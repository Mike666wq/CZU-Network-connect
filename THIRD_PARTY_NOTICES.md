# 许可范围与第三方声明

根目录的 [MIT 许可证](LICENSE) 仅适用于 bbben 有权授权的项目自有源码、原创文档及脚本，包括符合这一条件的桌面 Python 源码、测试、工具、构建脚本与文档。适用范围以本文件列出的排除项为准。

## 当前排除项

| 路径或内容 | 授权状态 |
| --- | --- |
| `assets/app-icon.png`、`assets/app-icon.ico`、`assets/app-icon.icns` | 桌面图标的素材来源与授权待核实。 |
| `android_flutter/` | 整个目录暂排除，包括 Flutter/Gradle 脚手架、`android/app/src/main/res/mipmap-*/ic_launcher.png` 中复用的桌面图标，以及 Android 源码和文档。集成分支中新增内容的贡献授权也待核实。 |
| `installer.iss`、`tools/mac_http_worker.spec` | 安装器脚本和打包规格文件的模板来源与复用条款待核实。 |
| `docs/resource-metrics.csv`、`docs/resource-metrics.json` | 生成的测量数据单独排除于本次源码、文档和脚本授权。 |
| 其他第三方或来源未核实的代码、素材、模板和贡献，以及生成的安装器、应用包和 APK | 按各自适用条款处理。来源或贡献授权未核实的部分不授予本次 MIT 许可。 |

## 第三方依赖与分发

桌面依赖和工具见 `requirements*.txt`、`pyproject.toml` 及桌面发布工作流，包括 Python、Qt/PySide6、psutil、tzdata、PyInstaller 和 Inno Setup。Android 测试版使用 Flutter、插件和 Android 构建工具，集成分支还使用 Chaquopy、Python、OkHttp 和 tzdata。各组件适用其原许可证，原版权和许可声明继续有效。分发时以实际打包的组件和版本为准，随包保留适用的声明并满足相应分发条件。

本文件说明当前源码的授权范围。历史标签、已发布的源码 ZIP 和二进制附件的许可与合规状态应分别核对。
