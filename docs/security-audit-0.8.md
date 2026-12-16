# flowglass（dsh-flowglass 0.7.4）安全审计报告

> 本报告随 0.8.0 fork 一并保留，原始审计对象是上游 0.7.4。0.8.0 新增诊断快照的确定性遮蔽见 `docs/agent-observability-0.8.md`；本报告列出的旧问题除特别说明外仍待修复，不因版本升级自动关闭。

- 审计日期：2026-12-16
- 范围：`flowglass/` 源码及其实际发布产物 `flowglass/flowglass/lib/{index,client,remote}.js`；以流镜主包为限，附带检查官方 Markdown 渲染与构建信息。只读审计，未修改被审源码，未对运行中的 DSH 发起攻击性请求。
- 方法：对 HTML/属性/URL 输出点逐一定位，对 Remote 入口、状态反序列化、日志读取缓存、持久化写入做数据流追踪；关键源码逻辑与打包产物逐段核对。
- 结论摘要：**未确认可由会话正文/工具输出直接触发的 XSS、RCE、任意文件读取或未认证网络利用**。确认 3 项中等风险（持久化残留、缓存无界/可放大、增量读取竞态），另有 1 项依赖 DSH 传输层授权的 Remote 边界问题和若干低危/待验证项。HTML 转义与导出默认脱敏基线较好。

## 发现总览

| 编号 | 严重级 | 结论 | 状态 |
|---|---|---|---|
| SEC-01 | 中 | 成功发送后的原始 prompt 仍长期留在 localStorage | 已确认（源码+产物） |
| SEC-02 | 中 | 日志缓存/Reader 无上限，RPC `state.limit` 无上限，可致 Host 内存与 HTML 放大 | 已确认（末端可达性见文） |
| SEC-03 | 中 | 持久日志增量缓存并发竞态，重复拼接事件且错误状态会粘住 | 已确认（静态交错），建议并发用例复现 |
| SEC-04 | 中（条件性） | Native Remote 无请求 schema/会话归属校验，安全依赖 DSH 传输授权 | 代码已确认；外部可利用性需集成验证 |
| SEC-05 | 低 | BUILDINFO 源哈希与部分工作区文件不一致、对象原型键等加固项 | 已确认，非直接漏洞 |

## SEC-01｜分支发送后 prompt 持久化残留（中）

**证据**
- `flowglass/plugins/toolbox/client.js:3850-3852`：`saveFlowLaunchBatch` 对包含完整 `batch.prompt`、items 的批次执行 `localStorage.setItem(RT.storageKey('flow.launch.' + encodeURIComponent(batch.workspace || '')), JSON.stringify(batch))`；发送前 `3898` 再次落盘，失败/未知重试路径也坚持保留该批次。
- `flowglass/plugins/toolbox/client.js:3934-3941`：重挂载时直接读取该键并恢复批次，说明它是持久恢复数据而非内存态。
- `flowglass/plugins/toolbox/client.js:5784`：当 `registrationPending` 为假且所有 item 状态都是 `success` 时，`launchRecovery` 为 `null`，即“结束恢复”按钮及其清理逻辑不再渲染；`5798-5800` 是唯一显式 `removeItem`。
- 打包产物对应 `flowglass/flowglass/lib/client.js:4176`（写入）、`4260`（读取）、`6123`（删除）。成功批次不会自动走删除分支。
- 叠加面：`flowglass/plugins/toolbox/client.js:3212-3222` 的 `flow.zoom-runs.<cwd>` 还会保存 `normalizeZoomRuns` 中截到 240 字符的 prompt（`flowglass/plugins/flow/tool.js:1189,1201`）。即使原草稿由 `clearFlowDraft` 清掉，恢复批次与流镜历史仍留有痕迹。

**触发场景与影响**
用户在开工台粘贴含令牌或私有代码的 prompt 并开始分支；即使全部成功，`flow.launch.<cwd>` 仍保留完整明文，成功态没有可见删除入口。共用同一 Windows 账户/浏览器配置者、同步备份、磁盘取证或同源 XSS/恶意扩展均可读取。这是浏览器 profile 的隐私残留，非跨站直接读取，定为中危。

