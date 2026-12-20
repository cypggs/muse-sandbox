# 附录 · 术语表（glossary）

> 定义均按本报告（Muse Sandbox 考古）的语境给出，不是通用词典义。

| 术语 | 本报告语境下的定义 |
|---|---|
| Sandbox（沙盒） | 本报告的研究对象：用户专属 agent 的完整计算机环境。由一台微 VM、其内的 runtime cell、宿主侧能力面与三层存储共同构成，而非单一容器（E105/E313）。 |
| 微 VM（microVM） | 用 Cloud Hypervisor 等轻量 VMM 拉起的 KVM 全虚拟化虚拟机。本例规格 4 vCPU / 7.7 GiB，是租户级隔离边界（E105/E106/E110）。 |
| Cloud Hypervisor | 本例的 VMM，DMI 厂商/产品自报值即为 cloud-hypervisor（E106）。 |
| runtime cell（运行时单元/细胞） | VM 内由 spawnd 拉起的 systemd-nspawn 风格隔离单元，承载某一角色的工作负载；daemon、exec worker、用户会话分属不同 cell/命名空间（E322/E305）。 |
| spawnd | 在 VM 内拉起与管理 cell 的平台守护组件；/etc/resolv.conf 由其静态渲染并只读 bind 进 cell（E322）。 |
| nspawn | systemd-nspawn，基于 namespace + cgroup 的轻量容器化机制；本例 cell 的形态判定即为 systemd-nspawn（E107/E322）。 |
| hatch daemon | 平台运行时本体进程（PID 706），由 cell 外部托管、向 runtime cell leader 注册，负责在客户机内监听 sandbox 能力 socket 并向宿主转发（E129/E504）。 |
| hatch-execd | 命令执行守护进程（PID 800），承接 agent 的全部 shell 执行请求，极轻量（RSS 约 4 MB）（E130）。 |
| runtime cell leader | 宿主侧管理 cell 生命周期的上级实体，daemon/execd 以 `--runtime-cell-leader=2827` 参数向其注册（E129）。 |
| JARVIS | 平台内部代号，体现在全部平台环境变量的 `JARVIS_*` 前缀上（E140）。 |
| 能力面（capability surface） | 平台提供给 agent 的全部能力（推理、搜索、媒体、连接器、认证等）的集合；在本架构中以宿主侧服务 + UDS 端点的形式实现（E135/E313）。 |
| socket 能力面 | 能力面的一种实现形态：每种能力一个 Unix Socket 文件投放在 /run/hatch/ 下，客户机内零 TCP 监听（E134/E313）。 |
| UDS | Unix Domain Socket，进程间通信的本地套接字；本架构内部通信的主干（E313/E314）。 |
| privsep（特权分离） | privilege separation。本例中指连接器代理层：每个连接器一个独立代理端点（共 572 个 socket），业务调用经它中转，凭据不进入 agent 进程（E507/E131）。 |
| authd | 认证守护进程，凭据的集中保管面；agent 只接触 `[credential:<uuid>]` 形式的不可逆引用（E505/E522）。 |
| 凭据引用（credential reference） | 代替凭据明文在工具面流转的 UUID 引用，只能交给指定下游（如浏览器任务）在当前挑战内使用，agent 无法解出原值（E522/E405）。 |
| egress（出站/出口） | Sandbox 向公网发起的全部出站流量路径。本例被强制收口到网关上的带凭证正向代理（3128），并有 TLS 锚点与审批流（E309/E509）。 |
| egress approval（出站审批） | 出站请求的工作流化裁决机制，含 daemon（请求）、admin（管理）、events（事件）三个角色端点（E509/E141）。 |
| Sentinel（哨兵） | 平台的安全/出口治理组件，有独立 HTTP API socket 与救援信号通道（E141/E511）。 |
| broker（代理者/经纪进程） | 代某一类工作负载持有并管理某项资源（典型是浏览器实例）的进程。本例 browser broker 按来源拆分：cron 与 proactivity 各一份（E510/E431）。 |
| browser broker | 浏览器平面的执行代理：持有浏览器实例、按任务调度，存活状态以 process-lock 文件标记（E510）。 |
| profile（浏览器） | 浏览器的登录态与状态集合（cookie、站点数据等）。本例默认 profile 全局共享，named profile 做多账号隔离，实体位于服务端环境（E403/E422）。 |
| erofs | 只读压缩文件系统。本例中平台资产（代码、技能、连接器、文档）由 /dev/pmem0p1 上的 erofs 镜像以 DAX 方式只读挂载到多处（E116/E212）。 |
| DAX | Direct Access，绕过页缓存直接访问持久内存上的文件系统；erofs 资产以 `dax=always` 挂载（E116/E208）。 |
| pmem | 持久内存设备。本例 /dev/pmem0p1 承载平台只读资产镜像（E116/E119）。 |
| overlay（overlayfs） | 分层联合文件系统。本例根文件系统 = 只读 lowerdir（/sysroot）+ tmpfs 上的 upperdir，写入全进 upper、重启即失（E114/E202）。 |
| scoped overlay（作用域叠加） | 在基础只读资产上再叠一层按作用域（会话/权限）拼装的 overlay，使同一资产呈现不同的可见集，如 connectors 视图（E117/E214）。 |
| btrfs 子卷 | 本例唯一持久存储：/dev/mapper/rv 上的 btrfs（zstd:3 压缩），/home/hatch 与 /data（resume）为其两个子卷（E115/E205/E207）。 |
| rv | 持久卷的代号（/dev/mapper/rv）；resume 目录中的 `rv-identity-ready` 等工件围绕它命名（E115/E139）。 |
| hotset（热集） | 实例恢复时优先装配/预热的状态子集，以 manifest 清单描述，分 tier（如 hotset.tier1.manifest）（E139）。 |
| handoff（交接） | 实例在宿主间/重启间转移时的一整套工件与协议：handoff-epoch、handoff-marker、干净关闭证明等（E139/E515）。 |
| 就绪门控（readiness gate） | 服务启动前必须满足的证明条件，如 execd 要求 runtime-cell.ready 文件存在、PG 就绪靠宿主投放标记文件（E148/E512）。 |
| CDC（变更数据捕获） | Change Data Capture。本例为文件型实现：DB 表变更时在信号目录落一个以"表名+时间戳+序号+哈希"命名的小文件，唤醒另一侧处理（E517/E518）。 |
| change-signal（变更信号） | 上述文件型 CDC 的单个信号文件，存于 ~/.hatch-db-change-signals/（E517）。 |
| 投影文件（projection） | 控制面真实状态在工作区的只读镜像文件（如 cron.d/ 下的作业文件），改它不生效，事实源在控制面 DB（E526/E523）。 |
| 期望状态 + 对账（desired state + reconciliation） | 平台的恢复/调度统一语义：先读持久化的期望状态，再逐组件比对并拉齐，检查点原子写（E523）。 |
| Environment（环境） | 用户侧对云浏览器执行环境的称呼（Environment 1/2），涉及其出口与 profile 隔离；平台文档无此概念，本机不可见（E404）。 |
| Secure VM / Confidential VM | 平台的两种数据处理形态：前者内容可能被平台记录审查、非端到端加密；后者在硬件 TEE 内处理、客户自有密钥加密，平台仅见运维元数据（E525）。 |
| os-intent（系统意图账本） | 记录"用户对系统层做过什么变更意图"以便重演的机制，见 runtime-cell 目录中的 os-intent-ledger.py（E150）；本次仅文件名级证据。 |
| hatch-git | 平台的 git 包装器：经 dpkg-divert 替换系统 git，只信任 git 自写的 config 键，拦截仓库配置中的命令执行钩子（E144/E145）。 |
| boot-restore.sh | 用户自建的重启恢复脚本（非平台原生），在易失根模型下重建 用户级服务/user systemd 等用户态状态（E153/E154）。 |
| 角色（role） | 后台工作负载的来源分类：交互会话、cron 执行器、proactivity 投递器、自改进作业群；隔离与资源分配按角色划分（E528/E510）。 |
