# CZU 校园网自动认证助手

**Mac M 系列 · Windows x64｜自动识别场景｜后台重连｜实时倒计时**

面向本校公共区域和宿舍网络的个人桌面工具。识别学校已有的 Dr.COM 认证门户，在需要认证时按页面实际协议提交账号密码；不是绕过认证，也不是通用的跨学校破解工具。

桌面正式版为 **v0.4.2**，由 GitHub Actions 原生构建，支持 Mac **M 系列（Apple Silicon）**和 Windows **x64**。Android **v0.5.0+2** 单独以预发布版提供，适用于运行 Android 8.0（API 26）或更新系统的 arm64 设备。

[桌面正式版下载](https://github.com/Mike666wq/CZU-Network-connect/releases/tag/v0.4.2) · [Android 预发布下载](https://github.com/Mike666wq/CZU-Network-connect/releases/tag/android-v0.5.0-beta.2) · [构建状态](https://github.com/Mike666wq/CZU-Network-connect/actions) · [资源占用报告](docs/RESOURCE_USAGE.md) · [发布指南](docs/RELEASING.md)

## 桌面版功能

- **场景自动识别**：先只读检查公共门户，无法识别时继续检查宿舍门户；不向两个入口试密码。
- **宿舍运营商**：校园网、中国移动、中国联通、中国电信，首次选择保存，以后自动使用。
- **共用或独立凭据**：账号密码可共用；入口、运营商及协议参数按场景分别保存和使用。
- **自动重连**：启动、网络变化、休眠唤醒及定时检查；已联网不重复提交登录。
- **午夜恢复**：北京时间 23:58–00:15 进入恢复窗口；前段每 60 秒检查，00:08 后每 30 秒检查，恢复后回到低频心跳。
- **过程可见**：采用“状态 / 设置 / 记录”三页结构；状态页展示五步流程、语义状态 Chip、当前场景、午夜恢复模式和真实调度倒计时，完整日志独立到记录页。
- **菜单栏／系统托盘**：关闭窗口后后台运行；可选登录系统后启动。
- **资源优化**：请求工作进程短生命周期，隐藏窗口暂停纯界面计时器；日志与展示记录有上限。

## 桌面版下载和使用

打开 [v0.4.2 Release](https://github.com/Mike666wq/CZU-Network-connect/releases/tag/v0.4.2)，选择符合设备的软件包。其他版本见 [Releases](https://github.com/Mike666wq/CZU-Network-connect/releases)。Release 草稿只有仓库管理员可见。

| 文件名 | 用途 |
|---|---|
| `campus-network-assistant-v版本-macos-arm64.zip` | **Mac M 系列版**，内含 `.app` |
| `campus-network-assistant-Setup-v版本.exe` | **Windows 安装程序（推荐）**，装到 Program Files，可选开机启动，自带卸载 |
| `campus-network-assistant-v版本-windows-x64.zip` | **Windows 便携版**，内含 `.exe` 和完整依赖目录 |
| `campus-network-assistant-v版本-source.zip` | 桌面源码选集，供开发参考。缺少 `installer.iss`、`assets/app-icon.png` 和 `android_flutter/` |
| `SHA256SUMS-all.txt` | 两端应用包、源码包及构建说明的校验值 |
| `build-info.json` / `macos-build-info.json` | 依赖版本与构建／冒烟验证信息 |

### Mac M 系列

完整解压后，将“校园网助手.app”放入 Applications 并打开。Mac 包使用本地 ad-hoc 签名，**没有 Apple Developer ID 签名／公证**；首次打开可能出现来源提示。请先核实仓库来源、校验值，再按系统的隐私与安全提示操作，不建议关闭全局系统安全保护。

### Windows

**推荐**：下载 `campus-network-assistant-Setup-v版本.exe` 安装程序，双击安装到 Program Files。安装时可勾选“登录 Windows 后自动启动”，卸载走控制面板标准流程；升级时安装程序会自动退出旧实例并覆盖文件，无需手动清理。安装程序内装的仍然是完整目录结构，运行性能与便携版一致。

**无管理员权限时**：将 ZIP **完整解压**到固定目录，再运行“校园网助手.exe”。必须保留 `_internal` 和 `http-worker` 目录，不能只复制 `.exe`。最终使用者无需安装 Python。

Windows 包**未使用 Authenticode 签名证书**，可能提示未知发布者。请确认来源并核对校验值，不关闭系统防护。升级前在旧程序中点击“退出”，再更换目录；启用开机启动后，不要随意移动应用目录。

### 首次配置

1. 打开顶部 **设置** 页，“认证场景”保持 **自动识别公共网 / 宿舍网**。
2. 输入账号密码。若两个场景一致，使用“两场景共用账号与密码”；密码框右侧可临时显示／隐藏内容。
3. 宿舍网首次使用时选择账号所属服务商，再点击 **保存修改**。运营商不能仅凭所在网络推断，需要首次明确选择。
4. 高级设置默认折叠；Portal 地址、场景后缀和表单联动只在需要排查或手动调整时展开。
5. 回到 **状态** 页即可查看当前场景、连接流程和下一次检查；关闭窗口后继续后台运行，点击“退出助手”才停止。

后台检查发现缺配置或账号错误时不会强制抢占当前页面；点击“完善配置”或“修改账号”后才会跳到对应设置项并高亮目标。Mac 可用 Command+1/2/3、Windows 可用 Ctrl+1/2/3 在状态、设置、记录三页间切换。

## Android 预发布版

从 [Android v0.5.0+2 预发布页](https://github.com/Mike666wq/CZU-Network-connect/releases/tag/android-v0.5.0-beta.2) 下载 `czuconnect-0.5.0+2-arm64-debug.apk` 和 `SHA256SUMS`。在支持该命令的电脑上，可在下载目录运行 `sha256sum --check SHA256SUMS` 核对 APK。此包使用调试密钥签名。若旧安装签名不同，升级可能需要先卸载旧版，卸载会清除本地设置。

预发布包来自 [`codex/android-core-integration`](https://github.com/Mike666wq/CZU-Network-connect/tree/codex/android-core-integration)，对应标签 `android-v0.5.0-beta.2`。它通过 Chaquopy 内嵌桌面共享的 Python 核心，使用 Android 前台服务进行后台检查。安装后连接校园 Wi-Fi，保存账号、场景及适用的宿舍运营商，再在应用内启动守护。CI 使用本地测试和模拟器，真机校园登录及后台行为仍需现场验证。

默认分支 `main` 的 `android_flutter/` 是 Flutter 界面与原生桥接脚手架。其连接按钮只返回收到请求的提示，守护按钮是占位实现。[预发布版 Android 指南](https://github.com/Mike666wq/CZU-Network-connect/blob/android-v0.5.0-beta.2/android_flutter/README.md) 提供 Flutter 3.24、JDK 17、Android SDK 34 的构建步骤，以及模拟器测试、手机权限和真机验收清单。

## 桌面版核心行为

| 状态 | 调度 |
|---|---|
| 稳定联网 | 每 600 秒（10 分钟）探测 |
| 通常时间断网 | 30 → 60 → 120 → 300 秒退避 |
| 北京时间 23:58–00:08 | 每 60 秒检查／重试 |
| 北京时间 00:08–00:15 | 每 30 秒检查／重试 |
| 23:58、00:00、00:08 | 恢复窗口边界强制检查 |
| 临时服务故障 | 按离线退避继续重试 |
| 未知失败连续三次 | 退避为 300 秒 |
| 明确账号、欠费、停用或配置问题 | 进入 5 分钟冷却。冷却结束后，下一次符合认证条件的检查会重试。阻塞态白天常规检查每 10 分钟一次，午夜窗口按恢复节奏检查 |

公共入口 `192.168.255.4`、宿舍入口 `172.19.0.1`。自动识别按“公共 → 宿舍”顺序，首个能确认的门户确定场景。两者都无法识别时显示未识别到校园网；这也可能由临时不可达造成，不能据此断言设备肯定不在校园。

只读查在线状态 → 明确未认证时验证配置和终端参数 → 提交认证 → 再次检查互联网。不将门户能打开、HTTP 请求成功或接口报告成功单独当作已经联网。配置缺失显示“需要检查配置”，不会误报成服务器拒绝。

倒计时直接读取真实调度期限，包括更早的午夜恢复边界，不会独立发起请求。后台使用单次 deadline 定时器直接睡到下一次检查；系统网络变化事件可提前触发，另以 60 秒接口签名轮询作为漏报兜底，不再每 5 秒轮询调度状态。

**机器必须开机、保持唤醒，应用运行且未暂停。** 它不会在睡眠／关机期间执行，不能替代连接 Wi-Fi、插入网线或修复学校服务故障。窗口隐藏只停界面刷新，后台调度继续运行。

## 桌面版安全和隐私

- 密码明文保存在本机用户目录 `校园网助手/config.json`，注意本机账户保护，不要上传或分享该文件。
- 门户使用学校现有的 **HTTP GET** 认证接口，不是加密凭据传输。公网探测使用 HTTPS 并校验预期响应。
- 探测和门户请求绕过系统 HTTP 代理，不修改代理、VPN、网卡或已有连接；VPN 路由仍可能影响实际访问。
- 请求有总时限：公网 4 秒、门户 10 秒。超时／暂停／切网后终止旧工作进程，不并发重试提交。
- 密码经私有 stdin 传给短生命周期工作程序，不出现在进程命令行、日志或公开构建数据中。
- `events.jsonl` 仅记录版本、北京时间、触发原因、场景、结果及是否尝试认证，约 1 MB 轮转；界面历史最近 160 条。不记录账号、密码、令牌、登录 URL 或服务端原文。
- 公共软件包与源码包不带本机配置、个人日志、缓存或真实门户采集文件。

## 验证情况与边界

- macOS 公共网和宿舍网均已有用户截图显示本轮认证成功且公网探测通过。
- 离线测试覆盖场景选择、服务商、配置重载、错误凭据、超时／取消、Qt 后台线程、倒计时、切网及跨午夜模拟恢复。
- 云端 Release 构建须先通过回归测试，再验证**打包后**程序的回环 HTTP、界面跟随和后台计时器；冒烟测试不读取个人配置、不访问校园门户，不代表现场网络和整夜使用已通过。
- Windows 本次版本及两端午夜真实恢复、托盘交互、开机启动仍应在设备上现场验证。
- 资源测量在 Mac M1、8 GB 环境进行；优化版本后台 footprint 约 74 MiB，RSS 是另一个口径。短时测试并非内存上限或长期零泄漏保证，不能用 Mac 数值代替 Windows 数值。完整数据见 [报告](docs/RESOURCE_USAGE.md)。
- 桌面版不支持验证码、短信登录、任意学校或运营商猜测。

## 桌面版开发和本地验证

源码开发支持 Python 3.10+；**Release 构建统一 Python 3.12**，直接依赖固定在 `requirements-release.txt`。Windows 依赖入口 `requirements-windows.txt` 引用同一文件。

```sh
python -m venv .venv
.venv/bin/python -m pip install -r requirements-release.txt
QT_QPA_PLATFORM=offscreen .venv/bin/python -m pytest -q
.venv/bin/python main.py
```

Windows PowerShell：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip --isolated install --index-url https://pypi.org/simple -r requirements-release.txt
$env:QT_QPA_PLATFORM = "offscreen"
.\.venv\Scripts\python.exe -m pytest -q
Remove-Item Env:QT_QPA_PLATFORM
.\.venv\Scripts\python.exe main.py
```

本机构建使用 Python 3.12，默认从官方 HTTPS PyPI 安装依赖。Mac M 系列运行 `./build.sh`。Windows x64 运行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1`。若要同时生成 Windows 安装器，请先安装 Inno Setup 并将 `ISCC.exe` 所在目录加入 PATH。缺少它时仍会生成便携 ZIP。受管理设备应遵循其执行策略。请使用 [v0.4.2 标签的完整仓库源码](https://github.com/Mike666wq/CZU-Network-connect/tree/v0.4.2) 构建该版本。

两个平台的请求程序均单独以标准输入输出可用的控制台模式打包，主界面始终是窗口应用。Windows 由 GUI 以 `CREATE_NO_WINDOW` 启动，不弹终端窗口；Mac 工作程序在 `.app` 内直接启动，不打开 Terminal。这样避免无控制台 GUI 的 stdin/stdout 环境差异。

## GitHub 自动构建和 Release

工作流：[`.github/workflows/release.yml`](.github/workflows/release.yml)。

- 推送 `main`、提交 PR 或手动触发：在 **macos-15 arm64** 和 **windows-2022 x64** 原生 runner 完成测试、打包、冒烟验证，提供 Actions Artifacts。
- 推送 `vX.Y.Z` 标签：标签必须匹配源码版本。两个平台均成功后由云端整理目录、验证原始校验值及打包测试，自动上传并公开发布 Release，包含两个应用包、源码包、构建信息和校验值。
- 上传完成前使用草稿保护不完整附件，全部成功后自动公开。不会自动覆盖已公开的 Release。
- 不在本机跨系统伪造 Windows 应用，也不提供 Intel Mac 构建。

手动一条命令也可触发完整云端构建和发布，不需要本地下载／上传：

```sh
gh workflow run release.yml --repo Mike666wq/CZU-Network-connect --ref main -f publish=true
```

该模式在两个平台验证后自动给本次测试的源码提交创建版本标签；已存在标签指向不同提交或 Release 已公开时停止，不改写历史。详细步骤见 [发布指南](docs/RELEASING.md)。

## 目录

```text
main.py                          轻量入口
http_worker.py                   Windows 工作程序入口
campus_assistant/gui.py          桌面窗口与后台任务桥接
campus_assistant/dashboard.py    状态、动画、流程和倒计时展示
campus_assistant/service.py      门户识别及公共／宿舍适配
campus_assistant/protocol.py     HTTP、JSONP和请求进程边界
campus_assistant/engine.py       认证状态机
campus_assistant/scheduler.py    心跳／午夜／唤醒调度
tests/                          离线回归测试
tools/                          打包、校验、资源测量工具
docs/                           性能报告和发布指南
```

## 许可

bbben 有权授权的项目自有源码、原创文档及脚本采用 [MIT 许可证](LICENSE)。图标、`android_flutter/` 等排除项，以及第三方组件的分发要求，见 [许可范围与第三方声明](THIRD_PARTY_NOTICES.md)。
