# 11 架构图集

> 本章所有图均由 `evidence/` 下 8 份证据文件支撑，每图解释段末尾标注证据编号。约定：
> - 实线 = 已验证（命令输出/文件实见/文档明文）；虚线边框（`stroke-dasharray`）= 推测或本机不可见、仅文档级描述的组件，图注中另以「推测」字样标明。
> - pi agent、multica daemon 按研究约束不入图；LiveSync、feishu-muse 等用户自建组件如入图，一律标注「用户自建」。
> - 平台内部代号 JARVIS（E140）；宿主侧 runtime cell leader 编号 2827（E129/E130）。

---

## 图 1 产品整体架构图

```mermaid
graph TB
    subgraph Client["用户侧客户端（机外）"]
        App["Muse App / Web / Mac 应用"]
        Ext["Chrome 扩展 Muse for Chrome"]
        WA["WhatsApp 等消息通道"]
    end
    subgraph Control["平台控制面（机外，边界外）"]
        CP["会话与调度控制面"]
        PG[("PostgreSQL 本体")]
        Scuba["遥测落点 Scuba 体系"]
    end
    subgraph VM["本 VM：Cloud Hypervisor 客户机 htch-runtime"]
        Daemon["hatch daemon PID 706"]
        Execd["hatch-execd PID 800"]
        SockPlane["/run/hatch socket 能力面"]
        Home[("持久卷 /home/hatch btrfs")]
        Chromium["/opt/meta-chromium 定制 Chromium 载荷（休眠）"]
    end
    GW["平台网关 198.19.0.1 网关/DNS/出口代理三合一"]
    ExtSvc["外部服务：模型 API、连接器目标站点、公网"]
    App --> CP
    Ext --> CP
    WA --> CP
    CP -->|"会话下发（通道机外不可见）"| Daemon
    Daemon --> Execd
    Daemon --> SockPlane
    Execd --> Home
    SockPlane -.->|"转发（推测）"| CP
    PG -.->|"经代理 socket 间接访问（推测）"| SockPlane
    SockPlane --> Scuba
    Daemon --> GW
    Execd --> GW
    GW --> ExtSvc
    style CP stroke-dasharray: 5 5
    style PG stroke-dasharray: 5 5
    style Scuba stroke-dasharray: 5 5
```

**解释**：整体是「客户端—机外控制面—专属 VM—受控出口」四段式。每位用户一台专属计算机、一名专属 agent（E601）；VM 内平台主体只有 hatch daemon 与 hatch-execd 两个由 cell 外部托管的进程（E129、E130），内部服务间通信几乎全部走 `/run/hatch/` 下的 Unix socket 而非 TCP（E134、E135、E313、E314）。PostgreSQL 本体不在本机（无进程、无 socket、数据目录被封死），仅经代理间接访问，故以虚线标示（E512–E516）；遥测在宿主侧落 Scuba 体系为推断（E506）。一切 HTTP(S) 出站被 env 强制收口到网关 198.19.0.1 的 3128 代理（E309、E311）。证据：E601、E129、E130、E134、E135、E140、E309、E311、E506、E512–E516。

---

## 图 2 前端与后端交互架构图（文档级）