**修复与测试**
批次全部成功且注册完成后自动 `removeItem` 并在内存中清除 `prompt`；发送阶段完成后仅保留用于核对的最小信息（如 `hash(prompt)`/长度），不要将原文持续作为重试依据。`zoom-runs` 若无需跨重挂恢复，应去掉 prompt 或提供历史清除/保留期限。补测试：成功完成后该键不存在；未知/失败只在需要恢复时保存；页面重挂后不把已成功批次的 prompt 放回 React state；`clearFlowDraft` 后 localStorage 不再有原 prompt（允许的显式恢复状态除外）。

## SEC-02｜缓存/输入无上限导致 Host 内存与输出放大（中）

**证据**
- `flowglass/plugins/flow/tool.js:28-33`：模块级 `const readers = {}`，`if (!readers[sid]) readers[sid] = makeSessionLogReader(ctx, sq)`；没有淘汰、总数或字节上限。`1167-1168` 的 `zoomCache`/`zoomGrowth`、`29` 的 `growth`、`1271-1272`、`2014-2016` 同样只增不减，键为会话 ID。
- `flowglass/shared/host.js:109-174`（产物 `flowglass/flowglass/lib/index.js:242-314`）：每个 reader 持有捕获全部事件的 `cache`；活会话取 `snapshotEvents()`，持久会话走 `readSession`/`readFrom`，随后缓存整份数组和 header，不设条数/字符/字节预算。常驻 Host 浏览大量或超大历史会话后，各 session 的完整事件数组会一直被引用。
- `flowglass/plugins/flow/tool.js:2136` 只限制下界：`if (!Number.isFinite(Number(st.limit)) || Number(st.limit) < 60) st.limit = 60`；渲染时 `2051`：`const limit = ... Math.max(PAGE, Math.floor(Number(st.limit) / PAGE) * PAGE) : PAGE` 无上界。上限 `100000` 仅在 UI 动作 `2559`（`fmore`）中，直接经 RPC 传 `state.limit` 可绕过。
- `flowglass/plugins/flow/tool.js:2009-2021` 每次刷新都 `readLog` → `replayEventsOf` → `projectFlowItems` → `buildNodes`；工具结果/用户消息在 `parseItems`（`398-428`）被完整复制进 `resultText`/`full`。没有单事件或全日志字节上限，默认刷新间隔为 1 秒（`client.js:1347-1354`）。
- 客户端本地 live 文本有 8000 字符限制（`client.js:3240-3254`、`tool.js:302-303` 服务端二次裁剪），但这不覆盖持久日志、`fcontext` 全文、`zoom` 历史、`limit` 放大。

**触发场景与影响**
正常路径下打开大量含大型工具输出的会话就能让 Host 堆持续上涨；带自动刷新/大日志的会话触发反复全量解析，造成卡顿或 OOM。若调用方能够访问 Remote，则可循环传入新 `sid` 或极大 `state.limit`，强制读取并渲染更多内容，放大为可控 DoS。Remote 调用权限见 SEC-04；不假设任意网页可调用。

**修复与测试**
用有总内存预算的 LRU 替换 `readers`/`growth`/`zoom*`（按 sid、总条目数、总字节淘汰；使用 `Map` 或 `Object.create(null)`）；为日志读取、单事件、返回 HTML、`fcontext` 文本设置硬上限与截断标识；handler 对 `limit` 同时设上下界（如 60–1000），大历史走分页；避免每轮重解析未变内容。测试：1 万个不同 sid 后缓存大小有界；单条 10MB 工具输出不会生成超限 HTML；`limit=1e12` 被夹到上限；连续刷新内存/延迟稳定。

## SEC-03｜增量日志缓存竞态会把同一批新事件拼接两次（中）

**证据** `flowglass/shared/host.js:139-146`（产物 `flowglass/flowglass/lib/index.js:273-280`）：
`const inc = await sp2.readFrom(sid, cache.count)`，随后直接以 await 后的共享变量 `cache` 计算：`cache = { sid, count: cache.count + add.length, events: cache.events.concat(add), ... }`。

