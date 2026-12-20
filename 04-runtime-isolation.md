# 04 · Runtime 与隔离技术研究

> 证据基线：`evidence/system-info.md`（E1xx）、`evidence/filesystem-inventory.md`（E2xx）、`evidence/network-inventory.md`（E3xx）、`evidence/browser-desktop-inventory.md`（E4xx）。
> 等级标注沿用证据文件约定：**已验证** = 命令输出直接确认；**高可信推断** = 多项证据交叉支持；**未知** = 证据不足。
> 排除项：pi agent、multica daemon 为用户自装组件，全文不分析、不归因。
> 视角约束（贯穿全文）：本次取证的 exec 视角位于一个 privsep worker 的独立 PID/网络命名空间内（E305），与主 runtime cell 不是同一命名空间。凡涉及主 cell 内部不可见的部分，均单独标注。

---

## 1. 隔离形态判定：VM 套容器化封装的多层嵌套

### 1.1 判定结论

**本 Sandbox 的隔离形态是多层嵌套：最外层为 Cloud Hypervisor 提供的 KVM 全虚拟化微 VM；VM 内部再以 systemd-nspawn 风格的 runtime cell 做一层容器化封装；cell 内部又为工具执行派生独立的 privsep worker 命名空间。** 不是裸容器共享宿主内核，也不是单层 VM 裸跑。

判定等级：**外层 VM = 已验证；内层 nspawn 式封装 = 高可信推断（其自述配置 + 形态证据锁定，拉起方式未直接观察）；privsep worker 命名空间分层 = 已验证（本视角即位于其中）。**

### 1.2 证据链

| 层 | 证据 | 内容 |
|---|---|---|
| 外层 VM | E105 | `lscpu` 显示 Hypervisor vendor = KVM、Virtualization type = full；`systemd-detect-virt --vm` 输出 `kvm` |
| 外层 VM | E106 | DMI 厂商/产品自报 `Cloud Hypervisor` / `cloud-hypervisor`，即 hypervisor 身份不是伪装推断，而是固件层自述 |
| 外层 VM | E321 | `/proc/cmdline` 含 `root=/dev/vda rootfstype=btrfs`、`ds=nocloud;s=http://169.254.169.254/latest/`、`console=ttyS0`、`systemd.set_credential=vmm.notify_socket:vsock-stream:2:512`——cloud-init nocloud 数据源、串口控制台、vsock 通知通道，均为完整客户机启动链的特征 |
| 外层 VM | E103 | 内核为客户机自带 `7.0.0-44-generic`（Ubuntu 24.04 定制镜像 `hatch-image 0.1.46`，E101/E102），非宿主共享内核——这是排除「裸容器」的决定性证据 |
| 内层 cell | E107 | 同机 `systemd-detect-virt`（不带参数）与 `--container` 均输出 `systemd-nspawn`：VM 内部同时呈现容器判据特征 |
| 内层 cell | E322 | `/etc/resolv.conf` 文件头自述：由 **spawnd** 管理、静态渲染、只读 bind-mount 进 cell，且明文写有「nspawn is configured with ResolvConf=off」——平台组件对自身形态的直接自述 |
| 内层 cell | E301 | exec 视角仅见 `lo` + 单条 veth `host0@if3`（对端在父命名空间），无 eth0/网桥/tun/tap，是典型 cell 接入形态而非 VM 网卡视图 |
| 内层 cell | E109 | PID 1 的 cgroup 路径为异常的 `0::/..`，非标准 systemd 路径形态，与内层封装对 cgroup 路径的重写相符（具体机制未知） |
| 内层 cell | E114 | 根文件系统为 overlay（lowerdir=`/sysroot` 只读镜像，upperdir 在 tmpfs `/run` 上），是 cell 式根文件系统拼装而非整盘客户机根 |
| worker 层 | E305 | exec 所在命名空间 PID/net 成对独立（`pid:[4026532325]`、`net:[4026532326]`），仅见 13 个进程，与主 cell 的 用户级服务 等进程互相不可见 |

