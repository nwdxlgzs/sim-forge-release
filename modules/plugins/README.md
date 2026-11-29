# 通用插件基础

dev76 Windows首增量已正式交付。已接入完整性容器、目标/模板发现、受限JS CLI、v2无硬件工程、目标能力工作台、通用二维媒体视图、协作运行适配器与独立舞台插件；121核心/九CEF阶段/最终中文空格精简PATH解包全部通过，另有零硬件真实CEF验证。设计与实施顺序见 [DESIGN.md](DESIGN.md) 和 PLAN 13.99。

## 依赖与安装

`sf::plugins` 只依赖 contracts/archive，独立于 hardware。`sf::plugin_engine` 使用内置 QuickJS-NG 和公共语言语法解析器，不识别板卡、角色或开发板 API。硬件包仍由原硬件适配器校验，现复用 Bundle 完整性容器及 Script 解释宿主。

通用与硬件主包统一放在应用同级 `plugins/<manifest-id>/<package>.zip`，每个父目录一个主包；扩展位于该父目录 `extensions/`。目录约束、旧生成包迁移与硬件扩展范围见 [LAYOUT.md](LAYOUT.md)。开发参考资料和固件备份仍独立。包不因安装而获得文件、网络、进程或设备访问权限。

插件拥有的工程归档转换协议、Native选择和只读媒体能力见 [IMPORTING.md](IMPORTING.md)。

## 包格式

Store ZIP 的 `manifest.json` 必须声明 `schemaVersion: 1`、`kind: "sim-forge-plugin"`、id/version/name/license、`hostAbi: "simforge.plugin/1"`、CLI、targets 和所有资源的 `files` 清单。每个文件记录准确 bytes/SHA256，未列资源、CRC 不符、重复路径和私有备份路径会被拒绝。包有 LICENSE.txt，CLI 资源及每个目标定义均在清单内。

ZIP 每次获取都会重新读取文件。最多128MiB、32项的进程内缓存只在全部字节和校验限额完全一致时共享已校验的不可变快照；相同路径、大小或修改时间本身不能授权复用。Bundle 和硬件契约的派生校验按该快照身份复用，不额外保留固件副本。损坏或变化的内容仍重新校验，已打开的快照保持原字节。

CLI 为 `{runtime:"quickjs", entry:"cli/main.js", protocol:"simforge.plugin-cli/1"}`。targets 声明独立 `{id, version, definition}`，definition 指向目标 JSON；目标不要求双面图、3D、屏幕、引脚、串口或固件。

目标定义包含 schemaVersion/name、languages、editors、capabilities、template、operations，可附带领域描述。editors 使用 code/blocks/blueprint/flowchart 内部标识。它们是包的声明；平台尚未注册的运行或编辑适配器不会因这份声明自动可用。

积木分类采用准确目标的operationUI.category优先，其次operation.category，再使用通用操作的默认分类，未知操作归“其他”。名称按NFC和首尾空格规范化，同名合并，每个可用操作仅归一类；不可用操作不影响分类顺序或颜色。与变量、函数、事件管理类别同名的插件操作仍呈现，不能通过分类名获得其他能力；标准动态引用也只展开已声明的操作。搜索只按当前工具箱与绑定的名称/标签/ID匹配，不查询其他插件或生成源码，不写工程。

template 指向 JSON，包含 entryPoint/language、目标工程路径到包内资源的 files 映射，以及可选 representations/scenePath。入口在 src/，模板资源总量受工程预算限制。场景可省略；存在时位于工程 resources/，其领域格式由目标定义。operations 指向目标操作契约 JSON，不与硬件操作表强制合并。

包身份重复会禁用该身份；不同包声明相同目标 id 时，该目标不出现在可选择目录中。工程锁定 `{id,version,digest,packageId}` targetRef 和准确 packageLocks，缺包或锁变化时只读打开，不自动选替代目标。v1 工程继续保留原硬件引用与格式。

## CLI 与解释宿主

`sf-plugin-cli --identity` 查询宿主能力，`--list` 查询已验证库存，`--plugin <id>` 执行一条 JSON 行请求。加 `--framed` 则使用现有四字节小端长度帧，并在进程生命周期内保留 JS 状态。请求为 `{protocolVersion:1,command,args}`；脚本提供同步 handleRequest，返回 JSON，结果包装在 result，错误包装在 error。

