# 项目交接说明（HANDOFF）

> 给接手这个项目的 agent 看。读完这份文档，你应该能独立继续开发。
> 最后更新：2026-12-03

---

## 1. 这是什么项目

一套 **Windows 批处理脚本**，用于 Android 设备的显示问题排查与日志采集。
配合 `adb` 使用，产物是本地 `LOGS_<时间戳>/` 目录下的日志快照。

**不是软件产品，是调试工具箱**。没有构建、没有依赖管理、没有测试框架。

仓库：`https://github.com/0aibin0/bat-executable-script.git`
本地路径：`D:\Desktop\debug_temp\bat_scripts\`

---

## 2. 当前状态

| 项 | 状态 |
|---|---|
| 脚本数量 | 8 个主脚本 + 2 个 backup |
| 已完成优化 | `disp_continuous_monitor.bat`（两轮）、`current_display.bat`（三轮） |
| 未优化 | `qcom_collect_logs.bat`、`PM_GPIO_CTRL-mimo.bat` 等其余 6 个 |
| 真机验证 | `disp` 和 `current_display` 都跑过真机；其余未验证 |
| 最近提交 | 见 `git log` |

---

## 3. 目录结构

```
bat_scripts/
├── HANDOFF.md                    本文件
├── README.md                     项目简介与用法
│
├── disp_continuous_monitor.bat   主力：复现问题时的长时抓取（GBK + 中文）
├── current_display.bat           快速：当前显示栈一次快照（纯 ASCII）
├── qcom_collect_logs.bat         高通平台多路并行采集（纯 ASCII，未优化）
├── PM_GPIO_CTRL-mimo.bat         PMIC GPIO 调试（GBK + 中文，766 行）
├── push_apk.bat                 推送 APK 到 /vendor/overlay
├── push_msm_drm_ko.bat          推送 msm_drm.ko 到 /vendor_dlkm/lib/modules
├── auto_shot.bat                相机连拍
├── power-key.bat                电源键压测
│
├── backup/                      早期精简版（monitor / capture_disp_log），仅供参照
├── docs/                        所有分析文档
│   ├── BAT_SCRIPTS_ANALYSIS.md          全仓静态审计（9 脚本、70+ 问题）
│   ├── disp_continuous_monitor_OPTIMIZATION.md
│   ├── current_display_OPTIMIZATION.md
│   ├── qcom_collect_logs_ANALYSIS.md
│   └── audit/                           审计原始素材
└── tools/                       排查用的窗口探针
    ├── WinEnum.cs                       Win32 窗口枚举（C#）
    └── catch_dialog.ps1                 抓对话框归属
```

---

## 4. 两个已优化的脚本：改了什么

### `disp_continuous_monitor.bat`

**定位**：复现一个显示问题时，长时间抓取现场。

流程：
```
复现前基线快照 → 并行实时抓取(logcat+dmesg) → 复现后快照 → 截图 → bugreport
```

关键设计：
- 采集窗口按 **PID** 精确回收（`Start-Process -PassThru` 拿 PID + `taskkill /PID /T /F`）
- 主窗口按 **S** 停止，或到 `MAX_MIN` 分钟 / `MAX_MB` 体积自动停
- 设备端 `pkill` 兜底（本机收尸失败时设备端也会退出）
- 每步 adb 判退出码 + 测产物字节数，失败项写进 `session_summary.txt`

**可调参数**（环境变量覆盖）：
`MAX_MIN` / `MAX_MB` / `POLL_SEC` / `LOGCAT_BUF` / `CLEAR_LOGCAT` /
`HARD_LIMIT_SEC` / `ADB_SERIAL` / `SKIP_BUGREPORT` / `KEEP_RUNS` / `DCMON_NO_EXIT`

### `current_display.bat`

**定位**：快速点查当前状态，几秒出结果。

流程（双击会先问要不要 bugreport）：
```
等设备 → root → 建目录 → 12 项快照 → 截图 → [可选] bugreport
```

关键设计：
- 双击后交互询问 `Also capture bugreport? [Y/N]`，默认 10 秒后按 N
- 脚本化调用：预先 `set ENABLE_BUGREPORT=0/1` 可跳过询问
- 截图三层校验：`screencap` 退出码 → 文件存在 → **PNG 签名**（不能只看大小，小屏合法 PNG 可能只有 2KB）

---

## 5. 必须知道的约定（踩过的坑，别再踩）

### 5.1 编码与换行

| 文件类型 | 编码 | 换行 | BOM |
|---|---|---|---|
| `.bat` | **GBK**（含中文时）或**纯 ASCII** | **CRLF** | 无 |
| `.ps1` | 纯 ASCII | CRLF | 无 |
| `.md` | UTF-8 | 不限 | 无 |

- **`.bat` 必须 CRLF**。写成 LF 会导致 cmd 整段解析错乱（表现为 `mmss"') do set "STAMP'` 这类半截命令）
- **不要用 UTF-8 + `chcp 65001` 写含中文的 .bat**。cmd 读取时会在字节层面错位，块内中文会让解析器把 `)` 当成块结束，报 `else was unexpected at this time`