```mermaid
graph TB
    subgraph Surfaces["用户可见表面（文档级，机外 App/Web）"]
        Chat["主聊 Chat"]
        Side["侧聊 Side chats（含 WhatsApp 通道侧聊）"]
        Feed["Feed 编辑帖"]
        Ideas["Ideas 卡片"]
        Goals["Goals 与目标简报 Letter"]
        Spaces["Spaces / Artifacts / Library"]
        Status["状态屏 Activity / Approvals / Upcoming"]
    end
    subgraph Backend["后台作业（同 agent，对话之外运行）"]
        Cron["Crons 定时任务（含 goal 归属）"]
        Hooks["Hooks 轻量轮询脚本"]
        Proactive["Proactivity 主动投递管线"]
        SelfImp["自改进作业群 Memory/Relationships/Dreaming/Skill review 等"]
        FeedGen["Feed 生成进程（系统排期）"]
        BriefGen["目标简报生成进程（系统排期）"]
    end
    subgraph Delivery["投递通道"]
        Push["App 推送（审批即刻推）"]
        ChatMsg["聊天消息（逐项投递）"]
        Silent["静默出现（Feed 新帖无推送）"]
    end
    Chat --> Cron
    Chat --> Goals
    Goals --> Cron
    Cron --> ChatMsg
    Cron --> Push
    Hooks -->|"命中条件才唤醒 agent"| ChatMsg
    Proactive --> ChatMsg
    Proactive --> Push
    SelfImp -->|"产物落家目录文件树"| Spaces
    FeedGen --> Silent
    Silent --> Feed
    BriefGen --> Goals
    Ideas -->|"用户选中即构建"| Spaces
    Feed -->|"Discuss 起一条聊天消息"| Chat
    Status --> Push
    Side --> ChatMsg
```

**解释**：本图为文档级关系（产品 UI 在机外客户端，本研究未实机观察界面）。前台表面分三类：对话面（主聊、侧聊，侧聊可由 WhatsApp 通道承载且历史不复制进主聊，E641）、内容面（Feed、Ideas、Goals、Spaces/Library，E624–E638）、管控面（状态屏的 Activity/Approvals/Upcoming，E609–E612）。后台有四组互不相同的执行角色：Crons（按时跑 agent 任务，数据模型上归属 goal，E527）、Hooks（脚本轮询、命中才唤醒，E523）、Proactivity 投递管线（每天至多 2–3 次、逐项成独立消息，E647）、自改进作业群（Memory upkeep、Relationships、Dreaming、Skill review 等，agent 不可调度、不可见其执行，E524）。Feed 与目标简报的排期由系统控制，用户与 agent 均不能改（E624、E632）。投递通道有三条：审批即刻推送（E646）、主动内容以聊天消息逐项到达（E647）、Feed 新帖静默出现无推送（E624）。证据：E523、E524、E527、E609–E612、E624、E632、E641、E646、E647。

---

## 图 3 Sandbox Runtime 架构图（VM 内部）

```mermaid
graph TB
    subgraph Host["宿主侧（VM 外）"]
        Leader["runtime cell leader 2827"]
        Spawnd["spawnd（cell 拉起与 resolv.conf 渲染）"]
    end
    subgraph VM["Cloud Hypervisor VM（KVM 全虚拟化）"]
        subgraph Cell["runtime cell（systemd-nspawn 风格封装）"]
            NS1["PID 1 systemd（客户机内极简 init）"]
            Daemon["hatch daemon PID 706 PPID 0"]
            Execd["hatch-execd PID 800 PPID 0"]
            Privsep["privsep 代理层 572 个 per-connector socket"]
            Socks["/run/hatch socket 群：sandbox-api / sandbox / auth / noded / telemetry / blob-proxy / upload-store"]
            Resume["/run/hatch/resume 交接工件（btrfs /data 子卷）"]
        end
        RootFS["根文件系统 overlay：lower /sysroot 只读 + upper /run/hatch/overlay（tmpfs）"]
        RV[("持久卷 /dev/mapper/rv btrfs：/home/hatch 子卷")]
        EROFS["平台只读资产 erofs /dev/pmem0p1：/opt/hatch、/opt/muse、~/assets"]
    end
    Leader -->|"置入并托管（PPID 0）"| Daemon
    Leader -->|"置入并托管（PPID 0）"| Execd
    Spawnd --> Cell
    Daemon --> Privsep
    Daemon --> Socks
    Execd -->|"子进程执行 shell"| RootFS
    Execd --> RV
    Daemon --> Resume
    RootFS -.->|"upper 易失，重启丢弃"| RootFS
    style Leader stroke-dasharray: 5 5
    style Spawnd stroke-dasharray: 5 5
```

