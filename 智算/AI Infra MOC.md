

|阶段|周期|核心目标|关键产出|对应 GitHub 路径|
|---|---|---|---|---|
|**P0: 基座构建**|W1-3|C++/CUDA 基础 + Transformer 原理|CUDA 算子 Demo + Anki 基础牌组|`01-Foundations/` + `mini_dl_framework.ipynb`|
|**P1: 内核基础**|W4-7|KV Cache + Attention + Profiling|PagedAttention C++ 实现 + 优化报告|`03-Inference-Kernel/` + `vllm_mem_snapshot.ipynb`|
|**P2: 引擎核心**|W8-11|vLLM/SGLang 调度器 + 源码贡献|引擎 PR/深度解析 + 自定义 Operator|`04-Engine-Practice/` + `vllm_basic_scheduler.ipynb`|
|**P3: 系统架构**|W12-15|分布式推理 + PD 分离 + 部署|多卡推理 Demo + K8s 部署脚本|`02-HPC-Core/` + `06-Deployment/`|
|**Buffer**|W16|查漏补缺 + 项目整合|GitHub 仓库 README 美化 + 博客整理|`00-Meta/` + `99-Resources/`|
|**P4: 求职冲刺**|W17-18|简历 + 面试 + 投递|最终简历 + 面试题库 Anki + 模拟面试||

## 🗓️ 每周详细任务（直接映射 GitHub 资料）

### 🔹 Phase 0: 基座构建 (Week 1-3)

**目标**：打通 C++/CUDA 开发环境，理解 Transformer 计算流，能手写基础算子

|周次|工作日任务 (2.5h/天)|周末任务 (7h/天)|核心产出|GitHub 资源映射|
|---|---|---|---|---|
|**W1**|• 配置 Linux C++/CUDA 环境  <br>• 学习 C++11/14 核心特性  <br>• Anki: CUDA 线程模型|• 手写 CUDA 矩阵乘法 (Global→Shared)  <br>• 阅读 `mini_dl_framework.ipynb`  <br>• 用 C++ 复现 MLP 前向|✅ `cuda_matmul.cu`  <br>✅ `mlp_cpp/` 目录  <br>✅ Anki: `CUDA::Basics`|`01-Foundations/编程与系统基础`  <br>`mini_dl_framework.ipynb`|
|**W2**|• 学习 GPU 内存层级 (HBM/Shared/Register)  <br>• 理解 Transformer Q/K/V 计算  <br>• Anki: 硬件参数|• 实现 CUDA Softmax + LayerNorm  <br>• 阅读 `pytorch_vista_deepseekV3.ipynb`  <br>• 用 Nsight 分析 Kernel 性能|✅ `cuda_norm_kernels.cu`  <br>✅ Nsight 截图报告  <br>✅ Anki: `Hardware::Memory`|`01-Foundations/深度学习核心`  <br>`pytorch_vista_deepseekV3.ipynb`|
|**W3**|• 学习 CMake/Pybind11  <br>• 理解 Attention 计算复杂度  <br>• Anki: C++ 内存管理|• 为 W2 算子编写 CMakeLists.txt  <br>• 用 pybind11 封装 CUDA 算子  <br>• 实现简易 Multi-Head Attention|✅ `CMakeLists.txt` + Python binding  <br>✅ `simple_attention.cpp`  <br>✅ Anki: `Cpp::Pybind11`|`01-Foundations/并行计算入门`  <br>`99-Resources/外部资源推荐`|

> 💡 **核心任务**：W3 结束前必须能用 C++ 调用自定义 CUDA 算子，这是后续所有工作的基础  
> 🔄 **扩展任务**：如果时间充裕，尝试用 Tensor Core 指令优化矩阵乘法（参考 CUTLASS）

---

### 🔹 Phase 1: 内核基础 (Week 4-7) ⭐️⭐️

**目标**：深入 KV Cache 机制与 Attention 优化，掌握 Profiling 方法论

