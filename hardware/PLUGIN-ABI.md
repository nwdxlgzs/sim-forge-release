# 硬件插件与宿主边界

本文件描述已接入的 `simforge.io/4` 与现有 `sf.program/1` 声明绑定。它们不等同于完整的通用语言 IR 或四引擎 Encoder/Decoder；后者继续见 `modules/program/PLUGIN-CODECS.md`。

## 安装与身份

应用启动时扫描同级 `plugins/<manifest-id>/<package>.zip`，增删后重启重新载入。ZIP 内的 manifest 逐文件声明字节数和 SHA256；宿主校验完整清单、CRC、普通路径、重复身份及额度。新板卡 ID 与 backend 无需加入宿主名单。请求仍必须匹配已安装包、冻结 Profile 与运行任务，未知 backend 不可执行。

包提供 catalog、workbench、示例、API/语言声明、双面 SVG、参数模型及运行模块。移除包后，板型、后端、节点、示例与语言资料都不再出现；工程原文件保留。重复或损坏的包不恢复成另一块内置板。开发资料与私有固件备份不进入 ZIP。

内置示例 `data/examples.json` 的每个文件可声明 `profileSources`，用硬件 Profile 版本号选取同一示例目录内的替代资源。未声明对应版本时使用 `source`。因此同一示例可随屏幕规格使用对应的配色与布局，工程源文件在创建时复制到工程目录。

## 通用仿真 I/O

新包的 catalog 声明 `runtimeAbi: "simforge.io/4"`，manifest 的 `runtime.abi` 与之相同，`runtime.module` 指向包内入口。新 ABI 不接受 `runtimeKind`。宿主不要求新包提供 `mpython.py`、`machine.py` 或另一块板的固件 API。

dev125 起版本1～3包在发现阶段明确拒绝，catalog与manifest混用版本或未知版本同样拒绝。升级包必须同时迁移调用与资源，不能只改版本字符串；旧用户工程文件保留。

`_sfio.input(index)`保持有类型输入；`output(index, json)`写标量与信号，`write_bytes(index, buffer)`提交完整定长字节，`has_output(index)`查询当前声明。宿主不再提供RGB、framebuffer、dimensions、brightness或tone固定接口。固件中的同名API由插件运行模块调用上述通道实现。

观察schemaVersion:3仅在state.outputs中发布声明的输出。支持boolean/integer/number/string/buffer/signal；每通道定义索引、类型、初值、断连值和停止策略。buffer包含sequence和dataBase64，signal包含值及最近256个连续变化事件，各自使用虚拟时间。最多64个输出，buffer总计不超过1MiB，文本按UTF-8字节限额；细则见`modules/hardware/OUTPUTS.md`。

`outputPresentation`声明任意多个rasters/colours/audio，引用真实通道，显式尺寸/像素格式/数量；模型通过rasterSurfaces与part.colour绑定位置和灯字节。Native验证绑定和大小，不按板名推断主屏或三颗灯。未装包时catalog为空，测试才显式安装compiled fixture。

`RGB888` 帧缓冲按行存储，每像素依次三个字节 R、G、B，绘图整型颜色为 `0xRRGGBB`。`RGB565_LE` 保留每像素两个字节的原有布局，`MONO_VLSB` 保留纵向位打包。屏幕规格取自本工程选中的硬件 Profile。

## 插件自有图形操作

包内 `data/ir.json` 可增加命名空间为 `plugin.*` 的操作，声明名称、语句/表达式类型、参数和返回类型；准确目标的 `targetDefinitions.calls` 提供对应模块、函数及实参顺序。例如：

```json
{
  "operations": [{
    "id": "plugin.example.drive", "label": "设置电机", "kind": "statement",
    "inputs": {"amount": "int"}, "availableTargets": ["example.board"]
  }],
  "targetDefinitions": {
    "example.board": {
      "apiModule": "myboard", "sensorModule": "myboard",
      "legacyTouch": false, "buttonStatus": false,
      "calls": {
        "plugin.example.drive": {
          "module": "myboard", "function": "drive", "arguments": ["amount"]
        }
      }
    }
  }
}
```

