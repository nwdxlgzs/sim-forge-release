# 离线语音运行库与模型

固定输入和整理产物见 `deps/ai-speech.lock.json`、`deps/ai-models.lock.json`。开发工具使用已有 Python/Node；最终产品只运行 C++ 后台进程和插件 JS，没有宿主 Python/Node 依赖。

运行库选用 Sherpa-ONNX 2.0.3 官方 C API 库。Windows/Linux 发行与通用推理[共用同一 ORT 核心](ORT-SHARING.md)；macOS 开发输入暂保留上游配套 ORT。四个目标：Windows x64、Linux x64、macOS x64/arm64；CPU 按需载入。原语音库 glibc 最高 2.17，共用 ORT 后 Linux 发行继续使用应用原有的 2.28 基线。Mac 仅准备依赖，不代表已交付或实测 Mac 编辑器。

```text
python scripts/ai_speech.py fetch --target windows-x64
python scripts/ai_speech.py prepare --target windows-x64
python scripts/ai_models.py fetch
python scripts/ai_models.py prepare
```

`--mirror` 仅替换传输路径，仍校验锁定字节数和 SHA-256。原始模型 tar.bz2 只选取固定成员，准备为 pre-builds-deps/models 下的普通文件，不生成模型ZIP。Kokoro 仅带 ONNX/音色/词表/词典/许可和小型规则文件，不带 v2 已忽略的 espeak 或旧 dict 目录；Whisper 只带 INT8 encoder/decoder、tokens 和 MIT 许可。模型分别约 183 MB、161 MB（十进制字节计），上游运行库下载约9～11MB，准备后为普通动态库。

平台语音 ABI 是 `speech.prepare/load/unload/synthesize/recognize`；插件提供模型家族、成员路径和前端配置。平台不依据板子/舞台名称分支。语音与通用 tensor 模型分属独立进程，运行库文件共用，工作进程可被父任务取消；所有媒体仅来自冻结快照、准确插件包或本次生成结果，不开放任意文件路径。

定向实测：`scripts/tests/speech_models.mjs`、`scripts/tests/stage_speech.mjs`；归档来源校验：`scripts/tests/test_ai_speech.py`。生成示例素材后用 `plugin-sources/stage/development/build-speech-example.mjs <sf-plugin-cli>` 重建示例图形。许可、来源及二进制 ABI 分析随模型/运行库目录和应用 licenses.zip 分发。
