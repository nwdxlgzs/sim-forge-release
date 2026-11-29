# 通用 IR：标量与结构化流程阶段

for-each 可选一对 `indexSymbol` / `indexBase`，保留遍历时的第二个绑定与序号起点。indexSymbol 必须是当前入口内、不同于项目符号的 int 局部；indexBase 为 int32 整数。省略时与原格式一致。实时或快照、可见性和只读规则仍由精确插件语义档定义，不在平台写入任何语言名称或起点默认值。

结构 IR v2 可使用 `condition` 触发器，包含严格 bool `test` 表达式。校验器拒绝局部 load 和 function-call，调用效果只可 pure/read；运行采样、边沿、重入等由精确匹配的插件语义档负责。v1 硬件适配并未因此获得新的事件语义。

dev86 新增独立的 `sf.ir` schemaVersion 2 与 `sf.ir-workspace/1`，供插件声明运行时语义；旧 v1 校验器和适配器保持原约定。v2 的 `semantics={id,structure:"sf.structured-runtime/1",behavior}` 必须与包声明完全相同。它验证有界结构、作用域、符号/参数归属、操作契约、控制上下文及类型兼容，不做 v1 的确定初始化分析或跨配置等价证明。dynamic/scalar 值仍需运行时守卫。函数/事件各有入口作用域，foreach 显式标记 snapshot/live；插件不能静默互换。

工作区包含有序 `units:[{id,key,name,module}]` 和 `channels:[{id,name,bindings:[{unit,message}]}]`。单元内模块独立校验，允许重复实例化相同模块；跨单元符号引用无效。每个消息声明恰好绑定一次通道，名称的领域含义和路由策略由插件负责。最多32单元/256通道，整体768KiB；模块仍受深度/身份/契约预算。舞台1.8实际接入编解码、运行启动及广播路由，并通过重新降低的全结构相等检查恢复。包语义差异与限制见 `plugin-sources/stage/docs/IR.md`。源映射/布局继续归原图形，其他语言适配及完整项目交换仍待。

2026-11-13：dev73已交付独立 C++ 校验器、具名 `sf.program/1` 双向适配、函数和集合结构，以及包内 Python Encoder/Decoder 和编辑器预览/应用，详 [CODECS.md](CODECS.md)。其他语言仍待适配；旧工程文件和布局不自动升级。本阶段不是任意 Python、Lua、C 或 C++ 的无损转换。

模块显式包含身份、目标、语义配置、作用域、符号声明及顺序区域。支持四种标量常量与加载/存储、算术/比较/短路、类型转换、顺序调用、条件链、while/repeat/forever、break/continue。`if.branches[]` 保存有序分支；第一分支保留条件节点身份，其余分支有独立身份。恢复旧图形时保留每个原始节点身份，局部变量以稳定符号身份引用。函数和列表结构见下文；事件、源码模块、方言区域尚待适配，遇到时完整拒绝，不能丢弃后声称转换完成。

`sf.scalar.checked/1` 明确有符号 int32、溢出报错、向下整除与除数符号余数、向零截断转换、有限 binary64、负零、严格布尔、Unicode 文本及 Python 3 的转文本语义。重复次数在 0～1000000 内，否则报错。它是当前公共子集的配置，不能套用到 Lua 字节字符串、整数回绕或 C/C++ 的未指定求值顺序。

独立校验器不查询旧注册表、不识别板名，也不生成 Python。调用契约由调用方提供，包含操作身份、目标、返回类型、命名参数、可选数值范围、字面属性枚举和效果。`arguments[]` 的顺序是实际求值顺序；每个参数求值后立即检查其类型与范围，再求值下一个参数。声明顺序和调用顺序分开保存，允许未来 Encoder 表达关键字参数导致的求值顺序差异。

