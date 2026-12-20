# 附录 · 本次取证命令清单（commands）

> 全部为只读命令，未执行任何写操作、未终止进程、未改配置。按类别汇总自 7 份证据文件的采集记录；凭证类文件仅做 `ls`/`stat` 级元数据查看，未读内容。

## 1. 系统与虚拟化

```bash
cat /etc/os-release                 # 发行版与平台镜像标识（E101/E102）
uname -a                            # 内核版本（E103）
hostname                            # 主机名（E104）
lscpu                               # CPU 拓扑与 Hypervisor 厂商（E105/E110）
systemd-detect-virt                 # 综合虚拟化判定（E107）
systemd-detect-virt --vm            # VM 层判定 = kvm（E105）
systemd-detect-virt --container     # 容器层判定 = systemd-nspawn（E107）
cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name   # DMI 厂商（E106）
free -h                             # 内存与 Swap 总览（E111/E112）
cat /proc/meminfo                   # 内存细节（E111）
cat /proc/cmdline                   # VM 启动参数、cloud-init 与 LSM 列表（E321）
cat /proc/1/cgroup                  # PID 1 的 cgroup 路径（E109）
cat /proc/self/cgroup               # 本进程 cgroup 路径（E122）
stat -fc %T /sys/fs/cgroup/         # cgroup 版本判定 = cgroup2fs（E120）
cat /sys/fs/cgroup/cgroup.controllers /sys/fs/cgroup/cgroup.subtree_control  # 控制器委派情况（E121）
id                                  # 当前身份 uid/gid（E123）
locale                              # 语言环境（E124）
ls -l /etc/localtime                # 时区（E124）
uptime                              # 启动时长（E125）
journalctl --list-boots             # 启动记录（E125）
```

## 2. 进程

```bash
ps aux                              # 进程总览与 RSS（E111 对照、E129）
ps -eo pid,ppid,user,%cpu,%mem,rss,stat,lstart,comm   # 全量进程表
pstree -ap                          # 进程树（E127–E133 的底稿）
ps -p 1 -o pid,ppid,user,comm       # PID 1 身份
cat /proc/1/cmdline                 # PID 1 命令行
cat /proc/<pid>/cmdline             # 目标进程命令行（E129/E130）
cat /proc/<pid>/status              # Name/Uid/Threads/VmRSS（E129）
readlink /proc/<pid>/exe            # 可执行文件路径
readlink /proc/<pid>/cwd            # 工作目录
pgrep -a <name>                     # 按名查进程存在性（用户级服务/cron 等缺席确认，E133）
```

## 3. 文件与挂载

```bash
cat /proc/mounts                    # 全部挂载（overlay/erofs/btrfs/tmpfs 证据主来源，E114–E119）
findmnt                             # 挂载树视图
df -h                               # 各挂载点容量（E114/E115/E118）
lsblk -f                            # 块设备与文件系统（E116/E119）
ls -la <dir>                        # 目录清单与权限（贯穿全部文件证据）
stat <path>                         # 单文件元数据
du -sh <dir>                        # 目录体积（E212/E237 等，一级估算）
find / -maxdepth 4 -name PG_VERSION # 定点查找（E513）
ls /opt/hatch /opt/muse /opt/hatch/runtime-cell   # 平台目录布局（E151/E216）
ls ~/.hatch-db-change-signals/      # CDC 信号文件命名与计数（E517，仅文件名）
ls ~/agents/ | wc -l ; ls ~/agents/ | grep -vc '^agent-'  # agent 档案计数与命名校验（E519）
cat ~/.postgres-ready               # 就绪标记内容（非凭证，E512）
which <bin>                         # 二进制在 PATH 的存在性（E421/E440/E441/E450）
dpkg -l | grep -i <pkg>             # 已装包确认（Xvfb/TigerVNC/noVNC 等，E440/E441）
/opt/meta-chromium/chrome --version # 定制 Chromium 版本（E420）
```

## 4. 网络

```bash
ip addr ; ip -d link                # 接口构成（E301）
ip route                            # 默认路由（E302）
ip neigh                            # 网关邻居与 MAC（E303）
ip rule                             # 策略路由（E320）
hostname -I                         # 本机地址（E302）
ss -tlnp ; ss -ulnp                 # TCP/UDP 监听（E134/E304，结果为空）
ss -xlnp ; ss -xln                  # Unix Socket 监听清单（E135/E313）
ss -x                               # UDS 已建立连接画像（E314）
ss -tan                             # TCP 已建立连接画像（E312）
cat /proc/net/tcp /proc/net/udp     # 监听旁证（E304）
cat /proc/self/ns/net               # 本命名空间标识（经 ls -l /proc/self/ns/ 等价读取，E305）
cat /etc/resolv.conf                # DNS 配置（E306/E322）
cat /etc/hosts                      # 静态主机表（E307）
cat /etc/nsswitch.conf              # NSS 解析顺序（E308）
env | grep -i proxy                 # 代理环境变量（仅记名与结构，凭证打码，E309）
ls /run/hatch/egress-tls/           # 出口 TLS 材料存在性（E310，未读内容）
curl -s https://api.ipify.org       # 经代理的出口公网 IP 自查（E311，一次）
iptables -L -n                      # 防火墙读取尝试（无权限，E319）
nft list ruleset                    # 同上（E319）
```

## 5. 服务与启动链

```bash
systemctl list-units --all          # 系统级单元总览（E142）
systemctl list-unit-files           # 单元启用状态（E143/E146/E149）
systemctl list-units --state=failed # 失败单元（为空，E142）
systemctl list-timers               # 定时器（含 ensure.timer 每分钟触发，E147）
systemctl cat <unit>                # 单元全文（hatch-git-guard、home-assistant、hatch-execd 等）
systemctl is-active <unit>          # 激活状态（E148 的双路径对照）
ls /etc/systemd/system              # 平台单元文件清单（E143）
ls ~/.config/systemd/user           # 用户级单元文件（E152）
systemctl --user ...                # user manager 可用性（本次无 bus，E152）
ls /etc/cron.d /etc/cron.daily      # cron 残留（E156）
crontab -l                          # 用户 crontab（命令不存在，E156）
ls -la ~/.ssh                       # SSH 材料文件名与权限（E155，未读内容）
```

## 6. 文档阅读（产品面证据）

```text
~/docs/muse.md                      # 产品本体与模型分工（E601/E602/E521）
~/docs/browser.md                   # 浏览器三形态、profile、接管规则（E401–E410）
~/docs/connectors.md                # 连接器权限模型与凭据引用（E522）
~/docs/chat/scheduling-and-watching.md  # Crons/Hooks/systemd 三分与恢复协议（E523）
~/docs/self_improvement.md          # 后台自改进作业清单（E524）
~/docs/data-handling.md             # Secure/Confidential VM 数据口径（E525）
~/docs/client-surfaces.md           # 客户端表面与设置体系（E604–E620 等）
~/docs/{feed,ideas,goals,artifacts,spaces,files-and-library,memory}.md  # 各产品面
~/docs/chat/*.md、~/docs/devices/*.md   # 通道与设备面（E640–E663）
```