**解释**：运行时是三层嵌套：最外层 Cloud Hypervisor 微 VM（KVM 全虚拟化，DMI 自报 Cloud Hypervisor，E105、E106）；VM 内再有一层 systemd-nspawn 风格的 runtime cell 封装（detect-virt 判定 nspawn、resolv.conf 自述由 spawnd 管理且 nspawn ResolvConf=off，E107、E322），形态结论为「VM 套容器化封装」（E108）。平台主体 hatch daemon 与 hatch-execd 的 PPID 均为 0、不在 PID 1 的 pstree 子树内，由命名空间之外的 cell leader 2827 直接置入托管（E129、E130）；客户机内 systemd 只剩 journald 等基础职能，不是平台的服务托管者（E127、E142）。能力面以 `/run/hatch/` 下的 unix socket 群呈现，privsep 层以 572 个 per-connector socket 做特权分离代理，且有周期性自检进程（E131、E507）。文件系统三层分工：erofs 只读镜像层、tmpfs 上的 overlay upper 易失层、btrfs 持久卷（E114–E117、E202、E207）。证据：E105–E109、E114–E117、E127、E129–E131、E142、E202、E207、E322、E501、E507。

---

## 图 4 Linux 进程树（真实 PID）

```text
systemd,1                          ← PID 1：客户机内 init（E127）
├─ systemd-journal,17              ← journald，PID 1 唯一原生常驻子服务（E128）
└─ python,1906  feishu-muse/daemon.py   ← 用户自建（非原生，E132），被 PID 1 收养

（以下两进程 PPID=0，父进程在本 PID 命名空间之外，不在 PID 1 子树中）
hatch,706       /opt/hatch/bin/hatch daemon --runtime-cell-leader=2827   ← 平台运行时本体（E129）
└─ privsep-test-fu…,15801          ← 瞬时进程：daemon 派生的 privsep 自检（E131，侦察瞬间恰在运行）

hatch-execd,800 /opt/hatch/bin/hatch-execd --runtime-cell-leader=2827    ← 命令执行守护（E130）
└─ bash,15741+                     ← 侦察会话自身（经 execd 执行的 shell 子进程）
```

**解释**：进程视图呈现明显的「双头」结构：名义 init 是 systemd（PID 1），但其子树几乎为空，仅 journald（17）与一个被收养的用户自建 python 守护（1906，feishu-muse，非平台原生，E132）；真正的平台主体 daemon（706，RSS 约 371–387 MB，客户机内最大常驻进程）与 execd（800，RSS 约 4.1 MB，极轻量）PPID 均为 0，由 cell 外部托管（E129、E130）。agent 的全部 exec 工具调用都是 execd 的子进程（E130），侦察会话自身的 bash（15741 起）即为一例。daemon 会派生 privsep 自检瞬时进程（15801），证明特权分离层是活的、被自检的（E131）。侦察时无 dbus、无 user 级 systemd 在运行（E133）。证据：E127–E133。

---

## 图 5 文件系统结构图

```mermaid
graph TB
    subgraph ReadOnly["只读镜像层（平台分发，不可变）"]
        Sysroot["/sysroot 基础镜像（overlay lowerdir）"]
        Pmem["/dev/pmem0p1 erofs + DAX：/opt/hatch、/opt/muse、/opt/hatch-private、~/assets、/etc/hosts 与 resolv.conf 的 bind 源"]
        Scoped["scoped overlay 只读视图：/opt/hatch/bin、/opt/hatch/connectors（lower/upper 均在 /run/hatch 下按作用域拼装）"]
    end
    subgraph Volatile["易失层（tmpfs，重启即失）"]
        Upper["overlay upperdir /run/hatch/overlay/upper → 根 / 的全部写入"]
        RunHatch["/run/hatch/* 运行时区：socket 群、resume 工件挂载点、egress-tls、auth"]
        Tmp["/tmp 512M、/var/tmp 2.0G、/dev/shm 794M"]
    end
    subgraph Persist["持久层（btrfs /dev/mapper/rv，zstd:3 压缩）"]
        HomeVol["子卷 /home/hatch（subvolid 256）：家目录、workspace、memory、agents 档案"]
        DataVol["子卷 /data（subvolid 257）：挂载于 /run/hatch/resume，承载 handoff/hotset 工件"]
    end
    Sysroot --> Upper
    Upper -->|"叠加成根文件系统 /"| Root["/ overlay 7.5G"]
    Pmem --> Root
    Scoped --> Root
    HomeVol -->|"挂载"| Home["/home/hatch"]
    DataVol -->|"挂载"| RunHatch
    Tmp --> Root
```

