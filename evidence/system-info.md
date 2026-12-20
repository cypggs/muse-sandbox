# 证据：系统信息（system-info）

> 采集时间：2026-12-06 约 13:53 UTC（本机系统时区为 UTC；用户时区 Asia/Shanghai 对应 21:53 CST）。
> 采集方式：只读命令。证据等级：= 命令输出直接确认；= 多项证据支持；= 证据不足。
> 研究对象：Muse 个人智能体产品的 Sandbox 计算机（hostname `htch-runtime`），用户 Case 的 agent 运行于此。

## 1. 操作系统与镜像

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E101 | 发行版 Ubuntu 24.04.5 LTS（Noble Numbat），x86_64 | 已验证 | `cat /etc/os-release`：`PRETTY_NAME="Ubuntu 24.04.5 LTS"`，`VERSION_ID="24.04"` |
| E102 | 平台定制镜像：`IMAGE_ID="hatch-image"`，`IMAGE_VERSION="0.1.46"` | 已验证 | 同上 os-release 末两行，非 Ubuntu 原版字段，系平台镜像标识 |
| E103 | 内核 `7.0.0-44-generic #1 SMP PREEMPT_DYNAMIC`（构建时间 2026-11-06 UTC） | 已验证 | `uname -a`：`Linux htch-runtime 7.0.0-44-generic... x86_64 GNU/Linux` |
| E104 | hostname 为 `htch-runtime` | 已验证 | `hostname` 输出；journal 首行亦为 `htch-runtime` |

## 2. 虚拟化形态（交叉证据）

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E105 | 硬件层是 KVM 全虚拟化虚拟机，Hypervisor 厂商标识为 Cloud Hypervisor | 已验证 | `lscpu`：`Hypervisor vendor: KVM`、`Virtualization type: full`；`systemd-detect-virt --vm` 输出 `kvm` |
| E106 | DMI 厂商/产品为 Cloud Hypervisor 自报值 | 已验证 | `/sys/class/dmi/id/sys_vendor` = `Cloud Hypervisor`，`product_name` = `cloud-hypervisor` |
| E107 | 同机又呈现容器特征：`systemd-detect-virt`（不带参数）与 `--container` 均输出 `systemd-nspawn` | 已验证 | 命令输出。说明客户机内部还存在一层 nspawn 式容器化封装，或其判据特征（overlay 根、cgroup 形态）触发了 nspawn 判定 |
| E108 | 形态结论：Cloud Hypervisor 微 VM（外层）＋ 客户机内 overlay 根文件系统与受限 cgroup 命名空间（内层），是「VM 套容器化封装」的嵌套形态，而非裸容器共享宿主内核（内核为客户机自带 7.0.0-44） | 推断 | E105+E106+E107+E109+E113 交叉支持；VM 边界由 DMI/KVM 证据锁定，内层封装的具体实现（是否真用 systemd-nspawn 拉起）未直接验证 |
| E109 | PID 1 的 cgroup 路径异常：`0::/..` | 已验证 | `cat /proc/1/cgroup` 输出 `0::/..`，非标准 systemd 路径形态，与内层封装/路径重写有关，具体机制未知 |

## 3. CPU / 内存 / Swap

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E110 | CPU：4 vCPU，AMD EPYC 9D64（宿主 88 核，客户机分得 4 核 1 线程/核，单 NUMA 节点） | 已验证 | `lscpu`：`CPU(s): 4`、`Model name: AMD EPYC 9D64 88-Core Processor`、`Thread(s) per core: 1` |
| E111 | 内存总量 7.7 GiB（8,124,612 kB）；侦察时 used 7.2 GiB、available 仅约 514 MiB | 已验证 | `free -h` 与 `/proc/meminfo` 的 MemTotal/MemAvailable |
| E112 | Swap 1.0 GiB，设备为 loop0，已用约 359 MiB | 已验证 | `free -h`：`Swap: 1.0Gi 359Mi used`；`lsblk` 显示 `loop0 [SWAP]` |
| E113 | 内存去向缺口：客户机内可见进程 RSS 合计远小于 7.2 GiB used，其余占用在本 PID 命名空间视图之外（疑为同 cell 的其他组件或恢复热集驻留），本次未定位 | 未知 | 对比 E111 与 process-inventory 进程 RSS 合计（约 0.6 GiB） |

