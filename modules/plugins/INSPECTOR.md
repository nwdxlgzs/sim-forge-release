# 运行值观察协议

目标的runtime可选声明`inspector: "simforge.runtime-inspector/1"`。没有声明的包保持原协议；运行器返回未声明的inspector会被拒绝。平台不认识角色、硬件或变量名，只验证并展示插件提供的分组、值和回执。插件自行决定绑定、作用域、名字、类型、只读值和修改语义。

每帧可返回`inspector: {protocol,revision,groups,edits,truncated}`。revision是20位以内无前导零的十进制字符串；观察内容或可写性改变时必须变化，暂停空闲帧应保持稳定。groups每项为`{id,label,items}`；item为`{id,label,type,editable,value}`，type为int/float/bool/string/list。超长值可替换为`preview`文字并设editable=false。组身份及组内item身份不得重复，不能把显示名当绑定身份。协议限制64组、256项、64KiB，列表最多256个基础标量，文本最多4096 UTF8字节，有限数值绝对值不超过10^12，int另限int32。

Web通过既有run.input发送`{kind:"inspector",editId,revision,groupId,itemId,value}`，editId必须与inputId相同；输入最多16KiB。Native鉴权工程/会话/任务/运行实例，核查捕获的插件声明、当前暂停状态、准确revision、绑定存在、可写性和精确类型，才放入该运行的有界队列。重复inputId保持幂等。插件处理队列时必须再次检查暂停状态与revision，避免暂停/继续或单步的排队竞争；过期请求通过回执拒绝，不结束用户程序。

回执为`{id,applied,message}`，id等于editId，最近最多32项。编辑器收到applied后才表示修改成功；未确认不自动重发。修改只针对运行中的状态，不修改工程文件、源码/图形、初始值、编辑器撤销历史或不可变快照输入。最终运行报告保留最后观察值；停止后的观察在界面只读，旧任务不再接收输入。

舞台1.7提供全局数值、各角色共享值、活跃入口局部值和调用中的函数帧；最近完成入口为只读。列表修改在原列表上替换内容，保留别名引用；不同角色和函数栈的同名变量不混合。超长值只预览，超过总预算时显示省略提示。异步继续/单步导致值变化时需重新选取最新值；本契约不是任意表达式执行器、通用调试器或持久初值编辑器。