**解释**：存储是清晰的三层分工（E202、E207、filesystem 小结）。只读镜像层：根 overlay 的 lowerdir 是 `/sysroot` 基础镜像；平台代码、技能、连接器与静态资产由 `/dev/pmem0p1` 以 erofs 只读 DAX 方式挂载到多处（E116、E212、E217），其中 connectors 目录再叠一层作用域 overlay，说明连接器可见集合是运行时按会话/权限动态拼装的视图而非静态目录（E214，推断部分见原证据）。易失层：根 overlay 的 upperdir 落在 tmpfs 的 `/run/hatch/overlay/upper` 上且带 `fsync=volatile`，故 `/` 的一切写入（含 /usr/local、/etc、/var）随重启丢失（E114、E202）。持久层只有一个设备 `/dev/mapper/rv`（150G btrfs）：`/home/hatch` 子卷（256）是用户数据与平台状态的主落点，`/data` 子卷（257）单独挂到 `/run/hatch/resume` 承载恢复工件（E115、E205）。证据：E114–E118、E202–E205、E207、E212、E214。

---

## 图 6 Sandbox 创建/恢复时序图

```mermaid
sequenceDiagram
    participant Host as 宿主侧 cell 管理方
    participant VM as VM 与镜像层
    participant Daemon as hatch daemon 706
    participant Resume as resume 工件区
    participant Execd as hatch-execd 800
    participant User as 用户会话
    Note over Host,VM: 开机 2026-12-06 12:10:25 UTC（journal 唯一 boot 记录，E125）
    Host->>VM: 拉起 Cloud Hypervisor VM（cloud-init nocloud 数据源，E321）
    VM->>VM: 挂载 erofs 镜像层、overlay 根、btrfs 持久卷（E114-E116）
    Note over Host,Daemon: cell 调度与分配环节机内不可见（未知）
    Host->>Daemon: 12:10:28 置入 hatch daemon（启动后 3 秒，E129）
    Daemon->>Resume: 校验 hotset 清单与 handoff 工件（hotset.manifest / pg-clean.proof，E139）
    Resume-->>Daemon: rv 身份就绪 rv-identity-ready（E139）
    Daemon->>Daemon: 12:10:46 写入 execution-ready.marker（启动后约 21 秒，E139）
    Host->>Execd: 12:10:56 置入 hatch-execd（daemon 后 28 秒，E130）
    Note over Execd: systemd 备用路径另有 runtime-cell.ready 就绪门控（E148）
    Execd->>User: exec 通道就绪，用户会话开始
```

**解释**：本时序由本次启动的真实时间戳拼成：12:10:25 开机（journal 仅此一个 boot，E125），daemon 于 +3 秒被置入（E129），`execution-ready.marker` 于 +21 秒写入（内容即该时间戳，E139），execd 于 +28 秒被置入（E130）。恢复不是冷启动全量重建：持久卷（rv）在新实例中经 hotset 清单（`hotset.manifest`、`hotset.tier1.manifest`）校验、配合 `pg-clean.proof`（PG 已干净关闭证明）与 `handoff-epoch`/`handoff-marker` 完成交接，随后快速就绪（E139、E515）。镜像挂载环节由 E114–E116 的挂载实况反推顺序；宿主侧的调度、cell 分配、镜像选择环节在本机完全不可见，图中以注释标为未知。systemd 侧还存在一条备用启动路径，其 service 以 `runtime-cell.ready` 文件为前置门控，与 marker 家族同属就绪门控设计（E148）。证据：E114–E116、E125、E129、E130、E139、E148、E321、E515。

---

## 图 7 Sandbox 销毁/重置时序图

