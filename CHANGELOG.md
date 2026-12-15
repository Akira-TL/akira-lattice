# Changelog

All user-visible changes to stable skills will be documented in this file.

## Unreleased

- 核心提示词新增“决策前调查”：影响较大的决策与推荐须先调查项目事实和一手来源再下结论，调查深度与出错代价相称；局部、易回退或有惯例可循的选择直接决定并说明；推荐须给出依据，未核实的判断须明说。

- 更新 `skills/matt` 固定版本：`parallel-execution` 只对带并行元数据的任务生效，多个 Agent 协作普通工作项不使用其领取协议；共用跟踪器账号时，单一协调者派工即构成领取互斥。

- 更新 `skills/matt` 固定版本：`bug` 标签颜色由 `#ea7866` 加深为正红 `#d9303e`，与 `spec` 橙色区分；主仓标签说明同步。

- 更新 `skills/matt` 固定版本：Matt 工作流标签统一为 10 个并规定颜色；wayfinder 只用单个 `wayfinder` 标签、类型写入正文，to-spec 为规范议题打 `spec`，领取工作项时把 `ready-for-agent` 换成 `doing`，建标签时同步已有同名标签颜色并删除不用的 GitHub 默认标签。

- 更新 `skills/akira` 固定版本：Guard 暂存检查改为一次批量读取 Git 索引，暂存数万个文件时耗时为分钟级；符号链接与子模块不再参与内容检查，shell 语法检查预开 `extglob` 并跳过声明其他解释器的脚本。新增仓库内 `.akira/guard.toml` 配置文件，目录直接文件数改为超过 8 个提醒、超过 15 个失败，支持平铺目录豁免，并区分本次新增与改名搬入的文件；独立工作树的 `.git` 文件不再计入。57 项 Guard 测试通过。

- 核心提示词禁止为确认文件变化或一致性而额外进行哈希、校验和及逐字符、逐字节校验；优先通过 Git 查看变化，必要检查限于已版本化或本次拟版本化文件，避免重复执行仍适用的检查。

- 删除 `agent-team` 推送后逐字节核对文件内容的要求，更新 `skills/akira` 固定版本。

- 核心提示词新增开发约束：代码文件禁止编写注释，设计、接口、使用及维护说明统一写入项目 `docs/`，并随代码变更同步更新。

- 更新 `agent-team` 实例管理：需要增员先询问用户，开启和关闭均须明确确认，具体模型由用户确定；派工、交回和节点结束时检查闲置并提醒关闭，等待决定期间保留实例。同步 `skills/akira` 固定版本。

- 接入用户提供的 `agent-team`，作为 Akira 系列项目级可选技能，登记能力目录并更新 `skills/akira` 固定版本；保留每仓固定团队及五份角色参考，补充现有提交门禁、发布前检查和用户开启独立验收会话的边界，不改变基础安装集合。

- `browser-access` 可读长会话默认监听空闲页面变化，合并事件并主动输出变化片段；机器接口显式启用通知，动作回读不重复通知，退出自动移除监听，文档刷新或失去页面身份时停止。

- `browser-access` 后续观察及动作回读仅返回真实节点变化片段，区分新增、更新、删除与顺序变化；截断时不误报删除。

- `browser-access` 的可读交互与 Python 会话默认在点击、输入、填写和实际选文件后回读，提供 `--no-observe` 显式关闭；机器 JSON 接口继续按需开启，文件预检不回读，回读失败不重试动作。

- 修正 `browser-access` 局部去重被普通块级包裹中断的问题：Airbnb 真实正文返回已合并 20 处局部重复文字，并精简 14 个长链接，独立卡片与控件继续保留。

- `browser-access` 默认优先显示当前可见弹窗，正文范围外的弹窗也先返回；按前后关系排序，正文不重复输出相同节点，共享总预算。提供 `--no-overlays` 显式关闭优先观察，不自动确认或关闭弹窗。

- `browser-access` 默认将长链接放入明确标注的路径预览，保留引用点击及 `resolve-artifact` 原址读取；增加 `--full-links` 显式读取模式，避免长查询参数挤占观察预算。

- `browser-access` 默认合并局部连续文字中的重复标签与重复价格组合，保留独立控件、卡片、表格单元格和预格式化文本，输出实际合并数量。

- `browser-access` 折叠普通 DOM 包裹节点，引用仅保留给可交互元素与必要观察根节点；改为有界显式栈遍历，解除 16 层导致的正文中断，并保留行内空格、预格式化文本与表格合并属性。默认预算为 6000 字符和 256 个保留元素；真实语雀页面的正文默认提取完整，可见文字核对一致，深层与引用交互回归通过。

- `browser-access` 默认精简 DOM 省略全部 `class` 属性，保留元素引用；通过 `--include-classes` 或 `include_classes: true` 按需读取原始类名，变化比较按相同选项隔离。真实浏览器回归通过，并从现有语雀页面只读提取实际返回。

- `browser-access` 的精简 DOM 默认附带元素引用，覆盖命令行观察、长会话及动作后回读；提供 `--no-refs` 或 `refs: false` 显式关闭，保持旧 JSON 控件元数据接口兼容，并验证节点替换与刷新后的引用失效保护。

- 集成 `browser-access` 的交互改进：同会话省略重复 DOM，等待返回具体条件和实际内容，动作可合并指定区域回读并在回读失败后阻止依赖动作；增加动作前有界等待、文档内元素引用及失效保护。截图支持视口、元素和整页，默认可保存临时 PNG，同会话可省略重复图片；技能要求保存后调用图片查看能力完成视觉检查。真实浏览器与 Midjourney、auto-gpt 调用兼容性验证通过；后台事件推送和异常退出回收尚未实现。

- 记录 `browser-access` 的开源实现研究：对照 Playwright MCP、Chrome DevTools MCP、agent-browser、browser-use 与 Stagehand 的观察、定位、事件及收尾机制，列出可借鉴方案和验证边界；本轮不改变浏览器执行行为。

- 调整 `browser-access` 默认返回：Agent 直接读取保留层级、定位属性与实时状态的精简 DOM，以及动作的实际回读结果；JSON 改为显式机器接口，保留 Midjourney 等旧脚本的兼容入口。DOM 在页面侧限制节点和字符数量，正文支持按偏移续读，连续操作复用连接；错误保留必要观测和定位线索，原有任务归属收尾与页面锁定继续生效。

- 重新设计 `browser-access` 的任务收尾：任务开始记录实例与页面归属，结束、取消或终止后默认关闭本任务启动且仍独占的实例，复用已有浏览器时只清理本任务新建页面；人工接管、未保存输入或持续等待时保留必要页面并说明原因。新增不启动浏览器的 `close` / `stop` 命令，核对实例与准确页面范围并验证关闭结果，保留持久配置；115 项含真实浏览器的回归测试及随后补充的 14 项收尾专项测试通过，实际关闭与配置保留验证通过。

- 更新 `skills/akira` 固定版本：纳入此前保留的 `midjourney-discord` 命令分派重构，各子命令统一返回结果并规范缩进，命令行为保持不变；37 项本地测试通过。