显式`--plugin <id>`只读取该父目录的唯一普通主ZIP，不扫描或验证无关插件和固件；该包全部结构/成员完整性、目标身份和准确扩展锁仍需通过。全局库存发现继续由`--list`负责。任务通信失败保留`PLUGIN_TRANSPORT`、命令与底层原因码，不能作为工程文件保存失败报告。

脚本通过 `sfReadPackageText(member)`、`sfParsePython(source)` 读取已验证包成员和有界通用语法树；组件接口 `sfExtensionCatalog()`、`sfCallExtension(id,request)` 仅访问本次准确锁定的组件。语法树解析不执行用户 Python。没有 std/os、Node、fetch、宿主模块加载或任意文件路径能力。

每个请求的脚本首次求值和处理共用1秒，内存64MiB、栈512KiB、最多8次有界语法解析，输入/输出各1MiB。后续 framed 请求重新计算请求预算。异步结果、待执行微任务和非 JSON 值被拒绝；序列化器在执行包代码前捕获，不受包替换 JSON/Number/Error 影响。旧硬件 codec 保留其既有可选字段省略规则，仍拒绝非有限数并由 Native 校验返回协议。

Native可为`program.encode`/`program.decode`增加顶层`conversionTimeMs`（1000～3600000毫秒）；脚本收到的请求不含此字段。应用“插件转换时限”默认60秒，保存于settings.json的`editor.settings.pluginConversionTimeoutSeconds`，独立于原WASM时限。调用前捕获预算；首次求值、请求处理、嵌套Lua模块及JS/Lua/WASM组件共用较早截止时间，不能按子调用续时。runtime/authoring等其他命令不能使用转换元信息，保留原1秒脚本预算及1500ms运行通信时限。

图形生成/运行通过`program.snapshotStart`、`program.snapshotResult`、`program.snapshotCancel`准备不可变执行快照；主服务不在轮询期间执行转换，停止与工程查询可继续响应。token绑定client/project/session，插件锁变化拒绝旧结果；取消确认工作进程退出，不产生运行任务、不修改工程文件。原`project.snapshot`同步协议保留。

这是解释进程的接口边界，不是 Native 用户程序的通用安全沙箱承诺。长期任务生命周期、取消和用户输入由任务服务注册的适配器管理。

## 当前验证

`generic-plugins` 在无 hardware 目录、中文空格路径、精简 PATH 的自有夹具中检查插件发现、冲突/损坏/私有资源拒绝、独立 CLI、预算与连续帧、服务创建/保存/快照/缺包只读及 v1/v2 原生工程行为。旧硬件包和源码编解码继续使用原回归。generic-plugins的基础夹具不声明运行能力。新增stage-plugin单独验证真正舞台运行、两角色键鼠/广播/造型、函数/列表/共享变量、画笔/克隆/声音、源码图形往返、取消/报告及缺包只读；真实CEF stage阶段验证四编辑器、资源实际解码与焦点输入，必须与基础检查分别记证据。

## 目标工作台与通用运行

project.target在工程鉴权后按精确targetRef/packageLocks返回编辑方式、操作表、可选scene2d/workspace、编解码方向与运行契约。v2不会回退第一块开发板。仅声明尚未实现的能力不会启用按钮。前端按当前目标切换注册表，Blockly动态注册包操作；旧v1通过独立硬件能力提供器恢复原表。

scene2d接受有界image/rect/ellipse/text和音频事件，媒体只能从已验证包assets/的不可变快照获得；资源URL包含manifest摘要，不暴露磁盘路径。workspace是包提供的文档上下文，不要求角色或硬件类型。

runtime声明 `{engine:"quickjs",protocol:"simforge.tick/1"}` 后，任务服务通过sf-plugin-cli工作进程发送runtime.start/tick/stop。启动输入固定快照，帧输入与输出有界，平台每33ms拉取一帧；包定义领域调度和语义。停止先确认子进程退出，沿用20步任务账本和快照报告。每次RPC核对精确包/目标身份；包更新不能接管旧快照。

codecs声明 `{protocol:"simforge.graph-source/1",language,directions:["encode","decode"]}`；program.encode/decode由包处理，缺方向则禁用。现有舞台适配sf.program，尚未声称sf.ir已经扩展为角色/克隆公共IR。旧硬件编解码不经此适配、不临时替换Native全局注册表。

开发源码在plugin-sources，scripts/plugin_packages.mjs产出plugins/<manifest-id>/的Store ZIP并装入相同应用目录。不携带Node或宿主CPython。舞台范围和API见plugin-sources/stage/docs/README.md。

