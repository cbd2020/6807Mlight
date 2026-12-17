# 6807Mlight · 状态灯桥接与七色固件

> 一句话：让 6807AI状态灯MLight（那个 USB 状态灯）识别 **DeepSeek Harness（DSH，命令行/Web 版）**、**Claude Code 终端版**、**Antigravity（2.0 / CLI / IDE）** 以及 **Codex 云端任务（`hostId=durable`）** 的运行状态——正在干活亮黄灯（呼吸），等你确认闪红灯，空闲绿灯。仓库里还带了这盏灯自己的 **七色固件** 源码。

## 仓库里有什么

| 文件/目录 | 作用 |
|---|---|
| `安装.command` | 双击安装（唯一需要做的事），v1.6.1 |
| `自检.command` | 双击体检，哪环坏了告诉你怎么修，v1.6.1 |
| `卸载.command` | 双击卸载，只删本包装的东西，不动状态灯本体 |
| `灯光实验台.command` | 直接对灯发串口命令当场看效果（测试固件用） |
| `原厂原始包/6807AI状态灯MLight-（macOS版）-1.2.1/` | **厂商原厂安装镜像**（dmg + 官方安装说明.txt），未做任何改动 |
| `原厂原始包/6807AI状态MLight-（macOS版）-1.2.1.zip` | 厂商原厂分发包原件（与左侧文件夹内容逐字节一致，仅作存档备份） |
| `桥接守护/dsh-bridge` | 会话骨架守护 v1.13 源码（安装器部署它，只替换 node 路径占位符） |
| `桥接守护/local.mlight.dsh-bridge.plist` | launchd 常驻配置模板（KeepAlive，崩溃自动拉起） |
| `固件源码/seven7.ino` | 状态灯七色固件源码（RP2040 Zero + 3×WS2812B） |
| `固件源码/七色固件v1.uf2` | 编译好的固件（拖入刷写） |
| `AGENTS.md` | 给电脑上 AI 助手看的技术手册 |
| `调试笔记.md` | 这套方案是怎么逆向调试出来的，全部经验 |
| `官方交接文档.md` | 状态灯厂商的官方资料 |
| `2026-10-31-200646-灯光桥接系统架构与性能.md` | 架构与性能分析 |

## 装机前提（缺一不可）

1. **macOS 13 以上**的 Mac。
2. 已安装 **6807AI状态灯MLight 1.2.1**（`/Applications/6807AI状态灯MLight.app`）——**没装也没关系**，安装器会自动挂载仓库 `原厂原始包/` 里的 dmg 弹出官方安装器，你点一次「开始安装」即可（厂商是 GUI 向导且有 Gatekeeper 校验，这一下必须人工点）。
3. 已安装 **node v24 以上**（终端里 `node -v` 能看到版本）。安装器会自动从 PATH 或 `~/.nvm` 里找。
4. 想被识别的工具本身装好：DSH（有 `~/.dsh/sessions` 目录）、Claude Code（有 `~/.claude` 目录）、Antigravity（有 `~/.gemini/antigravity*/brain` 目录）。没装也不影响安装，只是灯不亮对应状态。

## 谁依赖谁（30 秒看懂）

```
USB 灯硬件（RP2040 Zero + 3 颗彩灯；固件可选原厂版或本仓库七色版）
  ↑ 全机只有 MLight 会通过串口给灯发命令
6807AI状态灯MLight（厂商软件：判定状态、点灯、开 6807 网页）
  ↑ 只读「骨架镜像」，永不接触你的真实会话
灯光桥接守护（本仓库：把 DSH / Claude / Antigravity 的状态翻译成骨架镜像）
  ↑ 只读
DSH（~/.dsh/sessions）、Claude（~/.claude/projects）、Antigravity（~/.gemini/antigravity*/brain）
```

- 桥接**不替代** MLight，是「喂数据」的：MLight 本体（原厂原始包里的 dmg）必须先装好。
- 固件是**可选改造**：原厂固件只有红黄绿三色且完全够用；七色固件向下兼容原厂全部命令。
- 桥接守护对 DSH / Claude 的会话**永远只读**，这是设计红线。

## 安装步骤