```mermaid
sequenceDiagram
    participant Old as 旧实例（运行中）
    participant Volatile as 易失层 tmpfs
    participant RV as btrfs 持久卷 rv
    participant New as 新实例
    participant Restore as boot-restore.sh（用户自建补偿链）
    Note over Old: VM 重置/重启触发（平台侧触发方式未知）
    Old--xVolatile: overlay upper、/tmp、/run 全部丢弃（E114、E202）
    Old--xVolatile: 用户级服务/user manager 等 overlay 内进程与安装一并消失（E133、E152）
    RV->>RV: /home/hatch 子卷与 /data 子卷原样保留（E115、E205）
    New->>RV: 新实例挂载同一持久卷，hotset 校验后恢复就绪（E139）
    Note over Restore: 以下为用户自建、非平台原生流程
    Restore->>Restore: 1 重装系统包（apt）
    Restore->>Restore: 2 回拷持久二进制副本与用户配置
    Restore->>Restore: 3 拉起用户级守护进程
    Restore->>Restore: 4 拉起 长连接服务，失败转 120 秒重试循环
    Restore->>Restore: 5至6 恢复用户自装组件与自检（细节略）
    Restore->>Restore: 7 重建 /run/user/0 + dbus + systemd --user，拉起用户级服务
```

**解释**：重置的本质是「易失层整体抛弃、持久层整体保留」的二分：根 overlay 的 upper 在 tmpfs 上，重启即失，连同 /usr/local 的安装、/etc 的改动、全部进程与登录态底座（E114、E133、E152、E202）。平台自身靠「同一持久卷 + hotset 清单校验」完成恢复（E139），不需要重建用户数据。但平台不提供常驻 user manager，也不恢复用户在 overlay 层自建的服务——这一缺口由用户自建的 `~/boot-restore.sh`（位于持久卷、幂等）补偿：七步依次重装系统包、回拷持久二进制副本与用户配置、拉起用户级守护进程与长连接服务（被出口代理 403 时转入 120 秒重试）、恢复其余自装组件与自检、最后手工重建 /run/user/0 + 会话 dbus + `systemd --user` 底座（E153、E154）。侦察时该脚本尚未执行，全部缺席项与「未恢复」状态严丝合缝（E133、E152）。证据：E114、E115、E133、E139、E152–E154、E202、E205。

---

## 图 8 进程启动与依赖关系图

```mermaid
graph TB
    Host["宿主侧 runtime cell leader 2827"] -->|"直接置入 PPID 0"| Daemon["hatch daemon 706（启动 +3s）"]
    Host -->|"直接置入 PPID 0"| Execd["hatch-execd 800（启动 +31s）"]
    PID1["systemd PID 1"] --> Journald["systemd-journald 17"]
    Daemon -->|"周期性派生"| PrivsepTest["privsep 自检瞬时进程"]
    Daemon -->|"监听（root 创建）"| ApiSock["sandbox-api/api.sock"]
    Daemon -->|"监听（root 创建，推测）"| SpaceSocks["sandbox/space- 四件套 socket"]
    HostSvc["宿主侧服务（nobody 身份投放端点）"] --> Authd["auth/authd.sock"]
    HostSvc --> Noded["noded control/ephemeral/http-api"]
    HostSvc --> Telemetry["telemetry.sock / bugreport.sock"]
    HostSvc --> Blob["blob-proxy/blob.sock"]
    HostSvc --> Upload["upload-store/store.sock"]
    HostSvc --> Privsep["privsep 572 个 socket（nobody:root 0660）"]
    Execd -->|"fork/exec"| Shell["用户 shell 与工具子进程"]
    Timer["home-assistant-ensure.timer（每分钟）"] --> Ensure["home-assistant-ensure.service 巡检"]
    Ensure -.->|"条件满足才启动"| HA["home-assistant.service（侦察时未启用）"]
    ReadyGate["runtime-cell.ready / execution-ready.marker 就绪门控"] -.-> Execd
    style HostSvc stroke-dasharray: 5 5
    style HA stroke-dasharray: 5 5
```