现阶段支持 int、float、bool、string、list 的位置实参及同类返回值，不接受动态展开或任意源码模板。列表为最多256个基础值的引用集合，不能嵌套；列表结果经过独立受检包装，原标量helper保留兼容。标识符、重复/未知参数、类型、目标与映射受 Native 校验。参数求值顺序按声明保留。生成器仅导入实际使用的 API；只有自定义操作的板无需导出 A/B、RGB 或显示对象。手写源码导入与生成源码回读使用同一声明。积木自动生成输入槽，节点和流程图自动生成候选、默认值与引脚，宿主无需增加板型分支。独立包codec须声明sf.values.checked/1才可接收或返回集合IR；其开发及发行状态见PLAN13.97。

`sensorBindings` 继续映射传感器对象/方法，`outputModule` 与 `outputFunction` 声明通用输出 API。`apiModule` 为兼容的公共按钮/RGB/显示操作提供模块根；这些对象仅在使用相应操作时要求存在。不支持的语义保留在原源码与转换诊断中，不能丢弃后称完整转换。

## 界面声明

`workbench.profiles[].virtualIO` 提供接口目录、标题、默认选项、附加输入、说明文字及输出列表。`interactions[].device` 指向输入，`channel` 指向输出；`displaySurfaces[].channel` 指向副屏输出。每项显式声明 front/back 与边界。宿主不根据 X/Y、TOUCH、K1、ACT1 或通道名前缀猜测含义。数值按键的按下/松开值由 sensor 的 `pressedValue` / `releasedValue` 声明。

参数模型的器件可携带`solids`，每项为box/cylinder/sphere/torus、局部毫米size/position、角度rotation和十六进制color。每器件最多64个实体、每包16384个；所有数值有限且有界。`surfacePatch`控制是否将平面器件顶图铺在实体顶面。新器件组合不需要在宿主添加板型/器件名分支。`viewDirection`指定初始视角，`virtualScreens`可声明高度、画布大小和前背景色，平台不再按副屏ID猜测材质。

`plate` 表达具有厚度的圆角平板，`size:[宽,高,厚]`、`radius` 为外轮廓圆角。`holes` 每项可使用旧的圆孔 `[中心x,中心y,半径]`，或圆角矩形孔 `[中心x,中心y,宽,高,圆角]`；矩形孔宽高必须为正，圆角为0至短边一半，孔不得超出平板边界。每实体最多64孔，旋转后仍是真实贯穿孔，可用于接口套筒与外壳开口。坐标、角度、实体及孔数量均受 Native 包验证限制。

开关可声明 `interaction3d:{position:[x,y,z],size:[宽,高,厚],rotation:[rx,ry,rz]}`。位置和尺寸使用整个模型的毫米坐标，角度为度；它定义不可见的实际三维拾取体积，替代平面 ON/OFF 标签模型，不改变 `side/bounds` 的平面交互区。`solids[].motion` 除模拟轴外，也可引用当前准确 Profile 声明的开关输入，初值1、范围0～1；移动比例留在包内。未知开关/模拟轴的运动绑定会在发现包时拒绝。没有此字段的旧开关继续使用既有平面标签。

每个准确catalog Profile通过outputPresentation显式提供像素尺寸，模型只声明呈现表面的位置。`targetDefinitions.screen`声明彩屏转换坐标范围；旧声明缺省时保持既有320×172生成字节。首页仅按已装示例的packageId分页，每包最多四个可见示例，支持翻页、左右键、Home/End，无定时自动跳转。

## Agent 精确硬件契约

`data/catalog.json` 的每个 Profile 可声明 `agent:{schemaVersion:1,documentation:"docs/agent/…md",inputs:[…]}`。输入明确 `id/label/type/initial`，数值额外声明 `minimum/maximum` 与可选 `unit/pressedValue/releasedValue`。Native 对照该 Profile 原始传感器检查类型、范围、初值及按下/释放值，支持安全整数范围内的旧 uint32 触摸读数；未支持的输入名不因出现在资料里而获得调用权限。缺该声明的旧插件保留编辑和模拟，但 Agent 明确报告该包没有接口资料。

