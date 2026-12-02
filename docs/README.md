# 文档目录

核对日期：2026-12-02；当前待审核Linux deb修订 **0.1.0-dev.293.1**，其他应用包为已发布dev.293。本仓库只提供公开文档及发行管理，源代码、内部开发记录和设备私有备份不在此仓库。

| 内容 | 入口 |
| --- | --- |
| 产品与开始使用 | [首页](../README.md) |
| 工程、四种编程方式、运行、设置与排错 | [使用指南](../packaging/USAGE.md) |
| Linux ZIP/deb、沙箱与图形回退 | [安装与启动](../packaging/linux/TRIAL.md) |
| Linux桌面快捷方式修订 | [dev.293.1说明](releases/dev293.1.md) / [SHA-256](releases/dev293.1-SHA256SUMS.txt) |
| 当前变化、升级、附件和校验 | [dev.293发布说明](releases/dev293.md) / [SHA-256](releases/dev293-SHA256SUMS.txt) |
| 平台与已知限制 | [支持说明](../SUPPORT.md) / [机器可读矩阵](../packaging/support-matrix.json) |
| 舞台与本地AI | [舞台指南](../plugin-sources/stage/docs/README.md) / [AI指南](../plugin-sources/stage/docs/AI.md) |
| 掌控板3.0井字棋工坊 | [三模式与A/B操作](../examples/mpython3/tictactoe/README.md) |
| 插件发现与扩展 | [插件基础](../modules/plugins/README.md) / [目录协议](../modules/plugins/LAYOUT.md) |
| 插件运行与转换 | [WASM](../modules/plugins/WASM-PROVIDERS.md) / [运行模型](../modules/plugins/RUNTIME-MODELS.md) / [IR](../modules/program/IR.md) |
| 当前可视化编辑操作 | [积木、节点、流程图](visual-editing.md) |
| 图形编辑与剪贴 | [编辑交互](../modules/program/EDITING.md) / [剪贴板](../modules/plugins/VISUAL-CLIPBOARD.md) / [流程声明](../modules/plugins/FLOW-DECLARATIONS.md) |
| 板卡与语言接口 | [硬件ABI](../hardware/PLUGIN-ABI.md) / [插件语言](../packaging/PLUGIN-LANGUAGES.md) |
| 性能与发布隐私 | [说明](../packaging/PERFORMANCE-AND-PRIVACY.md) |
| 历史与发行管理 | [版本记录](../CHANGELOG.md) / [草稿约定](../RELEASING.md) |

板卡接口、默认键位和示例以安装的准确插件包为准。四种编程方式只转换插件支持的子集；Linux交叉编译不能替代实机验收。草稿附件只有仓库管理者能够审核，正式发布前不承诺公开下载可用。
