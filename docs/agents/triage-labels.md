# 工作流角色与标签映射

本文件将已安装的 `to-spec`、`to-tickets`、`implement`、`triage` 和 `wayfinder` 使用的工作流角色映射到主仓 GitHub 标签。角色与标签同名，颜色除 `bug` 外取原神、崩坏：星穹铁道的元素色（色值由玩家从游戏中取得，非官方公布）；`bug` 用正红，避免与 `spec` 的橙色混淆。

| 工作流角色 | GitHub 标签 | 颜色 | 元素 | 使用技能 | 什么时候打 |
| --- | --- | --- | --- | --- | --- |
| `wayfinder` | `wayfinder` | `#e8d85d` | 星铁·虚数 | wayfinder | wayfinder 的地图和决策票，类型写在正文的 `Type:` 行 |
| `spec` | `spec` | `#ef7a35` | 原神·火 | to-spec | to-spec 发的规范议题，工作项挂在它下面 |
| `ready-for-agent` | `ready-for-agent` | `#62d3a2` | 星铁·风 | to-tickets、triage | 拆出、写清了验收条件、可以领取的工作项 |
| `doing` | `doing` | `#54b0f0` | 原神·水 | implement、to-tickets、triage | 有人在做 |
| `needs-triage` | `needs-triage` | `#9c96f4` | 星铁·量子 | triage | 刚记下，还没评估 |
| `needs-info` | `needs-info` | `#88dbdc` | 原神·冰 | triage | 等别人补充信息 |
| `ready-for-human` | `ready-for-human` | `#eb77ea` | 星铁·雷 | triage | 要人来决定或动手 |
| `bug` | `bug` | `#d9303e` | 正红 | triage | 缺陷 |
| `enhancement` | `enhancement` | `#b5dd47` | 原神·草 | triage | 新功能或改进 |
| `wontfix` | `wontfix` | `#bebebe` | 星铁·物理 | triage | 决定不做，或者是重复的 |

## 用法

- **类型**：规范打 `spec`，wayfinder 的票打 `wayfinder`，工作项按性质打 `bug` 或 `enhancement`。
- **阶段**：开着的工作项只有两个阶段，`ready-for-agent`（准备好）和 `doing`（在做），领取时把前者换成后者。关闭即完成，关闭的议题不留阶段标签。还没准备好的用 `needs-triage`、`needs-info` 或 `ready-for-human`。
- **里程碑**：属于某个里程碑的挂上，不属于的不挂、不挂版本，当额外修复做。
- **拆票**：能并行就并行，只在真正需要先后的地方加阻塞关系；端到端验收另开一张票收口。
- 平台、影响范围这类信息写在正文里，不另设标签。项目需要的少量专用标签可以另加，但不和上表重名，颜色可取剩下的元素色，比如原神·雷 `#c154c7`。
- GitHub 默认的 `documentation`、`duplicate`、`good first issue`、`help wanted`、`invalid`、`question` 不使用，已删除。

下游技能从此表读取实际标签，不自行发明映射。标签的颜色和说明以本表为准，已有同名标签同步成本表的颜色和说明。