`ir_compat.cpp` 单独处理旧注册表、Python 生成规则和板级操作名。旧 RGB 参数按 r/g/b，显示参数按实际调用次序，包内 `plugin.*` 按声明的 `arguments` 顺序；不依赖 JSON 对象的字母排序。逆适配用再次降低后的结构相等检查防止丢失不同的调用顺序、未使用声明或外部符号身份，不能表示时要求未来显式脱糖。生成器只在这个兼容边界用于校验旧格式，不把生成代码作为 IR。

校验覆盖未知字段、重复身份、首分支身份、作用域、初始化与类型、目标归属、参数/属性、UTF-8、非有限数和深度/数量/总大小。分支初始化只汇合正常继续的路径，break/continue 后的死代码不会重新创建正常路径；可能零次执行的循环不向外泄漏初始化。游离节点继续由原布局和执行投影管理，不输入此模块。

`program-ir` 测试独立的陌生目标/操作契约、三板适配、条件链、负零、有限大浮点、求值顺序和拒绝边界；`program-ir-execution` 在真正 MicroPython VM 中比较往返前后输出、RGB、短路副作用、提前范围错误与溢出，并检查原工程源码未被保存覆盖。后者验证的是兼容适配行为，不作为包内编解码已实现的证据。

下一阶段按 [插件编解码契约](PLUGIN-CODECS.md) 接入受检包声明、独立 QuickJS 进程、请求/响应身份与摘要、取消、源码映射及真实编辑器预览/应用，再逐步扩展其余语言和结构。

2026-11-13流程图增量：新增`for-range`以及`scopes[]`中的`loop`作用域（parent/owner）。循环的start/stop/step在外层按序一次求值；循环变量为内层int32符号，不能逃逸到外层，空循环不使外层变量自动初始化。循环作用域必须恰好属于一个实际控制节点，拒绝父子环、悬空scope、跨词法访问。具名旧格式适配与QuickJS1.1.0包生成器同步，负步长、零步长和百万次预算有真实VM检查。函数/列表/事件尚未降低到此独立IR，旧完整图形功能保留明确标准路径。流程图控制投影是显示结构，不是把旧程序换名当新IR。

dev71新增具名`to_program_encoded`：允许包Encoder拥有私有词法scope/symbol身份，转入旧图形时只重绑这些内部引用，执行节点、调用顺序和字面属性不重写。恢复后重新降低并全结构比较，不可表示时拒绝。原`to_program`保持严格要求。Native通用语法接口和包内真正源码分析见[CODECS.md](CODECS.md)。

dev72函数契约：模块可含`functions[]`，每项为`{id,kind:"function",name,scope,parameters:[symbolId],returnType,body}`。函数作用域的kind为function，parent必须为模块、owner为函数身份；循环可嵌套其中。参数采用独立稳定符号身份，按声明顺序在入口初始化，允许store改写。参数与普通局部变量的命名空间分别校验；相同显示名不会合并绑定。函数不能捕获模块、兄弟函数或外层函数的变量。

表达式`function-call`和执行语句`invoke`记录function身份及有序`arguments:[{parameter,value}]`，前者还记录标量type；invoke可以丢弃返回值。每实参求值后立即验证精确类型。通用IR可表达不同的实参顺序；旧图形只能表达参数声明顺序，具名适配须重新降低核对，不允许静默重排。`return`只在函数内有效，void返回不带value，其余返回必须符合returnType。正常出口、return、break和continue分别检查；值函数不得存在可到达末尾的路径。显式无限循环只通过实际可达的break离开，不把return后的死代码恢复成可达路径。

函数上限64、每函数参数16、全模块符号128、总身份2048，仍受原深度/体积/执行额度约束。直接或间接递归、源码绑定函数、列表参数/返回等尚未加入本语义配置，整次拒绝。函数、参数及函数体执行节点均进入完整UTF8来源映射。流程图函数入口和return出口只是公共程序的控制投影，各编辑方式继续共享同一函数身份。