### 1.3 嵌套结构示意

```
宿主机（AMD EPYC 9D64，88 核） ← E110
└── Cloud Hypervisor 微 VM（KVM 全虚拟化） ← E105/E106/E321
│ Ubuntu 24.04.5 / 内核 7.0.0-44 / 4 vCPU / 7.7 GiB
└── spawnd 拉起的 runtime cell（nspawn 风格） ← E322/E107/E301
│ overlay 根（lower=/sysroot，upper=tmpfs） ← E114
│ btrfs 持久卷 /home/hatch ← E115
├── 主会话面：用户服务 / 用户服务（本视角不可见）← E305
└── privsep worker 命名空间（工具执行） ← E305
PID/net 独立 · 零 TCP 监听 · root 运行 ← E304/E123
```

---

## 2. 隔离原语逐项状态

| 原语 | 状态 | 证据与说明 |
|---|---|---|
| 硬件虚拟化 | **已验证启用** | KVM + Cloud Hypervisor（E105/E106），安全边界的最外层 |
| PID Namespace | **已验证启用（多层）** | worker 层 PID 命名空间独立（E305）；cell 与 VM 之间是否另有 PID 隔离未直接观察（未知） |
| Network Namespace | **已验证启用（多层）** | worker 层 net 命名空间独立、零监听（E304/E305）；cell 经单 veth 接入网关（E301/E302） |
| Mount Namespace / overlay | **已验证启用** | 根 overlay（E114/E202）、家目录 btrfs 上再叠 overlay（E207）、连接器目录 scoped overlay（E117/E214）——挂载视图按作用域拼装是本平台的核心手法 |
| cgroup v2 | **已验证存在但零委派** | 统一层级 cgroup2fs（E120），但根 cgroup 的 `cgroup.controllers` 与 `cgroup.subtree_control` **均为空**（E121），详见 §3 |
| User Namespace | **未知** | 一切进程以真实 root（uid=0）运行（E123），未见 uid 映射证据；`/tmp` 挂载出现 uid/gid=131072 偏移（E209），提示某些挂载做过 idmap/偏移处理，但不足以判定启用了 user namespace |
| seccomp | **未知** | 本次证据未包含 seccomp 状态采集（`/proc/self/status` 的 Seccomp 字段未取证），不臆测 |
| LSM（AppArmor/Landlock 等） | **部分已验证** | 内核 cmdline 声明 `lsm=landlock,lockdown,yama,integrity,apparmor,bpf`（E321）——客户机内核启用了这组 LSM，但各 LSM 对 cell/worker 进程的实际策略未取证（未知） |
| seccomp/AppArmor 对单个进程的生效情况 | **未知** | 同上，需在进程粒度补采 |
| 防火墙（nftables/iptables） | **不可见** | worker 命名空间无 CAP_NET_ADMIN，规则既不可读也不可改（E319）；平台管控主要实现在网关/代理层（见 05 篇） |

### 3. cgroup v2 零委派：实测结论与影响

**实测结论（已验证，E120/E121/E122）：** 客户机内是 cgroup v2 统一层级，但根 cgroup 没有任何控制器被委派下来——`cgroup.controllers` 与 `cgroup.subtree_control` 均为空，目录里只有 `cpu.pressure`、`memory.pressure`、`cgroup.stat` 等只读观测文件，没有 `cpu.max`、`memory.max`、`pids.max` 等任何配额文件。本进程 cgroup 路径为 `0::/`（E122）。

**影响（基于上述事实的直接推论）：**

