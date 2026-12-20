# 证据：服务清单与启动链路（service-inventory）

> 采集时间：2026-12-06 约 13:53 UTC。采集命令：`systemctl list-units/list-unit-files/cat/is-active`、`ls /etc/systemd/system`、`ls ~/.config/systemd/user`、通读 `/home/hatch/boot-restore.sh`、`ls -la ~/.ssh`（仅文件名与权限，未读任何密钥内容）、`ls /etc/cron.d` 等。
> 排除项：pi agent、multica daemon 为用户自装组件，其单元/恢复步骤仅标注存在，不分析、不归因于原生架构。

## 1. 系统级 systemd 总览

### E142 — 极简化的系统级 systemd
- `systemctl list-units --all` 共 244 个单元；侦察时处于 running 的服务实质只有 `systemd-journald.service`，其余多为 oneshot 已退出（exited）或未激活。
- 已验证 active 的平台相关项仅：`hatch-git-guard.service`（exited，常驻效果型 oneshot）、`home-assistant-ensure.timer`。
- 无 failed 单元（`systemctl list-units --state=failed` 为空）。
- 结论：客户机内 systemd 不是平台的服务托管者，只承担基础系统职能与少量平台钩子；平台主体（hatch daemon/execd）由 cell 外部托管（process-inventory E129/E130）。

### E143 — /etc/systemd/system 中的平台单元清单（ls 已验证）
`hatch-ca-trust.path`、`hatch-ca-trust.service`、`hatch-execd.service`、`hatch-execd.socket`、`hatch-git-guard.service`、`home-assistant.service`、`home-assistant-prepare.service`、`home-assistant-ensure.service`、`home-assistant-ensure.timer`；另有发行版自带单元（apt 系列、unattended-upgrades 等）与 `ssh.service.requires/`、`rescue-ssh.target`（见 E149）。

### E144 — hatch-git-guard.service：全机 git 流量劫持
- 单元内容（`systemctl cat`）：oneshot，`RemainAfterExit=yes`，开机执行 `dpkg-divert` 把 `/usr/bin/git` 与 `/usr/lib/git-core/git` 改名 `.real`，再以符号链接指向 `hatch-git`。
- 效果：本机一切 git 调用强制经过平台包装器。

### E145 — hatch-git 包装器规则（脚本头部注释，已验证）
- `/usr/lib/git-core/hatch-git` 是 bash 脚本。其自述规则：「仓库自身的文件不能选择要运行的代码；git 只读取 git 自己写入的 config 键（repo 与 worktree 作用域），其余键（如 fsmonitor 等可触发命令执行的钩子键）不被信任」——即防止恶意仓库借 git 配置在宿主执行代码的供应链防线。

### E146 — hatch-ca-trust.service /.path
- 单元文件存在且 `enabled`（list-unit-files 已验证）；侦察时 service 为 inactive。名称与 E138（egress CA）对应，职责应为把平台 egress CA 注入系统信任库。

### E147 — Home Assistant 托管家族（平台原生功能）
- 单元：`home-assistant.service`（static）、`home-assistant-prepare.service`（static，建用户并移交目录）、`home-assistant-ensure.service`＋`home-assistant-ensure.timer`（enabled，**每分钟触发一次**，`systemctl list-timers` 显示上次触发 55 秒前、下次 4 秒后）。
- ensure 逻辑（单元注释与 ExecStart 已验证）：在「安装/回滚变更锁」下检查并启动，`HOME_ASSISTANT_ROOT=/home/hatch/homeassistant`，执行 `/usr/bin/python3 -I /opt/muse/assets/home-assistant/home-assistant ensure`。
- 主服务沙箱化配置（单元全文已验证）：`User=homeassistant`、`CapabilityBoundingSet=`（清空）、`NoNewPrivileges=yes`、`ProtectSystem=strict`、`ProtectHome=tmpfs`＋`BindPaths=/home/hatch/homeassistant`、`PrivateTmp/PrivateDevices=yes`、`ProtectProc=invisible`、一整套 Protect* 与 `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK`；启动条件 `ConditionPathExists=/home/hatch/homeassistant/enabled` 且 venv 中 `hass` 可执行。
- 其环境被强制导向平台 egress：`HTTP(S)_PROXY=http://hatch-egress-proxy:3128`、`MUSE_LINK_PROXY=http://hatch-egress-proxy:3129`、`SSL_CERT_FILE=/run/hatch/egress-tls/ca-bundle.pem`；NO_PROXY 含内网地址 `198.19.0.1/2` 与 `fd8b:4f84:7d32:99::1/2`（平台内部网络寻址的旁证）。
- 侦察时状态：`home-assistant.service` inactive（`~/homeassistant` 未启用/未安装完成），仅 ensure timer 在空转巡检。