|周次|工作日任务 (2.5h/天)|周末任务 (7h/天)|核心产出|GitHub 资源映射|
|---|---|---|---|---|
|**W4**|• 阅读 `vLLM(四)：KV cache 管理机制`  <br>• 理解 PagedAttention 原理  <br>• Anki: KV Cache 术语|• 用 C++ 实现简易显存池 (Memory Pool)  <br>• 阅读 `vllm_mem_snapshot.ipynb`  <br>• 对比不同 block size 的显存利用率|✅ `memory_pool.cpp/h`  <br>✅ 显存碎片分析图表  <br>✅ Anki: `Kernel::PagedAttention`|`03-Inference-Kernel/KV-Cache 核心技术`  <br>`vllm_mem_snapshot.ipynb`|
|**W5**|• 学习 FlashAttention 原理  <br>• 理解 MLA/MQA 优化点  <br>• Anki: Attention 变体|• 实现简化版 FlashAttention Kernel  <br>• 阅读 `attention_mla_flops_with_prefix_cache.ipynb`  <br>• 用 Nsight Compute 分析 Roofline|✅ `flash_attn_simple.cu`  <br>✅ Roofline 分析图  <br>✅ Anki: `Kernel::FlashAttention`|`03-Inference-Kernel/Attention 优化专项`  <br>`MLA_diff_mode_mfu_calculation.ipynb`|
|**W6**|• 学习 Nsight Systems/Compute  <br>• 理解 Memory Coalescing  <br>• Anki: Profiling 指标|• 对 W5 Kernel 进行 Profiling  <br>• 优化 Bank Conflict + Coalescing  <br>• 撰写性能优化报告|✅ 优化前后性能对比 (≥15% 提升)  <br>✅ `profile_report.md`  <br>✅ Anki: `Opt::Profiling`|`05-Performance-Opt/Profiling 方法论`  <br>`sglang_profiling_from_scratch.ipynb`|
|**W7**|• 学习量化基础 (FP8/INT8)  <br>• 理解采样策略 (Top-p/Temp)  <br>• Anki: 量化参数|• 实现 INT8 矩阵乘法 Kernel  <br>• 阅读 `quantization.ipynb` + `LLM_sampling.ipynb`  <br>• 对比量化前后精度/速度|✅ `quantized_matmul.cu`  <br>✅ 精度 - 速度权衡曲线  <br>✅ Anki: `Kernel::Quantization`|`03-Inference-Kernel/调度算法实战`  <br>`quantization.ipynb` + `LLM_sampling.ipynb`|

> 💡 **核心任务**：W7 结束前必须能独立分析一个 Kernel 的性能瓶颈并给出优化方案  
> 🔄 **扩展任务**：尝试实现 Prefix Cache 的零开销机制（参考 `attention_mla_flops_with_prefix_cache.ipynb`）

---

### 🔹 Phase 2: 引擎核心 (Week 8-11) ⭐️⭐️⭐️

**目标**：吃透 vLLM/SGLang 调度器，具备修改引擎和贡献源码的能力

|周次|工作日任务 (2.5h/天)|周末任务 (7h/天)|核心产出|GitHub 资源映射|
|---|---|---|---|---|
|**W8**|• 阅读 `vLLM(一)~(三)` 快速入门  <br>• 理解 Continuous Batching  <br>• Anki: 调度术语|• 手搓基础调度器 (`vllm_basic_scheduler.ipynb`)  <br>• 对比 Static vs Continuous Batching 吞吐量  <br>• 绘制 vLLM 请求生命周期图|✅ `simple_scheduler.cpp`  <br>✅ 吞吐量对比图表  <br>✅ Anki: `Engine::Scheduler`|`04-Engine-Practice/vLLM 深度剖析`  <br>`vllm_basic_scheduler.ipynb`|
|**W9**|• 阅读 `SGLang(一)~(二)`  <br>• 理解 RadixAttention 原理  <br>• Anki: Prefix Cache|• 实现 RadixAttention 核心逻辑 (`sglang_radix_attention.ipynb`)  <br>• 对比 Paged vs Radix 的显存效率  <br>• 分析多轮对话场景的收益|✅ `radix_attention_demo.cpp`  <br>✅ 显存效率对比报告  <br>✅ Anki: `Engine::RadixAttention`|`04-Engine-Practice/SGLang 特色技术`  <br>`sglang_radix_attention.ipynb`|
|**W10**|• 阅读 `vLLM(五)~(七)` 调度细节  <br>• 理解 Chunked Prefill  <br>• Anki: 调度算法|• 阅读 vLLM C++ 源码 (`cpp_src/`)  <br>• 尝试添加一个自定义 scheduling policy  <br>• 用 pybind11 暴露给 Python|✅ 引擎源码阅读笔记 (含调用链)  <br>✅ 自定义策略 Demo  <br>✅ Anki: `Engine::CppSource`|`04-Engine-Practice/vLLM 深度剖析`  <br>`chunked_prefill_and_flash_decoding.ipynb`|
|**W11**|• 学习投机推理原理  <br>• 理解 LoRA/Multi-LoRA  <br>• Anki: 加速技术|• 实现简易 Speculative Decoding (`speculative_decoding.ipynb`)  <br>• 阅读 `LoRA_to_Multi_LoRA.ipynb`  <br>• 对比不同加速方案的收益/开销|✅ `speculative_demo.cpp`  <br>✅ 加速方案对比表格  <br>✅ Anki: `Engine::Acceleration`|`03-Inference-Kernel/调度算法实战`  <br>`speculative_decoding.ipynb` + `LoRA_to_Multi_LoRA.ipynb`|

