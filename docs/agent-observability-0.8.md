# flowglass 升级调研：面向 Agent 可观测性（2026-12-16）

对象：`flowglass` v0.7.4（`README.md`、`CHANGELOG.md` 2026-09-30）。约束：插件 UI 仅能访问 DSH session 数据 + 浏览器；优先离线可验证、不接外部服务、不编造 DSH 未提供的字段。经过取舍收敛为 **5 项建议**。来源均于 2026-12-16 直接抓取；标“预印本”的结果未经同行评审；外部产品能力只作设计参照，不代表 DSH 已具备这些字段。

## 一、外部现状与方向

### 1. 可观测性：trace/span + trajectory 两层视图

- **OpenTelemetry GenAI**：[原页](https://opentelemetry.io/docs/specs/semconv/gen-ai/)已标迁移，约定于 2026-05-05 独立为 [semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai) 仓库（GitHub API）；[README](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/README.md) 标 **Development**。已有 `gen_ai.invoke_agent.*`（duration、inference_calls、tool_calls）、`gen_ai.execute_tool`、memory client、plan internal、evaluation 等 span/指标/事件；prompt、工具参数/结果、memory 属敏感内容，**默认 `NO_CONTENT`，原文须显式 opt-in**（`OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT`）。语义可借鉴但仍在变动，不能假设 DSH 具备这些字段。
- **LangSmith**：[runs→traces→threads，trajectory 是扁平有序消息投影](https://docs.langchain.com/langsmith/observability-concepts.md)，单 trace 上限 25,000 runs。[View traces](https://docs.langchain.com/langsmith/view-traces.md) 明确两层：**Trajectory view 先扫读定位**异常工具结果、意外子代理交接或延迟尖峰，**Details view 再钻取**单个 run 的输入输出、时序、token、错误；[成本](https://docs.langchain.com/langsmith/cost-tracking.md)按 Input（含 cache）/Output（含 reasoning）/Other 在 trace tree 逐 run 拆分。
- **Langfuse**：[Agent Graphs](https://langfuse.com/docs/observability/features/agent-graphs) 与 Tree/Timeline 并列；**Aggregated** 把重复步骤折叠为带计数节点（循环画成环），**Expanded** 展开每次调用便于逐步调试。[全文搜索](https://langfuse.com/docs/observability/features/full-text-search)可与 `level:ERROR`、`latency:>2` 等过滤组合；[成本](https://langfuse.com/docs/observability/features/token-and-cost-tracking)按 usage type（含 cached/audio）计；[Masking](https://langfuse.com/docs/observability/features/masking) 推荐在 OTel span 导出阶段用 `mask_otel_spans`。
- **Arize Phoenix**：[metrics](https://arize.com/docs/phoenix/tracing/llm-traces/metrics) 提供延迟分位、成本、prompt/completion token 细分（cache、reasoning 等）、LLM/tool span 错误趋势；[ATIF 导入](https://arize.com/docs/phoenix/tracing/how-to-tracing/importing-and-exporting-traces/importing-atif-trajectories)把上下文管理映射为 `compaction N`、多轮为 `turn N` AGENT span，`subagent_trajectory_ref` 自动嵌套；[Span Replay](https://arize.com/docs/phoenix/prompt-engineering/overview-prompts/span-replay)只重放单个 LLM span，不是整条 agent 的确定性重放。
- **W&B Weave**：[README](https://github.com/wandb/weave/blob/master/README.md) 把 **Agents**（conversation→turn→LLM→tool，自定义循环用 `start_conversation/start_turn/start_llm/start_tool`）与 **Calls**（普通 `@weave.op` 函数、评估器）分面；“会话结构”和“函数调用账本”是不同视图。

### 2. 多代理与长程：分支、压缩、审批都是需要被看见的状态

- Anthropic [多代理研究系统](https://www.anthropic.com/engineering/built-multi-agent-research-system)（2025-06-13）：orchestrator-worker + 并行子代理；agent 约用 chat 的 **4× token**，多代理约 **15×**；强调确定性重试/检查点、可恢复状态与 observability，并指出共享上下文紧密耦合的任务不适合该架构。
- Anthropic [context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025-09-29）：长程依赖 compaction、结构化笔记/agentic memory、子代理；子代理可消耗数万 token，却只向主代理返回约 1,000–2,000 token 摘要。**原始事件与模型实际看到的压缩/记忆内容不是一份数据。**
- HITL 已是运行时一等状态：[LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts.md) 的 `interrupt(payload)` 触发时由 checkpointer 保存状态，以 `thread_id` 为游标，`Command(resume=...)` 恢复；OpenAI Agents SDK [HITL](https://openai.github.io/openai-agents-python/human_in_the_loop/) 用 `needs_approval`（可接收 `RunContext`、解析参数、call id），对畸形参数 **fail closed**，决策按调用绑定并支持 `always_approve/always_reject`。其 [Tracing](https://openai.github.io/openai-agents-python/tracing/) 自动记录 generation/function/guardrail/handoff/audio spans，并以 `RunConfig.trace_include_sensitive_data` 控制敏感数据。审批等待/拒绝应能单独定位，而非混作普通工具错误。

### 3. 安全治理：轨迹即敏感数据，脱敏不可盲目

- [OWASP LLM Top 10 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/)：LLM01 Prompt Injection、LLM02 Sensitive Information Disclosure、LLM03 Excessive Agency、[LLM08 Hidden Context Exposure](https://genai.owasp.org/llm2026/llm082026-hidden-context-exposure/)（system prompt、工具 schema、检索策略、信任边界等）；[Agentic Top 10 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)：ASI01 Agent Goal Hijack、ASI02 Tool Misuse、ASI06 Memory & Context Poisoning、ASI08 Cascading Failures、ASI10 Rogue Agents。
- 厂商共同原则是**默认最小化、显式 opt-in**：OTel 默认不采集内容；[LangSmith masking](https://docs.langchain.com/langsmith/mask-inputs-outputs.md) 在上传前按规则/anonymizer 脱敏，[redact-secrets](https://docs.langchain.com/langsmith/redact-secrets.md) 区分 secret 与 PII；Langfuse 在导出阶段改 span；OpenAI SDK 有显式开关。flowglass 无上传链路，但本地摘要、复制、导出同样会带出视图。
- [When Redaction Breaks Debugging](https://arxiv.org/abs/2612.23685)（2026-12-15，预印本，合成客服测试床）：类型化占位符（`<EMAIL>`）令部分身份故障不可见，并丢失依赖片段比较的自然错误；保留派生片段（如 `<PHONE_2.last4>`）在检测器高召回时把可见自然错误从 15/79 提至 27/79，召回降到 70% 以下收益消失。**脱敏不应无差别抹掉诊断所需结构，且应允许受控揭示。**

### 4. 评估与研究：自动归因不可靠，过程证据与可复现轨迹更重要

- [LLM Agent 评估调查](https://arxiv.org/abs/2507.21504)（2025-07-29）按评估目标（行为、能力、可靠性、安全）与评估过程建立二维分类，指出角色化数据访问、可靠性、动态长程交互与合规缺口，呼吁整体、真实、可扩展评估。
- [Who&When](https://arxiv.org/abs/2505.00212)（v3，2025-06-02）含 127 个多代理系统失败日志；当时最佳方法仅 **53.5% 找对责任 agent、14.2% 找对失败步骤**。[AgentRewardBench](https://arxiv.org/abs/2504.08942)（v2，2025-10-06）用 1,302 条人工复核轨迹（成功、副作用、重复性）测 12 个 LLM judges，无单一 judge 全 benchmark 占优，规则评估还低报成功率。过程奖励（[AgentPRM](https://arxiv.org/abs/2502.10325)，2025-02-14；[后续预印本](https://arxiv.org/abs/2511.08325)，2025-11-11）研究逐步信号，但属于训练/评估模型，不是 UI 能离线算出的真相。
- [AgentDebugX](https://arxiv.org/abs/2607.18754)（2026-07-21，预印本）把调试组织为 Detect→Attribute→Recover→Rerun；其 DeepDebug 报告 Who&When 严格 agent+step 准确率 28.8%（单遍基线 21.7%），说明可诊断性仍是独立瓶颈。UI 应提供**结构证据与定位辅助**，不冒充根因裁判。

## 二、flowglass 基线与已核实缺口

| 维度 | 已有基础 | 已核实缺口 |
|---|---|---|
| 导出 | 只读回放按 durable seq 前缀重建，不注入 live/不重执行；本地 Blob 下载 | 导出仅取当前视口可见 DOM 卡片（`plugins/toolbox/client.js:5198-5229,5730-5779`）：kind/status/几何/visible，可选 `summary`=textContent 压空白截 180 字符；`schema:'flowglass-diagnostic/1'` 但 `version` 硬编码 `0.6.1`（与包 0.7.4 不一致）；无稳定节点 ID、seq、turn/step、调用关系、时间、usage、错误分类；滚动/缩放即变，不能复现 |
| 用量 | 消息 meta 有耗时、seq、错误、结束原因、重试、输出 token（`plugins/flow/tool.js:927-942`）；`retriesByStep` 解析 `dsh-llm-retry`（`:324,378`） | 分支概览只汇总 nodes/tools/toolErr/`tok`/lastTime（`:1278-1296,1593`）；`assistant/message.usage` 的 input/cache 等未入汇总，无覆盖率、错误率、重试链或耗时分布；只显示“输出 +N tok”会低估成本 |
| 对比定位 | 按完整输入证据对齐；缺证据标“未对齐”；共享输入去重；“仅看差异”；“需要关注”入口 | 文档与检索未见“首个可证分叉”或异常/重试链汇总；差异列表不等于定位，更未区分错误传播 |
| 隐私 | 本地运行、无上传；浏览器隔离标记/备注 | 工具输入 `details` 默认展开（`tool.js:920`），输出/复制给全文；导出 `includeText` 直出摘要；无模式检测、遮蔽预览或显式原文开关 |
| 长流导航 | 键盘卡片、返回/Esc、焦点恢复；查找/类型/状态筛选，最多 200 节点并提示缩小 | 无 Aggregated/大纲层；逐卡 Tab/滚动扫描大流，缺少按轮次/子代理/异常直接跳转的结构地图 |

## 三、5 项可落地升级建议（按优先级）

| 优先级 | 建议 | 成本 | 本次一次实现 | 离线验证核心 |
|---|---|---|---|---|
| P0 | 1. 可信诊断快照 v2 | 中 | 适合 | 固定 `capturedAt` 时滚动/缩放/折叠后全量导出字节稳定，字段可回溯 |
| P0 | 2. 分支用量与失败账本 | 小–中 | 适合 | 汇总=逐节点之和；缺失/重试不重不漏 |
| P1 | 3. “首个分叉 + 异常链”只读诊断 | 中 | 适合做确定性最小版 | 对齐 fixture 精确定位；未对齐拒绝定位 |
| P1 | 4. 本地敏感值遮蔽与受控揭示 | 小–中 | 适合 | 假 secret fixture 默认不泄漏；显式揭示才见原文 |
| P2 | 5. 结构大纲与键盘渐进披露 | 中 | 可做最小大纲；完整虚拟化不在本次 | 键盘-only 可跳转/返回；ARIA/焦点断言通过 |

### 1. P0｜可信诊断快照 v2（中，适合本次）

**价值/证据**：让同事或评估流程按稳定 ID、seq、调用关系复现问题。现代可观测以 run/span/trajectory 为可核对单元（OTel invoke_agent/execute_tool/usage、LangSmith runs/traces、Phoenix ATIF 的 compaction/turn/subagent 结构）；当前导出只是视口截图的文本化。

**方案**：`flowglass-diagnostic/2` 从规范化节点模型生成，脱离 DOM 几何。manifest：schema 版本、真实包版本、`capturedAt`、会话 key、`scope: full|viewport`、节点数、`missingFields`、`content: redacted|original`。节点：稳定 key（优先来源 seq/callId，缺失用确定性复合键）、kind、status、turn/step、父/分支、callId、起止 seq/时间、usage 原始字段、错误/重试标记、脱敏后文本引用。全量模式稳定排序；触顶显式 `truncated` 与总数，不静默截断。布局几何只作独立 layout 调试段。

**离线验收**：合成会话含并行工具、重试、缺 usage、子代理、未知回执。`scope=full` 在滚动、缩放、折叠、改视口前后逐字节一致（测试注入固定 `capturedAt`）；每个节点能按 ID 回查 fixture；缺 usage 标 `null/未记录`，不填 0；`version` 等于包版本；诊断段不含坐标。无需外部服务。

### 2. P0｜分支用量与失败账本（小–中，适合本次）

**价值/证据**：多代理 token 约为 chat 的 15×，只算输出会误导分支比较。LangSmith Input/Output/Other 细拆、Langfuse usage type（cached/audio）、Phoenix 延迟分位与 LLM/tool 错误趋势、OTel prompt/completion/cache/reasoning 指标，都说明应按使用类型和调用层级核算。

**方案**：从已读取事件计算 节点→轮次→分支/全局 账本：inputTokens、outputTokens、cacheReadTokens、其余 usage 原始键（有则显示，名称以 DSH 为准）、LLM 调用数、工具调用数、失败工具数、错误数、重试次数（`dsh-llm-retry`）、已有时间戳可算的耗时、`usageCoverage = 带 usage 的 assistant 调用 / assistant 调用总数`。**不估算缺失 token、不内置美元价格**；跨分支仅在指标都有值且 coverage 可比时给 delta，否则“不可比/缺失”；按消息/调用 ID 去重，避免重试/回放重复计。

**离线验收**：两轮正常 usage 汇总等于逐条相加；缺一条 usage+重试+错误工具时 coverage 正确（如 2/3），缺失不伪装为 0，重试不重复计调用/错误；两分支 coverage 不同时不输出“谁更省”的定论；UI 明示输入/输出/缓存读取/缺失；断网无请求。

### 3. P1｜“首个分叉 + 异常链”只读诊断面板（中，适合做最小版）

**价值/证据**：错误显现处常非起因；Who&When 显示步骤归因很难，AgentDebugX 将归因独立成环节并保留不确定性；Phoenix Tool Response Handling 要求保留完整重试/后续调用序列，OWASP ASI08 提醒级联失败。基线“对齐/未对齐”是天然基础。

**方案**：只对**已对齐**分支按轮次/证据键比较规范化工具序列、输入、结果/状态，返回 `firstDivergence`（两侧节点 ID、对齐键、差异维度：输入/工具/结果/状态/耗时；无差异则“未发现可见分叉”）；存在未对齐区间则标“该区间无法定位”，不硬凑。异常链只连接显式错误节点、失败工具、`dsh-llm-retry` 重试，以及与同一调用/步骤 ID 或明确父子关系相连的邻居。只画可见关联，**不推断语义因果、不给责任分/排序、不自动重跑或改提示词**。

**离线验收**：步骤 1、2 相同、步骤 3 工具不同 → 精确给首差与两侧 ID；仅结果不同 → 标“结果差异”；含未对齐区 → 不给确定性首差；同调用重试只沿显式链出现一次；DOM 断言无“根因/责任/评分”，点位后焦点落到对应节点，不触发发送/重跑。

### 4. P1｜本地敏感值遮蔽与受控揭示（小–中，适合本次）

**价值/证据**：轨迹含提示词、工具输出、凭据/PII；OTel `NO_CONTENT`、OpenAI `trace_include_sensitive_data`、LangSmith/Langfuse 导出前脱敏都体现默认最小化。OWASP LLM02/LLM08 与脱敏调试预印本同时表明：既要防泄漏，也不能把用于定位的上下文无差别抹掉。

**方案**：纯函数 `maskSensitive(text)` 供展示、复制、摘要导出与原文导出共用。首版仅高置信模式：常见 API key/长随机令牌、Bearer/JWT、私钥块、`password=/token=` 赋值、邮箱、电话；返回 `{maskedText, findings:[{type,start,end,placeholder}], counts}`，不上报/不记录原值。默认展示遮蔽预览；占位符保留类型，必要时保留诊断所需尾部/前缀片段。只有点“揭示”或导出显式选“包含原文（可能敏感）”才出现原值，manifest 记录 `content` 模式；搜索摘要、复制、导出统一走该层，避免复制口漏出。标注“模式匹配，非完整 DLP，不能保证覆盖全部密钥/PII”。

**离线验收**：假 key、JWT、邮箱、私钥、普通报错 fixture：默认 UI/复制/导出均不含原值，counts 正确；点揭示仅当前字段显示原文，按钮 `aria-pressed` 与焦点可验证，再点恢复；错误码/路径等普通文本不被删到不可用；manifest 模式正确；超长输入有界耗时；断网一致。

### 5. P2｜结构大纲与键盘渐进披露（中，可做最小只读版）

**价值/证据**：先扫读后钻取的厂商做法之外，[WCAG 2.2](https://www.w3.org/TR/WCAG22/)（W3C Recommendation，2023-10-05）要求键盘可达（2.1.1）、焦点顺序合理（2.4.3）、焦点可见（2.4.7）；[WAI-ARIA APG Disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)规定展开/收起按钮语义。flowglass 键盘基础好，但长流缺聚合/大纲，逐卡 Tab 难以跨数百节点定位。以上是设计目标，**不是当前实现的合规结论**。

**方案**：从规范化节点树生成可选“大纲”面板，按 轮次→子代理分支→工具/错误 分组；连续重复只读步骤折叠为带计数组（如“读取文件 ×6”），点击展开真实节点。用原生 button 做 disclosure，`aria-expanded/aria-controls` 同步；跳转将焦点放到目标卡片并保留来源，Esc 返回；流式更新只用节制 live region 宣告计数，不逐 token 打扰。**只做结构摘要与跳转，不重写画布、不承诺完整虚拟化或性能达标。**

**离线验收**：200+ 节点 fixture 仅用键盘可打开大纲、展开/收起、跳到异常、Esc 回原卡片且焦点可见；不可交互元素不占 Tab 停靠点；`aria-expanded/aria-controls` 与实际可见区一致；Tab 顺序与视觉顺序一致。DOM/ARIA 断言 + 键盘走查，不把 axe 或截图通过称为完整 WCAG 认证。

**边界**：不做自动质量/根因裁判，不做云同步/远程价目。审批、权限、sandbox、compaction、memory 仅在 DSH 可读持久化事件存在时显示，否则“未记录/不适用”；模式遮蔽不保证完整 DLP，最小大纲不声称完整 WCAG 合规。

## 本次 0.8.0 落地与边界

2026-12-17 的首个 fork 版本选择了风险最低、离线可验证且直接提升诊断价值的两项 P0：

- **P0-1 诊断快照 v2 的服务端基础**：新增 `flowglass-diagnostic/2`、`flowglass-ledger/1`，从规范化节点模型导出稳定 ID、seq、kind/status、输入输出（预算内）、失败码、重试链和 usage 原始 field；不包含 DOM 几何。输出有节点数/文本预算、截断标记、确定性遮蔽报告与 FNV-1a 摘要。查看器按钮仍保留旧版 v1 导出。未实现建议中的完整 `missingFields`/子代理父引用/外部采集导出。
- **P0-2 的最小账本**：`buildFlowLedger` 按模型和轮次汇总已记录的 usage 字段、消息/工具/子代理/重试数量，不猜缺失 token、不内置货币价格。覆盖率与跨分支比较留待后续版本。
- **隐私**：导出前确定性遮蔽私钥块、JWT、Bearer/Basic、常见 key、凭证赋值、邮箱、手机号；v2 有 `redaction` 报告。未实现 UI 的受控揭示、全视图脱敏、自动外域图片策略。
- **未落地**：P1 首个分叉/异常链面板、P2 结构大纲与键盘渐进披露、完整虚拟化；审计中的 SEC-01～SEC-04 也未在本版本声称修复（详见 `docs/security-audit-0.8.md`）。
