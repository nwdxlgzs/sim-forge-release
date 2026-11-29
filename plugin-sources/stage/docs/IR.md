当前1.82/checked25新增sequence-index/sequence-slice：type为文本或列表，起止以显式null保存省略，step总是整数表达式。先完成容器/起点/终点/步长各一次协作求值，再检查类型和边界；列表在界限求值期间保留原引用，拷贝发生在最后。旧独立IR档不静默改名，新程序及源码按当前配置重建。详[SLICING.md](SLICING.md)。

# 舞台的结构 IR 适配

当前1.73/checked24新增for-each indexSymbol与可选indexStart表达式。省略起点保存indexBase=0；显式起点保留表达式身份和求值顺序，默认0与显式0不合并。绑定属于入口作用域，结束保留，详ENUMERATION.md。

历史1.72/checked23保存循环可选otherwise序列；body在当前循环内，otherwise在外层循环深度校验。正常耗尽进入，break/return/stop/error跳过；不能丢弃分支或把内层else退出捕获到内层。详LOOP-COMPLETION.md。

历史1.67使用 `sf.stage.checked/20`：新增通用 condition 触发器的只读严格布尔 test。图形、源码和 IR 共享表达式身份，按实例边沿采样由插件实现。旧19独立 IR 不直接冒充新档；源码及原图形会经当前编解码器校验。详 CONDITIONS.md。

舞台包声明 `simforge.structured-ir/2`，从同一受摘要保护的 ZIP 读取 `program/semantics.json`。本包拥有 Python 编解码、图形适配和运行语义；平台只验证通用结构、作用域、类型契约、引用及预算，不识别舞台动作名。

`program.toIR` 将当前执行图形降低为 `sf.ir`（schemaVersion 2），包含作用域、显式符号绑定、共享声明、函数、消息、事件和结构化区域。语句和表达式有独立身份，不携带原图形的 op 字段或画布布局。调用使用有序实参数组，恢复时不允许把不同次序悄悄排成参数声明次序。`program.fromIR` 先经 Native 校验，再重新降低并全结构比较；未使用声明、改变的绑定身份、live 遍历和不能表达的结构整体拒绝，不部分写工程。

`workspace.toIR` 接受 1～32 个 `{key,name,program}` 单元，产生 `sf.ir-workspace/1`。各单元有独立模块，允许实例化相同模块；局部符号不能跨单元使用。同名广播由本包绑定为显式 channel，每个消息声明必须恰好绑定一次。平台允许其他插件定义自己的通道策略；本包逆适配再次核对按消息名分组、单元顺序和身份，不能改组后假装等价。克隆继承原角色的单元绑定，保持原有广播接收行为。`workspace.fromIR` 返回各单元程序；造型、素材、源码路径和场景不属于程序 IR，仍由原工程文件管理。

本配置与硬件的 `sf.ir/1` 不等价：舞台 foreach 遍历快照，循环变量保留在入口作用域；重复次数为负时执行零次；局部变量动态定型，使用前赋值在运行时检查；浮点有限且绝对值不超过 1e12；函数允许受额度限制的递归。不能按操作名相似就套用硬件的静态初始化或 live 遍历规则。

每个调用按声明的 arguments 顺序求值，并在各实参之后检查。数值二元运算先求左右再检查，逻辑与或短路；集合方法先检查接收器再取索引/查找值；列表构造先求全部元素再检查。广播、等待和事件继续使用本包协作调度。全局数值和领域动作目前保留为带契约的插件调用，未降低为跨语言资源操作。此 IR 不是完整类型证明、终止性证明或另一种语言的执行器。

源码编解码、图形运行和舞台启动均实际调用该校验；启动在所有单元通过后才执行用户语句。Native QuickJS 每请求仍为64MiB/1秒，IR验证最多64次；只有包声明的workspace目标在runtime.start时最多解析32份源码，其余请求保持8次上限。模块/工作区最多768KiB、32单元，CLI请求和响应仍受原1MiB限额。过大的工作区完整拒绝。

这是插件内部适配 CLI，不是授予 Agent 或网页任意执行源码/文件操作的新权限。所有 program/workspace 请求固定 targetRef 和 packageLocks；手动保存、20步文件历史、游离草稿和已有硬件 v1 格式保持原机制。Lua/C/C++ 与其他语义配置的 Encoder/Decoder、跨语言诊断和项目级交换格式仍待后续实现。

条件表达式独立降低为select/test/whenTrue/whenFalse/type，先严格布尔条件，再求选中分支；不能降为普通顺序参数调用。Native检查全部分支的结构与类型，但不会替插件执行或证明动态值正确。源/图形通过同一选择结构往返，详SELECTION.md。

图形生成源码会以checked_choice_int/float/bool/string/list/value包裹条件表达式，保存图形所选结果类型的严格检查。它只有一个参数，仍是原生条件表达式，未选分支不执行；重新导入识别该保留标记并恢复精确操作类型，不能用int()截断来冒充整数校验。标记只能包裹条件表达式，保留名称不能定义为用户函数。手写普通a if condition else b仍按两支推断。

语义档sf.stage.checked/14新增文本匹配signal触发器，用准确操作契约和filter描述背景事件。它与按键input/edge和广播message不同，不能伪造为按键或消息。往返保留事件身份、匹配值及执行序列；运行匹配、重启和捕获等待由舞台插件管理，平台不认识背景。

1.58使用sf.stage.checked/15：dynamicClone语义项声明一次求值的克隆来源、当前实例与原角色区别、无效动态来源无操作、列表复制隔离和既有容量约束。新plugin.scratch.clone-target是参数为string、结果void的有序opaque调用；不把动态来源写成静态ID属性。平台只校验结构/契约，不能把旧独立IR档直接改名使用。

1.60使用sf.stage.checked/16：comparisonSequence保存按序缓存、首个失败后短路及协作等待。compare-chain的operands/operators与包内items/separators逐项往返，保留每个表达式身份，不能把中间函数复制成多个比较调用。平台只提供结构与声明式编辑能力。

1.62使用sf.stage.checked/17：成员判断先求查找值，再求并检查容器，最后检查文本查找值；每侧一次，协作等待与异常保序。集合index/remove仍先检查接收器再求查找值；舞台标量相等严格区分布尔和数值，遍历仍为快照。not in脱糖为contains外层not，文本和列表均可往返；不把旧独立IR档静默改名。

1.64使用sf.stage.checked/18：新增包内scalar按键选择报告器和任意键输入帽。表达式按声明顺序协作求值一次；旧key_down保持精确物理码。任意键只对已声明的新按下触发，重复/松开不触发，焦点suspend清状态；完整子集见KEYBOARD.md。18是独立的新语义档，不接收17作为等价输入。

1.65使用sf.stage.checked/19：新增property/target文本表达式的动态属性标量报告器。按声明顺序各协作求值一次，角色不回退全局变量，缺对象/属性为0；旧actor_*行为保持，详情ATTRIBUTES.md。Scratch固定/动态对象统一新操作，不把旧18 IR静默视为新契约。