1. 把整个仓库 `git clone` 下来（或整文件夹拷到目标电脑，U盘、AirDrop 都行）——**要完整**，`原厂原始包/` 和 `桥接守护/` 都在里面。如果文件夹是从网上/微信传的，先在终端跑一句去掉隔离属性（git clone 的不用）：`xattr -dr com.apple.quarantine 6807Mlight`
2. 把灯插上 USB。
3. 双击 `安装.command`。如果系统不让运行：右键点它 →「打开」→ 再点「打开」。
   - 没装 MLight：它会自动挂载原厂 dmg 并弹出官方安装窗口 → 在「系统设置 → 隐私与安全性」里点「仍要打开」→ 窗口里点「开始安装」→ 装完安装器自动继续。
   - 已装 MLight：直接装桥接，一步到位。
4. 过程中若弹出「终端 想要控制 系统事件」的授权窗，点**允许**（这是清理旧版登录项用的，点拒绝也能装）。
5. 等它跑完显示「安装完成」，过 1~2 分钟（状态灯刷新慢）后双击 `自检.command` 确认全绿。

## 原厂原始包 · 备查

| 文件 | md5（2026-11-23 校验） |
|---|---|
| `6807AI状态灯MLight-macOS-1.2.1.dmg` | `1c5d042811847b6f2da779ed48d03c11` |
| `安装说明.txt` | `09d71bebea454696a6022dafd572449a` |
| `6807AI状态MLight-（macOS版）-1.2.1.zip` | `1cf9917fff855e40da577eece71e8483` |

- zip 与解开的文件夹**逐字节一致**（里面的 dmg、txt md5 相同），zip 只是厂商原分发备份。
- ⚠️ zip 里的文件名是 GBK 编码，**macOS 自带解压会乱码**——要用请直接用文件夹里的文件。
- 仓库里的 `官方交接文档.md` 就是厂商《二次开发交接说明》原文（md5 一致）。

## 装完之后灯的规则（和状态灯原厂规则一致）

- 绿灯常亮：DSH / Claude / ChatGPT 至少一个「连接正常」且都没在干活。
- 黄灯呼吸：有回合（任务）正在运行。
- 红灯先闪后常亮：有工具在等你确认（提问/批准），红灯优先于黄灯。
- **DSH 的黄灯从「下一条新消息/新回合」开始亮**——状态灯原厂是增量设计，只统计它开始监视之后新开的回合，正在跑的老回合不补亮。

## 它在电脑上装了什么（心里有数）