## 插件语言声明

dev77新增可选目标字段 `languageServices: {python: {engine: "pyright", declarations: "language/python"}}`。当前仅支持Python/Pyright声明；其他引擎或语言会使该包校验失败。目录必须位于ZIP的language/下，成员仅允许模块名合法的UTF-8 `.pyi`，不执行包内Python。单文件最多256KiB、总量4MiB、最多128个，禁止空文本、NUL、路径穿越与脚本成员。

`python_language`按准确targetRef/packageLocks获取已验证包，生成独立stubs/plugin-<identity>挂载。只挂载当前目标声明，切换目标或缺包不能沿用其他插件/默认板接口。只读来源为plugin-package，携带包身份、版本、manifest摘要、成员和准确targetRef。服务在提交分析与返回结果时均重核目标锁。

Python引擎接受组合根提供的资源，不依赖hardware；旧板资源仍由旧适配层注入，公共typeshed与语言ZIP保持原路径。陌生插件不需要新增宿主API识别分支。`plugin-language`覆盖零硬件安装、舞台及陌生声明、导航/只读隔离、移除、变锁、升级重开与非法声明；真实CEF stage覆盖Monaco补全列表、参数诊断、F12与引用面板。

## 插件创作工作区

目标可在workspace中声明 `layout:"studio"`、`initialEditor:"blocks"` 和 `authoring:{protocol:"simforge.authoring/1",documents:[...],dragAction:"object.move"}`。平台按声明装配通用对象列表、属性字段、资源集合、搜索分类素材库、媒体试听、场景拖动和大舞台；角色、造型、声音和背景字段留在目标包内，宿主不写领域分支。

`project.authoring` 使用准确 targetRef/packageLocks，先取得编辑器未保存快照，再由包 CLI 返回 `{view,changes}`。Native 复核包锁、文件路径、UTF-8/大小预算、项目文档和图形身份；Web 将 changes 合并为一个文件历史事务，最多20步，仍由用户手动保存。查看动作不能产生 changes；缺包、替换、进程异常或竞态时整次拒绝并保留原缓冲。

舞台1.1提供角色新增/复制/移除、位置/方向/大小/可见属性、代码或图形执行来源、造型/声音/背景库和真实保存重开。runtime scope为workspace时，运行整个场景按每个角色的执行来源加载源码或图形程序。本增量仍不等于完整Scratch/Mind+，用户导入和绘制工具继续按计划推进。


运行器可选声明simforge.runtime-inspector/1，提供通用typed分组/值/只读预览。平台按准确运行实例、暂停状态、修订和类型验证修改，插件再次确认队列中的状态，最终以回执表示应用结果。角色、变量和函数帧不在平台硬编码；结束后的值进入运行报告。详[运行值契约](INSPECTOR.md)。

运行器可选声明simforge.runtime-prompts/1，在通用表单请求有界文本并通过准确run/request身份与回执确认；等待和队列归插件。舞台提供ask/answer与四方式示例，陌生插件验证通用输入。见[PROMPTS.md](PROMPTS.md)。

scene2d节点可选布尔flipX，在已有位移/旋转/统一缩放后水平镜像；Native与Web均校验，省略时保持原显示。它不定义角色方向、旋转方式或碰撞规则；这些由插件拥有。舞台1.10使用此标记实现左右翻转，独立非舞台场景同样可用。

dev129 的插件源码根通过各自 package.json 声明 CLI 运行时、入口与目标清单，构建器发现并统一发布；不再由打包器注入舞台目标。Lua 实验室独立提供受检 Lua 标量语言、四编辑器图形、结构 IR 和协作执行。删除包移除能力，宿主不识别其 API。详 Lua 范围（开发资料：`../../plugin-sources/lua-lab/docs/REFERENCE.md`）。

Lua 后端提供 `sfTry(function)`，将普通解析失败作为 `(false,error)` 返回，使插件能够产生结构化诊断。VM 的 deadline 或分配耗尽会穿透所有嵌套调用；内存耗尽后该 VM 永久失效。原生 `pcall/xpcall`、动态加载和 OS 库仍不开放。此接口不提供宿主权限，也不执行用户源码。

dev130 的图形创作按当前目标的操作和声明提供能力：`functionTypes` 出现时就是完整的参数/返回值类型列表，空数组不会被宿主扩展。未提供该字段的旧包，按其可用字面量与列表构造操作得到缺省类型。局部/共享变量只提供当前目标能够构造的初值类型；缺少对应变量操作时不提供创建入口。事件种类、输入身份与边沿均来自插件，缺少输入声明不会补入任何开发板按钮。旧图形不符合声明时保留文件并明确报错，不迁移或丢弃内容。

