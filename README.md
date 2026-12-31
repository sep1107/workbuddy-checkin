# WorkBuddy 每日签到脚本（跨平台）

支持 macOS 和 Windows 桌面客户端。统一入口 `scripts/wb_checkin.py` 按操作系统选择实现。Windows 用户可直接看 [Windows 便携包](windows/README.md)。

## macOS 快速开始

1. 确认 WorkBuddy 已登录，桌面已解锁。使用安装了 Pillow 的 Python 3。若缺少依赖，在所用 Python 环境中运行 `python3 -m pip install Pillow`。
2. 按下表检查执行程序的权限。脚本会操作桌面，运行时避免其他任务抢占鼠标。
3. 在仓库根目录准备日志目录，按需要选择试运行或正式领取。

```bash
mkdir -p ~/.workbuddy/scripts
python3 scripts/wb_checkin.py --dry-run
```

试运行跳过鼠标点击，也跳过打开头像菜单和动态定位。它仍会启动或激活应用、截屏、写日志，并尝试移开和复原 Obsidian 置顶便签。若当前没有显示签到卡片，试运行可能找不到按钮。

正式领取时执行 `python3 scripts/wb_checkin.py`。日志写入 `~/.workbuddy/scripts/checkin.log`。出现「今日已领」可确认界面状态。仅「立即领取」消失时脚本也会返回 0，需另核实结果。试运行返回 0 不代表已领取。

> **排障时用 `python3 scripts/wb_checkin.py --dry-run --debug`。** 单用 `--debug` 会实际点击。截图可能含其他窗口的内容，请勿公开。遇到异常页面、套餐或支付提示时停止，不要按旧坐标重试。详见 [macOS 排障](references/macos.md)。

## 权限设置

### macOS

| 权限 | 路径 | 用途 |
|------|------|------|
| 辅助功能 | 系统设置 → 隐私与安全性 → 辅助功能 | CGEvent 模拟点击、临时移动置顶便签 |
| 屏幕录制 | 系统设置 → 隐私与安全性 → 屏幕录制 | screencapture 截取屏幕后裁剪窗口 |

将运行脚本的程序（Terminal / iTerm / WorkBuddy）添加到列表并开启。

### Windows

- 在已登录且未锁屏的交互会话中运行；确保 WorkBuddy 客户端已登录。

## 定时任务

### macOS（launchd）

以下是首次配置每日 09:00 的示例。已有任务请沿用原时间和启动方式，勿覆盖同名配置。请先将示例中的解释器和脚本替换为本机绝对路径，确保该解释器能导入 Pillow、日志目录存在并已授权。

```bash
mkdir -p ~/Library/LaunchAgents
(
set -C
cat > ~/Library/LaunchAgents/com.workbuddy.checkin.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.workbuddy.checkin</string>
    <key>ProgramArguments</key>
    <array>
        <string>/absolute/path/to/python3</string>
        <string>/absolute/path/to/workbuddy-checkin/scripts/wb_checkin.py</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>9</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
</dict>
</plist>
EOF
) && launchctl load ~/Library/LaunchAgents/com.workbuddy.checkin.plist
```

## Windows 新版（2026-09-16）

Windows 使用 `comtypes` 直连 UIAutomationCore，以 `fuel-expanded-claim` 控件 ID 和精确文案判断签到；不需要设置昵称，也不再修改系统屏幕阅读器标志。带 DPI 感知、最小化窗口恢复、菜单重试、锁屏跳过、应用拉起和结果日志。

### 安装与执行

在 Windows 上将仓库放入长期保留的目录，确保 WorkBuddy 已安装并登录。先安装可在命令行运行的 Python 3.9+，然后：

1. 双击 `windows/1_setup_env.cmd`，创建隔离环境并安装 `comtypes`、`pillow`。
2. 双击 `windows/3_run_checkin_now.cmd`，执行并核对结果。运行期间不要操作鼠标。
3. 双击 `windows/2_register_daily_task.cmd`，注册每天 09:00 的 `WorkBuddyDailyCheckin`；可传入 `08:30` 等时间。

在仓库根目录的 Windows cmd 中，也可使用统一入口：

```cmd
"%USERPROFILE%\.workbuddy\binaries\python\envs\default\Scripts\python.exe" scripts\wb_checkin.py --json
"%USERPROFILE%\.workbuddy\binaries\python\envs\default\Scripts\python.exe" scripts\wb_checkin.py --dry-run --json
```

`--dry` / `--dry-run` 会导航菜单、读取状态，但不点击领取；`--exe` 可指定 WorkBuddy.exe 路径。默认路径为 `C:\Program Files\WorkBuddy\WorkBuddy.exe`。

计划任务使用当前用户的交互会话，无需存密码；锁屏时跳过，解锁后需手动运行或由兜底任务重试。`StartWhenAvailable` 支持错过计划时间后补跑，但不保证解锁时自动重试。`IgnoreNew` 仅防止同一个计划任务重复启动，手动执行和 WorkBuddy 兜底应错开时间。