## 4. 磁盘与挂载（持久化模型核心证据）

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E114 | 根文件系统 `/` 是 overlay：lowerdir=`/sysroot`（只读基础镜像），upperdir=`/run/hatch/overlay/upper`（位于 tmpfs `/run` 上）→ **根分区一切写入随重启丢失** | 已验证 | `/proc/mounts`：`overlay / overlay rw,relatime,lowerdir=/sysroot,upperdir=/run/hatch/overlay/upper,workdir=/run/hatch/overlay/work,...,fsync=volatile`；`df -h`：`overlay 7.5G /` |
| E115 | 唯一持久卷：`/dev/mapper/rv`（150G btrfs，zstd:3 压缩，subvol=`/home/hatch`）挂载于 `/home/hatch`，同一设备亦挂载于 `/run/hatch/resume` | 已验证 | `/proc/mounts`：`/dev/mapper/rv /home/hatch btrfs rw,nosuid,nodev,noatime,compress-force=zstd:3,...,subvol=/home/hatch`；`df -h`：`150G 8.2G used` |
| E116 | 平台只读资产由 `/dev/pmem0p1`（erofs，DAX）以只读方式挂载到多处：`/opt/muse/skills`、`/opt/hatch`（部分）、`/opt/hatch-private/{prompts,configs}`、`/home/hatch/assets`，并 bind 到 `/etc/hosts`、`/etc/resolv.conf` | 已验证 | `lsblk -f` 的 pmem0p1 挂载点列表；`/proc/mounts` 中 `/dev/pmem0p1 /home/hatch/assets erofs ro,...,dax=always` |
| E117 | 平台代码目录另有两处 scoped overlay（只读）：`/opt/hatch/bin`、`/opt/hatch/connectors`，upper/lower 均在 `/run/hatch/*-scoped-*` 与 `*-base-lower` 下，按作用域拼装 | 已验证 | `/proc/mounts` 对应两行 overlay 记录 |
| E118 | tmpfs 挂载群：`/tmp` 512M、`/var/tmp` 2.0G、`/run` 1.6G、`/run/hatch/auth` 1.6G、`/dev/shm` 794M；用户家目录下 `.stagged-uploads`、`.pki/nssdb` 为只读 tmpfs | 已验证 | `df -h` 与 `/proc/mounts` |
| E119 | 块设备清单：vda/vdb/vdc（vdc1 未挂载于主视图）、pmem0（p1/p3/p4/p5 分区）、loop0（swap） | 已验证 | `lsblk -f` 输出 |

## 5. cgroup

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E120 | cgroup v2 统一层级（cgroup2fs） | 已验证 | `stat -fc %T /sys/fs/cgroup/` = `cgroup2fs`；`/proc/filesystems` 含 cgroup2 |
| E121 | 根 cgroup 的 `cgroup.controllers` 与 `cgroup.subtree_control` 均为空 → **没有任何控制器被委派到客户机内**，客户机内无法再做 CPU/内存/pids 配额隔离（仅有 pressure/stat 等只读观测文件） | 已验证 | `cat /sys/fs/cgroup/cgroup.controllers` 与 `cgroup.subtree_control` 输出为空；目录列表含 `cpu.pressure`、`memory.pressure`、`cgroup.stat` 但无 `cpu.max`/`memory.max` 等配额文件 |
| E122 | 本进程 cgroup 路径为 `0::/` | 已验证 | `cat /proc/self/cgroup` |

## 6. 身份、时间与运行状态

| 编号 | 事实 | 等级 | 证据 |
|---|---|---|---|
| E123 | 一切进程以 root（uid=0）运行；root 的家目录被设为 `/home/hatch`（`$HOME=/home/hatch`，工作目录亦然），shell 为 /bin/bash | 已验证 | `id`：`uid=0(root)`；exec 会话 cwd 与 env 中 HOME（见 process-inventory E140） |
| E124 | 系统时区 Etc/UTC，locale 为 POSIX/C（LANG 未设置） | 已验证 | `/etc/localtime -> /usr/share/zoneinfo/Etc/UTC`；`locale` 输出 `LANG=`、`LC_CTYPE="POSIX"` |
| E125 | 本次启动：2026-12-06 12:10:25 UTC，journal 仅有这一个 boot 记录；侦察时 uptime 约 1 小时 43 分 | 已验证 | `journalctl --list-boots` 仅一行（boot id `0c0e8882…`）；`uptime` |
| E126 | `/etc/hosts` 与 `/etc/resolv.conf` 由平台从 pmem 镜像 bind 注入（非发行版默认文件） | 已验证 | E116 的 lsblk 挂载点记录 |