- 明确 Guard 行宽仅约束识别出的代码与构建脚本：文档（包括 Markdown 代码块）、配置、数据与资源文件不设 Guard 单行上限，按项目自身规则排版。更新 `skills/akira` 固定版本，补齐 Makefile、Dockerfile、CMake 构建脚本识别，并豁免 `.min.js` 等压缩生成文件的行宽；既有语法与其他架构检查保留。35 项 Guard 测试通过。

- 明确全局格式化规则的执行时机：编写与迭代阶段允许紧凑排版以减少词元消耗，每次提交前统一格式化并满足可读性与行宽要求，编写过程中无需为提交行宽反复手工排版。

- 全局提交规则要求优先复用或建立项目级提交前钩子，按项目及文件类型执行格式化与单行长度检查；保护未暂存内容，格式化产生差异后审查并选择性重新暂存。无法使用钩子时显式执行等价检查，格式化后仍超长的新增或修改行需保持语义手动拆分。

- 更新 `skills/akira` 固定版本：Git Guard 默认拦截新增或修改的代码行超过 120 字符，支持 `akira.guardMaxLineLength` Git 配置与 `--max-line-length` 临时覆盖，按暂存内容报告文件及行号；未改动的历史长行不阻塞提交，全目录检查仍报告历史问题。31 项 Guard 测试通过。

- 修复 `auto-gpt` 多页续接漏检：使用稳定消息 ID 识别虚拟历史中的新轮次，发送后只读等待新用户消息确认；正常入口改为不因事件或 30 分钟到期退出的持续观察进程，保留全部页面与未确认待办，旧会话或旧用户裁决不能确认新任务。默认按已核验布局定位完整助手活动，未知或不唯一时拒绝；75 项本地测试（含独立浏览器回归）通过，并已在四个真实已打开会话完成只读核对。本轮只修改本地源码与仓库固定版本，不推送或更新已安装技能。

### Added

- 为 `auto-gpt` 增加默认 30 分钟的单次控件等待期限：到期返回完整内存基线，Agent 可保留掉线计时和已报告标记继续等待，不触发正文读取、刷新或发送。新增期限、基线交接和非法参数测试；真实长时间监听直接使用本地源码，不以推送或更新安装为前提。
- 修正 `auto-gpt` 对断线提示的漏检：识别状态区域中“连接已中断，正在等待完整答复”，连续观察至少 3 分钟后才通知 Agent；自然恢复、发送状态、观察缺口或新轮次会取消候选或重新计时。脚本不刷新，Agent 先完整读取回复并保护输入现场，同一中断轮次只尝试一次恢复。20 项观察测试及 3 项独立本地浏览器测试通过；真实现场的前置保护拒绝了刷新，随后页面自行恢复。
- 将 `midjourney-discord` 接入已合并的 `browser-access` 长连接执行层：默认浏览器下先发现已打开频道，再按用户意图绑定频道与必要的准确页面 ID；整次业务命令复用同一连接，关闭、换址或重新加载后失去绑定，不自动换页或重发。新增频道发现、消歧及会话适配测试，37 项本地测试通过；真实 Discord 上传／生成等回归仍未执行。
- 更新 `auto-gpt` 的控件观察方式：前台只读脚本每分钟检查全部 ChatGPT 页面的停止、发送／语音等控件，稳定状态不输出事件或读取对话正文；控件变化后才交给 Agent 完整读取回复并判断续接或暂停。控件基线仅在内存中传递，取消观察保留浏览器；11 项聚焦测试和原专用窗口的一分钟静默／取消验证通过。
- 接入实验性 `auto-gpt` 技能源码：复用 `browser-access` 专用可见窗口，由当前 Agent 每分钟检查全部 ChatGPT 页面，完整阅读回复后显式续接或暂停；保留用户草稿和默认配置，不使用 Pro，不保存聊天，不建立自动发送后台服务。技能尚未通过 Skiloom 安装。
- 固定 `auto-gpt` 适用验证记录：真实任务自然传输超时后，由 Agent 阅读回复并发起一次“继续”，新用户轮次与新回复确认成功；单独列出尚未真实复现的人工、错误暂停及并发分支，不保存实际聊天。
- 补充 `auto-gpt` 七个独立空白页机械场景：已有草稿、输入后新增文字、模型／回复变化、生成状态和非 ChatGPT 目标均阻止动作，正常输入对照只触发一次本地回车；测试页已关闭，真实任务未受修改。
- 明确 `auto-gpt` 本轮以本地源码与适用验证交付；补充直接使用仓库内 `browser-access` 的测试入口，远端推送和 Skiloom 安装不作为测试完成前提。
- 记录 `auto-gpt` 专用可见浏览器与当前 Agent 会话监听的启动阶段执行能力调查，明确一分钟观察、人工认证及输入冲突的验证边界。