### 5.2 批处理语法坑（都实测过）

| 写法 | 现象 | 正确做法 |
|---|---|---|
| 块内 `echo a & echo b` | `& was unexpected at this time.` | 拆成多行 |
| 块内 `set "X=1" :: 注释` | `'X' is not recognized` | 注释单独占行 |
| 块内注释或 echo 含裸 `(` `)` | `else was unexpected at this time.` | 用 `^(` `^)` 转义 |
| 块内裸 `\|` | 管道提前截断块 | 先落文件再 `findstr` |
| `adb shell x 2^>nul`（直接命令） | 设备端收到字面量 `2>nul`，报 `can't create nul` | 直接命令写 `2>nul`；只有 `for /f` 内才需要 `^>` |
| `call :label "带(括号)的参数"` | 命令被拆成两半 | 参数不要有括号 |
| 变量在 `set` 之后同一批次内用 `%VAR%` | 取到旧值 | 用 `!VAR!`（需 `setlocal EnableDelayedExpansion`） |
| 变量定义在使用之后 | 展开为空，命令变成半截 | 定义必须放在使用之前 |

最后一条是 `disp_continuous_monitor.bat` 的真实 bug：`!ADB!` 定义在 `devices -l` 之后，导致那行执行的是 `devices -l`（无效命令）。

### 5.3 环境相关

- **`choice` 在无控制台（stdin 重定向）时返回 255**，不是 1/2。判断时要单独识别 255，否则 `if errorlevel 1` 会误判成"用户按了 Y"
- **`timeout` 可能被 Git-Bash 的 GNU timeout 抢占**（`invalid time interval '/t'`）。延时用 `ping -n N+1 127.0.0.1 >nul`
- **`find` 同样会被 GNU find 抢占**，文本判断用 `findstr`
- **不要用 `taskkill /F /IM adb.exe`**——会杀光全机器所有 adb，包括使用者自己终端里跑的。验证残留用 `tasklist /v` 查询
- **这台机器是 Dell/Windows 10，D 盘工作区需要 `danger-full-access`**

### 5.4 截图为什么绕 `/sdcard`

```bat
adb shell screencap -p /sdcard/_cdsnap_shot.png   :: 先写设备端
adb pull /sdcard/_cdsnap_shot.png screenshot.png  :: 再拉回本机
adb shell rm -f /sdcard/_cdsnap_shot.png
```

`screencap` 是**设备端**命令，`-p` 后面是设备路径。直接写 `./screenshot.png` 会在设备的当前目录（可能是只读的 `/`）创建失败。

---

## 6. 已知未解决的问题

### 6.1 双击弹「開啟檔案 - 安全性警告」

现象：双击 `.bat` 弹出未签名文件确认框，点「執行」后功能正常。

已确认（有实证）：
- 弹窗由 **`explorer.exe`** 弹出，窗口类 `#32770`，所有者是文件夹窗口 `CabinetWClass`
- 文件**没有** Zone.Identifier（用 Win32 `FindFirstStreamW` 直接验证）
- **与编码无关**：纯三行 `@echo off` + `pause` 的脚本同样弹窗
- 与 `%TEMP%` 写入、McAfee、SmartScreen 策略均无关

**推测与中文路径有关**：改到纯英文路径后，弹窗会带「開啟這個檔案前一定要先詢問」复选框（不同的系统代码路径）。中文路径下退化为无复选框的简版确认框。

**新 agent 若要继续查**：用 `tools/` 下的 `WinEnum.cs` + `catch_dialog.ps1`，在弹窗出现时抓归属。注意 PowerShell 脚本走中文路径会因编码失败，要用环境变量传路径。

### 6.2 `qcom_collect_logs.bat` 往 `%TEMP%` 写临时脚本

企业在 McAfee「阻止 Temp 执行」模式下会拦截。`disp` 已改为写输出目录，`qcom` 尚未处理。