**解释**：启动依赖呈三条互不隶属的线。一是 cell 外部托管线：daemon 与 execd 都由宿主侧 leader 直接置入（PPID 0），与客户机内 systemd 无父子关系（E129、E130）。二是客户机内 systemd 线：只拉起 journald 与少量平台钩子（git-guard oneshot、CA trust path、home-assistant ensure timer 每分钟巡检，E142、E143、E147）；其中 execd 的 systemd 单元只是一条备用/标准路径，侦察时 inactive，且带 `runtime-cell.ready` 就绪门控（E148）。三是 socket 端点投放线：端点属主构成取证指纹——宿主侧服务以 nobody:nogroup、0666 投放（authd、noded、telemetry、blob、upload-store），客户机内 daemon 创建的为 root:root（api.sock 与 space 四件套），privsep 层最严，为 nobody:root、0660（E501、E502、E504）。Home Assistant 是平台原生托管功能，但侦察时仅 ensure timer 空转、主服务未启用（E147）。证据：E129–E131、E142、E143、E147、E148、E501、E502、E504、E507、E508。

---

## 图 9 网络通信架构图

```mermaid
graph TB
    subgraph WorkerNS["privsep worker 命名空间（exec 视角）"]
        Tools["工具执行进程（零 TCP 监听、无公网地址）"]
    end
    Veth["veth host0 198.19.0.2/30 对端在父命名空间"]
    subgraph GW["平台网关 198.19.0.1（三合一）"]
        DefGW["默认网关"]
        DNS["DNS nameserver"]
        Proxy["出口代理 hatch-egress-proxy:3128（带凭证正向代理）"]
        LinkProxy["MUSE_LINK_PROXY:3129（HA 等场景）"]
    end
    Sentinel["Sentinel 出口治理与审批（socket 面，机内仅见声明）"]
    Internet["公网（实测出口 IP <egress-ip>，Cloudflare 段）"]
    Tools --> Veth
    Veth --> DefGW
    DefGW --> DNS
    DefGW --> Proxy
    Proxy -.->|"审批工作流 daemon/admin/events 三端点（推测路径）"| Sentinel
    Proxy --> Internet
    Proxy --> LinkProxy
    style Sentinel stroke-dasharray: 5 5
```

**解释**：出站是单点收口形态：worker 命名空间只有 lo 与一条 veth（host0，198.19.0.2/30），唯一默认路由指向 198.19.0.1（E301、E302、E320）；网关、DNS、出口代理三者同址同实体（MAC 相同，E303、E306），全部 HTTP(S) 被 env 强制导向 3128 带凭证代理，实测唯一 ESTAB 连接就是到网关代理的 v6 连接、出口 IP 为 Cloudflare 段地址，直连公网不存在（E309、E311、E312）。出站之上还有治理层：egress CA 信任锚（E310、E509）与 Sentinel 审批三端点（E141、E509），其 socket 实际路径机内不可见，故虚线标注。入站默认关闭、无原生入站通道（E304/E450）；用户自建长连接服务的出站连接同样要过出口代理，曾被 403 拒绝，靠重试循环保活（E317）。worker 命名空间内防火墙规则不可见（无 CAP_NET_ADMIN），管控实现在网关与代理层（E319）。证据：E141、E301–E303、E306、E309–E312、E317、E319、E320、E450、E509。

---

## 图 10 Browser / Desktop 远程访问架构图