日志位于 `windows/workbuddy-desktop-checkin/logs/`：当日 `result-YYYY-MM-DD.json`、最近一次 `last_result.json` 和月度文本日志。只有 `success` / `already_claimed` 算完成；`dry_ok` 只表示试运行通过。退出码：0 成功/已签/试运行通过，2 需人工介入，3 异常，4 跳过。

便携部署、可选 Skill 安装、兜底提示词与诊断方法见 [Windows 使用说明](windows/README.md)。

## 文件结构

- `scripts/wb_checkin.py`：跨平台入口。
- `scripts/wb_checkin_macos.py`：macOS 实现。
- `scripts/wb_checkin_windows.py`：Windows 兼容入口，转交新版日志执行器。
- `windows/`：可独立复制的 Windows 便携包、五个 CMD 入口及使用说明。
- `windows/workbuddy-desktop-checkin/`：Windows Skill、六个 Python 模块和 UI 地图。
- `tests/test_windows.py`：无需 Windows 桌面的回归测试。

## macOS 签到识别（v3.9）

脚本通过 CoreGraphics 取得窗口位置，用 Pillow 分析截图，通过 CGEvent 点击。进入头像菜单后，以「升级套餐」为视觉参照，动态查找下方的「Buddy加油站」菜单行。定位失败仍有比例坐标回退。

- 深色候选按钮的中心以窗口左上角为原点，横向比例须 ≤ 0.28，纵向比例须 ≥ 0.84。越界立即中止，避免误点套餐协议按钮。
- 无深色候选时先查实心灰色「今日已领」，排除描边的认证按钮。两者都未识别时，旧版卡片还有独立的回退路径，不受上述按钮位置检查保护。
- 点击后重新截屏检查已领状态。程序不会仅凭全屏像素变化寻找确认弹窗。

### 两平台对比

| 项目 | macOS | Windows |
|------|-------|---------|
| UI 自动化 | 截屏分析 + CGEvent | comtypes UIAutomationCore |
| 按钮定位 | 颜色+形状+位置图像分析 | 控件 ID + 精确文案 + 区域过滤 |
| 鼠标点击 | ctypes → CoreGraphics CGEvent | ctypes.windll.user32 |
| 截图验证 | 截图复核按钮状态 | 读取控件属性变化 |
| 屏幕阅读器标志 | 不需要 | 不修改系统标志 |
| 依赖 | Pillow | comtypes、pillow |

## 版本历史

| 版本 | 日期 | 主要变更 |
|------|------|----------|
| v3.9 | 2026-12-12 | 临时移开遮挡卡片的 Obsidian 便签并尝试复原，调整深色按钮中心位置检查。 |
| v3.8 | 2026-10-09 | 动态定位菜单行，增加支付页误点防护，处理版本更新提示。 |
| v3.7 | 2026-09-16 | 适配当时的头像菜单布局，旧固定坐标已停用。整合 Windows 便携包、UIA、计划任务、日志与测绘工具，修正状态过滤、JSON、UTF-8、桌面句柄及 XML 转义。 |
| v3.6 | 2026-09-11 | 优先检测深色候选，增加已领按钮的实心度要求，区分按钮消失的弱信号。 |
| v3.5 | 2026-09-10 | 适配 WorkBuddy 5.5.x：签到入口改「侧边栏 → 头像 → Buddy加油站」；新增 `cg_click_nomove()` 解决 Electron 下拉菜单"光标离开锚点即关闭"；新增 `is_sidebar_open()` 判侧边栏状态 |
| v3.4 | 2026-09-02 | **关键修复**：主流程改「先验证再弹窗」。适配 v5.4.x「立即领取」直接领取无弹窗；修复 `ensure_running`/`activate_app` 全局差异触发 `find_bright_button` 假阳性导致点错位置、日志报成功但实际未签到的问题；弹窗分支点击后同样二次验证，未检出「今日已领」报 WARNING 并返回 False |
| v3.3 | 2026-09-01 | 头像坐标改右上角 `(0.91, 0.04)`（旧左下角会点中"新版本就绪"横幅）；移除"亮色按钮质心"随机点击回退，改为安全 abort；配合 `wb_checkin.sh` wrapper 隔离解释器依赖 |
| v3.2 | 2026-08-17 | 回退流程重构；`find_bright_button` 增加 `win_rect` 限制搜索范围，防止点到其他应用窗口 |
| v3.1 | 2026-08-17 | 去除 System Events/AppleScript 硬依赖，改用 `CGWindowListCopyWindowInfo` + `pgrep` + `open -a` |

## 积分规则

- 每日签到 +100 积分
- 连续第 7 天额外 +1000 积分

## License

MIT
