# ORT 共享策略

Windows/Linux CPU 发行将通用推理与 Sherpa 语音所需的 ORT 合并为同一份核心及相匹配的 shared-provider 桥。`deps/ai-runtime.lock.json` 明确记录共享关系，并固定原 CPU/语音归档身份。输入变更时拒绝沿用旧兼容结论，需重新核对、测试和更新策略。

语音工作进程仍独立，以便取消、资源回收和隔离前端的工作目录；多个进程使用同一组安装文件，不再各自携带不同版本的 ORT。原始语音归档仍作为可重建的开发输入，其未采用的 ORT 文件不进入安装资源。逐文件固定摘要、动态依赖闭包及许可证校验继续生效。

依据是 ORT 的公开 C API 兼容约束；这不意味着不同版本的 Provider 可以任意替换。来源：[ORT C API 兼容规则](https://github.com/microsoft/onnxruntime/blob/main/.github/instructions/c-api.instructions.md)、[官方兼容说明](https://onnxruntime.ai/docs/reference/compatibility.html)。代码只对审核过的 CPU 语音消费者应用共享规则，不把 CUDA/DirectML/OpenVINO 等 Provider 与不同构建的 ORT host 混用。同摘要的 GPU host 仍由原有共享池去重。

Windows 使用现有 1.32.0 CPU 核心，实际中英/混合 TTS、ASR、向量与语音混合任务回归通过。Linux 使用同版核心，继续保持应用原有 glibc 2.28 基线；检查实际动态依赖和包内容，不冒充 Linux 运行实测。

macOS 的现有开发输入暂不改变：x64 通用核心为 1.22.1，与语音配套版本不同；ARM64 的系统版本与实际语音兼容验证也尚未完成。不为少一个文件而未经验证替换已有可用范围，后续在 Mac 构建/验收时再合并。

dev278 清单中的运行库总量：Windows 从 72,191,616B 到 54,287,488B，减少 17,904,128B；Linux 从 75,675,153B 到 48,648,544B，减少 27,026,609B。模型不受影响。这是全部 AI 运行库统计，不是单个 ORT 或整个安装包大小。
