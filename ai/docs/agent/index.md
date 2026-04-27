# 代码智能体对比

主流 CLI 编程智能体的设计哲学与架构分析。

对比四大主流 CLI 编程智能体的核心设计哲学：Claude Code、OpenCode、Gemini CLI 和 Qwen Code。

这些工具代表了四种截然不同的智能体设计方向：

- **Claude Code**: "稳健的执行者" - TAOR 循环与动态规划
- **OpenCode**: "去中心化的乌托邦" - 多智能体协同与持久化记忆
- **Gemini CLI**: "务实的流程管控者" - 反应式架构与企业级策略
- **Qwen Code**: "严谨的架构工程师" - 确定性状态机与工程规范

### 核心对比

#### 设计哲学对比表

<div class="table-scroll">

| 维度 | Claude Code | OpenCode | Gemini CLI | Qwen Code |
|------|-------------|-----------|------------|-----------|
| **核心运行模式** | TAOR 循环 (Think-Act-Observe-Repeat)<br>"运行时越笨，架构越稳定" | 多智能体协同 (Crew/Coordinator)<br>Captain/Orchestrator 管理专职 Agent | 反应式 + 服务化<br>CLI → Core → Tools | 确定性状态机<br>严格定义的 Agent Loop |
| **任务规划** | 隐式规划 (emergent)<br>动态决定下一步行动 | 显式规划 (Deliberative)<br>先产出 plan.md 再执行 | 上下文驱动<br>依赖 GEMINI.md 注入规范 | 混合模式<br>支持 Plan 模式，等待用户确认 |
| **上下文管理** | 索引而非存储<br>Auto-Compaction 自动压缩 | 持久化学习 (ELF)<br>SQLite 存储黄金法则 | 分层注入与压缩<br>GEMINI.md 分级发现 | Token 敏感<br>循环检测防止死循环 |
| **工具调用** | Bash 即万能接口<br>模型自由组合 CLI 命令 | 专业化工具集<br>每个 Agent 配备专门工具 | 沙箱化执行<br>Policy Engine 管控 | 强类型注册表<br>支持 MCP 协议 |
| **安全权限** | 信任光谱设计<br>plan 到 bypass 分级 | 沙箱隔离<br>子 Agent 独立执行环境 | 策略引擎<br>企业级细粒度管控 | 执行模式分级<br>ApprovalMode 控制权限 |

</div>

### 各智能体详解

#### Claude Code —— "反脆弱"的执行大师

**核心特性**：
- TAOR 循环：Think (思考) → Act (行动) → Observe (观察) → Repeat (重复)
- Auto-Compaction：上下文使用 50% 时自动摘要压缩
- Sub-agent 隔离：子任务上下文独立，避免交叉污染

**设计亮点**：
- 承认模型会犯错，通过短闭环和主动压缩保持长任务稳定性
- 最接近人类"边做边想"的工作流
- Bash 工具作为万能接口，模型可自由组合原生命令

---

#### OpenCode —— "群体智慧"的乌托邦

**核心特性**：
- 多 Agent 协同：Captain/Orchestrator 管理专职 Agent
- ELF 记忆系统：SQLite 数据库存储跨会话学习成果
- Ultrawork 模式：Strategist 规划 → Agent 执行 → Critic 校验

**专职 Agent 角色分工**：
- **Captain/Orchestrator**: 总经理，分发任务
- **Strategist**: 战略家，制定计划
- **Lookout**: 侦察兵，分析代码结构
- **Craftsman**: 工匠，执行具体编码
- **Critic**: 审核者，质量把关

**设计亮点**：
- 解决单体 Agent 的"遗忘"和"多任务阻塞"问题
- 不同角色各司其职，分工明确
- 跨会话的"进化"能力，积累黄金法则

---

#### Gemini CLI —— "企业级"的守门员

**核心特性**：
- 反应式架构：CLI 前端 + Core 后端 + Tools
- Policy Engine：企业级策略引擎
- 分层上下文：全局 → 项目级 GEMINI.md

**安全管控机制**：
- 工具执行受策略引擎管控
- 支持细粒度策略（允许/拒绝/重写/审计）
- 分层级的 GEMINI.md 发现机制

**设计亮点**：
- 注重 API 交互稳定性
- 企业级安全特性
- 务实的流程管控方案

---

#### Qwen Code —— "工业级"的严谨工程师

**核心特性**：
- 确定性状态机：严格定义 Turn → Loop
- 状态检测：循环检测器防止死循环
- MCP 协议支持：强类型 ToolRegistry

**执行模式分级**：
- **Plan 模式**：只读规划，禁止工具执行
- **Auto-edit 模式**：自动编辑，中等风险
- **YOLO 模式**：完全自主，高风险

**设计亮点**：
- 代码结构清晰，边界条件考虑周全
- 适合嵌入 CI/CD 流水线（非交互模式）
- 工业级严谨性，降低调试难度

---

### 总结

| 智能体 | 设计哲学 | 适用场景 | 核心优势 |
|--------|----------|----------|----------|
| **Claude Code** | 稳健执行 | 复杂长任务、需要边做边想 | TAOR 循环稳定性高 |
| **OpenCode** | 群体智慧 | 史诗级任务、需要多角色协作 | 多 Agent 分工 + 持久记忆 |
| **Gemini CLI** | 流程管控 | 企业环境、需要安全审计 | Policy Engine + 分层上下文 |
| **Qwen Code** | 工业严谨 | CI/CD 流水线、非交互场景 | 确定性状态机 + 工程规范 |

## 代码智能体

- [[code-agents|代码智能体详细分析]]
- [[../prompt/|Prompt 工程]] - 提示词技巧与模板
- [[../mcp/|MCP 工具集成]] - Model Context Protocol 协议

---

[[../llm/|→ LLM 基础知识]]
