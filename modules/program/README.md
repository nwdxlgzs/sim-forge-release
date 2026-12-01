# 公共图形程序基础子集

当前说明核对于2026-12-01。产品实现采用TypeScript/Blockly/Rete和C++20；代码编程、积木编程、节点编程、流程图编程通过插件声明的语义及有限转换协作。平台校验程序身份、结构、类型、引用与快照边界；语言或板卡特有的解析、生成和执行规则由准确锁定的插件提供。运行可使用MicroPython、QuickJS-NG、Lua或WAMR，具体支持由目标声明决定。当前用户入口见[使用指南](../../packaging/USAGE.md)，编解码契约见[CODECS.md](CODECS.md)、[WASM-PROVIDERS.md](../plugins/WASM-PROVIDERS.md)。

产品中的“蓝图编程”现统一称“节点编程”；内部 `blueprint` 标识和旧布局字段保持兼容。通用IR的独立标量/结构化流程校验与具名旧格式适配见[IR.md](IR.md)。包内Encoder/Decoder已提供各自声明子集的源码/图形转换、编辑器预览、导出与运行；支持的语法、引擎和往返边界以插件契约及对应验收为准，不将所有插件视为同一语言实现。

以下兼容格式与版本段落保留各阶段的实现记录，不作为当前全部插件的能力清单。目标定义可声明 `compactPrelude`：兼容生成器仅保留实际使用的可信辅助函数和传递依赖，并修正节点源码行号。源码模块和用户函数保持原样。严格AST导入逐个校验辅助函数及其依赖，缺失或修改实现时拒绝回转。掌控板2.2目标使用该声明降低实板内存占用，旧目标的生成方式保持兼容；这些接口不代表任意Python/Lua/C/C++互转。

`programs/*.program.json` 存储 `sf.program` v1。程序与节点使用小写 UUID；程序声明 graph authority、目标和准确注册表版本。有副作用操作按 `body` 数组执行；if/else、repeat、while 只允许结构化子序列，不接受任意控制流环路。第一版支持有符号32位整数、布尔、UTF-8文本、变量、算术/比较/逻辑、按钮/光线、RGB、OLED及串口。赋值类型固定；分支和可能零次执行的循环不能把新局部绑定泄漏到后续序列。运行时算术溢出报错，除零保留实际VM错误；RGB、坐标、等待和循环次数有显式范围。

布局、Blockly注释/折叠、未完成积木工作区在独立 `.layout.json`。不完整积木保留可编辑的完整序列化数据，前端与原生快照均拒绝运行；用户可修正或显式还原。未知图形版本、节点及扩展字段不经旧视图重写；源码编辑仍可独立使用。三种图形画布的缩放与平移由 Native 存在应用同级 `settings.json` 的 `graphViewports`，按工程、文件、程序、入口与视图隔离，不修改图形/布局文件，也不消耗文件撤销历史。实际验收范围见 PLAN 13.193。

工程事务自动登记新图形的 authority，网页不能改工程身份或revision。手写源码保持原入口；图形运行只在不可变快照中添加 `src/__sf_graph_main.py` 并选择该入口，已有同名文件时拒绝。生成器身份、注册表摘要和节点源码映射写入快照参数，原图形和场景字节随快照保留。预览读取相同快照源码；显式导出只创建新源码文件。

源码导入使用固定Tree-sitter0.25.10 C API与Python grammar0.25.0。AST白名单返回支持/未支持区域、损失、缺少的绑定、候选IR及源码映射；只有全部语法/类型/绑定可表达时才提供可应用候选。手写算术须证明在32位范围，准确生成器_sf_i/_sf_range辅助模板按AST核对；不插入未声明的溢出行为。RGB fill/write须紧邻，不跨越副作用。Unicode、转义、源码换行按明确规则解码；动态绑定、同名归一化、未知函数等拒绝。