- 补齐主仓 Matt 工作流配置：集中使用 `Akira-TL/akira-lattice` GitHub Issues，明确工作流标签映射、原生子议题与阻塞关系、共享账号串行领取，以及现有 `CONTEXT.md` 和 `.agents/adr/` 读取约定。
- 固定 `Akira-TL/skills` 新版本并加入实验性 `midjourney-discord`：通过用户已授权、已登录的 Discord 浏览器会话调用 Midjourney Bot，提供精确频道锁、`/info` / `/help` / `/settings` 只读命令、`/imagine`、任务状态与原图解析、按 message ID 的 U/V / Upscale / Remix 操作和附件下载；组件动作使用真实 pointer click 并按源 Prompt 关联结果，避免 Discord 虚拟列表复用导致跨任务误操作。该能力依赖 `browser-access`，通过 Skiloom 作为用户级 Codex Skill 安装，不读取 Discord token/Cookie，也不提供账号设置修改或 `Vary (Region)` / `Custom Zoom` 等复杂模态流程。
- 更新 `browser-access` 固定版本：支持专用浏览器数据目录、配置子目录与独立连接地址，以及 `profile-save` / `profiles` / `--profile` 命名配置保存、查询和选择；不提供参数时继续使用原有 `agent-browser`、`localhost:9222` 与 `.agent-browser\profile`。配置管理不读取、导入或管理日常 Chrome 配置；自定义实例控制前核验实际目录，拒绝目录不匹配、默认目录占用及相互嵌套，保存配置本身不启动浏览器。
- 建立公开的 `Akira-TL/akira-video-skills` 产品仓并以 `skills/video` submodule 接入 Lattice；首版提供 `akira-video` Primary Router，以及视频脚本、复用素材、镜头、一次性生成包、审片、整片后期核心 Skill 和可选广告领域 Skill。
- 为 Akira Research 的 Review series 增加 `review-revision`：修回再审按 evidence-before-persuasion 固定原 concern / resolution criterion，先检查真实 revised artifact 再核对 response letter，并区分已解决、部分解决、合理降低 Claim 闭合、新证据改变原问题与当前仍无法判断。
- 为 Akira Research 的 Review series 增加 independent review / project-informed mentor review 信息边界、正式同行评议报告、多视角隔离语义与真实第三方未发表稿件的 confidentiality / generative-AI policy gate；只有目标 venue 当前规则明确允许且授权成立时才处理第三方全文。
- 为 `akira-research-skills` 的 Review series 增加 `review-literature`：在 novelty / priority / contribution 判断前建立 bounded field frame 与 closest prior work，要求强 prior-work 判断读取足够原始内容，并复用 `literature-access` / `research-standards` 而不创建 Research Literature canonical state。
- 为 `akira-research-skills` 增加与 `akira-research` 平级的 `akira-review` 顶层 Router 及 `review-science` 核心科学评议 Skill：支持部分或完整科研材料的 Assessment Boundary、Research Question / Claim 重建、Claim-driven scientific assessment、可验收 Concern，以及“严在 Claim，克制在 Scope”的最低诚实修复边界。
- 建立公开的 `Akira-TL/akira-knowledge-skills` 产品仓，并以 `skills/knowledge` submodule 接入 Lattice；当前只固定 Akira Knowledge 产品边界与未来 `akira-knowledge` Primary Router 名称，尚无可安装 Skill。
- 扩展 Akira Knowledge 的探索记录：补充开源 Agent / Obsidian 知识库项目中的能力分层、round-trip safety、Raw Source / 长期 Knowledge、最小结构与写权限边界观察，并吸收 Akira Research 已落地的人类可读层 / Agent 内部层、单一 canonical editable source、用户内容 authority boundary 等设计原则；仍不将这些探索材料视为已定对象模型或 Skill 契约。
- Initialized the `akira-skills` repository structure.
- Added the first productivity skill, `general-word-document-generation`.
- Added `visible-browser-form-automation` for WSL-to-Windows Chrome CDP automation, dynamic form inspection, human-visible review, upload handoff, and explicit pre-submit safety boundaries.
- 为 `browser-access` 增加可复用的 Chrome DevTools Protocol 控制 CLI，统一 Agent Chrome 生命周期、target 选择、DOM 操作、文件上传与网络观察，并要求优先复用该执行层而不是临时编写 WebSocket/CDP 包装脚本。
- Added separate runtime source, user documentation, lifecycle directories, repository instructions, and shared terminology.
- Added the `akira` Router-owned Git + symlink Skill installer for shared source checkout, machine registration, update, remove, inspect and doctor workflows.
- Added canonical global static Agent configuration under `core/`, with on-demand references and runtime links.
- Added the harness-agnostic `agent-orchestration` Skill for mapping already-defined work units onto execution primitives actually provided by the current Agent harness, without making it a Parallel protocol dependency.
- Added `scientific-presentation-authoring` for structuring scientific presentations, writing evidence-bounded result slides, adapting reference-deck design rules without copying template content, and applying `humanizer-zh` to Chinese slide text.
- Added cross-platform Lattice deployment/check scripts and the `akira-guard` Skill execution layer for architecture thresholds, Skill structure validation, staged syntax checks, and guarded Git commits.
- Added `core/references/matt-skills.md` to record ownership and selective upstream-reference rules for the maintained `Akira-TL/matt-skills` repository.
- Added root `install.sh` and `uninstall.sh` as the human-facing static Agent configuration deploy and uninstall entry points.

### Changed

- 更新 `auto-gpt` 固定版本：身份核验显式允许浏览器查询等待 30 秒，外层进程等待 45 秒，修复 Windows 进程核验超过原 15 秒默认值时阻塞观察启动与续接的问题；实例不符或超时仍拒绝操作，不自动重启或重发。
- 核心提示词明确目录创建边界：任务工作目录及用户已授权的现有目录内可创建文件和子目录；范围外新建目录须先说明路径与用途并取得用户许可，工具间接创建和符号链接目标同样受约束，临时切换目录不扩大授权范围。

- 核心提示词增加直接表达规则：先说观点，删改没有信息增量的防御性表述，保留影响准确性、证据理解与结果使用的必要限定；文章和论文写作按需读取 `core/references/direct-writing.md`，覆盖贡献主线、指标与实验、不利结果、审稿意见、中英文表达及定稿检查，正文语言遵从用户指定或原稿语言。

- 补齐 `auto-gpt` 单页隔离的关闭处理：失败页面被关闭时单次返回移除事实，清理未知记录，不误报恢复或重新打开页面。

- 集成 `auto-gpt` 的低消耗监听与读取改进：正式入口隔离单页采集失败，重复错误及空轮询不再逐分钟汇报；正文按同一版本分段返回，已核验的独立长编码载荷单列摘要并按需读取。减少临时启动源码和调试信息进入上下文；执行器定期返回仍可能唤醒模型，不承诺零消耗。保留一分钟采样、30 分钟交接、人工判断与单次发送边界。

- `auto-gpt` 发送后独立确认用户消息和控件，不再依赖已被网站替换的旧回复容器；虚拟历史计数不增长时保留未确认，由 Agent 立即回读新轮次或新回复，仍不重发。15 项本地回复与动作测试通过。
- `auto-gpt` 独立本地浏览器测试先等待准确测试网址再建立文档锁，避免刚创建标签页仍在初始导航时偶发身份拒绝；不放宽真实页面锁。
- 修复真实监听发现的 `auto-gpt` 回复读取阻塞：`display: contents` 根容器通过可见后代或直接文字判断，不再因自身没有矩形返回未匹配；15 项本地回复与动作测试通过。
- `auto-gpt` 单次入口保留规范错误码，明确区分回复／模型选择器未匹配、多个匹配和排除范围重叠，减少真实监听时仅凭异常类型的重复调查；14 项本地回复与动作测试通过。
- 澄清 `auto-gpt` 的回复判断：中断前的助手活动和实际进展也是必须完整读取的资料，缺少固定标题或最终总结不算完全无回复；新入口布局未知时保留公共会话的严格保护路径。
- `auto-gpt` 回复提取保留 `display: contents` 的可见子节点与显式换行，避免布局容器无矩形时遗漏说明；新增独立本地浏览器验证。
- 固定 `auto-gpt` 本轮验证记录：区分真实持续观察与本地单次入口测试，保留重建时采集错误及尚未自然复现分支，不把旧刷新验证当作当前授权。
- `auto-gpt` 的采集失败补充规范错误码、阶段和失败目标，避免仅凭异常类型重复核对全部页面；不输出异常正文或协议上下文，仍由 Agent 决定只读恢复。
- `auto-gpt` 提供 Agent 显式发起的单次续接入口：一个连接完成焦点、输入、回车与新用户消息确认，绑定已读版本及非 Pro 模型，结果不明不重发。42 项本地观察、回复读取与动作测试通过，真实监听由用户指定的 Luna 子智能体继续承担。
- `auto-gpt` 增加经 Agent 核验的回复提取：完整回复、界面控件和机械载荷分开，载荷摘要仍绑定回复版本；四项独立本地 Chromium 场景通过，减少工具面板文字变化与编码输出造成的重复读取。
- `auto-gpt` 改为同一前台进程持续返回控件变化，30 分钟到期才交接完整基线；Agent 保留待处理队列并优先核对已结束对话。断线只等待自然恢复，取消旧的三分钟掉线事件和刷新分支；不更新本地安装来测试。
- 固定 `browser-access` 的复用连接保护修复：Python 与逐行会话的协议调用支持严格布尔保护条件，异步条件失败、非法参数或页面变化均不发送动作；避免续接为了保护输入而反复重建连接。
- 合并 `94d5` 开发树的 `browser-access` 整改与主树 `auto-gpt`、专用配置及 Midjourney 修改，固定同时保留页面目标锁定和单次动作条件复核的版本；合并后 99 项浏览器测试（含 16 项本地 Chromium 测试）与 25 项 Midjourney 本地测试通过，真实 Discord 业务回归继续保持待执行。
- 为 `auto-gpt` 的人工输入保护固定 `browser-access` 新版本：显式页面调用可在同一连接中先核对只读条件，条件未严格返回 `true` 时不发送动作；保护检查不决定续接或停止。

