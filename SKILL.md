---
name: workbuddy-checkin
description: 在 macOS 或 Windows 上配置、运行、排查或定时执行 WorkBuddy 桌面端每日自动签到领积分。
---

# WorkBuddy 每日签到

先区分正式领取、试运行、排障和定时配置。只做用户指定的操作，保留已有调度，避免多任务同时占用鼠标。确认客户端已登录、桌面可交互。从包根目录运行 `scripts/wb_checkin.py`，入口按系统转发参数，仅支持 macOS 和 Windows。

## macOS

- 需 Python 3、Pillow、可写的 `~/.workbuddy/scripts/`、辅助功能与屏幕录制权限。安装或设置 launchd 见 [README](README.md)。
- 正式领取用 `python3 scripts/wb_checkin.py`。仅检查用 `--dry-run`，需要保存阶段截图再加 `--debug`。**单用 `--debug` 会真实点击。** 试运行仍会激活应用、截屏、写日志并尝试临时移开与复原 Obsidian 便签，不验证完整菜单导航。
- 深色按钮必须通过左下位置检查，旧版卡片回退没有这项保护。若提示位置异常、进入套餐或支付页、界面不符，停止并报告，不按旧坐标补点或绕过检查。排障时读 [macOS 定位与验证](references/macos.md)。
- 以本次输出为准。识别「今日已领」可报已领。仅按钮消失是弱信号，即使退出码为 0 也报待核实。试运行不算领取，退出码 1 报失败。勿公开日志或截图。

## Windows

- 使用隔离解释器运行 `scripts\wb_checkin.py --json`。试运行加 `--dry-run`，会导航但不领取。部署、计划任务和退出码见 [Windows 使用说明](windows/README.md)。
- 兜底先查同一部署目录的 `logs/result-YYYY-MM-DD.json`，只有 `success` 或 `already_claimed` 算完成。未完成时错开其他任务，经该部署的 `scripts/run_checkin.py --json` 执行并落盘。锁屏跳过，解锁不保证补跑。
- 仅按有效区域、精确文案和 `fuel-expanded-claim` 识别。禁止点击认证入口 `fuel-action`。界面变化读 [控件地图](windows/workbuddy-desktop-checkin/references/ui-map.md)，用 `dump_uia.py` 诊断，不猜坐标。
