# 插件工程归档导入

目标可选声明 `importers`，每项为 `{id, name, protocol: "simforge.project-import/1", extensions: ["sb3"]}`。
声明属于准确锁定的目标 ZIP。平台不根据文件名猜测工程语义；不同格式由对应插件的
`project.import` CLI 实现。当前桥接接入可编辑的 v2 通用插件工程。

桌面端在当前工程授权范围内显示 Native 文件选择器，拒绝 renderer 提交 `sourcePath`。
服务固定所选普通文件的 SHA256、项目 revision、未保存文本快照和包锁，然后启动独立
CLI 进程。CLI 重读并核对文件摘要，移除路径，只把 `args.archive` 的名称、大小、摘要
及成员清单交给脚本。正常运行、转换和组件请求没有以下归档能力：

- `sfReadImportText(member)`：只读 UTF-8/NUL 检查的成员文本。
- `sfPrepareImportMedia(member, "image", {resolution, originX, originY})`：有界 PNG/SVG
  规范化，按可选原点填充透明边缘并输出居中 PNG。
- `sfPrepareImportMedia(member, "sound", {})`：验证并规范化 PCM WAV。
- `sfPrepareImportMedia(member, "image", {preserve:true})`：仅接收有效 PNG，保留尺寸和全部 RGBA 像素；不按旋转中心补边或重采样。该选项不能与原点或分辨率选项混用，用于可编辑素材的往返导入。

归档支持 Store/Deflate、普通目录和文件、UTF-8 标志及数据描述符；不展开到文件系统。
路径别名、链接、加密、ZIP64、重叠数据、CRC 不符和未列数据都会拒绝。归档最多16 MiB、
256成员、成员2 MiB、展开32 MiB。脚本文本读限1 MiB，最多128次成员读取和65次不同媒体
转换，规范媒体总计4 MiB；请求依旧有1秒/64 MiB脚本预算，导入可调用32次语法解析。

插件返回 `{complete, diagnostics, summary, changes, selection?}`。诊断包含 severity/message
以及可选领域位置；平台不解释领域积木。存在 error 或 `complete:false` 时 changes 必须为空。
文本提案只能写 src/programs/resources，不能删除文件或修改工程配置。媒体由 Native 单独
附加，以规范内容摘要命名，并再次验证。单次最多128个文件；所有修改经过工程快照验证。

预览不会写工程。应用前重新检查当前缓冲、revision 和准确插件/扩展可用性，应用为一次
未保存历史事务；手动保存沿用项目的冲突检查、20步历史和持久化机制。原归档保持只读。
导入器不能借此获得任意路径、进程、网络、设备或扩展跨父包访问能力。

SVG 仅支持明确的几何、描边和渐变子集；文字、嵌入图像、脚本、use、剪裁、遮罩和滤镜
会拒绝，需要原工程先转换为 PNG。平台不携带 Scratch VM 或任何格式专属解释器。
