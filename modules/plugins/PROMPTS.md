# 通用运行文本输入

目标runtime可选声明`prompts:"simforge.runtime-prompts/1"`。平台按准确包锁捕获能力；未声明而返回prompts或发送prompt输入均拒绝。平台只展示有界文本表单和传输响应，不认识角色、Scratch操作或提问调度。插件拥有等待、队列、文本含义和答案存储。

每帧的`prompts={protocol,request,queued,receipts}`包含一个可回答request或null。request为`{id,owner,label,maxBytes}`，id最多128字节、owner256、label4096、maxBytes为1～4096；queued为其后0～63个请求，无当前请求时必须为0。receipts最多32项，`{id,requestId,accepted,message}`，id唯一、message最多512字节，整体24KiB。内容按普通文本显示，不接收HTML、URL、脚本或任意表达式。

响应复用run.input：`{kind:"prompt",responseId,requestId,value}`，responseId必须等于inputId。Native核工程/会话/任务/运行身份、捕获能力、当前请求身份、暂停状态及实际UTF-8字节长度；value可为空、不含NUL。已接受的重复inputId保持原幂等结果，改值重用拒绝；旧问题和过长回答拒绝。这里只表示入队，最终以插件回执accepted为准。插件处理队列时再次验证请求身份和暂停状态，避免同帧回答竞争或继续/暂停竞争把内容送给另一问题。未知/过期响应产生拒绝回执，不终止程序。

Web不自动夺取编辑器焦点，提供“定位输入框”；中文输入法composition中的Enter不提交。暂停时表单只读、提示先继续；停止/任务切换后表单移除，草稿与pending状态按runId隔离。确认回执或8秒未确认提示区别于Native入队成功。组件不写工程文件，不使用宿主输入对话框，也不让插件注入UI代码。

舞台1.9由包内StagePrompts实现最多64项FIFO，ask只挂起当前协作入口；answer为当前工作区最近确认的文本，初始空串，限1024字节。其他入口和定时继续，单步不能跨过等待；stop和克隆删除清理等待。源码/图形/IR/三图形编辑方式使用同一声明，示例由实际Native Encoder生成。回应属于本次运行输入，可出现在运行轨迹、stdout和报告；不会更改源码、初始状态或文件历史。异步AI/网络组件、带类型的多字段表单和任意脚本输入未实现。