- 更新 `browser-access` 固定版本：本地专用 Chrome 改为核对 Windows 端口所有者、实际启动参数及调试实例标识，不再为身份核验强制添加 `--enable-automation`；无法核验时继续拒绝控制，网站认证仍交由用户人工处理。

- 更新 `browser-access` 固定版本：Windows Chrome 自动启动前实际检查调试端口的回环绑定能力，被系统保留或占用时提前报错，不再打开无法连接的窗口；不自动更换配置端口。

- 更新 `midjourney-discord` 固定版本：新增本地单图/多图参考上传、Discord CDN attachment URL 解析、带图 `/imagine`、image-prompt 文本签名关联、同一根任务的 grid / selected image / variation / upscale 结果 `collect` 与 `download-all`；实测完成双参考图上传 → Midjourney 生图 → U1/U2 → 任务树收集 → 全部图片下载闭环。运行入口同时禁写 Python bytecode，避免直接从 Skiloom immutable store 执行时生成 `__pycache__` 并触发 `CorruptStoreEntry`。

- 更新 `browser-access` 固定版本：新增固定目标的长连接会话和公开 Python 接口，统一错误码，强化作用域定位、真实点击、输入与文件上传验证，并提供变化等待、失败证据、截图、网络条件和资源解析。通用执行层通过单元、模拟协议、本地动态页面及 WSL 到 Windows Chrome 上传验证；真实 Discord 业务回归仍由上层技能在授权频道执行。
- 更新 `midjourney-discord` 固定版本：将浏览器/消息解析底层与 CLI/动作层拆分，保持现有 Discord 频道锁、Midjourney 生成、Remix 与下载行为不变，并通过 Akira Guard 的代码规模阈值检查。

- 更新 Akira Knowledge 固定版本：新增 Material Record 的显式结案治理，允许已核验但无需沉淀为长期知识的材料在绑定 current revision、记录原因并取得明确确认后进入 `已处理`；同步修正材料状态镜像写入后的 Authority fingerprint，将 Authority edit / Maintenance CLI 适配器从总入口下沉到专用模块，并要求 schema 8 缺失 Material resolution 结构化 Authority 时 fail closed，避免静默重建空治理表。

- 更新 Akira Video 固定版本到多 Agent 友好的语义目录命名：Video、Material、Scene、Shot、Batch 正式目录统一采用 `<编号前缀>_<中文语义描述>`，编号仅作排序提示、完整目录名才是路径身份；Scene 内 Shot 顺序由 `SCxx.md` 显式维护，Batch task 保留完整中文目录名，并同步 `akira` Catalog / 人类说明到当前 Material / Scene / Shot / Batch 模型。

- 更新 Akira Video 脚本写作能力：增加按需台词与互动写法参考，在不改剧情结构 / 事件的前提下，用身体反应、视线、停顿、打断、本能声、沉默、重复词 / 小动作、配角即时反应和潜台词把功能性对白改成自然表演；潜台词只用于指导表演，进入 Shot / 视频 Prompt 时只编译可观察动作、声音状态、时间窗口和正式台词。

- 更新 Akira Video 固定版本：新增按需逐镜 Prompt 写法参考，从真实 Scene 导演稿抽象目的 / 前因、空间 Blocking、站位与机位、摄影、相对时间节拍、台词、光声、入口 / 计划出口、参考 / 约束等写法，并明确这些字段如何编译为视频模型 `prompt.md`；复杂 Shot 可参考完整导演稿密度，简单 Shot 仍按真实需要裁剪。

- 更新 Akira Video 固定版本到 Material / Scene / Shot / Batch / Take 模型：取消长期 Generation / Input Version 层，人物 / 地点 / 道具 / 声音 Material 直接共置对象记录、用途 Prompt 与返回 Take，视频 Shot 直接共置 `SHOT.md`、`prompt.md` 与视频 Take；Prompt 文本历史由 Git 保存，真实外部执行由保留的 `Bxxx` 快照冻结。视频 Prompt 统一编译参考图身份及对应生图 Prompt、角色站位、景别、焦段、镜头时长、机位 / 运镜、主体动作、光影、场景氛围、台词、相对时间戳与 Continuity In / Out；Receive 的幂等状态也收回 Batch，不再污染 Material / Shot 目录。

- 更新 Akira Video 固定版本到 Scene / Shot 视频生成模型：可复用资产继续使用 G/I/Take，成片视频不再建立 G；每个 `SCxx` 目录直接包含 `SCxx.md` 与多个 `SHxxx/`，每个 Shot 通常约 5–30 秒并表示一段内部不断开的连续画面，直接拥有 `SHOT.md`、Input Version 与 Take，发生切镜即建立新 Shot。`Bxxx` 批次可混合资产 G/I 与视频 Shot/I，Receive 分别写回原 G 或原 SH，并拒绝旧 `Vxxx/generations/Gxxx` 视频目标。

- 更新 Akira Video 固定版本到简化生成组织：单支视频直接位于 `video/Vxxx_*`，共享人物 / 地点等对象的 Prompt 与 Generated Take 在对象自己的 G 内共置，资产逻辑版本直接引用 G/take；外部执行改为可同时包含多个 G/I 的 `video/batches/Bxxx/`，共享参考只复制一次并就地保留 `Bxxx.tar.gz`，不再为每个 G 建 `.tmp` 包或 handoff；同时增加人物、环境与场面调度（Blocking）专用 Prompt，并同步 `akira` Catalog 的 Video 产品说明。

- 更新 Akira Video 固定版本到新生产拓扑收口阶段：统一共享资产、单支 `Vxxx`、Generation / Input Version / Take 与 `Vxxx/edit/` 的正式路径和采用边界，删除仍暴露旧 Shot-owned Take 流程的生成包兼容命令，并把媒体审片 / 交付 QC 测试改为自包含当前拓扑夹具；完整 Video 子仓验证通过。

- 更新 Akira Video 固定版本到生成 / 接收实现验证阶段：在已接受的单 Agent Production、共享资产 + 单支视频、Generation / Shot 解耦设计上，新增作用域化 G / I outbound pack、输入冻结、G 内连续 Take、幂等 Receive、用户实际改输入后的 I 映射、分批返回 / 中断恢复和正式接收后自动清包，并以一次性短片、两集共享资产升级、返工恢复三个完整案例验证；完整 Skill 迁移仍后续进行。

- 更新 Akira Video 固定版本到已接受的下一阶段生产模型文档：明确单 Agent / `video-production` 唯一流程负责人、共享资产 + 单支视频记录、Generation 与 Shot 解耦的 G / I / take 追溯，以及幂等 Receive / 自动临时包清理；当前仅归档设计决策，Skill 重构尚未实施。

- 更新 Akira Video 固定版本到当前完整制作骨架：增加 `video-audio`、角色 / 场景 / 灯光设计、严格四视图、小说改编与对白时长、镜头摄影 / 表演 / 交互 / 连续性、项目内一次性生成包 CLI、返回候选真实审片、声音 / 字幕 / 多语言 / finishing、统一模型适配器契约与三组独立黑盒 fixture；保持浅目录、无项目状态数据库、广告与模型适配按需安装。