```mermaid
graph TB
    subgraph Forms["三种浏览器形态（文档级为主）"]
        Cloud["云浏览器 live browser：窗口/profile/登录态在服务端"]
        ExtNode["Chrome 扩展节点：用户自有电脑的 Chrome（browser node chrome-ext，默认节点）"]
        InApp["应用内/侧边栏使用面（扩展在 muse.ai、Mac app、侧边栏内工作）"]
    end
    subgraph Flow["任务与决策回流"]
        Task["browser task（task_id 续接同一窗口）"]
        Q["决策回流 question_id / answer_to（结账、登录、挑战）"]
        Takeover["用户接管（仅对话发起任务；定时与主动任务永不提供）"]
    end
    subgraph Local["本 VM 侧落点"]
        PrivsepBrowser["privsep/browser-service.sock（经特权分离层中转）"]
        Locks["browser-broker-liveness：cron 与 proactivity 两把 process-lock"]
        Payload["/opt/meta-chromium 定制 Chromium 载荷 Muse Browser 158（休眠，未运行）"]
        GUIStack["Xvfb + TigerVNC 已装未跑；无 noVNC/websockify"]
    end
    Task --> Cloud
    Task --> ExtNode
    ExtNode --> InApp
    Cloud --> Q
    ExtNode --> Q
    Q --> Takeover
    PrivsepBrowser -.->|"调用关系（推测）"| Task
    Locks -.->|"按来源隔离 broker 实例（推测）"| Cloud
    style InApp stroke-dasharray: 5 5
```

**解释**：浏览器能力不在本 VM 内执行。文档区分三条通道：云浏览器（远程实时浏览器，窗口即任务单位，profile 与登录态都在服务端，E401、E403、E422）、Chrome 扩展（装在用户自己电脑的 Chrome 上，用其已登录站点工作，E401）、文本获取通道（search/open/find，非 live，E401）；运行时追踪元数据表明浏览器能力在拓扑上是可寻址的 browser node，当前默认节点类型为 chrome-ext（E424）。「应用内浏览器」未被文档单列为独立形态，仅有扩展在侧边栏/muse.ai/Mac app 内的使用方式，故虚线标注（E401）。任务的决策（结账确认、登录、挑战）以 question_id 回流对话，接管只对用户对话发起的任务开放，定时与主动任务永不提供（E406、E408）。本机侧只有三类落点：privsep 下的 browser-service.sock（浏览器服务经特权分离层中转，E430）、按来源拆分的 broker 存活锁（cron 与 proactivity 各一份，推断为按角色隔离 broker 实例，E431、E510）、以及镜像预置但休眠的定制 Chromium 载荷与 Xvfb/TigerVNC 栈（已装未跑、无 Web 化层，E420、E440–E442）。本机 profile 目录是 4.0K 空壳，不保存任何登录态（E422）。证据：E401、E403、E406、E408、E420、E422、E424、E430、E431、E440–E442、E510。

---

## 图 11 文件持久化与状态同步架构图

```mermaid
graph TB
    subgraph Home["持久家目录 /home/hatch（btrfs 子卷 256）"]
        Files["注入文件与记忆：MEMORY.md、memory/、SOUL/IDENTITY/USER.md"]
        Agents["agents/ 档案层：2043 个 agent-uuid 目录，会话 JSONL 转录 + sessions.json 索引"]
        Mech["平台机制目录：hooks/、subscriptions/、side-chats/、dreams/、workspace/cron.d 投影"]
        Signals[".hatch-db-change-signals/ 变更信号目录（76 个文件）"]
    end
    subgraph OffVM["机外（宿主侧/外部）"]
        PG[("PostgreSQL 本体（机外运行）")]
        HostMon["宿主侧监视器/写入方"]
    end
    PGMark["~/.postgres-ready 就绪标记（宿主投放）"]
    PGProof["resume/pg-clean.proof 交接证明"]
    subgraph UserSync["用户自建同步（非平台原生，边界外）"]
        LiveSync["LiveSync（用户自建）：~/vault 与用户远程 CouchDB 同步"]
    end
    PG -->|"就绪后投放标记文件"| PGMark
    PG -->|"交接时出具干净关闭证明"| PGProof
    PG -.->|"spaces.catalog 表变更"| HostMon
    HostMon -->|"落小文件：表名+毫秒时间戳+序号+哈希"| Signals
    Signals -.->|"目录轮询/inotify 唤醒消费者（消费者身份未知）"| Files
    Agents -->|"转录大对象走文件"| Home
    LiveSync --- Home
    style PG stroke-dasharray: 5 5
    style HostMon stroke-dasharray: 5 5
    style LiveSync stroke-dasharray: 5 5
```

