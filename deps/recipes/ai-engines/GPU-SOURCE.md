# GPU 按需源码构建

2026-11-28 起，发行默认 CPU。GPU 的 Native 接口、后端选择、共享动态加载和编译选项保留；GPU 预编译整理包、专用原始下载及旧展开缓存均不是 CPU 构建的前提。CEF/WebGL 绘制使用系统图形驱动，和这里的模型推理后端分开。

`scripts/ai_gpu_build.py` 是开发构建脚本，产品没有增加 Python/Node 依赖。`plan` 只打印命令，不创建目录、读取源码、联网或编译；`build` 才调用上游构建工具。没有自动清理功能。工作目录固定在 `build/ai-engines/from-source/<target>/<backend>/`，不用旧的 `pre-builds-deps/ai/` 展开树。

## 后端与前提

| 引擎 | 后端 | 目标 | 构建环境 |
| --- | --- | --- | --- |
| llama.cpp | CUDA | Windows/Linux x64 | C/C++、Ninja、CUDA Toolkit |
| llama.cpp | Vulkan | Windows/Linux x64 | C/C++、Ninja、Vulkan SDK |
| llama.cpp | ROCm/HIP | Windows/Linux x64 | AMD HIP/ROCm SDK、其 clang 工具 |
| llama.cpp | SYCL | Windows/Linux x64 | 先初始化 oneAPI/DPC++/oneMKL 环境 |
| llama.cpp | OpenVINO | Windows/Linux x64 | OpenVINO 开发包 |
| llama.cpp | Metal | macOS x64/arm64 | 对应架构的 Xcode/Apple SDK |
| ONNX Runtime | CUDA / TensorRT | Windows/Linux x64 | CUDA、cuDNN，TensorRT 另需对应 SDK |
| ONNX Runtime | DirectML | Windows x64 | MSVC/Windows SDK；上游构建可能获取 DirectML 组件 |
| ONNX Runtime | OpenVINO | Windows/Linux x64 | OpenVINO 开发包，先加载其环境 |
| ONNX Runtime | MIGraphX | Linux x64 | ROCm、MIGraphX 开发包 |

四个既有 CEF 目标共有 20 个引擎后端配方。NVIDIA 用户态运行库、驱动等供应商组件不伪装成可从本项目源码编译的引擎：使用 SDK，或者显式选取有分发许可的运行库。macOS CoreML 沿用现有 CPU 核心的相应能力。

GPU 库在目标系统/架构原生构建，最多两个编译任务；CPU 编辑器的 Linux 交叉编译继续使用原流程。新 GPU SDK 的最低系统要求可能高于编辑器和 CPU 基线，不能由“有编译脚本”推断 Windows 7 / UOS 或每种 GPU 均已验收。

## 使用

准备独立的上游 Git 源码目录。llama.cpp 使用锁中的提交 `171527522610996f5f0acf12334e185156ca8f44`；ORT 使用对应 profile 的版本，锁中有 sourceCommit 时按 SHA 核对，否则核对该版本 tag。`plan` 输出准确 revision。构建拒绝不匹配 HEAD 或已修改的受跟踪源码，完成后再次核对并把真实提交写入来源记录。

```console
python -B scripts/ai_gpu_build.py plan --target windows-x64 --backend llama-vulkan --source deps/sources/llama-gpu
python -B scripts/ai_gpu_build.py build --target windows-x64 --backend llama-vulkan --source deps/sources/llama-gpu --vulkan-home C:/VulkanSDK/<version>
python -B scripts/ai_gpu_build.py plan --target linux-x64 --backend onnx-cuda --source deps/sources/ort-gpu --cuda-home /opt/cuda --cudnn-home /opt/cudnn --define CMAKE_CUDA_ARCHITECTURES=86
```

`<version>` 等示例占位符须换成真实路径。先安装上游所需的编译工具及开发依赖；ORT 使用其官方 Python 开发脚本构建 C/C++ 共享库，不构建 wheel，不把开发解释器放进产品。上游 CMake/ORT 在显式 `build` 时可能联网获取第三方依赖，包括供应商组件；本脚本不下载本项目旧的巨大 GPU 整理归档。

各 SDK 使用 `--cuda-home`、`--cudnn-home`、`--tensorrt-home`、`--rocm-home`、`--migraphx-home`、`--openvino-home`、`--vulkan-home` 显式传入。oneAPI 和 OpenVINO 的环境初始化使用厂商自己的脚本。`--define NAME=value` 可重复指定 GPU 架构等 CMake 参数；不能覆盖共享 ABI 的关键约束。

默认不复制整套 SDK。需要独立分发时，重复指定 `--runtime-file /exact/path/library` 和 `--notice /exact/path/vendor-license`：只从显式文件候选中复制真实动态依赖闭包所需文件，不扫描 SDK，也不带无用静态库、导入库或头文件。SDK 的 SONAME/版本不同于原锁时，用重复的 `--external-library exact-name` 显式声明外部前提；未声明、未提供的依赖会使构建整理失败。Windows 的受限 DLL 搜索不依赖任意 PATH，非系统供应商 DLL 通常应作为显式运行库文件带入。系统 GPU 驱动仍由系统提供。

## 连接现有构建与发行

成功后生成内容身份命名的 `pre-builds-deps/sim-forge-ai-local-<target>-<backend>-<hash>.zip`，携带架构、动态依赖、ABI 分析、逐文件摘要、许可证及构建来源。经完整归档验证后才写 `deps/ai-gpu.local.json`，原来的公共依赖锁不改。

一个目标有本地配置时，GPU 构建只选择其中实际成功构建的后端，多次构建逐个添加；不会要求旧的全后端大包。没有本地配置时，显式 GPU 模式仍可使用原锁的历史预编译方案。CPU 模式完全不读取本地 GPU 配置。

```console
python -B scripts/build.py --include-ai-gpu
```

继续使用原有的目标/构建目录参数。手动 CMake 为 `-DSF_AI_GPU=ON`，手动 staging 和打包各加 `--include-ai-gpu`；Windows 主机交叉 Linux 编辑器使用 `scripts/cross_linux.py --include-ai-gpu`，其 Linux GPU 输入须先在 Linux 构建或提供匹配原锁的包。所有步骤读取同一选择，CMake 依赖和 worker 固定摘要同步生成；缺包或摘要不符拒绝打包。最终安装仍只有一套 `ai/runtime/lib`，没有新增按后端反复展开的缓存。

本地配置不进入 Git、默认源码导出或源码指纹；复制到其他机器时需一起携带对应本地产物，并重新配置/编译 worker 固定摘要。源码导出和 `prepare_source.py` 默认只列 CPU 输入；需要历史 GPU 预编译输入时显式加 `--include-ai-gpu`，避免 `--with-prebuilt` 因已清理 GPU 包而失败。

## 验证范围

本次验证编译命令矩阵、CPU 缺失全部 GPU 输入时的独立性、小型模拟产物进入共享池、缺依赖/缺 Provider/篡改包拒绝、许可证与 SDK 文件选择、源码身份检查，以及源码导出。没有在本次下载 SDK、编译大型 GPU 库或重测 GPU 推理；之前的真实 CUDA/Vulkan/DirectML 记录见 PLAN dev274，不替代新的 SDK/产物实测。

上游接口依据：[llama.cpp 固定提交构建选项](https://github.com/ggml-org/llama.cpp/blob/171527522610996f5f0acf12334e185156ca8f44/ggml/CMakeLists.txt)、[ONNX Runtime EP 构建](https://onnxruntime.ai/docs/build/eps.html)。