- 更新 Akira Video 固定版本：增加 `video-design` 角色 / 场景视觉设计能力，并恢复人物、衣物角色、普通衣物、道具、场景五套严格 1:1、2×2 四视图生图模板；四视图只负责稳定已确认设计，不替代视觉设计本身。

- 更新 Akira Video 固定版本：将剧情/素材/镜头/审片/后期的详细生产规范下沉为按需 references，并加入 Runway、Veo、Seedance 三个不进入默认闭包的 in-progress 模型适配 Package。

- 扩展 `akira` first-party Catalog 与 Lattice submodule 拓扑：AI 视频制作通过 `akira-tl/akira-video-skills/akira-video` 作为项目级 `workspace` 入口，完整核心依赖由其 `skiloom-package.toml` 解析，广告与模型适配能力按需增加。

- 将 Akira Guard 并入必装 `akira` Package：Guard 脚本、staged syntax 检查、测试与运行规则从独立 `akira-guard` Skill 迁入 `routing/akira/`，正式提交入口改为 `~/.agents/skills/akira/scripts/guard.py`；Skiloom bootstrap 不再维护独立 `akira-guard` direct requirement。

- 将 Akira Skill 生命周期统一迁移到 Skiloom：`akira` 只保留能力选择、入口 Package 路由与默认 Target scope，依赖闭包以 `skiloom-package.toml` 为唯一事实来源；删除 Akira 自建 Git + symlink installer 与 `~/.agents/akira-skills.json` authority。Lattice 根安装器要求 `skiloom >= 0.8.15`，先以显式 Git `main` 建立 `akira-tl/skiloom/skiloom` direct requirement，再 bootstrap 用户级 `akira` 与 `browser-access`；Guard 随 `akira` 提供。Matt Engineering、Research、Review 与 Akira Knowledge 改为只安装到目标项目 / Vault 的 `workspace` Target，不进入用户级 `~/.agents/skills`。

- 更新 `akira` first-party Catalog：明确每个入口 Package 的默认 `user` / `workspace` scope；`akira-research-skills` 按 Research / Review 两个平级 series 路由，Knowledge 也固定为项目级 `workspace`；具体依赖闭包全部由 Skiloom resolver 与 `skiloom-package.toml` 解析，不再维护手写 bundle。
- 科研 PPT 的 `humanizer-zh` 从硬性终检依赖降级为可选语言 QA；默认外部来源切换为 `ai-zixun/humanizer-zh` 的正式 Release，并禁止在科研材料中启用作者声线 / Voice Adoption 或改变事实、术语、数字、限定条件和证据强度。
- 扩展 Akira Research Review series 的仓库级契约检查：机械验证双 Primary Router、三个 Review 专业 Skill 的调用方式与文档/metadata、共享科研能力边界、Communication 作者侧职责保留、Review 不进入 Current Loop 且不新增 Review 数据库 schema。
- 将 Akira Research 的独立 Reviewer scientific assessment、多视角 Review 与 re-review ownership 从 Communication 迁移到平级 Review series；Communication 继续只拥有作者侧 integrity、revision、response 与 submission，Review Result 只有经用户决定后才 hand back 到 Research / Communication 修改 canonical state 或稿件。
- 为 `akira-research-skills` 配置 Matt 工程流所需的 GitHub Issues tracker、workflow role label 映射与 single-context domain-doc 约定，并由 Lattice 固定对应 Research submodule revision。
- 收紧 Core 的用户可见中文表述规则：项目内部的领域概念、架构对象、状态、流程和决策名不再因英文命名或首字母大写而获得裸英文豁免；人类可读说明优先使用规范中文或普通中文描述，仅在首次建立对应关系时括注项目原英文名，并把命令、文件名、代码标识符、API/协议字段等必须逐字匹配的技术字面量与一般概念明确区分。

- 调整 Matt `wayfinder` 的连续推进语义：普通 decision ticket 完成后先向用户汇报决策与 frontier 变化，再重新查询 frontier 并直接准备下一张已授权 ticket；ticket closure 不再强制结束 session，只有真实的人机交互、阻塞、范围重议或上下文边界才暂停。
- 扩展 Akira Knowledge 探索记录：纳入 ContextD 的 Source-first、Authority / Projection 分离、派生 lineage 与 current-view 历史保留原则，并将人类可读知识正文的治理边界明确为“Agent 先说明拟新增、删除或修改内容，用户明确同意后再执行落盘”。

