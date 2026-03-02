SDK = 
  📚 库/API + 
  🛠️ 工具 + 
  📖 文档 + 
  🎯 示例代码 +
  🔧 调试工具

## ModelScope 为什么是 SDK

ModelScope 提供完整的开发工具包：
### 1. **库/API**（核心功能）
#Python库
from modelscope import snapshot_download  # 模型下载API
from modelscope.pipelines import pipeline  # 推理管道API
from modelscope.trainers import build_trainer  # 训练API

### 2. **命令行工具**
#工具集
modelscope download --model Qwen/Qwen2.5-3B  # 模型下载工具
modelscope list --model-type text-generation  # 模型列表工具
modelscope run --task text-generation  # 模型运行工具

### 3. **文档和示例**
- API 文档
- 使用教程
- 最佳实践指南

### 4. **调试和工具**
- 模型验证工具
- 性能分析工具
- 缓存管理工具

==因为SDK提供了模型下载API和命令行下载工具，所以下载模型前必须要下载ModelScope==
==pip install modelscope==