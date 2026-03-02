Qwen2.5 VL模型架构由三大核心模块构成：

**视觉编码器：** 采用原生动态分辨率[[Vision-Transformer|ViT]]，通过窗口注意力机制（8×8 patch窗口+4层全局注意力）实现计算量与分辨率的解耦。例如处理2K图像时，仅需传统方法1/4的计算资源即可保留完整空间信息
**多模态融合器：** 基于双层 [[多层感知机MLP]]将视觉特征压缩至语言模型维度，通过4×4 patch分组合并策略，将图像token序列长度降低75%，解决长序列输入效率瓶颈
**语言模型：** 继承Qwen2.5-LLM的18万亿token预训练权重，将1D RoPE扩展为时间对齐的MRoPE，使位置编码同时包含空间坐标（高度/宽度）与绝对时间戳信息，支持视频时序推理

## 总览

### 1. 相比于qwen2-VL的改进

- **Window attention**：  
    

- 在**vit encoder**部分，引入window attention，即一张图只在window范围内做双向attention，每个窗口的最大大小为112*112（即8*8个14*14的patch/token），这样可以进一步节省计算
- 如果一个窗口的尺寸小于112*112，也不会对他做padding，这样可以尽量保证图片在原生分辨率下做操作
- 在vit enocder部分，只有4层用的是基于整张图的full attention，其余层用的都是window attention

- **动态帧率采样(dynamic fps sampling)**：即可以人为设定采样帧率，按这个帧率对原始视频进行采样
- **改进3D mrope在T维度上的position_id计算方式**：从原来的默认值1，改成使用实际时间间隔进行加权计算
- 大幅扩展了qwen2vl的预训练数据集，从1.2万亿tokens增加到4万亿tokens
### 2. qwen2.5-VL训练的三个阶段

**stage1: 从头训练一个vit encoder**

- 使用的数据如下  
- **Image captions**：图像和对应的文本描述
- **Visual knowledge**: 涵盖名人、地标、动植物等识别数据，帮助模型积累视觉常识。
- **OCR数据**：从图像中提取的文本信息
- **使用[clip预训练](https://zhida.zhihu.com/search?content_id=259552779&content_type=Article&match_order=1&q=clip%E9%A2%84%E8%AE%AD%E7%BB%83&zhida_source=entity)**：使用（image, text）数据，在clip框架下进行预训练
**stage2: vit 和 qwenvl decoder的联合预训练**  
**stage3：长上下文预训练**
- **视频和代理任务数据**：为了处理更复杂的视觉-语言任务，强调对视频和代理任务的长时依赖理解
- **增加序列长度**：将序列长度从8,192增加到32,768，使模型能够处理更长的上下文。

### 3.process vision info
#### 3.1 图像预处理
- 处理异常图片，宽高比异常返回异常值
- 图片resize为28* 28

#### 3.2 视频预处理
对于每个视频做相同操作:
- 均匀采样
- 根据帧率计算采样间隔，再算时间维度上两个视频帧group的时间间隔= sample_fps * temporal_patch_size

### 4.ViT Encoder
#### 4.1 3D Conv
- 目的：做embedding，每个patch对应一个token，N个patch生成N个特征向量
![[Pasted image 20251010113548.png]]
输出的特征向量维度为：[t * patch_h * patch_w, conv_dim]
#### 4.2 MRoPE


## 相关论文
- 主论文： [[论文-Qwen-VL]]