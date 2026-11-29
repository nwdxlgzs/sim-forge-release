# 插件素材导出

目标的 authoring 资源条目可声明 `exportActions`，为最多八个普通 action 描述。
平台显示格式菜单，所选 action 通过准确锁定的插件 `authoring.apply` 返回导出提案。
平台不解释造型、角色、图层或其他领域文档。

提案必须包含普通只读 `view`、空 `changes`，并提供下列一种 `exportBundle`：

```json
{"kind":"zip","name":"素材","label":"可编辑素材包","extension":"art",
 "entries":{"art.json":{"text":"{}\n"},"media/image.png":{"asset":"assets/example.png"}}}
```

```json
{"kind":"file","name":"图片","label":"PNG图片","extension":"png","asset":"assets/example.png"}
```

ZIP 条目是文本或资源引用，二者只能选一项；不能包含路径、URL、代码回调或进程能力。
资源仅可来自当前工程的受管媒体，或准确主插件中的 PNG/WAV。ZIP 成员使用受限 ASCII
相对路径，拒绝大小写别名、设备名和文件/目录冲突。最多66个条目，文本每项128 KiB，
媒体总计4 MiB，归档最多8 MiB；普通素材继续沿用2 MiB上限。

`project.exportArchivePreview` 接收 sessionId、changes、selection、action、values、nonce，
以及工程 scope/baseRevision。服务执行一次插件，验证无工程修改/合成计划，解析媒体，
生成确定性的 Store ZIP 或原素材字节。回执包含 name/label/extension/kind、bytes、sha256、
各成员的名称/字节数/摘要、sourceRevision、targetRef、manifestSha256 和 processClosed。
预览不写文件，不产生编辑历史，也不保存工程。

Web 在整个窗口显示不透明的导出预览，可修改文件名并取消。确认后使用通用 Native
目录选择器的单次 selectionId 授权；renderer 不能传入 destinationPath。
CEF 验证当前窗口/代次/命令的授权，消耗 selectionId 后才向私有服务注入目录。
提交的 `project.exportArchive` 还带 fileName 和 expectedSha256。

服务重新执行导出、核对实际字节摘要，拒绝陈旧结果、非单组件名称或错误后缀。
文件先完整写入并同步临时文件，再以原子且不覆盖的方式发布；Windows 不使用
REPLACE_EXISTING，POSIX 使用同目录 linkat。已有文件、链接或并发出现的同名文件均不会
被替换。失败清理临时文件。回执提供 written/path 及与预览相同的内容摘要。

Web 同时检查当前工程会话、文件清单、未保存草稿、外部变化和包锁，防止把已过期预览
提交出去。导出的未保存素材不隐式保存到工程；后续导入仍属于插件的独立协议。
