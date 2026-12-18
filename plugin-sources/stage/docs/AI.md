# 舞台 AI

在积木、节点和流程图的「AI · 输入输出 / 语音 / 图像 / 文本 / 向量 / 模型与管理」分类添加操作；代码编程使用 `from stage import *` 中的 `ai_*` 接口。无需 API Key，推理在本机独立后台进程执行。首次调用校验并直接加载模型，运行、暂停和停止仍由舞台管理。AI 引擎的最低系统要求独立于编辑器，参照应用 ai/manifest.json；不能把新模型推理视为 Windows 7 或全部旧系统已兼容。当前舞台调用 CPU；CPU发行不携带GPU库；GPU适配保留为源码构建选项。

首页选择「本地 AI · 文字、语义与图片」示例。运行后用手动事件入口分别体验生成文本、中英文语义相似度、单行 OCR、检测 OCR、超分和恢复造型，避免一次加载所有模型。模型会自动按需加载，也可显式选择加载和卸载。

| 模型选择值 | 内容 |
| --- | --- |
| `ernie-4.5-0.3b` | ERNIE 4.5 0.3B Q4_K_M，GGUF 社区量化制品，适合轻量文本体验 |
| `pp-ocrv6-rec` | Paddle 官方 PP-OCRv6 tiny 中英文文字识别 ONNX |
| `pp-ocrv6-det` | Paddle 官方 PP-OCRv6 tiny 文字检测 ONNX |
| `bge-small-zh-int8` | BGE Small INT8约24MB，CLS池化、L2归一化，512维；旧名multilingual-embedding兼容 |
| `yolo26n` | YOLO26 Nano ONNX约9.94MB，COCO80类、640px输入、中文类别及检测框 |
| `subpixel-x3` | 240KB Sub-pixel CNN ONNX，固定 224×224 亮度输入，672×672 输出，色度插值 |

```python
from stage import *

ai_timeout(60)
print(ai_generate("你好，请介绍自己。", 64, 0.7))
print(ai_ocr("assets/ai-ocr-sample.png"))
print(ai_similarity("我喜欢小猫", "I like cats"))
picture = ai_upscale("assets/ai-ocr-sample.png")
ai_show_image(picture)
```

`ai_load(model)` / `ai_unload(model)` / `ai_loaded(model)` 管理上述模型；加载积木带名称选择。`ai_timeout(seconds)` 设置单次后台任务时限，默认 60 秒，可选 1～3600 秒；超时后的工作进程被终止，需停止并重新运行。

`ai_generate(prompt, tokens, temperature)` 返回文本。默认上下文 2048 token，提示与输出之和须在其内；当前为独立生成，无隐式聊天记录，历史对话请通过 ai_chat 的统一消息数组提供。温度 0 为贪心生成。ERNIE 4.5 0.3B 由舞台插件按模型随附模板组装消息。旧工程的 `rwkv7-g1` 选择值会在舞台插件中映射到 `ernie-4.5-0.3b`，无需重新下载旧模型。小模型的知识和指令遵循能力有限。

`ai_ocr(image)` 检测后逐行识别；当前检测后处理为轴对齐文本区域，倾斜/旋转、多栏复杂版式效果有限。`ai_ocr_line(image)` 直接识别一条文字。支持插件 `assets/*.png` 或冻结运行快照中的 `resources/media/*.png`，不读取工程之外的任意路径。单图 PNG ≤2MiB、尺寸 ≤2048×2048，快照 PNG 总计 ≤4MiB；超额素材只在调用 AI 读取它时报错，不影响普通舞台运行。

`ai_embedding(text, tokens)` 返回当前运行内的向量句柄；输入预算 2～512 token。`ai_vector_size(handle)`、`ai_vector_item(handle, index)`（从 0 起）、`ai_cosine(a, b)` 查询向量。`ai_similarity(a, b)` 直接返回两段文字的余弦相似度，范围 -1～1，并非概率。

`ai_upscale(image)` 将图片缩放为固定模型输入，返回 672×672 图像句柄，会改变非正方形图片的比例；目前不是任意原尺寸的三倍放大。`ai_image_width/height(handle)` 查询结果尺寸。`ai_show_image(handle)` 以当前角色显示结果，舞台传输预览最多 128×128；切换造型可恢复原角色。完整结果保存在推理进程，预览不代表原结果分辨率。

`ai_clear()` 释放本次运行的向量与图像句柄，不卸载模型；停止运行会结束推理进程并释放全部模型。最多 32 个向量结果、16 个原生图像句柄，请及时清理，句柄不能跨运行或存为持久资产。