添加函数参数按声明的第一个类型建立缺省值，同步处理已连接调用、当前入口的游离数据节点和断线恢复值，统一进入一次文件撤销。函数类型改变后保留需要修正的原调用数据。共享编辑器的源码预览使用全窗口主题弹窗，导出错误在弹窗内显示；没有新增 Lua、舞台或硬件型号分支。

范围循环的终点提示可由操作的 `inputLabels.stop` 声明。积木使用纯文字标签，切换目标重新装配；节点属性沿用同一标签，流程图使用操作自己的名称。未声明的旧包保留“不含终点”提示。实际边界、求值次数、迭代变量和溢出行为属于包的语义档和编解码/执行器，平台不根据语言名称推断。Lua实验室1.1使用独立的sf.lua.checked/2声明包含终点的数值for和repeat_n，不能把带另一语义档的IR直接当作等价结果。

通用创作画布的 `actions` 可选声明 `transform`、`duplicate`、`remove`，值为插件自己的动作身份。transform接收选中图层的完整 `{id,x,y,width,height,rotation}`（文字另有fontSize），平台提供缩放/旋转手势和本地预览，插件再次校验并形成单个未保存事务。手势取消、失去指针捕获和失焦不提交。复制和删除快捷键/右键仅在声明对应动作时可用，输入框独立；旧包仍可通过原有属性编辑，不隐式获得新动作。sf.vector格式未增加领域字段。

多选扩展使用稳定的`canvas.id`和可选`selectionActions`（move/duplicate/remove/order/align五个插件动作）。本地多选不进入工程或128字节selection令牌；`selectedIds`只在动作响应中提示选择，后续describe省略此字段会保留当前本地选择。`values.ids`是1～64个唯一图层身份组成的JSON字符串，仍遵守4096 UTF-8字节标量上限，过长时界面明确报错。move传公共dx/dy；order传front/back/raise/lower；align传left/center-x/right/top/center-y/bottom。平台提供通用手势和界面，包负责身份、限额、几何、层序及原子变更。没有声明此扩展的包保持旧单选行为。切换canvas.id会重置选择，单个图层属性不会冒充整组属性。

selectionActions另可声明`transform`，接收ids及`kind=scale,grip,factor`或`kind=rotate,degrees`，不能传任意替换图层。通用界面提供整体比例缩放（位置/尺寸/字号/线宽/路径点柄同步）和旋转，插件独立计算、校验与提交。可选`grouping`声明groups与create/ungroup/rename动作；每组含id/name/members/angle，可嵌套最多8层，禁止循环、外来身份和多父归属。grouping是创作视图，不改变sf.vector或Native场景协议。平台按声明渲染树和命中选择，Alt选成员，Ctrl+G组合、Ctrl+Shift+G取消组合；组合资料持久化、复制/删除整理均由包处理，平台不判断角色或板卡。旧包不声明就保留原交互。

Lua后端提供通用sfLoadPackageModule(member)：只从当前准确包的portable .lua资源加载文本模块并返回一个值，不接受外部路径、源码字节或二进制chunk。模块与入口共用同一VM、内存和当前请求时限；异常及致命预算按原规则传播，无package/require/OS/load/coroutine开放。Lua实验室将函数声明与显式continuation运行器作为包内模块维护；平台不理解它的语言规则或函数语义。
# 插件语言分析

`simforge.debugger/1` 可选 `stopped`（null或{id,path,nodeId,actorId,reason,depth,canStepOver,canStepOut,line?}）与 `stepping`（null或{action:over|out,actorId}）。reason为breakpoint/step/pause/completed，depth为0～32；completed不能继续步进，canStepOut需要depth>0且canStepOver。stopped要求execution.paused，stepping要求运行中且无hit/stopped。旧包不提供这些可选字段仍有效。平台校验有界路径/身份/位置和状态一致性，不推断调用栈。

runtime.controls可声明step-over/step-out，须同时声明debugger；界面只按声明显示按钮和按stopped能力启用。run.control对应请求必须带当前stopId，run.input中的execution也同样检查；Native在原输入幂等判断后核对暂停身份，旧值返回DEBUGGER_STALE。插件需在实际消费命令时再次核对，以处理排队和其他控制变化。任务/帧识别、返回、等待及断点优先级由包实现，没有源码执行权限或平台内置领域算法。