**触发场景与影响**
同一 sid 的两次读取并发进入增量分支（如两个面板/标签页、轮询与事件触发刷新重叠），都在旧数量 N 时调用 `readFrom(sid, N)`；期间磁盘追加 `[N,M)`。A 先恢复，缓存变成事件 `0..M`、count=M。B 再恢复时读取的是 A 的新 `cache`，又拼接同一段 `[N,M)`，得到含重复事件且 count 超过真实末尾的缓存。此后该 sid 的 `readFrom(sid, cache.count)` 从越界偏移读取，通常返回空增量，错误缓存会一直保留到走全量重读（重启/切回活会话）。后果是流程图出现重复消息/工具卡、节点数/运行状态错误、带入文本重复；属于完整性与可靠性缺陷，不是数据越权。竞态只在非 live 的持久读取路径出现；`snapshotEvents()` 同步路径不受影响。

**修复与测试**
在 `await` 前捕获 `const base = cache`；恢复后若 `cache !== base` 则重试/合并，只接受 seq 连续且大于 base 末尾的增量，并以 `base.count + accepted.length`、`base.events.concat(accepted)` 更新；或用 per-sid promise 队列串行化。测试：模拟 `readFrom` 返回延迟的 Promise，同时发两次读取后再追加一批，断言事件 seq 严格递增无重复、count 等于实际条数、后续增量可命中且不会越界。

## SEC-04｜Native Remote 信任调用方传入的 state/session（中，条件性）

**证据**
- `flowglass/flowglass/lib/remote.js:1-27` 导出 `toolboxNativeFlow/{tools,panel,plugins,sessionInfo}`，参数 codec 仅有 `Object.freeze({parse(value){return value}})` 一类直通定义，无字段白名单、长度/枚举/格式校验。
- `flowglass/flowglass/lib/index.js:3306-3345`：`NativeToolboxRemote` 将 `request` 交给 `registry.panel(request)`；`sessionInfo` 直接取 `request.session` 查会话 cwd/列表。`panel` 路径未将请求绑定到经认证的调用者/当前会话。
- `flowglass/plugins/flow/tool.js:2113-2150`：handler 接受任意 `state`，仅对部分字段做校验，`st.sid`、`st.home`、`st.crumbs`、`zoomRuns.routes/efforts` 元素等并未统一限制；`readLog(st.sid)` 可读不同会话。`fcontext`（`2560-2567`）只有在显式 `el.requireCompleted==='1'` 时才要求单条已完成助手消息，否则可取所选节点的完整文本（`fbookmark-jump` 的 `targetSid` 有正则，但仍是任意合法会话 ID）。
- 同一特性在 UI 中确实用于树内/子代理/多会话观察，因此跨会话读取是产品功能；问题在于 Host 只依赖传输/前端做约束，缺少自身的授权与输入边界。

**可利用性（需验证）**
本次只读审计**没有证明**未登录网页、模型工具或普通会话内容能调用 `toolboxNativeFlow`。若 DSH Remote 网关只允许已认证的本机用户且与 UI 同权，则主要是防御纵深/健壮性问题；若任何已装载前端、扩展或可被提示注入驱动的调用方能够发出 direct RPC，则可读取任意可读会话日志、cwd、构造超长输出/内存放大（SEC-02），风险升至中高。

**修复与测试**
按 DSH Remote 契约增加严格 schema 与数值/数组/字符串上限；在 Host 层获取经认证主体，并对 `session`/`state.sid`/`home`/`fcontext` 目标做与官方 session read 相同的权限与存在性校验，不以客户端字段决定权限；对未授权 sid 返回与不存在相同的错误。集成测试应覆盖：未认证调用被网关拒绝；认证用户 A 请求 B 的会话被拒；伪造 `sid="__proto__"/"constructor"`、超长 `limit`、超大 `__flowZoomLog`/`__flowSessionIndex`、未完成节点 `fcontext`（带/不带 `requireCompleted`）均有界且被正确校验。

## SEC-05｜低危、供应链与待验证项