1. **客户机内无法再做第二层资源配额隔离。** systemd 的 CPUQuota/MemoryMax、TransientUnit 的资源属性在这一层只记账不生效——子 cgroup 建得出，但没有控制器可写。这与本机运维中「自建子 cgroup 无配额文件、写 subtree_control 报 ENOENT」的既往实测一致（见 AGENTS.md 实验室记录）。
2. **真正的资源配额只能在更外层执行**：即 Cloud Hypervisor 层的 VM 规格（vCPU/内存总量，见 §6）与 cell 宿主侧（VM 内部、cell 之外的 spawnd/宿主视角，本次不可见）。换言之，本平台的资源隔离粒度是「一台 VM 一个用户」，VM 内部不再细分——这与单用户专属 cell 的产品形态自洽。
3. **OOM 与进程数失控在客户机内无兜底**：没有 memory.max/pids.max 意味着单个进程的内存膨胀只能靠 VM 总量与内核 OOM killer 裁决，worker 层无法自我设限。侦察时内存已高度紧张（used 7.2 GiB / available 约 514 MiB，E111），这一风险不是理论上的。

---

## 4. 安全边界在哪里

按证据可划出四道边界，由外向内：

1. **VM 边界（最强，已验证）**：Cloud Hypervisor + KVM 全虚拟化（E105/E106）。跨用户隔离靠的是 hypervisor，不是容器运行时——这是本平台安全模型的承重墙。用户进程即使拿到客户机 root（事实上就是 root，E123），逃逸面也是 VM 逃逸而非容器逃逸，难度量级不同。
2. **网络边界（已验证）**：cell 无公网地址（内部保留段 198.19.0.0/15 寻址，E302），出站被强制收口到网关代理并经 egress 审批（E309/E311，详见 05 篇）；入站默认关闭，无原生入站通道（E304/E450）。网络是本平台管控最密的一层。
3. **文件系统边界（已验证）**：平台代码与资产以 erofs 只读 DAX 方式从 `/dev/pmem0p1` 挂载（E116/E212），用户（root）也改不了平台二进制与技能/连接器基础层；可写面只有 tmpfs upper（易失）与 btrfs 家目录（持久）两处。凭证有独立只读 tmpfs 挂载 `/etc/hatch/credentials`（E323，本次未读内容）。
4. **privsep 权限分离边界（已验证形态，见 §5）**：agent 的工具执行被关进独立命名空间的 worker，平台服务经 UDS + privsep 中转按需调用，高权操作不与 agent 进程同居一室。

**边界内的坦诚事实**：VM 内部**没有**面向 agent 的权限边界——一切以 root 运行（E123），无 user namespace 证据，无 cgroup 配额，无 cell 内防火墙可见性。平台的安全假设是「VM 即信任域」：域内默认互信，隔离全押在 VM 边界、网络收口与 privsep 服务面划分上。对单用户专属实例的产品形态这是合理的取舍，但意味着任何进入 VM 的代码（包括被提示注入诱导执行的代码）都拥有整台 VM 的 root 权限，纵深防御只能靠网络 egress 治理与 privsep 把平台关键服务（凭证、审批）放在 agent 进程够不到的进程里——事实上平台正是这样做的（§5）。

---

## 5. 特权面与 privsep 分离设计

**已验证的形态证据：**

- exec 工具执行运行在独立的 privsep worker 命名空间内（E305），同命名空间可见的平台进程只有 `hatch daemon --runtime-cell-leader` 与 `hatch-execd` 两个，平台主体服务不在此进程面内。
- 平台内部通信几乎全部走 Unix Domain Socket，路径集中于 `/run/hatch/`（E313）：daemon HTTP API、sandbox-api、推理代理、STEFI 代理、遥测、authd（认证）、security（安全策略）、memory、sentinel（出口治理/审批）、rescue（救援信号）各有独立 socket。
- 连接器执行被拆成「每连接器一个」的隔离通道：`/run/hatch/privsep/` 下有逾百个 `*-connector-cli.sock`（E313），即每个连接器的 CLI 调用经 privsep 层单独中转，而非 agent 进程直接执行平台二进制。
- browser-service 同样经 privsep 暴露：`/run/hatch/privsep/browser-service.sock`（E430），与文档层「agent 不能修改浏览器权限」（E409）在实现层呼应。
- 本地 PostgreSQL 仅经 UDS 访问（`/run/hatch/postgres/.s.PGSQL.5432`），无 TCP 5432（E314）。

