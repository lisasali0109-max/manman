# GitHub 剧本 / 分镜 Skill 调研清单

2026-12-31 调研。结论：项目可行，电影只借机制改参数，不装整套；以后做短剧再装整套 shuohao-skills。

## 推荐前 3

1. [eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) — 8159 star，Apache-2.0，2026-12-31 仍在更新。拆角色/大纲/场景道具设定/写剧本/切分镜全套，其中 novel-storyboard 管分镜+视频提示词：节拍认领对账、18 道机检门、台词秒数检查、构图量化字段、切镜规则。以后做短剧装整套；电影只借机制。
2. [ifeihong/aigc-film-studio](https://github.com/ifeihong/aigc-film-studio) — 20 star，MIT。标题/大纲/剧本→资产锁定→分镜→16-block 视频提示词+首帧图提示词→质检，专打 AI 电影一致性崩坏。star 低但定位最对口，可读其 references 一致性部分挑能并入 manman_film 的。
3. [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) — 6531 star，MIT。小说改剧本/视觉设定/分镜/生图生视频提示词/剪辑全流程。适合当对照系看技能包组织；短剧味重，只借结构不借内容。

## 其余候选简表

| 仓库 | Star | License | 用途 | 备注 |
|---|---|---|---|---|
| [lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 4289 | MIT | 漫剧全流程：指令编译、烧钱 P0 硬门禁、机检 C1~C41、3D 白模预检 | 偏 Seedance，借门禁思路 |
| [liangdabiao/Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) | 3161 | 无 LICENSE | 小说→多集剧本+分镜，Seedance 2.0 专用 | 无 license，只能看不能抄用 |
| [ChrisChen667788/wind-comic](https://github.com/ChrisChen667788/wind-comic) | 787 | MIT | 自托管 AI 视频工作室，内含 screenwriter skill：三幕、角色声音指纹、Story Bible、审稿重写环 | 完整应用，skill 可单独借 |
| [Vi7QY/screenwriter-skill](https://github.com/Vi7QY/screenwriter-skill) | 140 | MIT | 只管剧本审稿，37 条规则 | 小而专，可借审稿清单 |
| [aicontentskills/ai-video-storyboard-skill](https://github.com/aicontentskills/ai-video-storyboard-skill) | 106 | README 写 MIT，无 LICENSE 文件 | 想法→6-18 镜分镜表+可复制提示词+一致性+后期清单 | 偏 30 秒短视频 |
| [Wenhui1122/cinematic-storyboard](https://github.com/Wenhui1122/cinematic-storyboard) | 1 | 无 | 导演式分镜，每镜起始/结束状态、声音、负面约束、连续性 | 概念好，无 license 不能抄 |
| [itsmesujan/universal-ai-filmmaker](https://github.com/itsmesujan/universal-ai-filmmaker) | 0 | MIT | 5-10 分钟 AI 电影全流程：连续性台账、提示词 lint、漂移检测、QC 评分 | 结构全但无实证 |
| [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | 3839 | — | 短剧 skill 精选导航，含豆包/Seedance/可灵提示词分类 | 以后按需找，不用装 |

## 试检结论（2026-12-31）

- 序幕广播 16 字塞 3 秒：shuohao 台词秒数机检预判会拦，豆包实测广播压画面播 3.6 秒、语速赶，验证为真问题。广播可缩字，镜 1 写死全黑 3 秒。
- 豆包序幕实测 15 秒只有 3 个切点（婴儿镜 0-5.5 秒、数钱镜 5.5-11 秒、母亲镜 11-15 秒），节奏拖一档。豆包默认拖长每镜，shuohao 的快切上限正好治这个；生成段切短、镜数加密。
- 第 5 场对比：按 shuohao 规则写 26 切 101 秒，我们 26 镜约 150 秒。镜数一样时长少三分之一：变大被压到 5 秒（我们 10 秒）、起名 5 秒说完（我们 9 秒想了想才起名），情感停顿被短剧快切碾平。它节拍不漏、台词逐镜装得下、构图字段细；但没有首中尾帧和尺寸/光点/结霜/轴线锁，frame 还会提前写角色名踩起名顺序。
- 它查不出的：光点变大、母亲年龄、字幕、窗帘自己动——靠我们的垫图和文字锁。

## 电影借用（改参数，不装整套）

1. 节拍认领表：每镜声明覆盖剧本哪几拍，机检全覆盖、恰好一次、不跨场。防漏拍、台词重复。
2. 台词秒数机检：按字数算秒数（满满约 3 字/秒、大人约 4-5 字/秒），装不进镜头就拦，生成前改掉不烧额度。
3. 构图量化字段：每镜写焦距/机位/构图/视线落点/焦点/稳定性，没垫图时构图不靠猜，有垫图时与首中尾帧互校。
4. 切镜规则改参数：信息镜 2-4 秒，情感镜 5-7 秒但动作必须推进不许拖；动接动切、反应镜头、切点在台词重音或动作变化处、没新信息不切。生成段按豆包 15 秒拆分喂。

## 不用

- 竖屏短剧钩子/反转/付费点套路（电影节奏，不要莫名其妙反转）。
- Seedance/H3 协议格式与专属语法（产物不能直接喂豆包）。
- 视频正文禁人名（豆包靠名字认人）。
- 15 秒段、每切 2-5 秒硬上限原参数（借机制改参数）。
- 无 license 仓库的文本（只能看思路）。

## 以后做短剧

短剧/漫剧是以后考虑方向。真做短剧时再装整套 shuohao-skills（更新快，现在装的版本到时也旧了）：15 秒段、快切、段尾钩子、节拍机检全对口。

## 声音统一（2026-12-31，Seed-VC 放弃后调研）（2026-12-31晚定版：方案1生成时锁声）

### 定版结论（用户2026-12-31晚拍板：先方案1）

- **方案1（优先执行）：生成时锁声。** 生成原声质量最好，后期换声本地小模型走不通。做法已写进电影 skill「声音锁」一节并同步仓库 `film/SKILL.md`：每角色逐字声音描述块（满满3岁奶声慢速、乖乖软慢短句、盖子短硬、姐姐9岁、父母30岁左右、店主夫妻、人贩子笑眯眯、广播女声），每段提示词必带对应块并写「同上一段同一嗓子」；同场相邻段同号生成；每角色选最稳段为音色标准段；验收逐句听音色漂移，用户确认才算过。
- **Seed-VC 本地：出局。** 安装卡在依赖+模型大下载并弹数据发送批准卡，跑25分钟未装完；用户叫停，半成品目录（3.0G，实际释放约1.6G）已删，不再本地装。
- **OpenVoice V2 ONNX：实测出局。** 66MB装载顺利、转换约5秒一句、时长节奏不变，但用户听合成视频评“很差，像在水里说话一样”。数据（基频350Hz接近参考394Hz）好看没用，听感定生死，不再推。
- **备选（方案1压不住漂移再试）：** 云端 Seed-VC（上传一句转一句、不用装，质量高一档）；Genie-TTS 克隆重配（约621MB CPU可跑，但台词重念改节奏口型）。

### 调研记录（定版前，保留备查）

Seed-VC 半成品已删（目录 3.0G，实际释放约 1.6G）。它卡在依赖+模型下载大、弹批准。以下按本机条件筛：无显卡、4 核、7GB 内存，保留台词节奏只换音色优先。

### 当时首选（已实测出局）：OpenVoice V2 音色转换器 ONNX 版

- 原理正对口：把已有录音（豆包生成的台词）换成参考音色，保留原话和时序，不重新念，口型节奏不动。猫台词同理，源音频是人声台词、参考是定版猫声。
- 只需转换器，不要 MeloTTS 底座：官方转换器权重 131MB；社区 ONNX 版 fp16 共约 66MB（converter 64.3MB + ref_encoder 1.6MB），int8 约 33MB。依赖只有 numpy + onnxruntime + soundfile + soxr，不装 torch，不会重演 Seed-VC 的大下载。
- CPU 可行：前馈模型无自回归，社区实测 4 核 CPU 转换 5 秒音频约 0.23 秒（ONNX 版）。MIT。
- 用法：每角色定一条干净参考音（满满/乖乖/盖子各一条），每段生成后抽出台词逐句转换再拼回。参考音 5-30 秒干净人声。
- 风险：输出 22.05kHz；官方仓库依赖老（Python 3.9 钉版），所以走 ONNX 版不走官方安装；中文转换质量需先拿一句实测再全量。

### 备选

| 方案 | 大小 | CPU | 方式 | 判断 |
|---|---|---|---|---|
| GPT-SoVITS + Genie-TTS（ONNX） | 模型约 230MB + 资源 391MB | i7 首句 1.13 秒 | 克隆配音重念 | 质量好但重念改节奏口型，作重配备选 |
| sherpa-onnx Kokoro 中英 | int8 约 126MB，103 音色 | 4 核实时 | 固定音色 TTS | 无克隆，选固定音色给配角/广播可用 |
| sherpa-onnx ZipVoice | 约 158MB | CPU | 克隆 TTS | 中英克隆重念，备选 |
| KittenTTS | nano 25-56MB；克隆版 492MB 需约 6GB 内存 | CPU 实时 | TTS/克隆 | 小模型无中文克隆，克隆版内存贴上限，不优先 |
| RVC | 推理件约 360MB+音色模型 | 推理可，训练要显卡 | 换音色保节奏 | 每角色要 10 分钟素材训练，本机训不动，排除 |
| so-vits-svc | 约 2GB 级 | 训练 6GB 显存 | 唱歌换声 | 偏唱歌、环境老、AGPL，排除 |
| CosyVoice2-0.5B | 约 4.9GB | CPU 慢于实时 | 克隆 TTS | 太大，排除 |
| IndexTTS-2 | 约 5.9GB | 需 6-12GB 显存 | 克隆 TTS | 太大且非商用授权，排除 |

（旧结论已被上方定版取代：OpenVoice实测出局，方案1生成时锁声优先，云端Seed-VC与Genie-TTS备选。）
