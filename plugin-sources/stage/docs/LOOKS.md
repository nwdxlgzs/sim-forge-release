# 外观与背景

`say(text)` / `think(text)` 显示跟随当前角色的说话/思考气泡；
`say_for(text, seconds)` / `think_for(text, seconds)` 等待虚拟秒数后继续当前任务。
其他角色和事件继续运行。正时长向上取整为毫秒，最多3600秒；零或负时长立即清除。
`clear_speech()` 清除当前角色气泡。新气泡替换旧气泡，旧计时结束不会清除新气泡。
隐藏角色不显示气泡，暂停不推进时间，单步每次最多推进100毫秒至等待终点。
文本最多4096个UTF-8字节；画面限制行数并省略，完整内容保留在可访问名称中。

`go_to_front()` / `go_to_back()` 在角色之间调整图层，`change_layers(int)`
正数前移、负数后移，`layer()` 返回从0开始的角色图层。背景和独立绘图的槽位保留。
`set_ghost(number)` / `change_ghost(number)` 将虚像效果限制在0～100%，
`ghost()` 读取当前值。克隆继承虚像效果，但不继承说话内容。

工程 `resources/backdrops.json` 保存稳定ID、名称、背景色和背景图元。
创作面板点击模板会把背景添加进工程列表，可复制、重命名、移除，至少保留一个，
最多32个。导入图片也添加到列表，原有背景继续保留。动作进入统一20步撤销历史，
Ctrl+S才保存。`switch_backdrop(id_or_unique_name)` 使用代码名称或唯一显示名称，
重复名称请用ID；`next_backdrop()` 循环切换，`backdrop_name()`、
`backdrop_index()`（从0开始）、`backdrop_count()` 查询状态。
切换不重置角色位置、程序或独立矢量绘图。旧工程未带列表时从原场景生成一项。

代码、积木、节点和流程图共享这些操作及插件结构IR。外观实验室演示双角色并发、
中文多行气泡、图层、虚像与背景切换。背景事件和切换等待详BACKDROP-EVENTS.md；当前没有全套Scratch图像效果、
富文本气泡、任意Python执行或完整Scratch项目兼容承诺。
