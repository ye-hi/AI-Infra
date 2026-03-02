# 多模态大模型推理 MOC

多模态大模型推理是融合视觉、语音、文本等多源信息，通过大模型进行联合理解与生成，并在异构硬件上高效部署与执行的端到端过程。本 MOC 聚焦 **推理阶段** 的完整技术栈，从底层硬件互联到上层服务化，涵盖模型、引擎、优化、运行时与工程实践。

> 📌 本 MOC 下所有子笔记按主题归类于对应文件夹（如 `Engines/vLLM.md`），确保知识结构清晰。

---

## 🧱 1. 硬件基础（Hardware）
### 1.1 计算单元
- [[Hardware/CPU 推理优化]]
- [[Hardware/GPU 推理加速]]（CUDA Core, Tensor Core）
- [[Hardware/TPU 与专用 AI 芯片]]
- [[Hardware/VPU-NPU-Edge AI 芯片]]（如 Intel Movidius, Ascend）

### 1.2 互联与通信
- [[Hardware/NVLink 与 NVSwitch]]（GPU 间高速互联）
- [[Hardware/InfiniBand 与 RoCE]]（多机多卡通信）
- [[Hardware/RDMA 与 GPUDirect]]（零拷贝数据传输）
- 通信瓶颈分析：带宽 vs 延迟 vs 拓扑

### 1.3 硬件选型指南
- 吞吐 vs 延迟 vs 能效权衡
- 云端（A100/H100） vs 边缘（Jetson, 手机 NPU） vs 端侧（MCU）

---

## 🧠 2. 模型架构（Models）
### 2.1 基础组件
- [[Models/Transformer 架构详解]]
- [[Models/Vision Transformer (ViT)]]
- [[Models/语音模型架构]]（Whisper, WavLM, SpeechT5）

### 2.2 多模态融合
- [[Models/多模态架构]]（早期/晚期/跨模态注意力）
- [[Models/统一多模态表示]]（如 FLAVA, ALIGN）
- [[Models/Qwen-VL / Qwen-Audio]]

### 2.3 新兴架构
- Mixture of Experts (MoE)
- State Space Models (SSM) 如 Mamba
- Recurrent Vision Models

---

## ⚙️ 3. 推理引擎与运行时（Engines & Runtime）
### 3.1 专用推理引擎
- [[Engines/vLLM]]：PagedAttention、连续批处理、Async 引擎
- [[Engines/SGLang]]：高效提示编程、RadixAttention
- [[Engines/TensorRT-LLM]]
- [[Engines/DeepSpeed-Inference]]
- [[Engines/Hugging Face TGI]]

### 3.2 通用运行时
- [[Runtime/ONNX Runtime]]（CPU/GPU/NPU 支持）
- [[Runtime/Apache TVM]]（自动调优、跨硬件编译）
- [[Runtime/NVIDIA Triton Inference Server]]（模型并发、动态批处理）
- [[Runtime/OpenVINO]]（Intel 硬件优化）

### 3.3 互联与调度 Runtime
- [[Runtime/Ray Serve]]（分布式模型服务）
- [[Runtime/KServe]]（Kubernetes 原生推理）
- [[Runtime/BentoML]]（模型打包与部署）

---

## 🛠️ 4. 模型优化技术（Optimization）
- [[Optimization/模型量化]]（INT8/4, FP4, AWQ, GGUF, SpQR）
- [[Optimization/模型剪枝]]（结构化/非结构化，Magnitude/ASP）
- [[Optimization/知识蒸馏]]（Teacher-Student, 多模态蒸馏）
- [[模型切分MOC]]（Tensor/ Pipeline/ Sequence Parallelism）
- [[Optimization/投机推理（Speculative Decoding）]]
- [[Optimization/FlashAttention 与内存优化]]

---

## 🧩 5. 工程与部署生态（Deployment）
### 5.1 模型平台
- [[Deployment/Hugging Face 生态]]（Transformers, Accelerate, Optimum）
- [[Deployment/魔搭 ModelScope]]（阿里模型开放平台）
- [[Deployment/Model Zoo 比较]]（HF vs MS vs OpenXLab）

### 5.2 多模态框架
- [[Deployment/LangChain / LlamaIndex 与多模态]]
- [[Deployment/Unstructured / LlamaParse]]（多模态文档解析）

### 5.3 部署流水线
- [[模型下载与配置]]
- 模型格式转换：PyTorch → ONNX → TensorRT → GGUF
- 容器化：Docker 镜像构建、GPU 容器优化
- 编排：Kubernetes + KFServing / KServe
- 监控：Prometheus + Grafana 推理指标

---

## 🌐 6. 多模态推理场景（Scenarios）
- [[ViT]]
- 视频理解与问答（Video-LLM）
- 语音-文本-图像联合生成（如 GPT-4o）
- 机器人感知与决策（VLA: Vision-Language-Action）
- 边缘多模态（手机端实时翻译、车载感知）
- AIGC 工作流（文生图 + 图生视频 + 语音合成）

---

## 🔗 7. 资源与社区（Resources）
- 论文：[[多模态论文]]（CVPR, NeurIPS, ICML, ACL）
- 开源项目：
  - [[Resources/vLLM GitHub]]
  - [[Resources/SGLang GitHub]]
  - [[Resources/Triton Server Examples]]
- 博客与教程：
  - Hugging Face Blog
  - NVIDIA Technical Blog
  - 魔搭 ModelScope 教程
- 性能基准：[[Resources/MLPerf Inference Results]]