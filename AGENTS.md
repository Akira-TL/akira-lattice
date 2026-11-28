# Repository instructions

This repository is the source of truth for Akira's maintained global static Agent configuration, Lattice deployment/checks, cross-repository routing, and pinned Skill repositories. Cross-project Guard execution is bundled into the always-installed `akira` Package.

## Source and ownership

Akira Skill source is intentionally split by cohesion rather than stored in one monorepo:

- `skills/akira` → `Akira-TL/skills`：通用 Akira Skills 与 `akira` 能力 Router。保留 Productivity、Akira Guard 和通用 Agent 编排。
- `skills/research` → `Akira-TL/akira-research-skills`：完整 Research 产品族，拥有自己的 `skills/`、`docs/`、scripts、tests 与 research.sqlite 契约。
- `skills/matt` → `Akira-TL/matt-skills`：Akira 自主维护的 Matt 系列工程 Skills；历史来源于 `mattpocock/skills`，上游只作为选择性参考来源。
- `skills/knowledge` → `Akira-TL/akira-knowledge-skills`：Akira Knowledge 产品仓；当前已提供 `akira-knowledge` Primary Router 与 Capture / Curate / Maintain / Retrieve 系列 Package。
- `skills/video` → `Akira-TL/akira-video-skills`：Akira Video 产品仓；当前提供 `akira-video` Primary Router，以及视频脚本、视觉设计、声音、复用素材、镜头、生成、审片、整片后期稳定 Package；广告与 Runway / Veo / Seedance 模型适配能力按需安装，外部生成通过项目内一次性生成包与返回审片闭环。

第三方 Skill 仓库不作为 Lattice submodule 固定；由 `skills/akira` 中的 Router 维护可信来源和按需安装边界。

不要为了路由方便复制产品正文。新的独立子仓只在能力形成清晰、高内聚产品边界后建立。

Lattice `docs/` 只保存基础设施、部署、仓库拓扑和第三方 source 说明；Skill 的人类文档跟随其 owning repository。

Global static Agent configuration lives under `core/`. Lattice-specific deployment and repository checks live under root `scripts/`; cross-project Git Guard execution is bundled into the always-installed `skills/akira/routing/akira/` Package. `~/.agents` and tool-specific prompt paths are runtime views, never canonical source.

## Installation boundary

Lattice root installation owns global static Agent configuration plus a narrow Skiloom bootstrap. It first establishes `akira-tl/skiloom/skiloom` from explicit Git `main`, then installs the Akira baseline Packages `akira-tl/skills/akira` and `akira-tl/skills/browser-access`. Guard is bundled inside the always-installed `akira` Package. `scripts/install.py` requires a supported Skiloom CLI and uses only its public candidate operations; it does not clone Skill repositories, maintain a private manifest, or write Skill Target projections directly.

General capability selection remains owned by the `akira` Router in `skills/akira/routing/akira/`, including the Catalog-defined default Target scope, while Package discovery, dependency resolution, source resolution, Registry / Store / Target state, install/update/remove/sync/repair/recovery are owned by Skiloom. Matt Engineering, Research, Review, Akira Knowledge and Akira Video are project-level workflow products and must use the target project / Vault `workspace` Target rather than the global user Target. Being pinned as a Lattice submodule does not mean a Package is installed into a Target.

## Authoring discipline

Choose user-invoked vs model-invoked before writing a Skill. Keep ordered work checkable, disclose branch-specific material through explicit references, and keep one source of truth for each rule.

Stable Skill behaviour changes require the owning repository's docs to change in the same semantic stage. Do not copy third-party Skill text without checking licence and attribution.

## Agent 间交接

凡是主要用于让用户复制给另一个 Agent、另一个会话或其他 Agent harness 的完整内容，例如 handoff、黑盒验收提示词、独立复核说明、Worker briefing 或长篇执行指令，统一先写入操作系统 `/tmp/` 下的描述性 Markdown 文件。用户回复中只提供文件路径和最短可执行提示词。

普通面向用户阅读的解释、结论和讨论不适用这条规则。

## Changes

修改 Skill 时先在 owning child repository 完成、验证并提交，再回到 Lattice 更新对应 submodule pointer。Router / 通用 Skill 修改属于 `skills/akira`；Research 修改属于 `skills/research`；Matt workflow、`ask-akira` 和 Parallel 修改属于 `skills/matt`；Knowledge 产品修改属于 `skills/knowledge`；Video 产品修改属于 `skills/video`。

Core、根静态配置部署、Lattice 自检、Router 产品目录或 submodule 集成变化需要记录 Lattice `CHANGELOG.md`；跨项目 Guard 行为变化先在 `skills/akira` 提交，再更新 submodule pointer。所有修改提交后运行适用的 Guard / targeted tests。

Do not add release tooling, package metadata, CI, marketplace manifests, or a license by assumption. Treat each as a separate repository decision.

## Agent skills

### 议题跟踪

需求、规格和规划决策统一记录在 `Akira-TL/akira-lattice` 的 GitHub Issues，使用 `gh` 并显式指定仓库。详见 `docs/agents/issue-tracker.md`。

### 工作流角色

`to-spec`、`to-tickets`、`implement`、`triage` 和 `wayfinder` 所需角色映射到同名 GitHub 标签，颜色与用法统一按该文件执行。详见 `docs/agents/triage-labels.md`。

### 领域文档

读取根 `CONTEXT.md` 与相关 `.agents/adr/` 决策记录，保留现有单一上下文与 ADR 约定。详见 `docs/agents/domain.md`。
