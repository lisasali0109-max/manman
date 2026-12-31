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
