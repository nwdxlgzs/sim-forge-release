# 插件代码分析与编辑器模式

通用插件的目标定义可声明 `languageServices.cli`。代码语义来自准确锁定插件的 `language.analyze` CLI；平台负责快照、进程隔离、结果校验和 Monaco 投影。此接口不挂载宿主文件、不执行正在编辑的用户源码，也不保证插件实现了完整语言服务器。

```json
{
  "languageServices": {
    "cli": {
      "protocol": "simforge.language/1",
      "languages": [{
        "id": "example",
        "label": "示例语言",
        "extensions": ["example"],
        "operations": ["sync", "complete", "hover", "signature", "definition", "references", "symbols"],
        "editor": {
          "keywords": ["let", "if", "else"],
          "lineComment": "//",
          "brackets": [["(", ")"], ["[", "]"], ["{", "}"]]
        }
      }]
    }
  }
}
```

每目标最多8种语言；ID为不超过32字节的ASCII标识符，名称不超过128 UTF-8字节。每语言1～8个扩展名，只含小写ASCII字母和数字，最长12字节，目标内不能重复；py/c/cc/cpp/cxx/h/hpp保留给原有后端。`sync`必须声明，其他操作可省略，未声明的操作不会注册对应编辑器提供器，也不能经Native请求调用。分析仅用于`src/`下声明后缀的文本文件。

`editor`可省略，只接受上述三个键，不能传正则、前端JS或任意Monarch规则。关键词最多128项、不重复、每项为不超过64字节的ASCII标识符；行注释是1～8字节可见ASCII标点；括号最多8对，每个开闭符为1～4字节可见ASCII标点且各不重复。未声明括号时采用`() [] {}`，显式空数组表示不提供括号。平台还提供基础数字、单/双引号字符串和操作符着色；这层字面量着色不等同语义解析。Monaco内部模式由包锁、目标和语言身份组合，插件只使用自身的原始ID。工程切换释放旧语法、配置和提供器；升级锁定Monaco版本时应核验注册/释放适配器。

CLI请求的`args`包含`protocol`、`targetRef`、`packageLocks`、原始`language` ID、`operation`、`path`、`files`和零起始UTF-16 `position`。`files`是本次捕获的同一语言文本快照，每文件最多128KiB、最多128文件、合计1MiB。行尾和表情的列必须按原快照计算；不能把宿主路径当成URI返回。

返回严格包含`result`和`diagnostics`。`sync`的result为null；补全为`{isIncomplete,items}`；定义/引用为`[{uri,range}]`；hover为`{contents,range}`或null；签名为单一`{activeSignature:0,activeParameter,signatures}`或null；符号为平面数组。诊断为`[{uri,diagnostics:[{range,severity,message,code?}]}]`。范围中的`start/end`均是`{line,character}`。URI只能为快照中的`file:///workspace/src/...`，禁止命令、任意宿主/外部/库URI、附加动作与未知字段。最多256补全/符号、1024导航位置、16参数；完整返回最多512KiB，并继续遵守插件解释器的时间和内存限制。

分析不保存文件、不增加编辑历史。接受补全形成普通未保存编辑。会话、工程、源码、模型或准确包锁变化后，异步旧结果会被丢弃。缺包的工程保留原文件，不能调用已移除插件的分析。

实际可参考Lua包的目标定义与`cli/language.lua`；它复用受检解析器而不运行用户代码。测试使用临时陌生语言包验证平台边界，测试包不会随产品发行。