目标可在`languageServices.cli`声明`simforge.language/1`及语言`id`、`label`、扩展名和操作列表。平台使用现有隔离语言worker的通用plugin后端，调用准确包内`language.analyze`，args包含协议、语言、操作、当前路径、只读文本快照和LSP UTF-16位置。没有宿主路径、动态可执行文件或外部语言服务器选择权限；不能覆盖现有Python/C/C++保留扩展名。

结果为`{result,diagnostics}`，支持sync、complete、hover、signature、definition、references、symbols；sync结果null。Native再次校验操作、字段、源URI、所有范围与数量；导航只能回到当前快照的src文件，不允许file:///宿主路径或伪造只读库文档。上限和具体行为见`adapters/language/plugin_engine.cpp`。语言语义属于包，前端按包声明动态注册Monaco提供器，不识别板卡、Lua API或领域规则。

语言声明还可包含`semantic`操作，返回`{data:[deltaLine,deltaStart,length,tokenType,tokenModifiers...]}`的LSP整数流；Native限制最多65536个非负整数，必须完整五元组。token只允许当前源码单行内的非空UTF16完整字符范围，按位置递增且不能重叠；行列增量累加越界拒绝，未截断。tokenType固定按以下顺序从0编号：variable、parameter、function、method、property、class、struct、enum、enumMember、type、namespace、macro、keyword、comment、string、number、operator；当前未声明modifier，tokenModifiers必须为0。空data合法。Native不解释语言绑定或修改源码。Monaco只在当前插件声明此操作时注册提供器；插件负责tokenType与词法绑定，未声明插件不获得宿主默认高亮。

dev154可选成对声明`prepareRename`与`rename`。前者返回null或`{range,placeholder}`，必须准确对应当前原文；后者接收额外`newName`（非空UTF-8，最多128字节），返回`{edits:[{uri,range,oldText,newText}]}`，最多2048处，不允许插入空范围、重叠、工程外URI或与请求不一致的新名称。范围采用LSP UTF16，半个代理字符拒绝。返回值总512KiB；没有截断。插件自行判定有效名称、作用域、公开接口与绑定安全。Native只核验只读快照中的修改建议，不写文件。Web加载准确声明源码后预览，F2/右键确认整体应用为一步未保存事务；工程身份、包锁、内容或保存修订变化拒绝旧提案。旧插件未声明则不出现此操作；本轮不新增Python/clangd重命名支持。


## 源码转换的工程上下文

目标的`codecs`可选声明`sourceContext: "simforge.project-sources/1"`，必须同时声明encode。声明后`program.encode`收到`sourceContext:{protocol,files}`，其中files仅为冻结工程的src/可编辑UTF-8文本，最多128文件、单128KiB、总1MiB；超额整体拒绝，不自动裁剪。未声明的旧包调用参数不变，平台不解析模块名或语言语义，也不提供宿主文件路径/读取接口。模块查找、编码与脱糖属于包。

预览的`sourceInputs`由服务重新计算完整上下文的摘要，插件不能伪造；应用时同时检查路径集合和字节。新增原来不存在的候选模块、删改任意源码都会使旧预览失效，当前缓冲区保留。异步转换仍沿用更保守的完整工程输入校验。源码映射可指向同一快照内各模块，图形生成输出不自动覆盖原始模块。

源码转换`unsupportedRegions`最多64条，必须有非空`code`（64 UTF-8字节内）和`message`（4096字节内），可有`severity=error/warning/info`。`path`省略时沿用入口，显式路径必须属于冻结快照的src文本。位置可用零基UTF-8 `startByte/endByte`（结束不含），或一基`line/column`及可选`endLine/endColumn`；列默认UTF-8字节，可声明`columnEncoding=utf16`。同时携带的范围字段必须一致；半个UTF-8/UTF16字符、换行对中间、越界或快照外路径整次拒绝。Native重新生成`navigation:{path,line,column,endLine,endColumn}`一基UTF16编辑器范围，插件不能直接授权导航。无行号或字节范围的旧结果保留说明，不猜测位置或显示无效跳转。诊断只读，不应用残缺图形。

## 有界局部仿射绘制