1. `/Applications/灯光桥接.app`：一个不占资源的小守护程序（隐私版）。由 **launchd 代理 `local.mlight.dsh-bridge` 常驻**（崩溃/退出自动拉起，登录自启，日志在 `~/Library/Logs/灯光桥接/launchd.log`）。每 2 秒看一眼 `~/.dsh/sessions` 里有没有会话文件变动；有就在**内存里**解压解析，只把「无内容骨架事件」（回合开始/结束、提问/应答的标记）写进 `~/.mlight-dsh-mirror`。状态灯只读这些标记——**你的对话内容、文件路径、命令输出一个字都不会给它**；对 DSH 原文件永远只读。
2. Claude 同理：监看 `~/.claude/projects`（明文会话），在内存里解析后只把 user/assistant 的骨架标记（时间戳、权限模式、结束原因，内容全部是「.」）写进 `~/.mlight-claude-mirror/<项目>/<会话>/session.v1.jsonl`（v1.8 起改用这个命名，MLight 只认 `session.v*.jsonl`；14 天以上的过期骨架和空目录自动清理）。MLight 被环境变量指向该镜像，**再也不接触你的真实 Claude 会话**。实测：真实文件 99712 字节 → 骨架约 471 字节，内容指纹零泄漏。
3. Antigravity 同理（v1.5 / 守护 v1.9 新增）：监看 `~/.gemini/antigravity*/brain/*/.system_generated/logs/transcript.jsonl`（兼容 Antigravity 2.0 / CLI / IDE），在内存中按行增量解析回合与 `ask_question` 状态，仅向 `~/.mlight-dsh-mirror/_antigravity/live/session.v1.jsonl`（复用 MLight 的 `DeepSeekMonitor` 通道，需两层子目录）追加无内容骨架事件（`turn/start`、`turn/end`、`ask_user_question` 的 `tool/call` 与 `tool/result`）。支持多会话并发、全新会话首回合即亮黄灯、异常中断 10 分钟自动超时复位，且**不改动 Antigravity 本体与配置，零用户内容落盘**。
4. Codex 云端任务（v1.6 / 守护 v1.12 新增）：原厂 `ChatGPTMonitor` 只读本地 `~/.codex/sessions/rollout-*.jsonl`，不识别 `ChatGPT.app` 的云端容器任务（`hostId=durable`）。守护会按字节增量读取 `~/Library/Logs/com.openai.codex/**/codex-desktop-*.log`，自动过滤掉本地会话，只追踪云端会话的启动（`turn/addUserMessage`/`turn-start`）、中断（`turn/interrupt`）和桌面通知（`turn-complete`/权限提问），通过 MLight 官方 `POST /api/agent/state` 直接上报到页面已有的 **ChatGPT（`codex`）** 槽位（显示「Codex 云端任务正在运行/等待确认」，与 DeepSeek Harness 区分），结束后 1 秒自动无痕回退原厂本地 Codex 监控。建议在 Codex 设置中将 **Notifications → Turn completion** 设为 **Always**，确保窗口聚焦时也能即时回绿。
5. launchd 代理配置：`~/Library/LaunchAgents/local.mlight.dsh-bridge.plist`。
5. 状态灯的开机启动配置（`~/Library/LaunchAgents/local.mlight.6807.autostart.plist`）里写入 5 个环境变量，告诉它：DSH 和 Claude 算已连接、DSH 的会话去镜像目录读、Claude 也读镜像、网络采样读假数据、只关心安装时刻之后的会话。
6. 日志在 `~/Library/Logs/灯光桥接/`（`mirror.log` 出错才写，超过 1MB 自动清空；`launchd.log` 是 launchd 的输出）。

## 隐私与安全要点（2026-10-31 审查结论）

- **读网络流量统计的 nettop 已彻底禁用**：MLight 原厂每轮会跑一次 30 秒的 `nettop` 读本机各进程流量字节（既拖慢灯的响应，也读你的网络统计）。本工具包用它的官方覆盖变量 `MLIGHT_CLAUDE_NET_BYTES` 指向一个写死「0 0」的假数据文件，nettop 从此一次都不会运行，灯的响应也从 10-30 秒降到 2-4 秒。
- **假数据文件**（`~/.mlight-dsh-mirror/.claude-net-bytes`）由守护自愈维持，`自检.command` 会检查它。
- 对 MLight 的逆向审查结论：仅监听本机 127.0.0.1:6807，60 秒持续观测零外联；未签名（adhoc）；只读各智能体会话目录、写自己的日志/配置、访问状态灯串口。

## 状态灯七色固件（改造部分）

原厂固件只认 RED/YELLOW/GREEN 三色。`固件源码/seven7.ino` 是改造后的七色固件 v1：

- 硬件：Waveshare RP2040 Zero + 3×WS2812B 串联，GPIO28（经 330Ω）→ DIN，GRB 800kHz。
- 串口 115200 8N1，一行一命令（`\n` 结尾），大小写不敏感，不回包。
- 保留原厂全部命令：`RED/YELLOW/GREEN × ON/BREATH/BLINK/OFF`、`BRIGHTNESS_n`、上电默认绿色 30% 亮度。
- 新增：`CYAN/BLUE/PURPLE/WHITE × ON/BREATH/BLINK/OFF`，共七色。
- 刷写：按住板上 BOOT 键插 USB，出现 `RPI-RP2` 盘后把 `七色固件v1.uf2` 拖进去。
- 装回后可用 `灯光实验台.command` 当场试每种颜色和动态（比如 `CYAN_BREATH`、`RED_ON+YELLOW_BLINK`）。

## 常见问题

**问：升级/重装了状态灯 MLight 之后，DSH 和 Claude 又变「未运行」了？**
答：它的安装器会重写自己的启动配置，把 5 个环境变量冲掉。重跑一遍 `安装.command` 即可（幂等，随便重跑）。

