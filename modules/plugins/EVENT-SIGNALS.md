# 插件声明的文本匹配事件

`targetDefinitions[target].eventTypes` 可含 `signal`，同时必须声明非空 `eventSignals`：

```json
[{"id":"foreign.ready","label":"任务完成","group":"外部模块",
  "filterLabel":"任务标识","defaultFilter":"first","format":"当任务 {filter} 完成"}]
```

最多64种信号。id为128字节内的唯一ASCII标识；label/filterLabel/defaultFilter/format
均为512字节内的非空无控制字符文本，group最多128字节。format仅可含 `{filter}`。
插件数据作为文本显示，不解释HTML、脚本、格式指令或二次占位符。

对应sf.program事件为 `{id,kind:"signal",signal:"foreign.ready",filter:"first",body:[]}`。
filter是512字节内的非空文本。平台验证声明与数据结构，提供事件选择、匹配值编辑、
四种编程视图、保留身份的修改和Agent编辑接口；不解释何时触发、如何匹配或如何重启。
运行和源码编解码由准确插件实现。插件卸载或声明缺失时原文保留，不能退回其他事件。

结构IR v2使用 `{kind:"signal",operation:"foreign.ready",filter:"first"}`。
Native只接受同目标、result=bool、effect=read、无attributes、唯一参数
`{name:"filter",type:"string"}` 的准确操作契约。未声明操作、错误类型、额外边沿或字段
会拒绝。该契约描述一个插件通知匹配器，不表示宿主会轮询它，也不授予外部输入权限。
旧IR v1、硬件按键/触摸/周期事件和现有图形结构保持各自声明。
