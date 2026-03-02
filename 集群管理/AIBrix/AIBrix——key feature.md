- **LLM Gateway and Routing**: Efficiently manage and direct traffic across multiple models and replicas.
- **High-Density LoRA Management**: Streamlined support for lightweight, low-rank adaptations of models.
- **Distributed Inference**: Scalable architecture to handle large workloads across multiple nodes.
- **LLM App-Tailored Autoscaler**: Dynamically scale inference resources based on real-time demand.
- **Unified AI Runtime**: A versatile sidecar enabling metric standardization, model downloading, and management.
- **Heterogeneous-GPU Inference**: Cost-effective SLO-driven LLM inference using heterogeneous GPUs.
- **GPU Hardware Failure Detection**: Proactive detection of GPU hardware issues.
- **KVCache Offloading and Cross-Engine KV Reuse**: High-Performance KVCache offloading framework supporting both naive KV offloading and cross-engine KV reuse.
- **Benchmark Tool**: A tool for measuring inference performance and resource efficiency.
# 理解 AIBrix：LLM 推理专用控制平面

核心定位：AIBrix 不是 Kubernetes 的替代品，而是在 K8s 之上构建的 **LLM 语义感知层**。K8s 管“基础设施拓扑”（Pod/Node 是否存活），AIBrix 管“LLM 语义拓扑”（模型/LoRA/KVCache 的实际状态）。二者协作：K8s 提供底座，AIBrix 叠加 LLM 专用能力。

---

## 1. LLM Gateway and Routing：语义级路由

### 问题本质

用户请求包含语义信息（如 `{"model": "llama-3-70b", "lora": "finance-v1"}`），但 K8s Service 只能基于静态标签做网络层负载均衡，无法感知 Pod 内部“实际加载了什么模型/LoRA/是否 ready”。

### 典型场景

企业用同一套 Deployment 模板部署 100 个推理 Pod，全部打标 `app=llm-worker`，具体模型通过环境变量区分：

- Pod-0：`llama-3-70b` + LoRA `finance-v1`（ready）
- Pod-1：`mistral-7b`（ready）
- Pod-2：`llama-3-70b`（冷启动中，模型未加载完）

**K8s Service 轮询分发** → 33% 概率路由到错误模型或冷启动 Pod → 请求失败/超时  
**AIBrix Gateway** → 查询运行时注册表 → 精准路由到 Pod-0

![[mermaid-diagram-2026-02-06-110257.png]]
### 关键机制

- **Unified AI Runtime（Sidecar）**：每个 Pod 内伴随运行，负责上报真实状态（模型名、LoRA、加载进度、queue_length）
- **动态注册表**：Gateway 基于此做路由决策，自动排除冷启动/过载/故障实例
- **Fallback 链**：主模型 SLO 不达标时自动切备用模型（K8s 无法跨 Deployment 路由）

> 💡 1 个 Pod ≠ 1 个推理实例
> 
> - 单 Pod 加载 10 个 LoRA → 对外暴露 10 个“推理实例”
> - 4 个 Pod 组成 TP=4 分布式推理 → 逻辑上是 1 个“推理实例”  
>     推理实例 = (模型权重 + LoRA 状态 + KVCache) 的语义单元，与 Pod 数量无固定映射


---
## 2. High-Density LoRA Management：轻量级多任务适配

### LoRA 是什么

- **Low-Rank Adaptation**：冻结基座模型权重，仅训练低秩矩阵（A×B）模拟权重更新 ΔW
- **优势**：70B 模型微调参数量从 70B 降至 0.1B（<0.2%），推理时可动态加载/卸载
- **类比**：基座模型 = 通用操作系统，LoRA = 轻量级 APP，秒级切换无需重启

### K8s 的局限

K8s 可调度 Pod，但无法管理“Pod 内部 LoRA 的加载状态”。例如：

- 用户请求需 `finance-v1` LoRA
- K8s 只知道“Pod-5 存活”，不知其是否已加载该 LoRA
- 若未加载，首次请求需等待数秒加载 → 违反 SLO

### AIBrix 方案

- **高密度共存**：单 GPU 同时驻留数十个 LoRA（共享基座模型权重，仅 LoRA 参数占显存）
- **路由感知**：Gateway 优先路由到“已加载目标 LoRA”的实例，避免冷加载延迟
- **生命周期管理**：自动卸载低频 LoRA 释放显存，按需预热高频 LoRA


---
## 3. LLM App-Tailored Autoscaler：语义感知弹缩

### 与 K8s HPA 的区别