dev73集合扩展：`sf.values.checked/1`继承标量约定并显式增加列表引用语义。旧`sf.scalar.checked/1`不更改；包含集合的模块选用新配置。列表上限256项，元素为四种基础标量，文本项目最多4096字节；赋值和函数参数/返回传递引用，`list-copy`建立独立浅副本。索引从0计数、负索引从末尾计数；insert夹取规则、基础值相等和live遍历遵循Python。list/scalar是新配置的类型：list保存对象引用，scalar表示从混合列表中取得的动态基础值，不能当成已经证明的整数或布尔值。

表达式为`list-create {items}`、`list-get {container,index}`、`list-length/copy {container}`、`list-contains/index {container,value}`，公共字段仍为id/kind/type。`assert {operand,expected}`把会抛错的精确类型守卫作为真正执行表达式保存，不能因未使用结果就删除。`list-mutate`记录operation及container/index/value/other；`list-pop`另含目标symbol。`for-each`记录独立loop scope/symbol/container/body，迭代符号type为scalar，不能泄漏到外层。

求值顺序是契约：构造先求所有元素再整体验证；contains先求needle再求并验证container；index/remove等方法先验证receiver再求needle；append/insert/set/extend/pop/delete辅助调用先按序求全部实参，再检查receiver/索引/值/容量。失败修改不部分写入。普通Python的订阅赋值则先求右侧，Encoder不能把有副作用/可能失败的RHS直接重排成helper。动态列表项目接入typed输入时，Decoder保留运行时守卫及原有逐参数求值时机。

包Encoder使用保守抽象分析证明普通源码没有新增容量/基础值/索引检查失败；别名共享抽象对象，copy分开，循环和分支合并实际可能状态。未知或无法证明内容完整拒绝并保源；受检生成helper必须和当前包的原始模板及依赖精确一致。契约声明可以为旧字符串或独立语义ID数组，两方向均核查实际IR配置在已声明集合内。验收见PLAN13.97及packaging/evidence/windows-release-dev73.json，契约说明不替代实际发行证据。


## 协作事件语义（dev74，开发验收中）

`sf.events.cooperative/1`继承values配置，要求同时提供`shared/messages/events`三个数组（可以为空）。空数组仍代表协作事件程序，不能转换成同步入口。共享声明为`{id,kind:"shared",name,type,initial}`，类型是基础标量或list；初值只允许同类型常量或基础常量列表。消息为`{id,kind:"message",name}`。`shared-load {state,type}`和`shared-store {state,value}`显式引用共享身份，不隐式捕获其他入口局部变量；列表继续传引用。

事件为`{id,kind:"event",scope,trigger,body}`。event scope的parent为module、owner为事件身份，局部初始化和可见性与函数同样隔离。trigger可为start、timer（1～60000毫秒）、message（消息身份），或input（operation/attributes/edge）。input引用外部传入的无参bool/read契约及其属性枚举，独立IR校验器没有板名、按钮编号或触摸阈值。具名旧适配只在该边界映射现有button/touch；任意新输入契约不能强行变成旧板型字段。

`broadcast {message,wait}`和`stop`保存真正协作操作。入口/函数开始、每语句、循环迭代和条件链的后续条件前让出，ready FIFO、按时刻再声明顺序入队、首次输入仅建基线、错过定时合并、广播等待全部接收器及其嵌套等待，异步广播不延长父任务。64源/64活跃/256排队/64等待组，异常传播并清理；stop终止全部处理器。普通函数调用在此配置下可以让出，不能按同步函数替换。

包内声明和完整执行体进入真实来源映射，共享初值、消息、事件及其所有节点均覆盖。包Encoder解析真实声明、注册和Python生成器控制结构，精确验证协作让出点与helper；修改合法语句重新解析，改变注册/让出或无法证明的并发集合表达完整拒绝并保源。并发时不能拿单入口容量证明推断共享列表安全，列表操作必须用明确受检形式。当前源码子集不包含任意手写回调、动态注册、异步await或事件入口提前return。