**设计解读（高可信推断）：** 这是经典的 privilege separation 布局——agent 进程面（可执行任意用户代码、root）与平台特权面（持凭证、管审批、管连接器密钥）以进程 + UDS 为界分离：agent 只能通过定义好的 socket 协议请求服务，拿不到服务进程的内存与文件描述符。逾百个 per-connector socket 说明隔离粒度做到了「一个连接器一个执行通道」，单个连接器被攻破或失控时爆炸半径被限制在本通道内。`/run/hatch/auth` 为独立 tmpfs 挂载（E118）、凭证目录只读挂载（E323）与此一脉相承。

**未知：** privsep 对端进程的实际 uid/能力集、socket 上的鉴权方式（是否有 SO_PEERCRED 校验）、以及各服务的沙箱化程度，本次未取证。

---

## 6. 用户进程可见资源

在 worker/cell 视角内，用户进程能看到与触及的资源面（均已验证）：

| 资源 | 可见形态 | 证据 |
|---|---|---|
| CPU | 4 vCPU（宿主为 AMD EPYC 9D64 88 核，客户机分得 4 核、单线程/核、单 NUMA） | E110 |
| 内存 | 7.7 GiB 总量；侦察时仅约 514 MiB available | E111 |
| Swap | 1.0 GiB（loop0 设备），已用约 359 MiB | E112 |
| 根文件系统 | overlay 7.5G 可写（易失） | E114 |
| 持久存储 | 150G btrfs 卷（已用 8.2G），zstd:3 压缩 | E115 |
| 临时空间 | `/tmp` 512M、`/var/tmp` 2.0G、`/run` 1.6G、`/dev/shm` 794M 等 tmpfs 群 | E118 |
| 平台资产 | `/opt/hatch`（约 3.5G）、`/opt/muse`、skills/connectors 等只读可见、不可改 | E116/E212/E213 |
| 设备视图 | `/dev`、`/sys` 为 tmpfs 伪装的精简视图（/sys 只读、4M 上限），非完整宿主机设备面 | E210 |
| 进程视图 | 仅本命名空间的 13 个进程（worker 层）；主 cell 进程不可见 | E305 |
| 网络 | 无公网地址、无任何监听、仅经网关代理出站 | E302/E304/E309 |

**一处未解缺口（未知，E113）：** 客户机内存 used 7.2 GiB，但本 PID 命名空间内可见进程 RSS 合计仅约 0.6 GiB，其余约 6.6 GiB 的占用在本视角之外——疑为同 cell 其他组件或恢复热集（hotset）驻留，本次未定位。这直接关系到「7.7 GiB 规格下用户实际可用内存」的判断：账面规格与 agent 可用量的差额目前无法从证据闭合。

---

## 7. 资源调度与配额

**已验证的配额事实只有 VM 规格一层：**

| 维度 | 规格/限制 | 证据 |
|---|---|---|
| vCPU | 4 核 | E110 |
| 内存 | 7.7 GiB + 1.0 GiB swap（loop 设备） | E111/E112 |
| 持久盘 | 150G btrfs（zstd:3 压缩、SSD discard），子卷划分 home（subvolid=256）与 /data（subvolid=257） | E115/E207/E205 |
| 根盘可写层 | overlay 显示 7.5G（upper 在 tmpfs 上，实际受 `/run` tmpfs 1.6G 与内存总量双重约束） | E114/E203 |
| 临时盘 | tmpfs 群各有 size 上限（/tmp 512M 等） | E118/E209 |

**未知/未取证：** VM 内部的 CPU 时间片调度、磁盘 IO 限速、网络带宽整形、实例池的预热/复用/空闲回收策略、并发实例上限——这些属于 cell 宿主侧与平台调度面，本视角不可见，证据文件中无记录，不臆测。唯一可作的推断是：由于 cgroup 零委派（E121），VM 内部不存在第二层配额，调度粒度止步于 VM 规格本身（高可信推断）。

---

## 8. Snapshot 与持久化：哪些是快照，哪些不是

本节逐项定性，避免把「持久」误读为「快照」。