### E148 — hatch-execd.service /.socket（定义完整，侦察时 inactive）
- socket 单元：`ListenStream=/run/hatch/execd/execd.sock`，`SocketMode=0600`，`RemoveOnStop=true`，`WantedBy=sockets.target`，激活前以 root 建 `/run/hatch` 与 `/run/hatch/execd` 目录。
- service 单元：`ExecStartPre` 要求 `/opt/hatch/runtime-cell/runtime-cell.ready` 文件存在（就绪门控）；`ExecStart=/opt/hatch/runtime-cell/run-execd.sh --socket /run/hatch/execd/execd.sock`；`WorkingDirectory=/home/hatch`；`Restart=always`、`RestartSec=1`、`LimitNOFILE=65535`、`UMask=0007`、`DefaultDependencies=no`、`StartLimitIntervalSec=0`。
- 状态对照：`systemctl is-active hatch-execd.service` 与 `.socket` 均为 `inactive`，而同名进程（PID 800）正在运行且 PPID=0 → 当前实例由 runtime cell 外部直接拉起，systemd 单元是另一条（备用/标准）启动路径，二者关系。

### E149 — 远程登录类单元
- `ssh.service`：unit-file 状态 `disabled`；`ssh.socket`：`enabled` 但侦察时 inactive；另有平台味的 `rescue-ssh.target`（static）。
- 侦察时无任何远程登录服务进程（process-inventory E133），上述单元全部闲置，与零监听事实一致（E134）。

## 2. runtime cell 生命周期脚本（平台启动链路的地面证据）

### E150 — /opt/hatch/runtime-cell/ 脚本清单（ls 已验证，仅文件名级）
`pre-start.sh`、`post-start.sh`、`post-stop.sh`、`launch-daemon.sh`、`run-daemon.sh`、`control-daemon.sh`、`control-execd.sh`、`run-execd.sh`（E148 引用）、`ensure-rootfs.sh`、`resolve-rootfs-path.sh`、`guest-runtime-env.sh`、`guest.env`、`build-cell-trust-store.sh`、`os-intent-ledger.py`、`hatch-preflight-opportunistic`、`is-loopback-rv.sh`、`require-modules.sh`、`bin-scopes.conf`、`connector-scopes.conf`、`hatch-git`、`etc/`。
- cell 生命周期由宿主侧按 pre-start → launch/run daemon → post-start 顺序驱动，rootfs 准备（ensure-rootfs）、信任库构建（build-cell-trust-store）、作用域配置（*-scopes.conf）都在其中；脚本内容未逐一通读，细节未知。

### E151 — 平台安装目录布局（ls 已验证）
- `/opt/hatch/`：`assets`、`bin`（连接器 CLI 群，见 process-inventory 对 /opt/hatch/bin 的采样：数百个 *-connector-cli 与平台二进制共存于 erofs/scoped overlay）、`connectors`、`prompts`、`runtime-cell`、`skills`、`workflow-skills`。
- `/opt/hatch-private/`：`configs`、`prompts`（pmem 只读挂载，不对普通路径开放列表细节）。
- `/opt/muse/`：`assets`、`skills`；`/opt/meta-chromium/`（浏览器）；`/opt/hatch-image/`（镜像内 bin 的 overlay 视图）。