- 为 Akira Knowledge 增加探索记录，暂存 FLO.W / Notion 与 Obsidian 的知识组织、低摩擦捕获、动态视图、本地 Markdown、Properties、Links、Bases、CLI 与 Agent 集成观察；明确这些内容仍是待讨论材料，不构成对象模型、数据契约或已发布 Skill。
- 收紧 `browser-access` 的动态表单交互策略：`click` 改为通过 CDP `Input.dispatchMouseEvent` 执行真实指针点击，新增 `type` 通过真实焦点、编辑键事件与 `Input.insertText` 输入文本；`fill` 降为原生表单控件的 DOM 兼容兜底并拒绝直接写入 `contenteditable`。表单验收同时要求核对站点自身 required/error/invalid 与条件显示等组件状态，避免“DOM 看起来有值但内部编辑器状态未同步”。
- 将软件工程全局入口从 `ask-matt` 切换为 `ask-akira`：Core 只指向 Engineering Primary Router；普通 `standard` flow 再由 `ask-akira` 按需加载 `ask-matt`，特殊 Execution Policy 与正式 Parallel coordination 保持在 Akira 工程路由层。
- 将 Skill 生命周期职责从 Core 收回 `akira` Router：Core 只负责在能力缺失时路由到 `akira`，所有发现、复用、项目级 view 与安装规则均由 Router 单一维护。
- 系统审查并重构 Matt 工程 Skills：把固定 sub-agent、后台 Agent、`/clear`、`/compact` 与固定 token 阈值等执行器假设下沉为 harness capability；保留 review isolation、TDD seam、claim、Gate 等真正的工程不变量，并为缺少隔离/并行能力的环境定义可审计退化路径。同步修正 `implement → code-review` 的提交顺序、将内部 Skill 依赖改为真实加载且 fail closed、把 Spec 从 `ready-for-agent` 执行队列移出，并升级 `setup-matt-pocock-skills` 为按已安装流程建立 workflow-role mapping、幂等补齐 GitHub/GitLab labels 与生成 tracker adapter 的仓库级初始化入口。
- 继续收紧 Matt 工程契约与运行时兼容性：普通 Ticket 只有在 Acceptance Criteria、验证与 code-review 闭环后才关闭，`ready-for-agent` 与真实 execution frontier 分离，TDD 仅在存在可观察行为与独立 expected result 时进入 red→green；`implement` 的裸编号解析、内部依赖和 user-invoked Skill 边界统一 fail closed。Tracker adapter 改为 capability detection，不再按在线最新文档假设本机 GitHub CLI 已支持 sub-issue / issue-dependency flags；旧版 `gh` 使用 `gh api` 访问同一 native GitHub relationship。同步修复 ADR convention ownership、bulk triage evidence、architecture report-only 模式、prototype/merge 的 Git state ownership、Teach workspace/quiz、Wizard 输入与 Router/文档漂移。
- 重构 Akira 的 Word 与科研 PPT Skill 主入口以落实 progressive disclosure：Word 将默认页面/样式与对象排版、学术字符/引用格式、文种适配拆为按需 references；科研 PPT 将完整 deck 骨架/页面类型/讲稿规则以及参考稿/布局细则拆为按需 references，同时把结果页证据边界、图文对应、`humanizer-zh` 依赖和实际文件 QA 保留在主入口，降低普通调用的常驻上下文成本而不减少规范内容。
- 补齐 Research 对 first-party 可选能力的按需路由：认证浏览器、DOCX 与科研 PPT 能力缺失时交给 `akira` Router 按 Catalog 请求用户授权并安装最小 Skill；Research 不复制这些执行层，拒绝或无法加载时保留明确的人工/格式未完成状态。
- 审查并收紧 Akira 通用 Skill 边界：修正 `akira-guard` 的旧运行时入口；将 `humanizer-zh` 登记为科研 PPT 中文文案终检的显式外部按需依赖并限制为语言清理；将 Word Skill 收回 DOCX 表示层，不再决定文献来源准入、科研论证、Results / Discussion 解释或结论强度。
- 根 `install.sh` 恢复最小 Skill bootstrap：只从云端 `Akira-TL/skills` 获取并执行 `akira` 自带安装器，确保 `akira`、`browser-access` 与 `akira-guard` 已注册；不从本地 submodule 安装，也不在 Lattice 根仓复制通用 Skill manager。
- Matt 工程仓改为 Akira 自主维护产品：移除 Claude plugin、marketplace、Changesets/npm release、本地执行器链接和整仓 upstream 自动合并基础设施；`mattpocock/skills` 只作为选择性参考来源。
- 进一步裁剪 Matt 产品面：删除不属于 Akira Matt 路线的上游 `misc` 与实验性 `in-progress` Skills，只保留 `ask-akira`、`parallel-coordinator`、`parallel-execution` 三个 Akira 扩展，并移除上游网站导航与旧安装分发语义。
- Guard 将 `misc` 视为非稳定 Skill bucket，并把 `skills/matt` 纳入根项目结构检查；删除 `upstream matt` 自动 merge/push 命令。
- 修正 Akira 共享 source checkout 的 revision 记录：同一 repository 的 checkout 被安装或更新动作推进时，同步刷新该 source 下所有已注册 Skill 的 manifest commit/ref，避免机器级 provenance 落后于实际文件。
- 重构 Skill 发现与安装拓扑：`~/.agents/sources/` 作为唯一受管 Skill source checkout，`~/.agents/skills/` 作为唯一机器级已安装 Skill 注册表；安装实现归属 `akira` Router，不管理项目级或执行器专用 Skill view。具体执行器按自身机制引用机器级注册项，不复制 Skill 内容或维护第二份 source checkout；同名不同 repository 冲突继续 fail closed。
- 更新 Core 的 Skill 发现规则：Lattice 根安装器只从云端 bootstrap `akira`、`browser-access` 与 `akira-guard`；其他能力仍先检查 `~/.agents/skills/<skill>`，机器级缺失时才由 `akira` Router 确认来源、用途与最小集合，并在用户授权后调用自身安装脚本。
- 收紧 Core 的语言与 Git ownership 判断：凡自然语言中出现英文术语都先按可核验的规范名称处理；提交前遇到此前会话、其他 Agent、用户或来源不明的修改时，先判断是否属于当前接手文件或已确认工作内容，只有无法确认归属时才提醒用户。
- 按能力内聚性重构 Akira Skill source：完整 Research 工作流独立到 `Akira-TL/akira-research-skills`；`Akira-TL/skills` 保留 `akira` Router、浏览器、Word、科研/学术 PPT、Guard 与通用 Agent 编排；`ask-akira`、`parallel-coordinator`、`parallel-execution` 回归 `Akira-TL/matt-skills` fork。Lattice 只固定这些 source 的开发 revision；所有机器级 Skill 安装由 Router 按真实任务并经用户同意后执行。
- 将 `akira` 的 first-party 能力发现集中到按需读取的 `CATALOG.md`：统一维护 Akira 通用 Skill、Research suite、Matt 产品族的准确名称、用途、GitHub source、发布状态、安装粒度和项目安装命令；详细 Git + symlink 机制下沉到 `INSTALLATION.md`。
- 移除 Lattice 对 OpenAI `plugins` 仓库与固定 `ngs-analysis` source view 的 submodule 管理；OpenAI Plugins 改由 `akira` Router 作为外部能力来源按当前清单发现，只有具体任务需要且用户同意时才把对应 Skill 安装到机器级注册表。