文档必须是包清单中逐SHA校验的非空UTF-8 `docs/agent/*.md`，最多64KiB。包不允许自带解析后的 `agentContext` 或伪造来源；Native 生成精确 Profile、包ID/version、manifest摘要、文档成员/摘要、输入声明和契约摘要。资料是参考数据，不能覆盖宿主权限/审批规则。各语言桩修订分别提供接口说明，S3、旧ESP32、固件2.5和K10不混用API。

Agent预览与实发冻结同一套硬件契约、工具schema、系统指令和上下文摘要；后续轮次复用捕获内容，执行前核对契约身份。工具的输入枚举来自包，运行值仍经Native类型/有限值/range/整数检查。更换文档或Profile会使旧预览失效，缺包不从其他板回退。界面允许查看本次实际发送的硬件参考与摘要。

常规观察返回显示尺寸、格式、帧号和 `frameEvidence`（原始像素SHA256、字节数、非零字节数），避免大屏全帧反复占满模型历史。完整像素仍保存于Native运行报告，摘要不声称识别了屏幕语义。只读工具 `inspect_display(surface,points)` 仅接受1～16个指定像素坐标，多个光栅时必须指明surface，同时返回task/run/snapshot/seq/frame及整帧SHA。RGB565像素为0..65535，单色为0/1；越界、空区域或过大请求拒绝。

`agent-hardware-plugin` 使用同一EXE、更换包/板/模块/通道名，实际运行三协议模型替身和超级板VM，检查摇杆/滑杆/编码器输出、区域像素、来源摘要、预览/实发一致、只读/非法输入/坏包/缺包/陈旧资料。它不替代付费模型、真实设备或通用IR多引擎编解码验收。

## 验收

`model.analogInputs` 声明 joystick / encoder / slider 的 ID、中文 label、正反面、bounds、depth 和 axes。每轴明确 device、minimum、maximum、initial、step；摇杆可声明 spring 与 center，编码器可指定 radiansPerStep。平台在平面和立体模式共用手势状态机；Native 校验通道确实属于每个 Profile、范围不越界、步长为正、坐标有限，拒绝未知类型和重复通道。板卡切换、失焦、取消与视图卸载会释放摇杆；有界串行队列合并旧位置，回中始终排在已发出的移动之后，发送方固定到原运行实例。

`solids[].motion` 将包内轴绑定到局部毫米 translation 或每单位角度 rotation；增量相对于轴 initial，旋转围绕器件原点。运动件保留为独立实体，静态件仍按材质合批。宿主不根据 JS1、ENC1、POT1 或通道名字推断动作。输入直接送到 Native 快速运行，真实程序决定输出；界面不会伪造设备响应。

`plugin-independence` 用同一个服务/工作进程，改包 ID、Profile、backend、模块及输出函数，增添输入/输出与带新参数名的表达式/执行操作，验证源码 → IR → 生成 → 实际运行 → 再导入。它还移除公共按钮/显示导出，检查缺包、重复包、坏摘要、非法 API 映射与工程保留。`plugin-workbench` 使用真实 Blockly、蓝图候选/引脚生成及 React 渲染检查任意通道 ID、背面控件与副屏绑定。另有原三板与真实 CEF 回归；各轮通过范围以独立测试报告为准。

## 插件分区开关

每个catalog Profile可提供switches数组（最多64）。每项声明id、input、label、side、bounds、inputs/outputs/features/records；input必须是本Profile初始为1、范围0..1的整数传感器。inputs和outputs仅能引用本Profile通道，features仅限screen/rgb/audio；多个开关共享的通道要求全部ON。halts:true表示总电源。开关不能互相断开，避免无法恢复。所有ID、范围、坐标、额度和归属由Native验证。界面及model从准确运行Profile取得该声明，不信任另一份workbench覆盖。

