# 本地大模型部署指南

> 在普通电脑上运行开源大模型，无需高端显卡

## 桌面端推荐 (32GB内存)

| 场景 | 模型 | 核心特点 | 性能 | 内存占用 |
|------|------|----------|------|----------|
| **首选** | Google Gemma 4 26B MoE | MoE架构，256K上下文，原生函数调用 | Arena: 1441, LiveCodeBench: 77.1% | ~15GB (Q4) |
| **性能旗舰** | Google Gemma 4 31B Dense | 极致性能，支持多模态 | Arena: 1452, LiveCodeBench: 80.0% | ~20GB (Q4) |
| **数学/代码** | 智谱 GLM-Z1-32B | 双循环推理，128K上下文 | 代码漏洞识别92% | <10GB (INT4) |
| **轻量高能** | 阿里 Qwen3.5-9B | 高性能紧凑，22K上下文 | 多语言MMLU领先 | ~6GB (Q4) |

## 端侧推荐 (手机/树莓派)

| 场景 | 模型 | 核心特点 | 内存占用 |
|------|------|----------|----------|
| **端侧旗舰** | Google Gemma 4 E4B | 80亿参数，128K上下文，多模态 | ~6-8GB |
| **端侧首选** | Google Gemma 4 E2B | 手机/IoT优化，51亿参数 | ~3-4GB |
| **极致轻量** | 阿里 Qwen3.5-0.8B | 嵌入式/IoT，毫秒级推理 | ~1GB |

## 部署工具

| 工具 | 平台 | 特点 | 难度 | 推荐场景 |
|------|------|------|------|----------|
| **Ollama** | Win/Mac/Linux | 一条命令安装，模型库最全 | ⭐ 极低 | **首选**，快速上手 |
| **LM Studio** | Win/Mac | 图形化界面，无需命令行 | ⭐ 极低 | 新手用户 |
| **llama.cpp** | Win/Mac/Linux | 纯CPU优化最佳，GGUF格式鼻祖 | ⭐⭐⭐ 中等 | 深度定制 |
| **LocalAI** | Win/Mac/Linux | 兼容OpenAI API | ⭐⭐ 低 | 替换云端API |
| **vLLM** | Linux | 吞吐量最高，高并发 | ⭐⭐⭐ 中等 | 服务端部署 |

## 快速开始

### Ollama 安装

```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# 下载安装包：https://ollama.com/download

# 运行模型
ollama run gemma3:4b
ollama run qwen2.5:7b
```

### llama.cpp 编译

```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make

# 运行模型
./llama-cli -m model.gguf -p "你好"
```

## 模型下载

- **Hugging Face**: https://huggingface.co/models
- **ModelScope**: https://modelscope.cn/models (国内镜像)
- **Ollama Library**: https://ollama.com/library

## 注意事项

1. **量化选择**: Q4_K_M 是性能和质量的平衡点
2. **内存需求**: 实际运行需要模型大小 + 2-4GB 系统开销
3. **协议**: Gemma 4 系列采用 Apache 2.0，可免费商用

---

[[index|← 返回 LLM基础]]
