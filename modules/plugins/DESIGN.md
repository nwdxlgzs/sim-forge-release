# 通用插件与工程目标设计

状态：2026-11-13 分阶段实施。容器、解释宿主、工程目标及快照基础已实现并专项通过；通用工作台/二维视图/运行契约与首个舞台包已接入，Windows dev76已完成核心/桌面/正式解包验收。下文为持续扩展设计，完成范围与限制以README及实际测试为准。PLAN 13.99 为实施顺序，IDEA.MD 保持只读。

## 平台职责

dev83组件首增量：`plugins/<manifest-id>/extensions/*.zip`使用通用simforge.extension/1容器与simforge.components/1协议；目标主动声明组件ABI。packageLocks仍为唯一精确锁列表，主包第一，最多8个组件；派生selected/extensionLocks不是新配置权威。宿主验证和组合类型/接口，插件CLI负责领域编解码与分派。纯标量表达式每次在独立QuickJS上下文计算；没有父资源/全局、Date、随机或持久状态，64MiB/1秒/32KiB/父deadline有界。组件声明和参考通过准确extensionLock进入语言服务及Agent，未知组件ID无需宿主分支。具体已交付范围见舞台docs/EXTENSIONS.md；异步/联网/AI/WASI组件尚未实现。

sim-forge 模拟工坊管理工程、文档/四种编辑方式、文件事务、任务生命周期、资源加载、受控解释引擎、通用输入/渲染传输与 AI 工具授权。插件提供目标、领域操作、图形工具箱、编解码器、运行逻辑、场景、示例、文档和语言资源。硬件是领域能力之一，不是工程存在的前提。

依赖方向为 `project/contracts/archive/process → plugins → domain adapters`。通用插件模块不能 include hardware、知道板名、强制硬件模型或引用固件备份。服务在组合根连接插件提供者、工程和任务。旧硬件包先通过独立适配器暴露通用目标；保留其现有严格校验和专用 runtime，不能降低旧校验以便塞入舞台。

## 包和目标

应用同级 `plugins/<manifest-id>/<main>.zip` 接纳通用与硬件包，每个父目录只有一个主包，扩展位于该父目录 `extensions/`。开发输出也为项目 `plugins/`，开发参考 `hardware/`、源码 `plugin-sources/` 和真实备份独立。发现与摘要保护规则见 LAYOUT.md。

通用包复用 Store ZIP 读取和摘要核验，但不复用 HardwareDefinition。包必须完整锁定所有文件，具有独立 id/version、宿主 ABI、目标列表、权限/资源预算及显式 CLI 入口。目标包含名称、精确身份、工程模板、支持语言/编辑方式、操作契约、可选场景/运行能力。可视场景、物理设备与编译部署分别声明；空目标、重复/冲突身份和无效入口不可选。

首版只开放已经实现并验证的能力；未知能力可以保留描述，但不得使目标看起来可运行。文件、网络、设备、宿主进程都不因安装 ZIP 获权。资源按包摘要和成员路径访问，不返回任意本机路径；插件不能注入任意 HTML/React/脚本到特权页面。

## 工程兼容

manifest v1 继续由硬件适配路径解释，原文件不静默迁移。manifest v2 使用精确 targetRef 和 packageLocks，允许没有 hardware/scene.json，场景路径和格式由所选目标定义。通用事务层保留未知文件和描述数据；领域校验由被锁定目标提供。创建、读取、保存和运行均需校验目标/包锁，不能仅校验目标字符串。

缺包、摘要变动或新版本语义不能复用旧授权；打开保源且只读，明确说明缺什么。工程入口、程序表示和运行快照不依赖板卡引用。快照固定目标、运行器、编解码器、资源与输入配置，后续编辑不改变当前运行。

## 运行与观察

任务层负责进程、开始/停止/取消、时限、输入序号、快照身份、日志和20步运行历史。插件运行器接收固定工程和有界输入，产生带运行实例身份的领域状态/事件。通用传输不能要求 boardInstanceId、RGB、OLED 或只有 A/B 两个按键。硬件适配器继续验证现有硬件观察协议；舞台使用独立场景协议。

舞台包的逻辑在本地受控解释工作进程运行，首个引擎优先复用已内置 QuickJS-NG；不引入产品 Node.js/宿主 CPython。网页渲染场景和反馈键鼠，不能成为用户程序拥有本地权限的入口。具体调度、并发/广播等待、输入边沿、随机种子、帧率与限额须先确定契约并写行为对照，再连接长期运行任务。

## 舞台与编辑

舞台/角色/造型/背景/声音/画笔等为插件领域数据。平台只提供经校验的通用2D资源、变换、层级、文字和音频/输入通道。舞台插件提供领域操作及对这些通道的映射，不能在main.tsx按插件id加入角色模拟分支。