- 重构 Akira Research 的 Git-native 科研工作流：`main` 固定为已接受的 canonical research state，真实科研路线使用 `research/<kind>/<slug>` 分支并以保留拓扑 merge 或 annotated archival tag 收口；Analysis 新增由 Git commit 固定的独立 Attempt、`src/` 公共实现与 `scripts/analyses/` 执行入口隔离，默认采用 Python 完成统计/数据处理并由 R 独立消费结果表绘图；项目初始化写入针对机器 artifact、可重建输出和人类 convenience PDF 的 `.gitignore`。同时将人类文献区稳定为 `literature/papers/` + `collections/`，不再用 `to-read/read` 文件移动表达状态，并为阅读 Markdown 增加顶部/结尾同一状态的“我已阅读并确认当前版本”复选框及 Git content OID 版本确认 provenance。
- 扩展 Akira Research 的论文阅读协议：先按背景知识构建、前沿跟踪、方法学习、研究设计学习、证据核验或写作结构学习选择章节顺序；研究设计与方法阅读主动追踪基础工作、代表实现、后续改进和边界条件，并把被引次数、发表时间与引文网络连接度降级为发现/排序信号。人类阅读 Markdown 新增“关键图表与定位”和 `akira:user-notes` 用户专属区；Agent 不修改该区内容，用户补写自己的笔记也不会改变阅读确认的 content OID。
- 固定 Akira Research 人类论文笔记格式：新 sidecar 使用 `akira:literature-note:v1`，以原始论文题名、固定书目信息表和固定顺序的二级标题构成稳定阅读骨架；三级标题仍按论文类型自由展开，用户笔记区内标题不参与门禁。completion 只机械检查结构，不以字数、实验数或图表数制造内容填充；历史旧格式 sidecar 保持兼容。
- 扩展 Akira Research 的原始研究论文写作流程：长篇 research manuscript / thesis 先完整盘点写作材料，再按“主要结论 → Results → Discussion → 反推 Introduction → Methods → Abstract / Title → Supplement / Appendix”起草；Results 先用小标题与 Figure / Table 搭骨架并要求层层递进，Introduction 与 Results / Discussion / Conclusion 做首尾闭环。材料可以分配到主文、Supplement、Appendix 或 canonical support，但不得因不利于预期故事而静默遗漏；同时新增科研逻辑连接词、结论强度与术语一致性的受控表达参考。
- 为 Akira Research 的 Communication 增加写作类型路由：长篇正文开始前先区分原始研究论文、普通叙述性综述和系统综述/范围综述/荟萃分析；普通综述按 Review Question / Scope、材料盘点、问题导向组织、跨论文综合、真实研究缺口与 future direction 组织，不再套用原始研究论文的 Results / Discussion 流程，也不再默认要求新建 conceptual framework / taxonomy。正式证据综合研究若检索、筛选、质量评价、数据提取与综合 provenance 未完成，则返回科研流程而不是直接写稿。
- 重构 Akira Research 的长篇科研写作生成纪律：正文前先明确贡献来自经验性发现、方法、resource、evidence synthesis 还是概念本身，建立稿件术语表，并按“读者问题 → evidence → 最窄结论”组织 section / paragraph；新命名必须先核验已有术语、证明命名本身有贡献必要性、给出可操作定义并获得用户明确批准。新增生物学与生物信息学的原始研究 / 普通综述叠加层，并把写作参考收敛为 `REFERENCE.md`：只维护已核验 DOI 与阅读入口，每次开始或重新开始长篇正文前实际打开 1 篇通用结构参考和 2 篇同类型已发表论文，直接从原论文观察 section / paragraph 用语与推进方式，不复制原句，也不把 writing reference 当科学证据。
- 增加外部科研 Skill 按需使用协议：K-Dense Scientific Agent Skills 不作为 submodule 或默认依赖，只在当前科研任务确实需要具体专业工具、数据库或软件知识时审计单个 Skill 的来源、revision、license、脚本/网络/凭据和职责边界，再征得用户同意后安装到机器级 Skill 注册表；具体执行器的加载方式由执行器自身负责，第三方 Skill 只补执行知识，不接管 Akira 的科研决策与 provenance。
- 吸收可量化迭代实验的受控执行思想到 Analysis Attempt：存在稳定机械指标时，结果前固定 baseline、metric、方向、target 与 guard，每个 Attempt 只做一个主要可解释变化，并保留改善、未改善和 invalid 路线；机械 target 不替代 scientific validity，外部 controller 不接管科研 Git 历史。
- 加强 Communication 的完整性与修订审计：长篇 draft 在 reviewer-style review 前检查高风险 Claim↔source、citation support、数字/统计与 scope，实质 revision 后再做最终 drift 审查；reviewer response 按意见—验收标准—真实修改 artifact 闭环，默认先独立核验 revised manuscript / analysis / figure，再读取 response letter，避免“作者说已完成”替代可检查证据，同时加入 reverse outlining 检查 section thesis、段落主信息与 evidence 的映射。
- 继续收紧 Communication 的最终交付边界：最终 PDF / DOCX / PPTX 必须基于真实渲染页面做排版 QA；多视角 reviewer-style 自审只有在真实上下文隔离时才称独立审查，concern 同时区分最低诚实修复、更强补强方案与无可写作性补救；Title / Abstract / Highlights 等压缩表面不得删掉会改变 Claim 真值或 scope 的限定；显微图、gel/blot、医学影像等原始科研图像必须保留处理 provenance，并禁止 clone、healing、generative fill、选择性 erase 或未披露拼接改变 evidence。
- 加强 Literature 的反确认偏差与跨框架综合：当前 Active Uncertainty 已有主要判断时主动执行以推翻或限定它为目标的反证检索，真实记录 negative/null result、失败复现、边界条件、方法批评及零命中边界；跨学科综合先核对 construct、measurement、unit、population、time 与 inference target 的可比性，不可通约的证据框架并列保留，禁止制造假共识或假冲突。
- 明确受监管科研与预注册的 authority boundary：规范内容与项目适用性分开，`unknown` 不得静默变成 `not applicable`，exemption route 不等于已获豁免，多 jurisdiction / institution / funder 冲突不由 Agent 私自裁决；Akira 的结果前 Git / Design freeze 只证明内部版本冻结，不得冒充外部 preregistration、trial registration、protocol registration 或 Registered Report acceptance。
- 将第三方科研 Skill 审计升级为多轮吸收记录：为 `codex-autoresearch`、`nature-skills`、`academic-research-skills` 与 K-Dense 按需来源明确 Akira owner、已吸收方法、拒绝项和复审触发条件；固定证据金字塔、A–F 总评分、论文/数据库数量配额、固定 revision 轮次、第三方状态机与期刊专属模板继续拒绝进入 Akira 全局科研规则。
- 为 `research-tree` 增加模糊 Idea 收敛协议：当用户只有宽泛主题或现象兴趣时，不直接生成漂亮 Research Question，而是只追问会改变科研路线的研究对象、科学目标、关键未知、competing explanations、现实边界和判别性 evidence；必要时先用低成本 Literature Discovery 建立问题空间，再进入正式 Research Tree。
- 严格化 Akira Research 的核心人类可读层：Hypothesis、Design、Study、Dataset、Analysis 与 Interpretation 统一采用 owner-defined 固定 Markdown 结构和相对导航；目录索引固定提供 `Objects` 与 `Relations` 入口，completion 机械校验已知上下游关系、断链和 `.research/` 人机边界；Hypothesis / Design 在首次冻结前先完成格式与学术语言检查，历史冻结 artifact 仅在真实迁移基线且迁移后未修改时保留旧格式。
- 为 Communication 增加学科 / 目标 Venue 叠加层：先由 Document Type 决定原始研究、综述、证据综合或 Proposal 的科学写作流程，再按目标 discipline / audience / journal / conference 调整表达与审查重点；Venue 具体要求继续从当前官方 Author Instructions / reporting guideline 核验，不能反向改变 canonical evidence。
- 重构 Akira Research 的 Communication 工作区边界：`communication/<product-slug>/` 固定为人类传播视图，`.research/communication/<product-slug>/` 保存审计、追溯、验证与材料盘点等内部支持 artifact，生成/验证代码继续位于正常代码区；completion gate 同时检查两类传播目录、阻止顶层平铺和跨 Product 混放，并新增 `research-db relocate-communication-artifact`，用于在真实文件迁移后受控同步既有 artifact path，而不改写 role、timing 或 pre-communication source freeze。
- 将 Akira Research 的论文 Communication 草稿固定为 venue-neutral canonical source；只有进入真实目标期刊准备时才登记稳定期刊短代码并建立 `<journal-code>-release/` target workspace，其中只保存 manifest、配置、build/template source 与 QA 依据。DOCX/XLSX/PDF 以及被声明为生成物的 LaTeX 不作为可编辑 authority，completion 同时校验 journal registry、workspace identity、canonical source 与 build source drift，并阻止 target workspace 内出现第二份独立稿件。
- 为 Akira Research 的正式稿件增加不可变 annotated Git tag：每个 `(article, journal)` lineage 采用 `1.0 → 1.1 → …` 两段版本，新的整数 baseline 需要用户批准或显式项目决定；真实公开后才允许同 commit 的 `release-YYYYMMDD`。Tag 创建前会在临时输出目录实际重放 target build 并核验声明输出，成功创建后 completion 反查 tag object/commit，禁止移动、lightweight 重建、删除复用、非法序列和无公开依据的 release。
- 为上述 Research 人类阅读与论文发布链增加自动化端到端系统黑盒：隔离项目必须从 `RESEARCH.md` 与完整 Research Tree 可点击进入核心科研对象，保持并列假设为同根 sibling，并完整走通 venue-neutral manuscript、目标期刊 workspace、可重放 build、`1.0 → 1.1` checkpoint、真实公开 release 及非法 `final`/生成物漂移的 fail-closed 检查。
- 统一 Akira Research 的 Literature 人类阅读格式：单篇论文 note 改用无版本号的 `akira:literature-note` 类型标记，`literature/README.md` 与 Collection 使用固定可跳转结构，并机械校验论文文件命名、同名 PDF、本地链接和完整索引；旧 marker 仅在 schema migration 中确定性替换，历史正文和用户笔记保持不变。
- 为 Literature 增加长期文献监测（Living Literature Monitoring）：围绕 Research Question / Active Uncertainty 保存周期性 update search，并复用既有 Search Run、Candidate、Paper、去重和 Evidence Gate；普通新增默认静默，只有新的 contradiction、boundary、method、replication、guideline 等会改变科研判断的变化才主动通知，当前 harness 没有 scheduler 时不伪装后台持续运行。
- 增加 Zotero 推荐阅读出口：默认把 `core/high + relevant` 文献导向 `Akira Recommended Reading` collection，使用 Zotero 10+ 官方 Local API 时限制为单次 probe、每次调用最多一次授权请求，并保守去重已有 DOI / title-year；Local API 不可达、未启用、用户拒绝或 WSL/Windows 网络不通时立即生成标准 RIS fallback，不扫描端口、不做 GUI 自动化、不写 `zotero.sqlite`，且不接管用户自己的 Zotero 分类体系。
- 调整 Core 的用户可见回复规则：复杂任务允许先完整展开，但必须在末尾以独立“结论”收束当前最重要的新发现、状态变化、关键证据、需查看的产物路径与真正下一步；过程性记录和常规校验不再默认进入结论。
- 将多 Agent 执行边界改为 harness-agnostic：Parallel / Ask-Akira 不再依赖固定执行产品或执行器 Skill；Codex、Claude Code 或其他 harness 都只作为实现载体，具体子 Agent、进程、模型与 worktree 能力以当前工具契约为准。
- 将原环境绑定的多 Agent 执行 Skill 迁移为可选的 `agent-orchestration`，移除固定 CLI 与模型名称假设，并从 Core 必需运行时 Skill 检查中删除该执行层依赖。
- 重写 Skill 安装职责：不再依赖第三方 Skill package manager；安装 CLI 与实现位于 `skills/akira/routing/akira/scripts/`。Lattice 根 `install` 只通过云端 checkout 调用该实现 bootstrap 三个基础 Skill；后续按需生命周期仍由 `akira` Router 负责，根 `uninstall` 与 Lattice 自检不直接管理机器级 Skill source、manifest 与注册表。
- 明确 Core 的发布 tag 可变性边界：仅推送 tag、尚未产生 GitHub Release、包仓库版本或其他不可撤回正式发布产物时，允许修复后删除并重建同名 tag、继续使用原版本号；正式发布后 tag 与版本内容才进入不可变状态。
- 将跨项目 Akira Guard 的执行脚本、staged syntax 检查与测试迁入默认安装的 `akira-guard` Skill；正式 Git 提交统一调用 `~/.agents/skills/akira-guard/scripts/guard.py`，Lattice 根仓只保留 `scripts/lattice_check.py` 处理自身静态配置、submodule revision 与 remote ownership。
- 细化 Core 的 Git 提交节奏与回退语义：以“一次明确修改目的”作为默认原子提交单位，每个完成阶段立即提交而不等待用户确认；有先后依赖的状态变化必须通过独立提交保留真实顺序；用户明确否定当前 Agent 最近实现时，在 ownership 与工作树安全前提下先 reset 被否定提交，再重新实现，避免在已否定历史上继续叠加修正。
- 收紧独立 Agent 验收流程：需要黑盒验收、独立复核或最终 Agent 验收时，当前 Agent 不再自行启动验收 Agent，而是先向用户提供完整可复制的验收提示词，由用户新开独立会话执行；当前 Agent 仅在用户回传结果后负责审计、归因和修复。
- 扩展 Core 的本地上下文读取边界：仅在确需本机系统、服务部署、端口、反向代理或开发环境信息时，允许按既有路由读取 `~/.config/akira/`，无关任务仍禁止读取。
- 收紧 Core 的中英文与专业学术表述规范：面向用户的自然语言以中文为主体，专业术语首次出现默认采用“规范中文名（English Full Term, ACRONYM）”格式，后续仅使用规范中文名或公认缩写并保持权威来源规定的拼写与大小写；专有名词、程序、命令、工具、库、框架、产品、项目及技术字面量按官方原名保留，禁止为中文化强行直译；同时继续禁止自造术语、缩写、分类名或概念名。
- Made `ask-akira-research` legacy Analysis provenance reads schema-aware: `research-db analyses` now reads v13/v14 projects without touching later-only fields and reports unavailable provenance dimensions through `schema_capabilities` instead of leaking low-level SQLite row errors.
- Renamed `visible-browser-form-automation` to `browser-access` and generalized it into a harness-first browser access layer with one-time user-browser authorization, persistent Profile reuse, authenticated page access, network resource resolution, and the existing dynamic-form safety behavior.
- Clarified the color boundary in `general-word-document-generation`: inserted images may retain color, while tables, text, shapes, borders, and other Word-native non-image content remain limited to black, white, and necessary grayscale unless the user explicitly requests color.
- Rebalanced global Agent configuration: short stable engineering defaults stay in the Core, large procedures stay in Skills, low-frequency facts stay in references, and mechanically decidable rules move to the Guard.
- 为 Akira 的本地长期上下文增加按资料域路由：基础资料、学术履历、项目经历和系统配置分别按需加载，不再继续堆叠到单一用户资料中。
- Renamed the static configuration source from `context/` to `core/` so project context remains exclusively owned by the Matt flow and future dynamic context/Memory remains reserved for `contextd`.
- Changed Claude, Codex, OpenCode, and the generic Agent prompt entry points to direct symlinks from their native prompt filenames to `core/AGENTS.md`, eliminating intermediate prompt forwarding.
- Standardized Git submission on `guard.py commit`: agents may selectively stage with `git add -- <paths...>`, but normal commits go through the Guard; documented that an Agent harness or tool contract may impose stricter shell constraints than the repository itself.
- Made the per-turn Git development cadence explicit in Core: decide whether the previous atomic change should be committed, plan the next change, implement, run minimum syntax checks, show all local branches/worktrees, then optionally surface broader build or check commands.
- Centralized installer-created Agent configuration backups under the Git-ignored `backup/` mirror tree and migrate legacy adjacent backups from managed prompt paths.
- Matt runtime Skills 统一从远端 `Akira-TL/matt-skills` 安装；Lattice 的 `skills/matt` submodule 只固定开发 revision。`mattpocock/skills` 保留为 fetch-only upstream 参考源，Guard 只验证远端所有权，不再自动整体同步。
- Split Akira-authored Skills into the independent `Akira-TL/skills` repository and mount it at `skills/akira`, leaving Lattice to pin both self-authored and Matt-derived Skill repositories as separate submodules.
- Moved Akira Skill user documentation into `skills/akira/docs/`, so Skill source and its documentation now share one independent repository and Lattice no longer keeps duplicate Skill docs.
