AIBrix Router 是 **AIBrix LLM 推理栈的智能流量网关**，作为 **Envoy Gateway 的扩展组件**，统一处理所有 LLM 推理请求的路由决策，屏蔽底层模型、适配器、硬件和调度策略的复杂性。

---
### 一、核心定位与架构
|特性|说明|
|---|---|
|**部署位置**|Envoy Gateway 扩展（通过 External Processing Hook）|
|**角色**|**唯一入口点**（Single Entry Point）|
|**抽象能力**|• 多模型管理  <br>• LoRA 适配器路由  <br>• 异构 GPU 后端  <br>• 多种扩缩容策略|
|**设计原则**|**低延迟 + 高吞吐 + 可插拔**|

---
### 二、内置路由策略（9 种）
|策略|适用场景|核心逻辑|
|---|---|---|
|**random**|基准测试/简单负载|随机选择 Pod|
|**least-request**|短请求/均匀负载|选择**进行中请求数最少**的 Pod|
|**throughput**|长文本生成|选择**已处理加权 token 数最少**的 Pod|
|**prefix-cache**|多轮对话/缓存复用|优先选择**已有 prompt 前缀 KV Cache** 的 Pod|
|**least-busy-time**|CPU 密集型任务|选择**累计处理时间最少**的 Pod|
|**least-kv-cache**|VRAM 敏感场景|选择**当前 KV Cache 最小**的 Pod|
|**least-latency**|低延迟要求|选择**平均处理延迟最低**的 Pod|
|**prefix-cache-preble**|高效分布式缓存|结合 **Preble 论文** 的缓存命中 + 负载均衡|
|**vtc-basic**|公平性要求|基于 **Virtual Token Counter** 平衡用户公平性与资源利用率|
|**pd**|Prefill/Decode 解耦|**拆分请求** 到 Prefill 和 Decode Pod|
|**session-affinity**|会话保持|通过 `x-session-id` 头实现 **粘性会话**|