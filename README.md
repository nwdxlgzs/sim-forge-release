<p align="center"><img src="assets/sim-forge.svg" width="96" alt="模拟工坊图标"></p>

# sim-forge 模拟工坊

以工程为中心的编程与模拟环境：在代码编程、积木编程、节点编程和流程图编程之间协同编辑，连接硬件仿真、舞台创作和 AI 助手。

本仓库用于公开文档和发行管理，不包含 sim-forge 源码。安装包、便携压缩包及校验文件先保存于 **Draft Release**，经审核后手动发布。本次 1.0.0 不附介绍视频；已发布的历史版本保持原样。第三方依赖的许可与归属见发行包内 `licenses.zip`。

[文档目录](docs/README.md) · [使用指南](packaging/USAGE.md) · [舞台与本地 AI](plugin-sources/stage/docs/AI.md) · [版本说明](CHANGELOG.md) · [平台与已知限制](SUPPORT.md) · [发布管理](RELEASING.md)

![模拟工坊首页](assets/home.png)

## 当前版本

**1.0.0 正式版 · 2026-12-04，Release 草稿待审核**。Windows x64 安装程序和 ZIP、Linux x64 deb 和 ZIP 四份成品已完成准备，默认携带 CPU AI 运行库。正式版版本号已生效，GitHub Release 保持 Draft，审核发布后才可公开下载。

本版汇总课堂临时 AI 配置、工程包与素材自包含、纯流程图/思维导图、工程媒体 TAB、弹窗布局及 Native 内嵌顶栏等更新。窗口图标按笔画中心对齐，最大化后使用独立还原图标；设置等弹窗打开时窗口三键同步遮罩，关闭后恢复。运行期间部署会提示先终止运行，并提供终止入口。

Windows 定向 CEF、ZIP 搬迁和实际安装/卸载检查通过；Linux 交叉编译、ELF/glibc 2.28 和 ZIP/deb 内容核验通过，尚未在 UOS V20E 实机安装运行。详情见[1.0.0 说明](docs/releases/1.0.0.md)、[SHA-256](docs/releases/1.0.0-SHA256SUMS.txt)和[附件清单](docs/releases/1.0.0-assets.json)。历史已发布 Release 保持原样。

## 可以做什么

- **四种编程方式**：代码、积木、节点和流程图共用工程；转换先预览，明确应用后生成独立副本，支持范围由插件声明。
- **硬件开发与仿真**：插件提供开发板外观、接口、示例、键位及运行语义；快速仿真、串口、设备备份和部署按目标能力启用。
- **舞台创作**：角色、事件、变量、函数、造型、声音、背景、画笔、克隆和游戏示例，支持 Scratch 3 工程的明确子集导入。
- **本地 AI 与工程助手**：离线文本生成、常见物体检测、OCR、语义向量、超分、语音合成和识别；工程助手支持配置自己的模型 API。
- **插件与扩展**：`plugins/<插件标识>/<主包>.zip`，同级 `extensions/` 管理扩展；可用目标和能力取决于安装的准确插件包。

![积木编程与硬件场景](assets/blocks.png)

## 开始使用

1. 从已发布的 Release 选择与系统对应的安装包或 ZIP；1.0.0 当前保存在草稿中，供仓库管理者审核。
2. 安装，或将 ZIP 完整解压至可写目录。Linux ZIP 的启动方式见使用指南。
3. 新建工程，选择插件目标、模板及父目录；以后打开 `simforge.project.json` 恢复工程。
4. 编辑后按 **Ctrl+S** 手动保存；**F5** 运行，**Shift+F5** 停止。运行使用开始时冻结的快照。
5. 根据目标切换代码、积木、节点或流程图，使用仿真输入、舞台交互或设备入口验收程序。

默认手动保存，保留最近 20 步文件撤销与 20 次运行记录。默认仿真上限为 3600 虚拟秒，0 表示不限时。产品运行不要求安装 Node.js 或宿主 Python。

![舞台创作](assets/stage.png)

## 文档目录

| 内容 | 入口 |
| --- | --- |
| 工程、编辑器、运行、设置与排错 | [完整使用指南](packaging/USAGE.md) |
| 舞台编程与游戏创作 | [舞台指南](plugin-sources/stage/docs/README.md) |
| 离线 AI 与输入输出 | [AI 操作与模型](plugin-sources/stage/docs/AI.md) |
| 通用插件与扩展协议 | [插件文档](modules/plugins/README.md) |
| 硬件插件边界 | [硬件插件协议](hardware/PLUGIN-ABI.md) |
| 中间表示与转换 | [IR 文档](modules/program/IR.md) |
| 插件语言服务 | [语言服务协议](packaging/PLUGIN-LANGUAGES.md) |
| 启动性能与中性交付 | [性能及隐私说明](packaging/PERFORMANCE-AND-PRIVACY.md) |

当前准备的版本为 1.0.0 正式版，Release 待审核发布。四种编程方式不保证任意源码和任意语言无损互转；舞台也不等同于完整 Scratch/Mind+ 替代。平台验证范围以具体 Release 说明为准。