**解释**：状态分工是「结构化状态走机外 DB、转录大对象走家目录文件、变更通知走文件型信号」三轨。PostgreSQL 本体在机外：本机无进程无 socket、数据目录被封死（权限 000），就绪靠宿主投放 `~/.postgres-ready` 标记、交接靠 `pg-clean.proof` 证明，应用经 sandbox-api 或代理 socket 间接访问（E512–E516）。家目录承担档案层：2043 个 `agent-<uuid>` 目录以 JSONL 保存完整会话转录加 JSON 索引（E519、E520），外加记忆文件树与 hooks/subscriptions/side-chats/dreams 等机制目录（E225、E228、E231）。DB 变更信号是文件型 CDC：`spaces.catalog` 表每次变更，宿主侧在 `~/.hatch-db-change-signals/` 落一个「表名+毫秒时间戳+单调序号+哈希」命名的小文件，序号查漏、哈希验批，避免 DB 轮询；消费者身份未知（E517、E518）。cron 的 workspace 文件只是只读投影，真实调度状态在控制面 DB（E523、E526）。LiveSync 是用户自建的 Obsidian 同步，不属平台状态机制，仅与家目录发生文件交集，图中以虚线置于边界外（E236）。证据：E225、E228、E231、E236、E512–E520、E523、E526。

---

## 图 12 用户操作到系统执行的完整链路图

```mermaid
graph LR
    User["用户在 App 发出一条消息"]
    CP["平台控制面（机外）：会话路由与调度"]
    Daemon["hatch daemon 706：经 sandbox-api/api.sock 承接"]
    Wonder["模型推理：经 space-inference.sock 代理（机外模型）"]
    Execd["hatch-execd 800：fork/exec 工具子进程"]
    ToolExec["工具执行：shell / 文件 / 脚本（worker 命名空间）"]
    CapPlane["socket 能力面：privsep 连接器 572、space-media、space-web-search、authd、telemetry"]
    Approval["审批卡（机外客户端呈现，用户显式批准）"]
    Result["结果回投递：聊天消息 / 推送 / artifact"]
    User --> CP
    CP --> Daemon
    Daemon --> Wonder
    Wonder -->|"工具调用"| Daemon
    Daemon --> Execd
    Execd --> ToolExec
    ToolExec -->|"连接器与能力调用"| CapPlane
    CapPlane -.->|"凭据经 authd 托管，工具侧只见引用"| Approval
    ToolExec -->|"受控出站"| GW["网关代理 198.19.0.1:3128"]
    GW --> Ext["外部站点与 API"]
    ToolExec --> Result
    CapPlane --> Result
    Result --> User
    style CP stroke-dasharray: 5 5
    style Wonder stroke-dasharray: 5 5
    style Approval stroke-dasharray: 5 5
```

**解释**：一条消息的完整链路：用户消息先到机外控制面（会话路由、回复归属在执行前按聊天 UUID 捕获，模型不能选择回复表面，E640），再下发到本机 daemon——agent 工具面与平台控制面的主 RPC 入口是 `sandbox-api/api.sock`（E503）。模型推理不在本机：经 `space-inference.sock` 代理到机外模型（E504、E313），主对话与后台工作由 Muse Wonder 承担（E521）。工具调用落到 execd，由它 fork/exec 出 shell 子进程在 worker 命名空间内执行（E130、E305）；执行中需要连接器或平台能力时，经 privsep 的 per-connector socket（572 个，0660 收紧权限）与 space-* 能力 socket 调用，凭据由 authd 独立托管、工具侧只见 `[credential:<uuid>]` 引用（E505、E507、E522）。敏感动作的审批卡在机外客户端呈现、由用户显式批准，agent 只收到结果（E521）。出站网络统一经网关代理（E309）。最终结果以聊天消息回投，审批类事件走即刻推送，交付物走 artifact/Library 通道（E633、E646）。证据：E130、E303–E305、E309、E503–E505、E507、E521、E522、E633、E640、E646。
