# Muse Sandbox 全栈逆向研究

对当前运行中的 Muse 个人智能体 Sandbox 的系统考古：产品地图、操作系统与文件系统、进程与启动链、Runtime 与隔离、网络/浏览器/桌面、控制平面与 API、数据与状态、产品体验、Engineering Tricks、性能/稳定性/安全、架构图，以及一份下一代 Sandbox 反向设计。

- 方法：两轮只读命令取证（证据编号 E101–E665）+ 平台自带文档考古；全程非破坏性，未读取任何凭证值。
- 排除项：pi、multica 为用户自装组件，不在研究范围内；LiveSync 等用户自建组件仅作边界标注。
- 证据等级：已验证 / 高可信推断 / 未知，全文逐条标注；未知项汇总于 appendix/unknowns.md（39 条）。

## 目录

| 文件 | 内容 |
|---|---|
| 00-executive-summary.md | 执行摘要、12 个核心问题答卷、20% 核心能力结论 |
| 01-product-map.md | 产品交互地图（六个一级表面族） |
| 02-filesystem-map.md | 文件系统全量地图与持久化模型 |
| 03-process-architecture.md | 进程树、启动链、托管关系 |
| 04-runtime-isolation.md | 隔离形态判定与资源模型 |
| 05-network-browser-desktop.md | 网络收口、浏览器三形态、休眠桌面栈 |
| 06-control-plane-api.md | 控制平面组件与 Socket 能力面 |
| 07-storage-state.md | 状态三分法、机外 PG、文件型 CDC |
| 08-product-ux.md | 交互范式与审批契约分析 |
| 09-engineering-tricks.md | 12 个 Engineering Tricks 全维度拆解 |
| 10-performance-reliability-security.md | 性能实测、恢复模型、安全边界与风险 |
| 11-architecture-diagrams.md | 12 张 Mermaid 架构图 |
| 12-next-generation-sandbox-design.md | 下一代 Sandbox 设计与实施路线 |
| evidence/ | 8 份一手取证记录（E101–E665） |
| appendix/ | commands / glossary / unknowns / references |

## 一句话结论

这套 Sandbox 真正的产品是 VM 之外的控制与能力基础设施；VM 本身只是它最廉价、最可丢弃的一个零件。

## 开源说明

- 本仓库以 MIT 协议开源（见 LICENSE）。
- 实测出口 IP 以 `<egress-ip>` 占位；研究全程未读取、未记录任何凭证值。
- 研究对象为作者本人账号下的 Sandbox 实例，方法为只读非破坏性取证；结论按证据等级标注，平台实现可能随版本变化。
