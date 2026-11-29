# 启动性能与中性交付

## 本轮定位

首页原本静态引入了代码、图形编辑器和场景实现；全局主题还间接引入 Blockly。插件 ZIP 即使内容相同，同一同步操作中也会反复完整读取。CEF 在创建窗口前还提前校验并捕获全部板卡图形和插件素材。

现在首页仅加载平台和目标目录。编辑器、语言服务和场景按需加载；积木主题不再把 Blockly 带入全局主题。首次加载有局部状态提示，已经访问过的图形编辑器继续保留挂载状态，避免切换时丢失草稿。

`archive::ReadScope` 只在一个同步操作内复用经过完整校验的不可变 ZIP 捕获。操作结束后，下次仍重新读取；同大小、同修改时间的替换不能复用旧捕获。缓存有条目和字节上限，不依赖文件名或修改时间授权插件。

CEF 的硬件图形和插件媒体在第一次对应资源请求时捕获，不阻塞首页的窗口创建。AI、设备和语言工作进程维持按需启动。

首次启用或强制验证 `--ignore-gpu-blocklist` 的一分钟 WebGL 检查独立于正常首页加载；性能优化不跳过这项验证。

本机 dev.286 对照：静态启动 JS 从 5,289,585B 降到 792,080B（约 85%）；三段初始化合计从 2888.3ms 降到 2222.0ms，其中插件 2432.9→2019.1ms、工作台模块 218.8→29.4ms。CEF 采样点包含异步状态与资源查询，单次 captureMs 为 4640.2→4942.2ms，未据此声称完整冷启动已提速。实际桌面仍有其他活动窗口，未清系统缓存；这属于同机功能与阶段对照，不是独立性能基准。完整原始数据随本机验收报告保留。

## 编译和发布隐私

`SF_NEUTRAL_BUILD` 默认启用：MSVC 使用 `/experimental:deterministic` 配合 `/pathmap`，并使用中性的 PDB 路径；GCC/Clang 使用文件路径前缀映射，Clang 也映射调试编译目录。`__FILE__`、断言和调试记录使用源码树的中性位置，不记录构建者的工作目录。

自编第三方同样处理：WASM 配套 C++ 运行库和 Linux llama/ggml 使用前缀映射；OpenSSL 的版本信息会直接记录编译命令与安装目录，因此交叉配方使用相对工具/源码路径、中性安装前缀及 DESTDIR 暂存，curl 单独映射源码前缀。旧缓存没有中性构建标记时会重建。Linux CPU 核心 r2 保留同一 ORT 字节和 ABI，共享 pin 随整理归档更新。

内部 WORKMEM 不进入 SRC-REL 或 Git 源码归档。历史公开验收记录的本机路径已替换为中性变量，应用发布元数据也执行相同处理。用户 settings.json、私有资料、密钥文件和固件备份继续排除，不修改用户保存的配置。

发布脚本在写正式归档前扫描实际发布文件及内层 ZIP，检查当前构建目录、用户目录/账户标识和 API Key 字面量。报告仅包含文件名和问题类别，不输出匹配到的私密值。第三方许可证、作者归属和公共测试证书保留。

```powershell
python -B scripts/release_privacy.py source --report build/test-results/source-privacy.json
python -B scripts/release_privacy.py runtime --directory build/runtime-dev93/windows-x64 --report build/test-results/runtime-privacy.json
node scripts/tests/web_startup.mjs
```

编译日志、CMake 缓存和测试运行记录仍是本机开发资料，源码导出和发布包均排除这些文件。扫描结果针对本次实际输入和产物，不代表修改 Git 历史或删除本机开发资料。

清理目录时参照根目录 `CLEANUP.md`，不要把设备备份当作编译缓存。