> 💡 **核心任务**：W11 结束前必须能解释 vLLM 调度器的完整工作流程，并能修改一个小功能  
> 🔄 **扩展任务**：尝试向 vLLM/SGLang 提一个文档 PR 或 bug fix，积累开源贡献记录

---

### 🔹 Phase 3: 系统架构 (Week 12-15)

**目标**：掌握分布式推理、PD 分离架构与生产级部署

|周次|工作日任务 (2.5h/天)|周末任务 (7h/天)|核心产出|GitHub 资源映射|
|---|---|---|---|---|
|**W12**|• 学习 NCCL 原理与 API  <br>• 理解 Ring/Tree AllReduce  <br>• Anki: 集合通信|• 用 NCCL C++ API 实现 AllReduce (`collective_operations.ipynb`)  <br>• 测试不同拓扑下的通信带宽  <br>• 分析 NVLink vs PCIe 差异|✅ `nccl_demo.cpp`  <br>✅ 通信带宽测试报告  <br>✅ Anki: `System::NCCL`|`02-HPC-Core/集合通信原理`  <br>`collective_operations.ipynb`|
|**W13**|• 学习 TP/PP 并行策略  <br>• 理解 Ulysses 优化  <br>• Anki: 并行策略|• 实现简易 Tensor Parallel Demo (`parallel_strategies.ipynb`)  <br>• 阅读 `ulysses_mha_demo.ipynb`  <br>• 分析通信 - 计算重叠优化|✅ `tensor_parallel_demo.cpp`  <br>✅ 通信重叠优化方案  <br>✅ Anki: `System::Parallel`|`02-HPC-Core/互联网络与拓扑`  <br>`parallel_strategies.ipynb` + `ulysses_mha_demo.ipynb`|
|**W14**|• 学习 PD 分离架构  <br>• 理解 KV Cache 传输优化  <br>• Anki: 架构设计|• 阅读 `PD 分离（一）~（二）`  <br>• 设计简易 Prefill-Decode 分离 Demo  <br>• 分析 KV 传输的压缩/流水线方案|✅ PD 分离架构设计图  <br>✅ KV 传输优化方案文档  <br>✅ Anki: `System::PDSeparation`|`04-Engine-Practice/vLLM 深度剖析`  <br>`PD 分离（一）` + `PD 分离（二）`|
|**W15**|• 学习 Docker/K8s 基础  <br>• 理解服务监控指标  <br>• Anki: 部署运维|• 编写推理服务 Dockerfile  <br>• 用 Prometheus+Grafana 监控 QPS/延迟  <br>• 实现简易健康检查端点|✅ `Dockerfile` + `docker-compose.yml`  <br>✅ Grafana Dashboard 截图  <br>✅ Anki: `Deploy::K8s`|`06-Deployment/容器与编排` + `监控与可观测性`|

> 💡 **核心任务**：W15 结束前必须能独立部署一个可监控的推理服务（单机即可）  
> 🔄 **扩展任务**：尝试实现 PD 分离的 KV Cache 传输优化（参考 `kv_cache_transfer_vs_recomputation.ipynb`）

---

### 🔹 Buffer Week (Week 16)

**目标**：查漏补缺，整合项目，准备面试素材

|任务类型|具体内容|产出|
|---|---|---|
|**项目整合**|• 整理 GitHub 仓库结构，美化 README  <br>• 为每个 Demo 添加运行说明和性能数据  <br>• 撰写 1-2 篇技术博客（如"手搓 PagedAttention"）|✅ GitHub 仓库 ready for interview  <br>✅ 2 篇技术博客链接|
|**知识复盘**|• 回顾 Anki 错题，强化薄弱点  <br>• 用 `00-Meta/面试题库索引` 自测  <br>• 模拟回答"请介绍你的项目"|✅ Anki 掌握率 ≥90%  <br>✅ 3 分钟项目介绍稿|
|**缓冲备用**|• 如果前面有任务未完成，本周补上  <br>• 如果进度超前，提前开始 `08-Job-Prep`|✅ 进度 100% 完成|

---

### 🔹 Phase 4: 求职冲刺 (Week 17-18)

**目标**：将技术能力转化为 Offer，精准投递 + 面试准备

|周次|工作日任务 (2.5h/天)|周末任务 (7h/天)|核心产出|GitHub 资源映射|
|---|---|---|---|---|
|**W17**|• 用 `08-Job-Prep/简历优化指南` 修改简历  <br>• 用 STAR 法则包装 3 个核心项目  <br>• Anki: 高频面试题|• 模拟面试（找朋友/录音自测）  <br>• 整理 `08-Job-Prep/高频面试题库` 到 Anki  <br>• 研究目标公司技术栈 (`08-Job-Prep/目标公司映射`)|✅ 最终版简历 (PDF)  <br>✅ 面试题库 Anki 牌组  <br>✅ 目标公司清单|`08-Job-Prep/` 全部文件|
|**W18**|• 开始投递（优先内推）  <br>• 每天复盘面试问题，更新 Anki  <br>• 保持 Anki 复习 + 轻度编码手感|• 模拟终面（系统设计 + 项目深挖）  <br>• 准备"反问面试官"的高质量问题  <br>• 心态调整 + 休息|✅ 投递记录表  <br>✅ 面试问题复盘文档  <br>✅ 心态平稳 ready for offer|`00-Meta/周计划模板` (用于投递管理)|