|维度|K8s HPA|AIBrix Autoscaler|
|---|---|---|
|**扩缩指标**|CPU/Memory 使用率|LLM 专属指标：queue_length、tokens/sec、P99 延迟|
|**冷启动处理**|无感知，新 Pod 立即接收流量|模型预热完成前不加入路由表，避免首请求超时|
|**缩容安全**|达阈值即缩容|检查“无活跃请求 + 无 KVCache”后再缩容，避免中断长对话|
|**原子单位**|Pod|推理实例（1 Pod 可承载多实例，如多 LoRA）|

> ✅ AIBrix 不直接管理物理节点，而是管理“推理实例”的生命周期。物理节点扩缩仍由 K8s Cluster Autoscaler 负责，AIBrix 通过调整 Pod 副本数间接驱动。
> 

---
## 4. Heterogeneous-GPU Inference：SLO 驱动的异构调度

### K8s 的基础能力

- 通过 Device Plugin 识别 GPU 类型（A100/H100/L40S）
- 可用 `nodeSelector` 或资源名（如 `nvidia.com/h100: 1`）指定类型

### 不足之处

- 无法根据 **SLO 需求**（如“P99 延迟 < 200ms”）自动选择合适 GPU
- 无法混合调度：高优先级请求用 H100，低优先级用 L40S 降本

### AIBrix 方案

- **SLO → GPU 映射策略**：
```
policies:
  - slos: {p99_latency: "<200ms", context_length: ">32k"}
    gpu_types: [h100]  # 长上下文需大 HBM
  - slos: {p99_latency: "<1s", context_length: "<4k"}
    gpu_types: [l40s, a10]  # 短请求用低成本卡
```
- **动态降级**：H100 资源不足时，自动将非关键请求调度到 A100（需用户接受稍高延迟）

> ✅ K8s 管“把 Pod 调度到有 GPU 的节点”，AIBrix 管“这个请求该用哪种 GPU 才能满足 SLO 且最省钱”。


---
## 5. GPU Hardware Failure Detection：硬件级健康检查

### K8s 的局限

- Liveness Probe 仅检测进程存活（如 `curl localhost:8000/health`）
- 无法识别：GPU ECC 错误、显存损坏、PCIe 链路降级等硬件问题
- 结果：进程活着但 GPU 已损坏 → 请求持续失败，K8s 仍认为 Pod 健康

### AIBrix 方案

- **集成 DCGM/nvidia-smi**：Sidecar 实时采集硬件指标（ECC error count、温度、功耗）
- **主动隔离**：检测到异常时，Sidecar 主动将自身标记为 `unhealthy` 并上报注册表
- **流量迁移**：Gateway 立即停止向该实例路由，将请求重定向到健康实例

> ✅ 两层健康检查：
> 
> - K8s：进程级（“服务是否响应”）
> - AIBrix：硬件级（“GPU 是否可靠”）


---
## 6. KVCache Offloading & Cross-Engine KV Reuse：显存优化

### KVCache 是什么

- LLM 自回归生成时，需缓存已生成 token 的 Key/Value 向量，避免重复计算注意力
- 问题：128K tokens 上下文 → KVCache 占用 >80% 显存 → 限制 batch size 和并发

### 卸载（Offloading）原理

- **多级存储**：GPU 显存（L0）→ CPU DRAM（L1）→ Disk/Remote Store（L2）
- **策略**：不活跃请求的 KVCache 卸载到低速存储，活跃请求保留在 GPU
- **挑战**：PCIe 带宽瓶颈 → 需智能判断“卸载收益 > 重计算成本”

### Cross-Engine KV Reuse

- **场景**：多个请求共享相同前缀（如相同 system prompt）
- **优化**：首个请求生成的 KVCache 可被后续请求复用，避免重复计算
- **实现**：AIBrix 维护全局 KVCache 索引，路由时优先选择“已缓存该前缀”的实例

> 💡 类比操作系统虚拟内存：用“空间换时间”，支持超长上下文推理。


---
## 7. Unified AI Runtime：语义状态的桥梁

所有 LLM 语义能力的基石：每个 Pod 内伴随运行的 Sidecar，负责：

- 模型下载与校验（对接 Hugging Face/ModelScope）
- 上报运行时状态（模型/LoRA/KVCache/queue_length）
- 标准化指标采集（tokens/sec、P99 延迟）
- 与 Gateway 协同实现语义路由/弹缩

> ✅ 没有 Sidecar，AIBrix 就无法感知“Pod 内部真实状态”，退化为普通 K8s Service。