C运行时新增通用`_sfevents.run_inputs`接收包提供的布尔读取函数，GC根和失败清理覆盖这些函数。旧run协议保留用于旧图形，不能据此声称所有旧板算法已外置。包事件源码使用本地快速仿真调度原语；实板部署需经图形恢复后走已有板端生成器，不直接上传依赖本地扩展的源码。本轮不代表实板验证。

## 条件选值

受检IR1支持独立表达式select：{id,kind:"select",type,test,whenTrue,whenFalse}。条件严格为布尔（动态标量输入必须显式检查），只求值一次，再求选中的一支；两支仍进行身份、作用域、类型与结构验证。结果类型保持，scalar结果不可接受list分支，list仍为引用。IR2同结构由各插件语义档定义；两个语义档不据此声明跨语言等价。平台验证不执行包代码，硬件WASM兼容和包内JS编解码各自负责准确Python降低与结果守卫。

## 连续比较

表达式`{id,kind:"compare-chain",type:"bool",operands:[...],operators:[...]}`保存3～64项和恰好少一项的比较关系（`== != < <= > >=`）。先按序求前两项并比较；失败返回false，后续项不求值；成功则缓存右项作为下一次左项，再求下一项。中间表达式只求值一次，缓存的是值或引用，不是重新读取的变量。异常立即传播，协作函数等待、暂停和取消保持原求值位置。每一项仍接受身份、作用域、类型和结构验证，不能以短路为由丢弃无法转换的源码。

IR1相邻类型沿用既有比较兼容规则，IR2运行含义由包的精确语义档声明。硬件Python Decoder直接生成原生链式比较，避免lambda脱糖破坏yield；舞台包缓存每个中间值并保留协作让出。图形用插件自有操作和平台声明式sequence编辑能力保存items/separators，不将板卡或语言名加入宿主。成员/身份关系尚未加入此表达式，遇到时整次拒绝并保源。

dev189：v1增加通用text-contains {id,kind,type:"bool",value,container}，与v2同名结构分别按各自语义档校验。v1两侧必须精确string，动态基础值需显式assert表达式；value先求，container后求，每侧一次，不能隐式提前插入会改变异常次序的类型检查。not in是unary/not包裹包含。既有scalar/values/events配置含义不改；编码、生成及具名图形适配均由插件提供，校验器不认识语言或板名。Unicode匹配不归一化。

通用portable sf.ir/2的while/until/repeat/forever/for-range/for-each允许可选otherwise语句序列；body增加循环深度，otherwise保持外层深度。结构保留不意味着任意语义档或插件支持此特性，编码器必须显式声明并拒绝无法还原的内容。Stage checked23定义为正常耗尽执行、break/return/stop/error跳过。

portable sf.ir/2 for-each可携带indexSymbol和indexBase常量或indexStart整型表达式（二者互斥）；序号符号可为int或由插件检查的dynamic，仍必须同scope/local且不同于项目符号。Native只校验结构/类型/引用，动态起点求值和检查顺序由精确语义档承担，不将其他插件固定起点/词法作用域静默改写。

硬件 sf.ir/1 的独立语义档现增加 `sf.scalar.checked/2`、`sf.values.checked/2`、`sf.events.cooperative/2`，以精确的 `loopCompletion` 声明加入循环可选 otherwise；这是语义档版本，schemaVersion 仍为1，不与结构化 sf.ir/2 混淆。零次和正常耗尽执行，break/return/exception跳过，continue继续迭代；otherwise控制上下文属于外层循环。六种循环含until均可表示；范围/逐项迭代变量仅循环体可见，循环新赋值不向后推导为确定初始化。旧三种/1档及未声明插件拒绝otherwise，伪造语义对象拒绝。编码、解码、脱糖和板级规则由插件提供。