| 机制 | 定性 | 证据与说明 |
|---|---|---|
| 根 overlay + tmpfs upper | **不是快照，是易失可写层** | lowerdir=`/sysroot` 只读基础镜像，upperdir 落在 tmpfs `/run/hatch/overlay/upper`，带 `fsync=volatile`（E114/E202）。一切对 `/`、`/usr`、`/etc`、`/var` 的写入随 VM 重启整体丢失——它是「镜像 + 内存盘草稿纸」，不提供任何时间点恢复能力 |
| 平台只读资产层（erofs/pmem） | **不是快照，是不可变分发** | `/dev/pmem0p1` 以 erofs + DAX 只读挂载平台代码/技能/资产（E116/E212），随平台版本更新而整体替换，用户不可写 |
| btrfs 持久卷（/home/hatch） | **是持久化，不是已证实的快照** | `/dev/mapper/rv` 150G btrfs 子卷 `subvol=/home/hatch`（E115/E207），其上再叠一层同参数 overlay。btrfs 具备子卷快照能力，但**本次证据中未观察到任何快照子卷、快照调度或回滚入口**——「文件活过重启」靠的是整卷持久挂载，不是快照机制（快照是否存在：未知） |
| resume 卷（/run/hatch/resume） | **持久的恢复/续跑卷，用途为高可信推断** | 同一 btrfs 设备的 `/data` 子卷（subvolid=257）单独挂载于 `/run/hatch/resume`（E115/E205）。命名与独立子卷划分指向「会话恢复/续跑状态」用途，但其内部数据结构与读写方本次未取证——定性为持久卷而非快照 |
| hotset（恢复热集） | **仅有间接旁证，未证实** | 唯一线索是内存缺口 E113：约 6.6 GiB 内存占用在本命名空间视图之外，证据文件原文即标注「疑为同 cell 的其他组件或恢复热集驻留，本次未定位」（未知）。「重启后快速恢复工作集」与用户侧 boot-restore 恢复机制（E235，属用户自建脚本而非平台快照）在现象上相关，但不能据此断言平台存在内存快照/热集恢复机制 |
| 内存快照 / VM 快照 | **无证据** | 未发现 suspend/resume 文件、VM snapshot 元数据或检查点目录；journal 仅有当前一次 boot 记录（E125）。定性：未知，不排除在 hypervisor 层实现但本视角不可见 |
| boot-restore.sh | **不是平台机制，是用户自建补偿** | 持久层里放一份恢复脚本，重启后重装系统包、恢复用户级服务与守护进程（E235）——它恰恰反证了根层易失且平台未提供根层快照恢复 |

**持久化模型一句话总结（已验证部分）：** 平台用「只读镜像层（erofs）+ 易失草稿层（tmpfs overlay）+ 单一 btrfs 持久卷（home 与 resume 两子卷）」三层分工实现状态管理（E202/E205/E207 归纳）；真正的快照/检查点能力在本次证据范围内**未被证实存在**，凡涉及「重启后恢复」的现象，均应优先归因于持久卷 + 恢复脚本/续跑卷，而不是快照。

---

## 9. 本篇核心结论

1. **隔离承重墙是 hypervisor 而非容器**：Cloud Hypervisor 微 VM（已验证）＋ nspawn 式 cell 封装（高可信推断）＋ privsep worker 命名空间（已验证）的三层嵌套，跨用户安全靠 VM 边界，VM 内部则默认 root 互信、无第二层配额。
2. **cgroup v2 零委派是本机最有分量的单点实测**：控制器未下放使 VM 内部一切配额机制失效，资源隔离粒度被锁定在「一 VM 一用户」的 VM 规格层；叠加内存已近饱和（available 约 514 MiB）与约 6.6 GiB 不可见占用，实际可用资源显著小于账面规格。
3. **持久化是三层分工而非快照**：erofs 只读分发 + tmpfs 易失 upper + btrfs 持久卷（home/resume 双子卷）；快照与内存检查点在证据范围内未被证实，resume 卷与 hotset 均只有命名/旁证级别支持，引用时必须保留这一等级区分。