OFF断开输入并清零输出，后续写入仍校验但不生效；显示清黑、RGB熄灭、音频停止。总电源OFF在虚拟时钟边界暂停用户程序，持续处理输入、取消及时间预算，ON恢复同一VM，不自动重启快照。开关与普通输入共用run.input、运行身份和顺序轨迹，支持确定性回放。目录仅显示records相关开关全ON的条目，输入框直接位于条目内；开关管理保留OFF项，平面/3D及面板读取相同Native状态。

## 外观资源会话快照

CEF启动一个浏览器会话时建立PackageAssets，逐清单验证安装包后仅保留appearance/*.svg；全会话最多512成员/64MiB，以包ID、manifest SHA和成员路径精确寻址。资源URL携带清单摘要，返回immutable缓存声明。翻面读取不再枚举目录、读取ZIP或重复计算全部包摘要。已有会话保留已验证字节，安装/删除/更换包需重启以取得新界面；新会话不从旧缓存回退。未知包/摘要与非外观路径拒绝，坏包不进入快照。Native硬件外观测试在删除自有包副本后进行1000次读取，并验证新会话、坏包及路径边界。

## 多层装配与包内脚本上传策略

`appearance/model.json` 可声明 `faceOffsets:{front:0,back:11.6}`，单位毫米；范围为0～2000，仅接受front/back键。模型背面器件与SVG纹理随实际表面高度一起移动，次级PCB、铜柱、电池和连接器使用通用solids构造，不再以加厚单块PCB伪装多层硬件。省略时保持既有板模型。不可见几何和未量尺寸必须记录估计范围。

准确catalog Profile可声明 `deploymentRecipe:"data/deployment.json"`，由包拥有脚本部署的芯片/容量/描述。Native只接受现有 `native-cpp-raw-repl-1` 传输与main.py入口，不接受包提供任意命令、可执行路径或固件烧写策略。服务预览与设备worker分别从当前已校验ZIP重取准确Profile和recipe，核对plan中的recipe ID/SHA；缺包、变包或错误芯片/容量在打开串口前拒绝。真实写入仍须核当前芯片身份与已校验完整固件备份。旧三板的编译期recipe暂保兼容，继续迁移。

`_sftext.mono` 接收显式尺寸的 MONO_VLSB 缓冲；`_sftext.color` 接收 RGB565 缓冲与显式字体大小。包内定义显示对象、字体模式、默认大小、背景状态与 `gui.Image` 路径策略，宿主不注册这些固件模块。


## 精确 Profile 的程序规则

catalog 的每项可声明 `programRules:{schemaVersion:1,operations:{},events:{}}`。两张表以任意操作 ID 或事件 kind 为键，每条规则为 `{enabled:boolean,reason:string,fields:{字段名:[允许的原始标量值]}}`。字段属于分类选择，不表示表达式或运行时值范围；不匹配时返回 PROGRAM_PROFILE、节点身份和 JSON pointer。字段白名单可为空，表示该操作在当前配置没有可用选择。缺省规则没有额外限制，平台不按 API、板型、传感器名称猜测支持能力。契约最多256KiB，每张表512项、每规则16字段、每字段1024个唯一布尔/有限数字/短文本值。

包内 `data/ir.json` 的 targetDefinition 可携当前默认规则；工程捕获时以锁定的准确 catalog Profile 覆盖，即使其未声明规则也会移除默认规则。Native 导入预览、图形执行/部署生成与包内 WASM 生成器共享分类校验。先投影执行图，再检查规则，因此游离节点仍保留在文档，不影响执行；类型、注册身份及包锁校验继续独立生效。工作台隐藏被禁用或没有可选值的操作，图形选择字段只显示允许的值。


## 插件恢复镜像与设备备份

硬件 manifest 可选 `recoveryFirmware` 数组，声明 id、label、entry、format、chip、flashBytes、writeOffset、bytes、sha256、profiles。当前仅接收 `firmware/*.bin` 的完整 Flash 镜像，`format:"full-flash"`、从地址0恢复；每项必须与包内完整性清单一致，并绑定本包准确 Profile。不能以任意 ROM/eFuse 文件或空的 firmwareIncluded 标志代替恢复镜像。不同 Profile 可以没有镜像；虚拟插件无此要求。

有匹配当前芯片、容量和精确 Profile 的内置固件时，不要求先读取设备固件即可上传或刷写。部署预览携带包清单与固件摘要，Native worker 开串口前重取校验；替换/损坏/删除镜像不能沿用旧授权。可使用「使用插件内置固件」捕获镜像，再预览和确认写入。现有厂商手动导入路径继续支持无内置镜像的包。

无匹配镜像时必须先完成设备完整 Flash/ROM/eFuse 双读校验。新备份放在应用同级 `plugins/<插件ID>/hardware-firmware-backup/<备份ID>/`，独立于只读 ZIP。程序只接受安装的插件身份，不接受网页指定输出路径；列表在重启和缓存清理后仍可发现，旧应用同级备份继续可读和用于原设备。升级插件或发布新包均不得打包/清除这些设备备份。

维护者通过 `hardware/firmware-sources.json` 锁定可选的本地 Flash 原始文件，构建时只读校验、只复制声明的 Flash；原始 private-res、照片、ROM/eFuse 和原 main.py 不被改动或随插件导出。`scripts/hardware_packages.mjs stage --target ... --without-firmware` 可构建不携带镜像的包；源码发布缺少私有镜像时仍可构建无固件插件，并回到强制先备份策略。当前内置镜像是采集时的整片快照，包含当时文件系统与配置，尚未执行实体回刷验收。


## 物理按键与媒体输入（dev127）

`appearance/model.json` 的 `faces.front/back` 中，交互部件显式写 `input`，其值是当前包 `controls` 中的控制身份；可带 `inputLabel`。Native 要求所有相关 Profile 都声明该控制，平面与3D共用映射。`button` 或 `reset` 形状不决定动作，真正的 input/reset/boot 由 control.action 决定；未写 input 的部件只保留外观，不按左右位置猜 A/B，也不自动获得复位行为。`inputPanel:true` 可显示通用按键面板，支持包自己的标签、键位和系统动作。

catalog 的准确 Profile 可选 `mediaInputs`（最多32项），每项明确 `channel`、`source`、`zero`、`fullScale`。source 为 `audio-level`（麦克风或系统音频的归一化电平）或 `image-luminance`（摄像头平均画面亮度）。channel 必须属于本Profile的数值输入，且不能是带按下/松开语义的控制；同一通道不得重复绑定。zero/fullScale是源值0/1时的输入值，允许反向映射，必须有限、不同并在通道范围内。映射结果截断到通道范围，integer最后取整，number保留小数。平台不按 sound/light 名称、单位或常见 ADC 量程推断能力。

摄像头可显式带 `calibration:{reference:1000}`。此时映射跨度乘以用户设置的白色画面参考值/reference，再按输入范围截断；reference必须在0～1000000之间且不含0。没有 calibration 时仅按零点/满量程映射，不根据 lx/ADC 文本猜测。音频不接受 calibration。用户的来源/设备/增益/白色参考仍属于全局设置；板级映射属于插件。例：

```json
{"mediaInputs":[
  {"channel":"ambient-probe","source":"audio-level","zero":-2,"fullScale":4},
  {"channel":"brightness-proxy","source":"image-luminance","zero":0,"fullScale":64000,"calibration":{"reference":64000}}
]}
```

一个来源可驱动多个已声明通道；界面列出各自标签、数值和单位，并锁住相应的手动数值输入。模组OFF时不发送该通道，ON后继续发送当前采样值。采样间隔为200ms乘以当前启用映射数量，无变化不重复写；不保证覆盖默认3600虚拟秒的整段墙钟采集额度。输入轨迹达到上限时停止采集并提示重新运行，手动输入与媒体输入共用该上限。同一来源按顺序发送，不让旧请求与重启后的请求交叠。结束、隐藏、切工程/运行或准确Profile/映射改变均释放来源，重新运行需主动开启。未声明mediaInputs的旧包没有媒体能力，不隐式开启硬件。采集只提供估算信号，摄像头亮度不等于物理照度测量。

`plugin-media-inputs` 用同一个Native服务检查陌生通道、改名按键、装饰部件和15种非法声明。`media-sensors` 用媒体与系统音频替身检查多通道、反向/浮点映射、开关、权限、迟到授权、背压及释放；实际CEF以合成摄像头/麦克风验证界面到Python通路。它们不代表实体传感器或系统音频端点已验收。

## 通用声音创作窗口（dev136）

通用作者视图可选audioEditor：`{id,label,asset,action,closeAction,values,operations}`。asset只可为准确父包assets下的WAV或规范化工程resources/media/<sha>.wav；operations从trim/delete/silence/reverse/normalize/fade-in/fade-out中显式声明。宿主不猜测插件对象和槽位，apply/close均为包的opaque action，values为有界标量。资源卡可声明editIcon区分声音和绘图。无audioEditor的包不会获得领域声音管理。

平台project.audio只处理授权工程草稿或准确父包WAV，inspect返回最多1024组/声道的min/max、采样帧数及源摘要，transform要求摘要和半开整数采样帧范围，返回新资源的binary提案且不落盘。Web将该提案描述送入当前包authoring，包自行决定文件关联；二进制与文本作为同一事务应用。任一步期间项目会话/修订/文件清单/草稿变化都会拒绝旧结果。活动任务仍从原快照读声音；原包和原资源不被覆盖。


## 通用标量状态展示（dev240）

catalog 可声明 `outputPresentation.values`（最多32项）：`{id,channel,label,group?,unit?,choices?}`。channel必须引用本Profile已有boolean/integer/number/string输出；buffer/signal使用各自展示契约。宿主校验引用、类型、标签长度及choices唯一值/合法范围，不识别联网协议或板型。group由插件命名；未声明分组时使用通用“程序输出”。

choices是最多32项`{value,label}`，用于布尔、枚举或“未连接”等特殊值；匹配时显示标签，不再附加数字单位，其他标量显示原值和可选unit。界面只读显示观察中的state.outputs，未运行时为占位，结束后明确标注最终状态。输入控制不能替代实际输出。


### 设备只读备份声明（simforge.device-backup/1）

实体硬件主包可在manifest的`deviceBackup`字段声明包内`data/*.json`。未声明的包不提供备份能力，不由平台猜测芯片、按钮或下载模式。纯虚拟插件无需声明。

声明包含schemaVersion=1、protocol=`simforge.device-backup/1`、reader=`esp32-readonly/1`、label、targets和modes。targets列出本插件部署配方实际拥有的chip/flashBytes组合；目前已支持的读取传输为ESP32和ESP32-S3，1～32MiB的二次幂容量。modes为micropython和/或rom，各有id、label和guide（title、steps文字数组、after）。指引按纯文本呈现，不执行HTML、JS或外部命令；新传输需要平台实现相应通用读取适配器。

Native列举只返回验证通过且声明备份的包。开始任务由服务捕获声明和精确packageLock，渲染器不能传入地址、输出目录或自定义读取脚本。读者在探测芯片/容量后、读取备份区域前匹配targets；不匹配返回BACKUP_TARGET_MISMATCH，不发布区域镜像。服务在验证文件摘要之外再次检查芯片、容量和packageLock。目标组合只防止芯片/容量误选，不能区分使用相同芯片和容量的不同板型；实际板型和串口仍由用户确认。

备份保留于`plugins/<packageId>/hardware-firmware-backup/<backupId>/`。导出的源码和插件包不采集这里的设备记录，也不采集private-res。声明变化只影响新读取；已完成的旧备份仍按设备身份、布局和完整摘要验证，取消、损坏或未完成的记录不可用于恢复。清除缓存保留备份。