**问：换/升级了 node 版本？**
答：守护里写死了 node 路径。重跑 `安装.command`（会写入新路径）。

**问：灯一直不黄？**
答：先跑 `自检.command`。链路上任何一环断了它都会指出来。注意 DSH 要新回合才亮——给它发条新消息试试。

**问：想彻底删掉？**
答：双击 `卸载.command`。状态灯 MLight 本体不受任何影响（ChatGPT/Codex 的识别是它原厂自带的）。

## 参考部署（Apple 芯片 Mac，2026-11-23 验证状态）

- macOS（Apple 芯片），node v24.22.0（nvm），DSH 0.2.1-rc.5（`dsh web` 常驻），Claude Code
- 守护 v1.8 由 launchd 代理 `local.mlight.dsh-bridge` 常驻运行中；DSH 回合运行中 → 黄灯呼吸，回合结束 → 绿灯；Claude / ChatGPT 连接正常。
- 状态灯硬件已刷七色固件 v1（`固件源码/`）。

## 版本历史

- **v1.6.1（2026-12-17）**：守护升级 v1.13，Antigravity 新增**非守护后台任务（background task）**状态追踪：耗时命令转入后台运行且模型结束当前回合等待唤醒期间，状态灯持续保持黄灯呼吸，直至收到任务完成/取消/重启通知后回绿（自动排除 `IsDaemon=true` 常驻服务与 `schedule` 定时器/Cron，并结合任务日志 `mtime` 做 60 分钟静默防卡灯兜底）。
- **v1.6（2026-12-16）**：守护升级 v1.12，新增 **Codex 云端任务（`hostId=durable`）** 监控：按字节增量解析 `~/Library/Logs/com.openai.codex/**/codex-desktop-*.log`，跨文件按时间排序后通过 MLight 官方 `POST /api/agent/state` 上报至页面已有的 **ChatGPT（`codex`）** 槽位（与 DeepSeek Harness 区分，空闲时 1 秒自动回退本地 Codex 监控）；同步更新 `安装.command` 与 `自检.command`。
- **v1.5.2（2026-12-03）**：守护升级 v1.11，Antigravity 多会话与子代理改为聚合单一虚拟状态机（`virtualTurn`），修复子会话/并发会话结束时原厂 MLight 单文件 `activeTurn` 被清空导致仍在运行的主会话误变绿灯的问题；同步更新 `自检.command` 活跃会话统计。
- **v1.5.1（2026-12-01）**：守护升级 v1.10，完善 Claude Code 三处灯态边界：修复工具返回后长思考期（如 `--effort max`）误回绿灯；支持 `--dangerously-skip-permissions` 下 `AskUserQuestion` / `ExitPlanMode` 正常亮红灯；过滤 `/clear` 等本地斜杠命令与 `isMeta` 记录并增加 `turn_duration` / `Esc` 中断兜底防止卡黄灯。
- **v1.5（2026-11-30）**：守护升级 v1.9，新增 **Antigravity（2.0 / CLI / IDE）** 实时骨架监控（复用 `~/.mlight-dsh-mirror/_antigravity/live/session.v1.jsonl` 两层目录通道，支持多并发、`ask_question` 红灯与新会话首回合即亮黄灯）；修复 macOS 27 Bash 3.2 下 `安装.command`/`自检.command` 的 `$VAR）` 未加花括号报错及 `自检.command` 第 82 行 Python 括号语法错误。
- **v1.4.1（2026-11-23）**：收编厂商原厂原始包（dmg + 官方安装说明 + zip 原件）；安装器没检测到 MLight 时自动挂载原厂镜像弹官方安装器，装完自动继续；MLight 缺开机配置时自动启动一次补生成。
- **v1.4（2026-11-23）**：安装器改用 launchd 代理常驻（替代登录项）；守护源码独立到 `桥接守护/`；收录七色固件源码。
- **v1.3（2026-10-31）**：隐私版发布（骨架镜像 + nettop 禁用 + Claude 侧镜像）。
- 守护 v1.8（2026-11-13）：Claude 镜像改 `<项目>/<会话>/session.v1.jsonl` 命名（修复灯从未识别到 Claude 的问题），自动清理旧命名镜像与过期骨架。