导入预览绑定不可变源码/目标/布局和解析器身份，明确接受说明后，原生层核对当前revision和源码/目标字节，返回编辑缓冲patch。原手写源码保持不变。图形+布局应用共用一次内容undo/redo；新建文件本身沿用不撤销约定，撤销后为空图形。importOrigin保存原快照/源码SHA/UTF-8字节范围及损失，不伪称后续编辑仍等于原文。源码注释保留在源文件和快照，不自动搬到图形。

当前接掌控板2.0、掌控板3.0及K10各自board-main的MicroPython快速模式，函数/列表已交付，协作事件/共享状态的开发范围见EVENTS.md。Agent受限节点、连线及定义/签名批量操作见EDIT-PROPOSALS.md。三板图形按当前运行目标生成并经Native脚本部署；事件图形显式生成自包含板端调度器，默认快速仿真仍用本地C扩展。掌控板3.0已有三编辑途径实板验证，其他两板本轮仅软件证据，最新事件部署实测范围以PLAN与对应证据为准。可描述接口的源码模块已实现并通过专项，边界与使用见[SOURCE-MODULES.md](SOURCE-MODULES.md)；其他图形语义及完整M2仍按PLAN推进。产品不运行宿主Python。开发回归与实际CEF回归覆盖真实VM行为比较、AST导入/代码往返、未知数据、类型/溢出、视图往返、20步内容历史、未完成草稿和应用重启恢复。蓝图多选、剪贴、组移动/删除及引用边界见[编辑交互](EDITING.md)。

掌控板3.0的0.3.0包增加 `board.sound`、`music.pitch`、`music.play` 和 `music.stop`，积木/蓝图共享输入和Native生成，AST只接受可证明范围的音高/时长及字符串音符；旧支持包的声音图形在Native运行前明确拒绝。曲谱列表和后台播放API保留源码能力，不伪装为完整图形事件系统。


dev26编辑视图：新建空图形只有启动帽子，条件mutator的else-if链编码为原嵌套control.if。布局增加dataNodes/dataLinks/fallback，图形数据编辑会在同一内容事务中将表达式lower到公共IR；Native类型检查/生成仍为运行权威。引脚默认值在连接后隐藏，断开恢复原值；数据编辑和IR一起撤销/保存。普通执行断线存disconnectedInputs，游离段保留但不参与运行；临时断开的结构连线存flowCuts，修复前拒绝运行或生成。编辑与布局规则见[EDITING.md](EDITING.md)。任意控制流和手写回调转换仍待PLAN后续；函数与协作事件见FUNCTIONS.md和EVENTS.md。


Python兼容编码器在if、while入口和布尔短路右侧传播可证明的整数区间。只在条件保证的分支缩小范围，循环出口与可能溢出的分支仍保守检查；不插入截断、不移除原条件。守卫证明回归同时执行手写与生成源码，未经守卫的无限增长仍拒绝转换。

Portable IR v2的for-range可显式带numericType=int/float/dynamic，存在该字段时起点/终点/步长均为数值表达式，迭代符号为local且类型匹配或dynamic。省略仍按原整数三输入校验。平台校验形状/类型/身份，不决定范围闭开、舍入、捕获次序或数值类型选择；这些在插件精确semantic profile中定义。Lua checked8使用dynamic保留其起点/步长的运行时选择。


序列扩展使用sf.scalar.checked/3、sf.values.checked/3或sf.events.cooperative/3，并携带精确sequences语义；若有循环else，同时保留loopCompletion。sequence-index支持文本单码点，sequence-slice支持文本/基础列表，start/stop为显式null或int表达式、step为int表达式。序列和三边界按序求值一次，省略边界不等于-1，终点不含，步长0抛错，列表返回独立浅复制。旧profile拒绝这些结构。Python插件以目标structuralOperations声明slice/index角色和字段，不依赖固定操作ID；平台只校验契约。完整可用范围及固件差异见插件SLICING.md。