🔗 快速导航
📁 00-Meta/                    # 元数据与学习管理
├── [[00-Meta/学习目标与能力画像]]
├── [[00-Meta/周计划模板]]
├── [[00-Meta/面试题库索引]]
└── [[00-Meta/项目包装指南]]

📁 01-Foundations/            # Phase 0: 基础铺垫 (2-3周)
├── [[01-Foundations/基础概念理解]]
├── [[01-Foundations/编程与系统基础]]
├── [[01-Foundations/深度学习核心]]
└── [[01-Foundations/并行计算入门]]

📁 02-HPC-Core/               # Phase 1: HPC核心 (4-5周) ⭐️
├── [[02-HPC-Core/集合通信原理]]
├── [[02-HPC-Core/互联网络与拓扑]]
└── [[02-HPC-Core/调度与资源管理]]

📁 03-Inference-Kernel/       # Phase 2: 推理内核 (4-5周) ⭐️⭐️⭐️
├── [[03-Inference-Kernel/KV-Cache核心技术]]
├── [[03-Inference-Kernel/调度算法实战]]
└── [[03-Inference-Kernel/Attention优化专项]]

📁 04-Engine-Practice/        # Phase 3: 引擎实战 (4-5周) ⭐️⭐️⭐️
├── [[04-Engine-Practice/vLLM深度剖析]]
├── [[04-Engine-Practice/SGLang特色技术]]
└── [[04-Engine-Practice/其他引擎对比]]

📁 05-Performance-Opt/        # Phase 4: 性能优化 (3-4周)
├── [[05-Performance-Opt/Profiling方法论]]
├── [[05-Performance-Opt/典型优化Case-Study]]
└── [[05-Performance-Opt/优化思维训练]]

📁 06-Deployment/             # Phase 5: 工程部署 (2-3周)
├── [[06-Deployment/服务化架构]]
├── [[06-Deployment/容器与编排]]
└── [[06-Deployment/监控与可观测性]]

📁 07-Multimodal-Extension/   # 多模态作为扩展方向 🔄
├── [[07-Multimodal-Extension/多模态推理差异点]]
├── [[07-Multimodal-Extension/视觉Token-KV-Cache管理]]
└── [[07-Multimodal-Extension/多模态部署实践]]

📁 08-Job-Prep/               # Phase 6: 求职冲刺 (2-3周)
├── [[08-Job-Prep/项目包装策略]]
├── [[08-Job-Prep/高频面试题库]]
├── [[08-Job-Prep/简历优化指南]]
└── [[08-Job-Prep/目标公司映射]]

📁 99-Resources/              # 资源索引
├── [[99-Resources/InfraTech仓库索引]]
├── [[99-Resources/外部资源推荐]]
└── [[99-Resources/术语 Glossary]]


## 📊 学习进度追踪


| 阶段                            | 核心模块                  | 预计周期 | 状态  | 关键产出                      |
| ----------------------------- | --------------------- | ---- | --- | ------------------------- |
| `[[01-Foundations]]`          | 编程/深度学习/并行基础          | 2-3周 | ⬜   | MLP训练Demo、CUDA矩阵乘法        |
| `[[02-HPC-Core]]`             | 集合通信/互联/调度            | 4-5周 | ⬜   | Ring-AllReduce实现、通信拓扑设计   |
| `[[03-Inference-Kernel]]`     | KV Cache/调度/Attention | 4-5周 | ⬜   | 手搓调度器、PagedAttention Demo |
| `[[04-Engine-Practice]]`      | vLLM/SGLang源码实战       | 4-5周 | ⬜   | 引擎PR、自定义Operator          |
| `[[05-Performance-Opt]]`      | Profiling+优化闭环        | 3-4周 | ⬜   | 性能优化报告（≥20%提升）            |
| `[[06-Deployment]]`           | K8s+服务化+监控            | 2-3周 | ⬜   | 可部署的推理服务Demo              |
| `[[07-Multimodal-Extension]]` | 多模态扩展（选修）             | 贯穿   | ⬜   | Qwen-VL部署优化方案             |
| `[[08-Job-Prep]]`             | 项目包装+面试准备             | 2-3周 | ⬜   | GitHub项目集、面试题库、简历         |
📝 更新状态：`⬜ 未开始` / `🟡 进行中` / `🟢 已完成` / `⭐️ 已产出`
