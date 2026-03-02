AIBrix 为 **大语言模型（LLM）推理服务** 提供了 **双模自动扩缩容框架**，结合 **Kubernetes 原生能力** 与 **LLM 专用优化**，支持从 **实时响应** 到 **预测规划** 的全场景需求。

---
### 一、核心架构：双模扩缩容体系

|模式|类型|决策依据|适用场景|
|---|---|---|---|
|**Reactive（响应式）**|Metrics-based|实时指标（GPU/请求/吞吐）|突发流量、动态负载|
|**Proactive（预测式）**|Optimizer-based|离线画像 + 优化求解|计划性负载、成本敏感|


---
### 二、四类扩缩容机制详解

#### 1. **HPA（Horizontal Pod Autoscaler）**

- **原理**：基于 CPU/内存/自定义指标的 Kubernetes 原生扩缩容
- **优势**：简单可靠，与 K8s 生态无缝集成
- **局限**：对 LLM 特有指标（如 KV Cache、Token 吞吐）支持有限
- **适用**：✅ 通用工作负载（稳定利用率场景）

#### 2. **KPA（Knative Pod Autoscaler）**

- **原理**：双窗口机制（稳定窗口 + 惊群窗口），快速响应突发流量
- **AIBrix 增强**：**内部直接采集指标**（非依赖 Prometheus 抓取），降低延迟
- **优势**：秒级扩缩容，适合流量尖峰
- **适用**：✅ 突发流量场景（如 vLLM + Llama2-7B）

#### 3. **APA（Advanced Pod Autoscaler）**

- **原理**：AIBrix 自研 LLM 专用扩缩容器
- **核心创新**：
    - **波动容忍缓冲**：减少因指标抖动导致的频繁扩缩容（Thrashing）
    - **LLM 指标感知**：深度集成 `kv_cache_size`、`token_out_count` 等
- **适用**：✅ 延迟敏感型 LLM 服务（需稳定性）

#### 4. **Optimizer-based（优化器驱动）**

- **原理**：**离线画像 + 在线优化**，**不依赖实时指标阈值**
- **工作流**：
    1. **LLM Request Monitoring**：分析历史请求模式（Token 分布、并发特征）
    2. **GPU Optimizer**：基于成本模型 + SLO 约束，计算最优 GPU 数量
    3. **主动下发**：提前调整资源，避免等待指标触发
- **优势**：
    - ✅ **前瞻性**：在负载到达前完成扩缩容
    - ✅ **成本最优**：异构 GPU 场景下精准平衡性价比
    - ✅ **SLO 保障**：基于历史数据预判资源需求
- **适用**：✅ 计划性负载（如营销活动）、✅ 异构 GPU 集群、✅ SLO 严格场景

---


### 三、关键指标集成（LLM 专属）

AIBrix 直接消费 **vLLM 等推理引擎暴露的指标**：

- `request_count`：并发请求数
- `token_in_count` / `token_out_count`：输入/输出 Token 量
- `engine_latency_ms`：端到端延迟
- `kv_cache_size`：KV Cache 占用（VRAM 关键指标）
- `engine_gpu_utilization`：GPU 利用率

> 🔑 **价值**：超越传统 CPU/Memory 指标，**真正理解 LLM 负载特征**