1. **构建哈希漂移（低/需发布方确认）**：`flowglass/flowglass/BUILDINFO.json` 的 `sourceHashes` 与工作区不一致。`plugins/toolbox/flow-launch.js`、`plugins/toolbox/flow-stable.js` 在统一 CRLF→LF 后可匹配；`plugins/toolbox/host.js`、`shared/host.js` 即使换行归一仍不匹配。抽查产物 `flowglass/flowglass/lib/index.js:242-314` 与源码 `shared/host.js:109-174` 的读取/竞态逻辑一致，未发现被植入的额外逻辑；更像换行/构建产物记录问题，不能据此断言篡改。建议确定性构建、统一行尾、CI 重算哈希并附 SBOM/构建提交。包只有 peerDependencies（React、DSH 组件、typert-protocol、可选 dsh-better-sidebar），无自有 npm 运行依赖，供应链面较小；但根 `flowglass/package.json` 与发布包 `flowglass/flowglass/package.json` 的仓库 URL/peer 范围不同，发布时需确认来源。
2. **普通对象键（低）**：`readers`、`growth`、`zoomCache` 使用普通对象且键来自 sid；如 `sid="toString"` 会命中继承函数，`"__proto__"` 使调用抛错被 catch，尚未形成原型污染/RCE，但行为异常且 `readers` 无法淘汰。改用 `Map` 或 `Object.create(null)`。
3. **官方 Markdown 远程图片（待端到端验证）**：`flowglass/plugins/toolbox/client.js:3011-3012` 默认启用 Markdown 预览；官方 MarkdownText 的 URL 校验会拒绝 `javascript:` 等脚本协议，但 http(s) 图片会自动加载。若恶意工具结果/被注入的助手输出可生成带敏感数据的远程图片 URL，预览时可能向第三方发请求（IP/时间/URL 中数据泄露）。这是 DSH 官方组件的策略，需确认是否有代理/图片策略开关；flowglass 不应自行渲染 raw HTML。建议默认不自动拉取外域图片或使用受控代理。
4. **导出与“带入”**：`client.js:5212` 默认 `includeText:false`，JSON 不含摘要；勾选才含可见卡片 `textContent` 前 180 字符。SVG 仅对 `&<>\"` 转义、坐标为数值。`fcontext`/`zoomRelay` 可把所选内容或最近结论（最多 12000 字符）写入草稿但不自动发送；应提示工具输出/间接注入风险并给 `fcontext` 设字节上限。未发现导出自动写入会话 ID/cwd/隐藏详情。

## 已做得好的安全边界

- **HTML 输出**：`shared/host.js:3` 的 `esc` 覆盖 `& < > " '`；`flow/tool.js` 的消息、工具参数/结果、技能详情、crumb、notice、选项等均经 `esc`。`tool.js:1172-1203` 用 `/^[\w-]{1,80}$/` 约束 sid，`data-map-node` 等来源于受限 sid/数字。`normalizePresentationRules`（`142-165`）限条数/长度、颜色仅 `#RRGGBB`、工具名白名单，显示规则不能注入样式/标签；未发现正文控制的 `id/name` 或 DOM clobbering 路径。
- **React 原始 HTML**：`flowglass/plugins/toolbox/client.js:6218` 的 `dangerouslySetInnerHTML` 只接收 Host 生成的单一 `html`；稳定壳（`flow-stable.js`）的 `innerHTML`/模板解析也是重新挂载这一输出。Markdown 走官方 MarkdownText React 组件，raw HTML 分支不直接当标签执行；没有第二条来自消息的 `innerHTML` 数据流。侧边栏图标 `innerHTML` 来源为静态 SVG/注册表 icon，普通消息不可影响。
- **事件与攻击面**：主包静态注册只启用 `create_flow()`（`flowglass/flowglass/lib/index.js:3351`），未启用动态插件管理/重载；未注册模型工具（`registerTool` 直接抛静态未启用），未发现 `eval`/`new Function`/`child_process`/任意文件路径读取；`readLog` 只通过 DSH sessionQuery 读会话事件。
- **别名的隐私默认值**：live overlay 每 attempt 文本/推理各截 8000 字符；历史 prompt 截 240 字符；展示规则最多 24 条且字段有长度限制；SVG 仅转义后嵌入固定结构、下载用 Blob，不经过 `file://` 或服务端脚本。

## 建议优先顺序与复测

1. 先修 SEC-01（清理成功批次的 prompt）与 SEC-03（并发单测），收益确定、改动小；再实现 SEC-02 有界缓存与统一上限。
2. 在 DSH 真实 Remote 授权模型下完成 SEC-04 集成测试；完成前不要断言“模型可直接调用 Remote”或“未登录网页可读会话”。
3. 修复后回归恶意 Markdown/HTML/URL、`__proto__` 等 sid、超大工具返回、并发读取、成功后 localStorage、`fcontext` 上限及构建哈希。

**限制声明**：未做端到端攻击或网关渗透；SEC-04/SEC-05(3) 的可利用性需集成验证；其余证据来自只读源码。