通用sf.vector图层允许可选`affine:[a,b,c,d]`，对应SVG `matrix(a b c d 0 0)`，位于平移与rotation之后，省略等同单位矩阵。四项必须为有限数，非零行列式（可含反射），奇异值1/64～64，仿射局部宽高≤8192；原坐标/点柄/层数/字体/线宽限额保持。Native只做通用结构与额度验证，前端渲染和命中同一正逆映射；不接受SVG脚本、URL或无限递归。

可选`canvas.features`包含`affine`时，平台使用既有selectionActions.transform发送`kind=stretch/grip/factorX/factorY`；Shift仍发原`kind=scale/grip/factor`。旧插件不声明保持旧等比交互。变换与组轴/所有业务校验属于插件；平台只做预览和动作中继，不上传任意替换矩阵。描边、文字和曲线随矩阵绘制，不用均值近似非等比效果。

## 可编辑复合路径与样式

通用sf.vector的path可带contours（0～31个附加子路径，每项points/可选handles/closed，主路径仍用原字段）；所有子路径合成一个SVG path，保留nonzero/evenodd孔洞。全路径共用512整图几何点额度，不因多轮廓扩额。可选paint完整八项fillRule/fillOpacity/strokeOpacity/lineCap/lineJoin/miterLimit/dashArray/dashOffset，范围见Native vector_path_contract，旧图层省略仍round端点/连接与不透明颜色。样式和轮廓只允许有界数据，没有SVG源码/URL/脚本。

通用project.prepareResource(kind=vector)由Native选择.svg，严格规范化为resources/vectors/SHA.vector.json纯文本草稿；不改工程直到插件关联提案被应用。Native提供语法/几何转换，角色/造型/身份重建规则属于插件。Web上报sourcePath无权限，CEF选择器只注入用户明确选择的单路径。插件action.import可为vector；参数仍path/name有界标量，读取已有文本快照，不增加任意文件能力。


位图文字声明：bitmapEditor.operations可含text，同时fonts提供1～8个唯一{label,path}，path为准确主插件ZIP中的fonts/*.sff。平台不认识字体家族或板卡，字形/度量与许可由插件提供；缺字拒绝，不隐式使用系统字体。二进制格式、UTF8/排版范围与只读preview见modules/media/BITMAP.md。Stage开发配方development/bitmap-fonts.json通过通用scripts/bitmap_fonts.mjs引用已锁定字体源，生成资源与attribution；产品不下载/生成字库。插件源码导出包含配方，安装包只保留生成字库和来源摘要。

Package的派生target校验可按Bundle不可变storage identity复用；StoredZip在此之前完整重读/逐字节比较所有ZIP字节，路径、长度或mtime不能授权命中。缓存最多32项，弱引用过期清理；任何更改字节进入新完整校验，包锁与扩展锁仍逐请求核对。

通用位图合成和插件图层创作事务见 [BITMAP-COMPOSITION.md](BITMAP-COMPOSITION.md)。平台仅校验、解析授权PNG、合成并提交完整草稿；图层文档与动作语义属于插件。

通用sf.scene2d节点可选布尔foreground，省略为false。普通节点按原顺序绘制，再绘制callouts，再绘制foreground节点（仍保持数组顺序）；适合插件声明的前景控件。平台不根据节点ID或插件名称选择层级，Native/Web均严格检查类型，不增加原始SVG或脚本能力。

可选debugger.features声明condition/hitCondition/logMessage及对应conditionHint/hitConditionHint/logMessageHint有界文案。断点同名可选字段为不透明单行UTF8文本（condition/logMessage≤2048字节，hitCondition≤64）；平台不解析次数语法或表达式。未声明字段在run.input和运行观察中拒绝，未知语言可独立解释。观察每项可选hits/logDropped安全非负整数与error≤512字节；编辑请求不能带观察计数。Web仅按声明显示居中草稿和原始提示，一次历史/手动保存/陈旧草稿拒绝；步进、身份和快照不变。

Operation可声明bindingType为1～8个不重复的数值输入字段名，要求name为binding、body为sequence，来源字段类型为int/float/number。Web将这些来源的已知类型作数值合并：全int为int，含float为float，未知为value；缺省保持原结构绑定类型。此声明只用于图形和引用的显示/连接类型，不执行或推断插件循环。没有板卡/语言名称分支；不同插件可独立选择数值来源字段。

可选`canvas.features`的`reflection`需要`selectionActions.transform`，通用绘图入口发送`kind=reflect/axis=horizontal|vertical`。动作由插件验证并执行，旧包未声明不显示。Native只验证可逆矩阵与资源上限；平台没有角色、背景或组合镜像业务分支。