模型直接位于应用 `ai/models/<模型>`，运行库位于 `ai/runtime`，无需首次展开。来源、版本、SHA-256 和许可证见工程锁清单及随包 `licenses.zip`；普通舞台启动不加载模型。

## 中英文语音（离线 CPU）

首页示例「本地 AI · 中英文语音合成与识别」包含中文朗读、英文朗读、两个声音素材转写及合成→识别→播放的完整流程。四种编程方式共用 AI 分类；不需要 API Key 或联网，也不会自动使用麦克风。

`kokoro-zh-en` 为 Kokoro v1.1-zh INT8，中英文语音合成，24 kHz 单声道，103 个音色；示例已实测编号 0 的英文音色与编号 3 的中文音色，其他编号可自行试听。`whisper-base` 为 Whisper Base 多语言 INT8，自动识别语种，输出转写文本。中英混合输入可用，但小模型可能误字、漏空格或标点，不作为高精度转录承诺。

```python
from stage import *

ai_timeout(60)
audio = ai_synthesize("你好，世界。Hello world.", 3, 1.0)
print(ai_audio_duration(audio))  # 毫秒
print(ai_transcribe(audio))
ai_play_audio(audio)            # 播放并等待；暂停和停止跟随舞台
ai_speak("Welcome to the studio.", 0, 1.0)  # 合成并播放
```

`ai_synthesize(text, voice, speed)` 返回本次运行的语音资源，`speed` 为 0.5～2，文本为 1～512 个 UTF-8 字节。长文本请分段合成；单段结果上限 2 MiB。`ai_play_audio(audio)` 适用当前运行生成且未清理的语音；舞台需要打开声音输出。结果不自动加入角色声音或工程文件，程序不自动保存；`ai_clear()` 释放插件侧结果引用，停止运行会回收引擎。

`ai_transcribe(audio)` 接收当前角色声音名称、插件内 `assets/*.wav`、运行快照内 `resources/media/*.wav`，或本次运行生成的语音。可先在声音栏目导入 PCM WAV；支持 8/16 位、单/双声道，并自动处理采样率，建议使用 16 kHz 单声道。单段最多 30 秒且文件不超过 2 MiB；PNG 与 WAV 的 AI 快照输入总共不超过 4 MiB。空白静音返回空文本，越界路径和未授权素材会拒绝。

每次运行最多生成 32 个不同语音结果，总量 16 MiB；已生成内容按摘要存于运行产物，随最近 20 次运行历史管理，不能跨工程/跨运行任意读取。语音模型可用 `ai_load` / `ai_unload` 显式加载或卸载，默认按需加载；模型任务时限沿用 `ai_timeout`，默认 60 秒，首次模型校验、引擎加载拆成两个独立任务，各自计入同一可配置时限；暂停/停止仍可响应。

语音前端参数在插件 `ai/speech.json`；平台仅提供语音引擎、受限媒体传输、任务调度与内容寻址资源。Sherpa-ONNX 2.0.3 运行库按需动态加载，Windows/Linux CPU语音和张量推理共用一套经验证的ONNX Runtime，工作任务仍在后台进程执行。模型和运行库直接分发，来源与许可证随包提供；不包含旧 espeak 数据和无用词典目录。


### 直接资源、聊天与图像分类

AI 运行库位于应用 `ai/runtime` 的共享库池；模型位于 `ai/models/<模型>`。均是普通文件，外层交付 ZIP 对 AI 文件使用 Store，启动或加载时无需解压缓存。原始上游下载归档只用于依赖准备与来源校验。各模型逐文件校验，并回传加载进度；语音、张量和文本生成由同一 broker 的独立通道同时执行，互不等待同一串行队列。Windows/Linux CPU运行库共用ORT host及对应Provider桥。

文本模型为 ERNIE 4.5 0.3B Q4_K_M。`ai_generate(prompt, tokens, temperature)` 接受普通用户文本，舞台插件按 `ai/models.json` 中的 ERNIE 对话格式组装消息。其他模型仍可使用 GGUF 内嵌模板或其已配置的模板。`ai_chat(messages, tokens, temperature)` 的 messages 是 JSON 数组，每条包含 `role`（system/user/assistant）和文本 `content`。请勿再手写 `User:` / `Assistant:` 模板。生成期间，程序输出区逐步更新文字；模型返回的 `<think>` 内容单独折叠显示。未返回思考内容的模型不会显示虚构的思考过程。

