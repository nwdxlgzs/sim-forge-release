# 事件入口显示与创作

可选 `condition` 事件保存 `{id,kind:"condition",test:布尔表达式,body:[]}`。四编辑方式共用条件树；Native 编辑接口为新表达式分配身份。结构 IR v2 的 trigger 使用 `{kind:"condition",test:...}`，只接受严格 bool，拒绝局部 load、函数调用及非 pure/read 操作。平台不规定采样周期、边沿或重启策略，这些由插件的语义配置和运行实现定义。事件标签/分组仍来自 eventPresentation，插件缺席时不凭空提供此能力。

目标的操作注册表可在 `targetDefinitions[targetId]` 声明事件显示规则。它只改变标签、分组与可创建入口，事件身份、输入身份与执行结构继续保存在 `sf.program`，源码及运行语义仍由目标插件拥有。旧包没有此字段时使用通用标签；没有声明的事件种类不会出现在创建列表中。

```json
{
  "eventTypes": ["start", "button", "timer"],
  "eventInputs": {
    "button": [{
      "id": "opaque-input",
      "label": "外部输入",
      "edges": ["released"],
      "group": "外部模块",
      "labels": {"released": "当外部模块完成"}
    }]
  },
  "eventPresentation": {
    "kinds": {
      "start": {"label": "启动事件", "format": "当模块就绪", "group": "入口"},
      "timer": {"label": "定时事件", "format": "间隔 {periodMs} 毫秒", "group": "时间"}
    }
  }
}
```

`eventTypes` 支持结构种类 `start/button/touch/timer/broadcast/manual/signal`。`button` 是兼容输入边沿的结构名，显示层不据此判断设备是否为物理按钮；例如按键、指针和创建信号可使用自己的标签。`signal` 提供插件声明的文本匹配事件，须同时提供 `eventSignals`，详见[信号事件契约](EVENT-SIGNALS.md)。插件仍须提供能执行声明事件的编解码器和运行时。

每个输入含稳定 `id` 与显示 `label`；可选 `edges` 限定 `pressed/released`，缺省为两种。可选 `group` 供选择器分组；`labels` 按边沿提供完整触发名称，其优先级高于种类模板。只有一个边沿时，界面隐藏无意义的边沿选择。`touch` 使用同一输入结构。每种输入最多512项，身份不得重复，边沿和标签必须对应。

`eventPresentation.kinds` 的可选字段为 `label/format/group`，只能引用已声明的种类。格式占位符按种类固定：输入支持 `{input}/{edge}`，定时支持 `{periodMs}`，广播支持 `{message}`，手动支持 `{label}`；启动不含占位符。Native在获取工作台时检查未知字段、错误类型、重复值、控制字符、未声明边沿、未知/未闭合占位符与配额，失败时保留工程源码，不提供图形工作台。

标签只作为文本渲染。用户的消息名和手动名称只替换一次，不重新解释其中的大括号或HTML。显示名称改变不修改稳定输入ID、消息ID、事件ID或源码。

平台从声明构造可搜索的创建列表。工具栏、Blockly事件工具箱、节点和流程图局部右键共用同一个列表；搜索支持多个关键词，键盘可导航。新入口体为空并选中它，可一次撤销，Ctrl+S才保存。广播接收入口尚无消息时，会在同一事务中创建消息。手动入口使用不重名的初始名称。受限工程、活跃积木草稿和已失效的选择不得写入。

舞台包提供按键按下/松开、点击角色、克隆创建、绿旗、定时、广播与手动入口的中文显示。硬件旧包继续使用原事件能力，不凭空添加新输入或手动执行能力。