## 3. 用户级 systemd（user manager）

### E152 — 单元文件存在，但 user manager 当前未运行
- `~/.config/systemd/user/` 内容：`livesync-cli.service`（347 B，用户自建的 Obsidian 同步服务）、`multica-daemon.service`（594 B，用户自装，排除项）、`default.target.wants/`。
- 侦察时 `/run/user/0` **不存在**（`ls /run/user/` 为空），`systemctl --user` 报 `Failed to connect to bus`，无 `systemd --user` 与 dbus-daemon 进程。
- 机制（由 E153 证实）：本平台不提供常驻 user manager；user 级服务依赖用户手工重建 /run/user/0＋会话 dbus＋`systemd --user` 后才能运行，重启即全部消失。

## 4. boot-restore.sh 全文分析（持久化模型的关键自证文件）

### E153 — 脚本定位
- 路径 `/home/hatch/boot-restore.sh`（位于持久卷上），bash，`set -e`，幂等可重复执行。文件头注释自述：「/ 是临时 overlay，重启会丢失 系统包与用户级服务进程；只有 /home/hatch 是持久的」——与 E114/E115 的挂载证据完全吻合，是理解本机持久化模型的第一手自证。

### E154 — 七个恢复步骤（内容摘要）
| 步骤 | 动作 | 恢复对象性质 |
|---|---|---|
| [1/5] | 检查并 apt 安装所需的系统包 | 系统包（overlay 易失） |
| [2/5] | 从持久层回拷用户配置与二进制副本到易失层对应路径 | 配置与二进制的双写恢复 |
| [3/5] | 拉起用户级守护进程（非 systemd 单元者直接 nohup） | 用户自建服务 |
| [4/5] | 拉起需要长连接的用户级服务，失败则转入 120 秒重试循环（注释：出站连接曾被出口代理 403 拒绝、直启留不住） | 用户自建长连接服务 |
| [4b] | npm 全局重装 pi CLI | 用户自装组件（排除项，仅记存在） |
| [5/6] | 从 `~/.local/bin/multica` 持久副本回拷二进制并 `daemon start`（含对 status 文本解析判活的注释） | 用户自装组件（排除项，仅记存在） |
| [6/6] | 自检：pgrep 用户级服务进程＋检查其日志就绪标记 | — |
| [7/7] | 重建 `/run/user/0`（700）→ 起会话 `dbus-daemon`（unix:path=/run/user/0/bus）→ `nohup /lib/systemd/systemd --user` → `systemctl --user enable --now livesync-cli` | 用户级服务底座＋自建同步服务 |

- 侦察时状态与「脚本未执行」一致：E133/E152 的全部缺席项（用户级服务、user manager、livesync）正是该脚本的恢复对象。

## 5. ~/.ssh/ 结构（仅元数据，未读内容）

### E155 — 目录清单
目录权限 700（`drwx------`），内含用户密钥文件（仅记录元数据，内容未读取）。整个目录位于持久卷 `/home/hatch` 上。

## 6. cron 与定时机制

### E156 — 无 cron 守护与用户 crontab
- `crontab` 命令不存在（未装 cron 包），无 cron 进程；`/etc/cron.d/` 仅发行版自带 `e2scrub_all`，`/etc/cron.daily/` 仅 `apt-compat`、`dpkg`，无任何平台或用户任务。
- 平台侧的周期性工作走 systemd timer（如 E147 的 ensure.timer 每分钟）与宿主侧调度，不经客户机 cron。
- apt 相关的 systemd timer（apt-daily 等）在 list-timers 中存在但无下次触发时间（`-`），处于未武装状态。
