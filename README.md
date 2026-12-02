<p align="center"><img src="assets/sim-forge.svg" width="96" alt="模拟工坊图标"></p>

# sim-forge 模拟工坊

以工程为中心的编程与模拟环境：在代码编程、积木编程、节点编程和流程图编程之间协同编辑，连接硬件仿真、舞台创作和 AI 助手。

本仓库用于公开文档和发行管理，不包含 sim-forge 源码。安装包、便携压缩包及校验文件先保存于 **Draft Release**，经审核后手动发布。本次 dev.293.1 不附介绍视频；已发布的历史版本保持原样。第三方依赖的许可与归属见发行包内 `licenses.zip`。

[文档目录](docs/README.md) · [使用指南](packaging/USAGE.md) · [舞台与本地 AI](plugin-sources/stage/docs/AI.md) · [版本说明](CHANGELOG.md) · [平台与已知限制](SUPPORT.md) · [发布管理](RELEASING.md)

![模拟工坊首页](assets/home.png)

## 当前版本

通用程序包 **0.1.0-dev.293** 已发布；Linux deb的桌面快捷方式修订 **0.1.0-dev.293.1（2026-12-02）** 待审核，只有一个修订deb和两个校验附件。Windows安装器及双平台ZIP继续使用dev.293，应用二进制、插件和模型保持不变。

本次针对“应用菜单有入口、桌面没有图标”修订安装流程，新增普通用户快捷方式脚本、中文/自定义桌面支持、失败诊断及明确恢复命令。安装修订deb后，以普通用户运行 `sim-forge --repair-desktop-shortcut` 可恢复入口；用户自改文件保留。详见[修订说明](docs/releases/dev293.1.md)。

积木替换与双向拼接、节点/流程图拖动修复仍属于[dev.293](docs/releases/dev293.md)。Linux本修订已通过实际脚本文件与安装调用链的隔离测试、归档与权限检查，尚未在UOS V20E实机安装运行。草稿附件审核发布后才可公开下载。

## 可以做什么

- **四种编程方式**：代码、积木、节点和流程图共用工程；转换先预览，明确应用后生成独立副本，支持范围由插件声明。
- **硬件开发与仿真**：插件提供开发板外观、接口、示例、键位及运行语义；快速仿真、串口、设备备份和部署按目标能力启用。
- **舞台创作**：角色、事件、变量、函数、造型、声音、背景、画笔、克隆和游戏示例，支持 Scratch 3 工程的明确子集导入。
- **本地 AI 与工程助手**：离线文本生成、常见物体检测、OCR、语义向量、超分、语音合成和识别；工程助手支持配置自己的模型 API。
- **插件与扩展**：`plugins/<插件标识>/<主包>.zip`，同级 `extensions/` 管理扩展；可用目标和能力取决于安装的准确插件包。

![积木编程与硬件场景](assets/blocks.png)

## 开始使用

1. 从已发布的 Release 选择与系统对应的安装包或 ZIP；Linux dev.293.1 修订目前在草稿中审核，其他成品使用已发布 dev.293。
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

这是开发预览版本。四种编程方式不保证任意源码和任意语言无损互转；舞台也不等同于完整 Scratch/Mind+ 替代。平台验证范围以具体 Release 说明为准。
