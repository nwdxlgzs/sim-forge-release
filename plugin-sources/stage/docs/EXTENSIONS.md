# 舞台组件扩展（1.6）

组件以独立 Store ZIP 安装在应用 `plugins/<父插件ID>/extensions/`，在工程工具栏的“扩展组件”页导入并显式启用。导入不会启用，也不会保存源码。先保存当前修改，再“保存扩展配置并重新载入”。这个动作立即保存工程配置；目前配置本身没有撤销历史，可以重新选择原组件集合。普通源码和图形继续使用手动保存及20步历史。

容器为 `sim-forge-extension`，宿主ABI为 `simforge.extension/1`；声明协议 `simforge.components/1`，当前舞台ABI为 `simforge.stage.components/1`。组件包含独立身份、版本、命名空间、类型化操作/源码映射、QuickJS入口、Python声明和Agent文档。当前仅开放int/float/bool/string的纯计算表达式，最多8个组件、每包64项操作、每项8个输入。示例数值组件提供clamp/map/distance；代码需显式 `from mathkit import *`，四种编辑方式共用同一组锁定操作。

工程唯一权威是既有 `packageLocks`：主包在首项，后续为精确版本/摘要的组件锁；工作台的selected和接口extensionLocks只是投影。缺包、重复、命名空间或API冲突使目标不可用，保留源码并只读，恢复原包后可继续。运行固定捕获的组件ZIP字节、源码及场景，不在每帧重新选包。平台通用模块校验并组合声明；舞台ZIP自己负责编解码、显式导入规则和运行分派，宿主不识别mathkit身份。

每次计算在新的独立QuickJS或Lua上下文，WASM使用独立WAMR工作进程中执行，仅读自身包，不继承舞台全局或其他组件；没有持久状态、Date、Math.random、文件/网络/设备权限，受64MiB、1秒、32KiB输入/输出及父任务期限限制。扩展声明与参考自动进入当前工程语言服务和Agent上下文，不改变审批规则。尚未开放异步事件、联网/AI组件、带宿主导入的WASI组件或任意用户界面；后续需独立权限与预算契约。

## WASM纯计算后端

扩展runtime可指向包内.wasm；字节受完整包摘要校验，WAMR使用simforge.wasm-json/1的sf_alloc(i32)->i32、sf_call(i32,i32)->i64和sf_free(i32)内存接口。sf_call结果低32位为地址、高32位为UTF8 JSON长度。父包通过同一sfCallExtension传operation/arguments，后端对调用方透明。平台按扩展声明检查操作ID、准确输入名、int32/有限float/bool/UTF8文本及结果类型；无业务操作分支。

每次新reactor，无跨调用状态；无宿主/WASI导入、启动段或隐式构造器，64MiB线性内存/8MiB模块与32KiB组件输入输出。初始化、通信和执行共享父原1秒预算，不因切后端重置；超时终止该worker，平台工程保留。需要初始化的C++/Rust模块应在sf_call内显式且有界地执行，不能用未审核宿主能力。

内置“位运算工具（WASM）”在扩展组件勾选后提供bitkit_and/xor/test，C源码随includeSource设置进入src/。使用from bitkit import *；未启用或缺包不能借用其他工程配置。它是纯计算组件，不包含网络AI、异步事件或设备权限。开发编译见包内docs/REFERENCE.md，产品不启动Node/Python/编译器。