常见物体检测使用 YOLO26n（COCO 80类）。`ai_classify(image)`返回最有把握的物体英文类别，无目标返回空字符串；`ai_confidence()`返回上次最高置信度，无目标为0。`ai_classify_top(image,count)`返回最多1～20个检测物体的JSON数组，无目标为[]，同类多个物体可以各有一条。默认置信度阈值0.25，模型直接输出最多300个xyxy/置信度/类别候选，仅合并IoU>0.95的近乎完全相同框，保留最高分标签；不是开放词汇识别，也不会识别COCO之外的任意物体。RGB居中等比补边、0～1归一化、坐标反投影与类别均在插件中，Native只执行通用图片/张量操作。

输入输出类别还提供 `ask_text(label)` / `text_answer()` 进行文本交互；`ask_image(label)` 等待用户通过 Native 选择 PNG / JPEG / BMP 图片，`image_answer()` 返回当前运行的图片资源；`show_image(image)` 和 `show_text(text)` 显示程序输出。图片先按设置在 Native 解码、转正并缩小为≤2 MiB、边长≤2048的PNG，不会自动写入工程文件。仅当前运行可以访问新上传资源；终止后随最近20次运行保留，下一次运行不能借用。需要长期保留的素材请通过工程资源导入并手动保存。

```python
from stage import *
ask_image("请选择要识别的 PNG 图片")
show_image(image_answer())
show_text(ai_classify(image_answer()))
print(ai_confidence())
show_text(ai_generate("请用一句话介绍自己。", 96, 0.0))
```

### 文件与文字输入

`ask_file(label)` 打开 Native 文件选择框读取 UTF-8 文本（最多4096字节），`file_answer()` 返回内容；`ask_audio(label)` 选择 PCM WAV（最多2 MiB），`audio_answer()` 返回仅当前运行可用的资源，直接传给 `ai_transcribe`。图片同样通过 `ask_image` → `image_answer` 传给识图或OCR。`ask_text` 支持多行文字（Shift+Enter换行，Enter提交）。

选择器取消后可以重新选择，或点击“跳过此输入”继续程序。`input_cancelled()` 可判断最近一次输入是否跳过。输入输出结果按角色隔离；Scratch 的 `answer()` 继续返回舞台最近一次回答。上传和文件读取不会自动修改或保存工程，跨运行不能复用临时媒体路径。

```python
from stage import *
ask_file("选择提示词文本")
if not input_cancelled():
    show_text(ai_generate(file_answer(), 128, 0.7))
ask_audio("选择中文或英文录音")
if not input_cancelled():
    show_text(ai_transcribe(audio_answer()))
```

发布包默认仅携带CPU运行库，已有8个模型保持可用。需要GPU的发行者可按构建文档启用GPU配置；GPU与CPU使用相同插件接口和统一库池。


### 积木交互与声音

「AI · 输入输出」中的四个取值积木 `choose_image(label)`、`choose_audio(label)`、`choose_file(label)`、`choose_text(label)` 会等待输入，然后直接返回结果。可以嵌入识图、转写、文本生成的输入槽，也可先赋给变量以重复使用；跳过返回空文本，请用 `input_cancelled()` 判断后再调用模型。原来的 `ask_*` + `*_answer` 两步方式继续兼容。输入区放在舞台辅助区最前面，程序输出在其后，上传仍使用Native文件选择和运行隔离。

```python
from stage import *
picture = choose_image("选择要识别的图片")
if not input_cancelled():
    show_image(picture)
    show_text(ai_classify(picture))
recording = choose_audio("选择PCM WAV")
if not input_cancelled():
    show_text(ai_transcribe(recording))
ai_speak("你好，欢迎来到模拟工坊。", 3, 1.0)
```

“朗读并播放”合成后直接播放并等待结束；“合成语音”只返回资源，需接到“播放AI语音并等待”。舞台声音默认开启，全局静音和音量设置仍生效。浏览器若拒绝自动播放，会保留声音提示，点击舞台或“重试声音”可恢复；暂停、继续和终止同步控制实际播放器。音色编号3用于中文，0用于英文；语速0.5～2。首页“本地AI · 上传、语音与交互”配有五个可手动运行的入口。


### 按功能学习：8个完整示例工程

首页舞台编程示例前8项依次为：

