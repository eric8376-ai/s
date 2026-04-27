# 主流大模型指南

> 各大厂商大模型架构与特点一览

## 模型总览

| 模型系列 | 所属公司/机构 | 核心架构 | 架构特点 |
|----------|-------------|----------|----------|
| GPT系列 | OpenAI | Decoder-Only (Transformer) | 自回归生成；GPT-4开始引入MoE |
| Gemma/Gemini系列 | Google | Decoder-Only + MoE | 26B MoE（8专家激活2）；31B Dense旗舰 |
| Llama系列 | Meta | Decoder-Only (Dense) | 纯稠密架构，拒绝MoE以保证训练稳定性 |
| Qwen系列 | 阿里 | Dense + MoE + Hybrid Attention | Qwen3-Next：超稀疏MoE（512专家）+ Gated DeltaNet |
| DeepSeek系列 | 深度求索 | MoE + DSA稀疏注意力 | 三级门控路由；DSA降推理成本40-50% |
| Mistral系列 | Mistral AI | SWA + GQA + MoE + Mamba | 滑动窗口注意力；开源MoE先驱 |
| GLM系列 | 智谱AI | Encoder-Decoder + MoE | GLM-5：256专家激活8；前三层稠密 |
| Kimi系列 | 月之暗面 | Decoder-Only + 长上下文优化 | 滑动记忆窗口；分层注意力压缩；200万token |
| Claude系列 | Anthropic | Decoder-Only + 安全对齐 | 渐进式对齐训练；毒性率仅0.3% |
| ERNIE系列 | 百度 | 双塔知识架构 | 参数化+非参数化知识分离；KRAM检索增强 |
| BERT | Google | Encoder-Only | 双向注意力；MLM+NSP预训练 |
| T5系列 | Google | Encoder-Decoder | 统一文本到文本框架；Span Corruption去噪 |

## 架构分类

===+ "Decoder-Only"
    当前主流架构，自回归逐token生成。

    **代表模型**：GPT、Llama、Qwen、Claude

    **优势**：
    - 生成能力强
    - 架构简洁，易于扩展
    - 少样本学习能力强

    **适用场景**：文本生成、对话、代码编写

=== "MoE (混合专家)"
    多专家路由架构，激活部分参数提升效率。

    **代表模型**：Gemma、DeepSeek、GLM-5

    **优势**：
    - 总参数大但激活参数少
    - 推理成本低
    - 知识容量大

    **适用场景**：大规模部署、多任务场景

=== "Encoder-Decoder"
    编码器理解输入，解码器生成输出。

    **代表模型**：T5、GLM、BERT

    **优势**：
    - 理解与生成分离
    - 适合理解类任务
    - 对称结构训练稳定

    **适用场景**：翻译、摘要、问答

=== "长上下文优化"
    针对超长文本处理的架构创新。

    **代表模型**：Kimi（200万token）、Gemini（256K）

    **关键技术**：
    - 滑动记忆窗口
    - 分层注意力压缩
    - 稀疏注意力（DSA）

    **适用场景**：长文档分析、多轮对话

## 选型建议

| 需求 | 推荐模型 | 理由 |
|------|----------|------|
| 通用对话 | Claude / GPT | 综合能力强 |
| 代码生成 | Claude / DeepSeek | 代码能力突出 |
| 本地部署 | Gemma / Qwen | 开源、多尺寸 |
| 中文场景 | Qwen / GLM | 中文优化 |
| 长文本处理 | Kimi / Gemini | 超长上下文 |
| 知识问答 | ERNIE / GPT | 知识增强 |

---

[[index|← 返回 LLM基础]] | [[local-deploy|本地部署指南 →]]