### 6.3 其余 6 个脚本未优化

`PM_GPIO_CTRL-mimo.bat`（766 行）、`push_apk.bat`、`push_msm_drm_ko.bat`、`auto_shot.bat`、`power-key.bat`、`qcom_collect_logs.bat`。

它们的缺陷已在 `docs/BAT_SCRIPTS_ANALYSIS.md` 里逐条列出（含严重度、行号、修复建议），按那份文档走即可。

---

## 7. 怎么验证改完的脚本

```bat
:: 1. 先备份
copy xxx.bat xxx.bat.bak_%date:~0,4%%date:~4,2%%date:~6,2%

:: 2. 静态检查（编码 / CRLF / 括号平衡）
::    用 python 读二进制确认：CRLF 计数 == 行数，loneLF == 0

:: 3. 真机跑（需要设备已连接且 adb root 可用）
set DCMON_NO_EXIT=1 & set SKIP_BUGREPORT=1 & set MAX_MIN=1
call disp_continuous_monitor.bat
```

**验证要点**：
- 退出码是否为 0
- 产物字节数是否合理（0 字节或几十字节的文件说明命令失败）
- `session_summary.txt` 里的失败项
- 设备端 `adb shell ps -A | grep -E 'logcat|dmesg'` 是否有残留

**注意**：`disp_continuous_monitor.bat` 用 `DCMON_NO_EXIT=1` 才能在脚本里调用（否则结尾 `pause` 会挂住）。

---

## 8. Git 与推送

**仓库**：`git@github.com:0aibin0/bat-executable-script.git`

**重要**：这台机器直连 GitHub 的 22/443 端口被封，SSH 走 `~/.ssh/config` 里配置的代理：

```
Host github.com
    HostName ssh.github.com
    Port 443
    ProxyCommand "D:/00_project/99_AIBIN/python/bsp_tools/bsp_tools/.venv/Scripts/python.exe" ".../ssh_proxy.py" %h %p
```

**推送必须在 cmd / PowerShell 环境执行**。在 bash（niubash）环境下 `ssh.exe` 会崩溃（退出码 `0xC0000409`，还会在项目目录里留下 `sh.exe.stackdump`）。

**可靠的做法**：用 DSH 的 `terminal_open` 开一个 shell 终端，在里面执行 git：

```powershell
git add -A
git commit -m "..."
git push origin main
```

`ops_bash` 工具走的是 niubash，遇到 `EXECUTOR_UNAVAILABLE: Niubash prepared runtime repair failed` 就没法用，改用终端即可。

**代理偶尔抽风**：`kex_exchange_identification: Connection closed by remote host` 是代理瞬断，直接重试一次通常就成功。

**`.gitignore` 已排除**：`LOGS_*/`、`*.bak_*`、`*.exe`、`*.dll`、`*.stackdump`、脚本运行时产物（`id.txt` / `devices.txt` / `root.txt` / `pull.txt` 等）。

---

## 9. 用户偏好（重要）

- **每次分析完 diff / 日志 / 代码，都要在工作区生成 md 格式的分析文档**（不要 docx、不要只在对话里口头总结）。同一个问题只在一份文档里更新，不同问题用不同文档
- **JIRA/WIKI 评论格式克制**：只写结论 + 单个主证据日志块，不要多级标题/表格/多条分点
- **分析过程的辅助脚本、临时文件**要收进专用目录（如 `_analysis_artifacts/`），根目录只留最终产物
- 用户是 `Xuebin`（JIRA: `ext-fih-xuebin.yin`），注意与其他姓名相近的同事区分

---

## 9.5 工作区是干净的

根目录只保留项目文件（8 个脚本 + 文档 + `.gitignore`）。
之前误放在这里的 `repair_unitrans.exe`（33MB，与本项目无关）已移到上级目录。

---

## 10. 下一步建议（按优先级）

1. **`qcom_collect_logs.bat` 的 `%TEMP%` 问题** —— 企业环境下可能直接被拦，影响可用性
2. **`PM_GPIO_CTRL-mimo.bat`** —— 766 行，`docs/BAT_SCRIPTS_ANALYSIS.md` 里列了 H-07/H-08/H-09/M-02/M-08/M-09 等多条缺陷，风险较高
3. **双击弹窗问题** —— 若用户在意体验，可继续查（有 `tools/` 的探针可用）
4. **其余脚本的退出码校验** —— 这批脚本的通病是"失败也报成功"