先交付可运行的角色移动、外观、键鼠事件和消息示例，再逐步多角色资源编辑、声音、画笔、碰撞与克隆。四种编辑方式共享明确可表达的语义及程序身份；每角色独立程序和变量作用域。现有 sf.scalar.checked/1、sf.values.checked/1、sf.events.cooperative/1 并不自动具有 Scratch 的类型转换/角色语义，不能借相同积木名称承诺等价。

首版模板和运行代码由包拥有，移除包必须连带移除可选目标/示例/领域积木，平台仍可启动并保留工程文件。用一个陌生测试插件覆盖无舞台、无硬件的目标，验证平台没有第二组固定目标白名单。

## 必须穿透的调用点

| 当前入口 | 所需边界 |
| --- | --- |
| schemas/project.schema.json、project.cpp、snapshot.cpp | manifest版本分派、通用目标/可选场景；保留v1 |
| Projects::supported/create、project.boards | 通用目标目录/精确锁，旧板接口兼容 |
| hardware::Package、package_workbench | 通用包完整性与领域adapter分离 |
| tasks.cpp、worker/main.cpp、simulation-client | 目标提供运行器/输入/观察，物理部署单独能力 |
| codecs.cpp、program registry、language资源 | 编解码与语言能力按目标注册，保留来源锁 |
| project-home/main/workbench/preferences | 按能力选择视图和命令，名称模拟工坊 |
| Agent上下文/工具、desktop资源scheme、stage/package脚本 | 通用契约来源、原生授权、插件资源和打包 |

## 验收证据

无 hardware 包启动→选择舞台→创建→积木编辑→运行→键鼠响应→停止→手动保存→关闭重开，必须真实 CEF 通过。进一步覆盖四方式支持范围及拒绝保源、多角色事件、包移除/冲突/锁变动、取消和时限、编辑器快捷键冲突、只读/中文空格目录和精简PATH；旧五硬件Profile继续回归。最终增量经完整发行门禁打ZIP，上限5档。Windows、Linux/macOS、实板各自记证据。

## 官方行为参考

- Scratch VM：每个target（角色或舞台）保有自己的积木AST。https://github.com/scratchfoundation/scratch-vm
- Mind+官方功能预览：实时模式、舞台/角色、每角色程序与广播。https://mindplus.dfrobot.com.cn/yulan
- Mind+无硬件入门：角色、绿旗、保存/打开工程。https://mindplus.dfrobot.com.cn/mp2/GettingStarted/UserTutorialCoding/01-say-hello/

上述用于核对体验范围，不把复制品牌素材、.sb3任意导入或引入上游完整产品作为本阶段结论。


## 运行值观察与暂停修改

可选simforge.runtime-inspector/1是通用观察协议，平台只识别有界类型/分组/回执及暂停修订；角色、函数帧、变量身份、别名和修改语义由插件运行器拥有。Native按本次准确插件锁捕获能力，在run.input鉴权和队列内验证；插件再次拒绝排队竞争。观察与编辑仅作用运行状态，不能借变量修改写工程或执行任意表达式。舞台1.7和独立custom-language夹具分别验证，具体契约见INSPECTOR.md。监视字段不替代程序IR语义。

## 插件语义与公共结构 IR

可选codecs.ir声明simforge.structured-ir/2、包内profile路径及workspace能力；Native完整性校验并在工作台返回精确语义配置。sfValidatePortableIR只做有界结构/绑定/类型契约检查，不执行IR、不提供文件/网络/设备权限，也不证明跨语义等价。sf.ir/2与sf.ir-workspace/1独立于旧硬件v1；工作区单元隔离、消息通道显式绑定，领域路由策略仍归插件。舞台1.8在编解码和启动实际降低并校验，消息按该IR分派；逆适配重新降低作全结构比较，不能丢失声明或改变求值次序。具体配置与未实现范围见舞台docs/IR.md。新增workspace.* CLI与program.*一样固定准确targetRef/packageLocks，包括组件锁。QuickJS全请求1秒/64MiB不变，只有声明workspace的runtime.start可解析32份源码，其余维持8次，防止原角色容量与解析额度不一致。

通用输入请求由runtime.prompts声明simforge.runtime-prompts/1，平台按准确运行/请求身份、暂停和UTF8额度接受响应，最终以插件回执确认。表单不抢焦点，composition Enter不提交；等待/排队/答案语义留给插件。不能将该文本能力当Agent任意输入或网络权限。详PROMPTS.md。

二维声音通过可选scene.audioState提供当前声部、虚拟时钟和暂停标记，平台只做有界校验与媒体播放投影。角色音量、重复播放/停止及协作等待属于插件；声音设备/播放许可失败不影响原生程序。延迟载入、静音恢复和单步按当前时刻定位，不回放过期事件。旧audio事件继续兼容，两协议互斥，详AUDIO.md。