| 工程 | 默认演示 | 手动入口 |
| --- | --- | --- |
| AI 01 · 模型加载与管理 | 加载、检查状态、卸载、清理 | 文本模型管理 |
| AI 02 · 文本生成与多轮消息 | 普通提示与历史消息 | 输入自己的问题 |
| AI 03 · 图像分类与置信度 | 类别、候选、置信度 | 上传照片 |
| AI 04 · 中英文文字识别 | 单行和多行OCR | 上传文字图片 |
| AI 05 · 中英文向量与相似度 | 512维向量、分量、余弦、语义比较 | 输入两句文本 |
| AI 06 · 轻量图片超分辨率 | 超分、尺寸、角色预览 | 上传、恢复造型与清理 |
| AI 07 · 中英文朗读与语音识别 | 朗读、合成、时长、播放、转写 | 上传录音、输入短文 |
| AI 08 · 上传、输入与取消处理 | 输入工作流说明 | 四种输入、两步取值与取消分支 |

每个工程包含README.md说明和源码/共享图形，可切换四种编程方式。F5运行默认演示；在图形工具中选一个手动事件，再点“执行此脚本”。各工程独立按需加载模型，不会启动全部大模型；覆盖清单为同包docs/ai-examples.json。

程序输出支持复制文字、手动关闭跟随并停下来阅读、点击“查看最新输出”恢复跟随。完成的模型加载/语音准备记录默认折叠，具体信息可展开；文本生成只显示一个流式结果卡片。模型进度名称由插件提供，平台不内置任何模型或板卡名称。

上传图片支持 PNG、JPEG、BMP，由平台 Native 解码、按 EXIF 方向转正并自动缩小为 PNG；原始媒体上限（默认 64 MiB，0 不限）、最大边长（默认 2048 px）与 RGBA 解码预算（默认 256 MiB）在全局设置的“仿真”中调整。转换后的 PNG 保持现有 2 MiB 资源/传输预算，必要时继续按比例缩小。运行时上传不导入或保存工程，模型仍按自身输入尺寸处理图片。

`ai_classify_top(image,count)`的每个检测包含COCO顺序的`index`（0～79）、英文`label`、中文`label_zh`、`confidence`、`box:{x,y,width,height}`和`imageWidth/imageHeight`。检测框采用Native规范化后的输入图片像素坐标，原点在左上角；超大上传图片会先按输入设置缩小。80类词表和中文翻译由插件携带，来源与AGPL-3.0模型许可见`ai/yolo26.source.json`、`ai/YOLO26-LICENSE.txt`。例如狗为`{"index":16,"label":"dog","label_zh":"狗",...}`。旧模型名`mobilenet-v2`和`yolox-nano`在舞台插件中映射到`yolo26n`，发布包仅带新权重。默认犬照片的署名和CC-BY-SA-3.0许可见`ai/example-image.source.json`和`ai/EXAMPLE-IMAGE-LICENSE.txt`。

运行时也可以直接在舞台消息气泡中回答、上传图片/音频/文本文件或跳过。气泡跟随提问角色，靠边时自动换位置；舞台下方的输入与完整输出记录继续保留，两个输入位置共用同一份草稿和提交状态。键盘输入不会触发舞台控制；暂停时两处一起禁用。每个角色显示最新的输出气泡，可收起，下面的完整结果不受影响。

### 检测阈值与空结果

`ai_detection_threshold(0.25)`设置下一次检测的阈值，支持代码、积木、节点与流程图，范围0<threshold<=1。`ai_detection_info()`返回JSON：model、threshold、peak（中英文类别/分数）、detectedCount、reason和summary。未运行时reason=not-run；低于阈值为below-threshold，候选完全在补边区为outside-image，检出为detected。空结果仍为[]/空字符串/0，同时在舞台输出阈值和最高候选说明。候选低分不代表识别正确；COCO80没有狼、怪物或具体游戏角色类别，不能保证任意游戏截图可检出，降低阈值会增加误报。

### 轻量嵌入模型

默认采用BGE Small 中文模型的INT8 ONNX（约23.9MB），词表及配置共约0.12MB，取CLS向量并做L2归一化，仍输出512维；不再携带原DistilUSE约137.9MB的权重与投影。既可输入中文，也可输入英文；跨语言语义对齐能力需按实际场景评估，不承诺原DistilUSE的多语言性能。`multilingual-embedding`旧模型名映射到`bge-small-zh-int8`，函数接口和512维向量接口保留。模型来源与MIT许可记录见`ai/embedding.source.json`及模型目录的LICENSE.txt。

## 自定义模型

舞台工具栏的“配置插件 AI 模型”管理外部LLM、本地GGUF和ONNX模型，设置按插件存入应用settings.json，不写入工程。密钥只由Native持有，程序使用模型ID。使用ai_use_text_model(model)或ai_use_detection_model(model)选择模型，ai_models()列出当前可用项。检测模型须配置匹配的输入宽高、输入名称、输出布局和标签；相同类别顺序可沿用插件默认标签。新增配置在下次运行生效。
