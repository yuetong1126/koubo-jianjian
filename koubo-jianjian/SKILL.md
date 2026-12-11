---
name: koubo-jianjian
description: 在 ChatCut 里把口播/出镜讲话视频做「干净版」剪辑——按音频包络粗剪、修转写错字、去重复和气口、出字幕、按台词定位插静态图片、抽帧复查、导出成片和 SRT。不定风格、不做动效卡片、不做信息卡、不做白板圆圈、不做音效床和 BGM。用户说「精简版剪辑」「干净版口播」「koubo-jianjian」「只剪一下不要动画」「去气口去重复导出字幕」，或已有视频只要一份 SRT 时使用。不用于花式动效/信息卡/白板风/高级感干货风（那些用 whiteboard-koubo 或 premium-talk-edit），不用于无人声视频，不用于纯 AI 生成视频。
agent_created: true
---

# 口播剪辑 · 干净版（无风格、无动画、无音效）

只保留口播剪辑里「剪」和「出字」的部分。成片只有四样：人声、字幕、按台词位置插入的静态图片、SRT 文件。**不定风格包、不做**动效卡片、信息卡、白板、圆圈、音效床、BGM、花字。用户要那些时，说明本技能不覆盖，改走 `whiteboard-koubo` 或 `premium-talk-edit`。

## 开工前

1. 当前对话能调用 `mcp__chatcut_desktop__*` 工具（如 `get_active_project`）就算连上。工具没出现时，不要自己写脚本去连；请用户确认 ChatCut 已打开登录，然后新开对话。连不上如实说，不要假装连上。
2. 收齐三样：① 视频文件路径；② 要不要插图片，若要，每张图片路径 + 配哪句台词（或第几秒）+ 停留几秒；③ 输出要什么（成片、SRT、还是两者）。缺哪样只问哪样。
3. **画布固定 9:16、1080×1920、30fps，导出固定 1080p**（本人 2026-12-11 最终拍板：不管原始素材多大或多小，成片一律 1080p——为了对外分享时傻瓜化，别人拿到照着跑，不用每次判断素材）。画布和导出分辨率都写死，用户没别的说法就按这个，不要问「要不要定风格」——本技能不定风格。**素材方向用 ffmpeg 现测，注意旋转标记**：`ffmpeg -i` 的 `Video:` 行显示的是编码宽×高，若带 `Display Matrix: rotation of 90/270 degrees`，实际显示方向要把宽高对调（例：编码 3840×2160 + 旋转90° = 显示 2160×3840 竖屏）。本人的原相机素材都是竖屏，别预设「横转竖」。原生 4K 竖屏素材缩到 1080p 画布是缩小、画质好；低清素材（如 544×960）放到 1080p 画布是插值放大，交付时如实说明即可，不要再问用户要不要调档位。
4. **脚本自带**：本技能 `scripts/` 目录里已内置粗剪要用的 6 个脚本（`words_from_raw.py`、`envelope.py`、`islands.py`、`build_cut.py`、`measure_mix.py`、`timeline_words.py`），全部只用 Python 标准库，不依赖别处。用**本技能目录下的绝对路径**调用，不要去找 `premium-talk-edit`。开工前确认这 6 个文件在；缺了如实说、停下来，不要自己写脚本替代。Windows 上跑脚本前先设 `PYTHONUTF8=1`，Python 命令可能是 `python` 或 `py`。音频转换要 `ffmpeg`，没装先问用户。
5. 路径一律从工具返回里取，不要自己拼。写文件用宿主自带的文件工具，不要用 `python3 -c`、heredoc、`cat >`。

## 流程（8 步，按顺序做，每完成一步给用户一句进展）

### 1. 核对素材、定画幅
- 画布固定 9:16、1080×1920、30fps，人物脸在中上部、正对镜头。素材自带硬字幕要先说明。
- **素材方向先测**（`ffmpeg -i <file>`）：看 `Video:` 行宽×高，并检查有没有 `Display Matrix: rotation of 90/270 degrees`——有就把宽高对调才是实际显示方向。例：编码 3840×2160 + 旋转90° = 2160×3840 竖屏（本人原相机素材就是这种）。别只看编码尺寸就判定横屏、也别说「横转竖」——画布固定竖屏，素材缩进去即可。
- `create_project` 带 `compositionWidth:1080`、`compositionHeight:1920`、`openWindow:true`——用户习惯看着剪辑界面自动填充，漏这个参数窗口不弹。
- 不套风格包、不装 mg 组件库（这是干净版和两套风格技能的根本区别）。

### 2. 人声粗剪（音频包络法）
- `push_asset` 传视频 `filePath`。音频会自动转写；不要跳过。转写是云端识别、会上传音频，开始前跟用户说一句；用户要求本地/不上传时改走本地 ASR，不要偷偷上传。等转写跑完再往下。
- `words_from_raw.py` 转写逐词 → `words.json`；`envelope.py` 生成音频包络 `env.json`。
- `islands.py list env.json --words words.json --from T0 --to T1` 找切点，岛内要硬切用 `islands.py fine`。**剪辑点只从音频包络取**；词级时间可能偏 ±0.5 秒，只当「这附近说了什么」。
- 写选条表 `pieces.json`（留哪几遍、删哪几段），`build_cut.py --track V1` 生成 `cut.json`/`adds.json`，铺到 V1。
- 导出一次音频，用 `measure_mix.py --src-env env.json --cut cut.json` 核对声音偏移。
- `timeline_words.py <projectPath> --words words.json -o tl_words.json` 生成成片上的逐词时间；之后每改一次人物片段都要重跑。
- **铺时间线必带源标题**：往 `timeline.md` 写 `[sN]` 行前，`## V1` 下面必须有一行 `### <视频文件名>`（跟 library 文件名一致），否则 `apply_script` 报一堆 "Unknown transcript source (missing) / SCRIPT_REFERENCE_INVALID"。`[sN]` 行从 library/*.md 用程序逐字提取，别手抄。
- **冗余处理**：重复的句子、卡壳、说错重来（要理解意思，机器删不了）——先列给用户确认留哪句，再用 `read_script` 生成 `timeline.md`、把要删的字词 `~~划掉~~`、`apply_script` 提交；填充词和长停顿用 `clean_script` 机械删（默认删「呃」+ 把超 250ms 停顿压到 250ms）。`clean_script` 不删「额/呢/啊/嗯」和重复句，别答应「所有废话一键清空」。
  - **这一步由小崔通读判断，不花 ChatCut 积分**（区别于 AI 合成换话/生成，那些才扣 generationCredits）。「去重≠免费」的说法要掰正：AI 通读判断不额外扣 ChatCut 积分。
  - **判断边界**：只删「同一意思连说两遍」的纯重复；「还有我的小停顿，还有我的小重复」这类列举两项的不算重复，删了丢意思，保留。通读再看，别按字面相同机械删。
  - **必须逐字全扫，别只挑扎眼的**：首轮去重曾只删了最显眼的 4 处，本人看片后发现「都自动化/全程自动化」「放到对应的时间点上/时间点上」这类夹在句子中间的连说重复还留着。逐句读完整转写，一个词一个词过，别凭印象挑。转写串字（如「时时间点上」多一个「时」）也在这步用 `~~` 划掉。
  - **改前重拿最新版**：`clean_script` 之后 `read_script` 得到的 timeline.md 是按词切开的（`[sN@M]` 每行一个 clip，不再是整句 `[sN]`），别拿最初 17 段的旧版去改，会 "String not found"。
  - **删词后的连锁坑**：`apply_script` 删词→台词前移，但**图片轨 V2 不会被它动**（工具原话 "Tracks without transcript ... Script leaves as they are"）→ 图片会跟台词错位。正解：去重后 `find_transcript` 重新定位台词帧，`edit_item` 的 `updates` 把图片 `startFrame` 挪到新帧。**每做一次去重都要重新对齐图片**，不是只在第一次；连续两轮去重会把台词累计前移上百帧，图片必须跟着重定位到最新帧。字幕卡会自动重排（removed/trimmed/moved），但重点色 inline span 和字幕位置不丢，抽帧确认即可。
  - **验证删词看 SRT，不看 captions JSON**：`apply_script` 提交后，读 `project.chatcutproject/captions/*.json`（转写库原始卡）仍显示**旧文字**——脚本是在时间线的卡片引用上做 removed/trimmed，不改底层库。别据此误判"没删成功"。正解：导出 SRT，在 SRT 文本上搜重复词，计数为 0 才算删干净；注意区分"重复词"和"正常同名词"（如「自动化工具」里的「自动化」不是重复）。
- **错别字分两种，不要混**：机器认错的字（声音对、字幕错，如「活/火」「今年50/戒尿不湿」）→ `manage_transcript action:"fix"`，`FIX [sN]: wordIdx -> "新词"`，`preview:true` 先验证再提交，只改文字不动声音；本人真说错、要换成说对的那句 → 这是 AI 合成替换，本技能不做，如实告诉用户要花成本或重录，**绝不把「改字幕文字」当成「改了他说的话」蒙过去**。

### 3. 内容对照表（先定图片位置，不核对）
- 动手插图片前，按口播逐段列一张表给用户确认：**口播原话 → 画面出现哪张图 → 停留几秒**。讲到几个具体东西就逐个出现。
- 这一步只**定**位置，**不核**时间——图片还没插进去，没得核。核对放到第 6 步。
- 用户没给图片就跳过这张表，直接往下。

### 4. 字幕
- 项目没有字幕就先开启（`edit_captions` 的 enable）。
- 字幕文字跟着第 2 步修过的转写走；到「跨刀词」位置查叠字，按语义通读再改一次同音错字（`read_captions` 读、`edit_captions` 改）。
- 样式设在轨道上，不要逐条改；用户没指定就用默认干净样式，不套信息卡动画模板。
- **默认字幕样式：白字＋黑边＋加粗**（本人 2026-12-11 定的）。用 `edit_captions` 的 `action:"batch"`、`edits:[{action:"set_track_style",trackId,style:{color:"#ffffff",strokeColor:"#000000",strokeOpacity:1,strokeWidth:6,fontStyle:{variant:"normal",weight:"700"}}}]`。描边固定 `strokeWidth:6`、`strokeOpacity:1`（2 太浅、4 仍浅、6 为本人确认的合适值；画布固定 1080p，不再有别的档位）。设完抽帧确认字没被黑边吃掉、黄字仍清楚。
- **重点词变色：不是机器自动识别。** plain 模板的 `rendersKeywords` 是 `false`，`set_card_emphasis` 标了也画不出来。真要给词上色，只能用 `set_card_span_style` 对具体词设 inline 颜色：`edits:[{action:"set_card_span_style",cardId,spans:[{text:"词",style:{color:"#FFD700"}}]}]`。
  - **只用黄 `#FFD700` 一种重点色**（本人 2026-12-11 改定：红色 `#FF4D4F` 取消，不再区分主题/问题两类颜色）。
  - **反复标**（本人 2026-12-11 改定，推翻 v1 的"只标首次"）：同一个核心词反复出现就反复标黄，不要只标第一次。重点是"哪些词算核心"，由小崔通读判断。
  - **重点由小崔通读全文挑，不是本人原话**：交付时明确列出标了哪些词，让本人复核、可增删；不许写成"本人定的重点"。
  - 拿卡片 ID 不用分页 `read_captions`：直接读项目工作区 `.../project.chatcutproject/captions/<captionsItemId>.json`，`[0]["cards"]`，每卡 `tokens` 的 `text` 拼起来就是卡文，用完整卡文精确匹配再取 `id`。
- **字幕位置：固定 top=1370**（本人 2026-12-11 画红线指定）。字幕落 y1377–1433、距抖音底部遮挡区起点 y1440 仅 7px、贴边——这是本人明确要的位置，不要自作聪明上移；只如实提醒遮挡风险。
  - 操作：`edit_captions` 的 `action:"batch"`、`edits:[{action:"update_track",trackId,layout:{left:81,top:1370,width:918,height:73}}]`。`update_track` 的 trackId 只能放 edits[] 里，放顶层或塞 json 都会报 "must NOT have additional properties"。
  - 用户若再发截图指定位置：用 PIL 量出字幕文字中心与红线中心的截图 y，换算比例 = 1920 / 截图高，新 top = 红线中心y×比值 − 字幕高/2(约36)。
  - 改完抽帧确认字幕底部不越过 y1440、且不盖住脸。
- 抽帧复查用 `preview_timeline` 的 `views:["viewer"]` + `viewerFrames:[...]`，平台遮挡区检测是 `measure:{platform:"douyin"}`（platform 放 measure 里，别放顶层）。

### 5. 插图片
- 按第 3 步定好的位置插：`push_asset` 传图片 `filePath`，`type:"image"`。
- 用 `find_transcript` 按台词找时间线帧位置（可一次传最多 50 句批量查）；用户给的是「第几秒」直接换算帧号 = 秒 × fps。
- `edit_item` 的 `adds` 把图片放到时间线：`type:"image"`、`assetId`、`startFrame`、`durationFrames`（= 停留秒数 × fps，没说就默认 3 秒）。放到画面上层的新轨道，不盖字幕。
- **⚠️ 图片默认撑满全屏、会把人脸盖掉 85%~99%**（实测：`fit:"contain"` 也按画布比例放大）。插完必须接着用 `updates` 把它缩成画中画：`width:420`（约画布39%）、`left:600`、`top:480` 放右侧，人脸只挡 26%~39%、不挡字幕。注意 width/height 被原图比例锁死——只传 width 让 height 自动算，别同时传两个（报 "violate the locked aspect ratio"），要强行拉伸才加 `keepAspectRatio:false`。缩完抽帧看人脸和字幕都没被盖。
- 按图片文件名配台词时：文件名就是线索（如「自动剪辑.png」配「自动剪辑」那句），但要先看一眼图片内容对不对得上，别只凭名字盲插。

### 6. 抽帧复查（这里才核对图片时间）
- `preview_timeline` 抽帧确认：图片是不是出现在该出现的地方、停留够不够、有没有挡住字幕和人脸。不对就调 `startFrame`/`durationFrames`。
- 同时查字幕/图片/脸之间有没有互相遮挡、文字有没有重复。
- **中途检查只抽帧，不要反复导出成片来看**。

### 7. 验收交付（成片）
- `export` 用 `format:"video"`、`resolution:"1080p"`、`fps` 跟项目走（30），返回 `{outputPath, taskId}` 后用 `track_progress` target `export` 等渲染完成，再把路径给用户，不要在渲染完之前当成品交付。分辨率固定 1080p、与素材原始尺寸无关——原生 4K 素材是缩小，低清素材（如 544×960）是插值放大，如实说明即可，不要再问用户要不要改档位。
- 导出后再过一遍：人声完整、字幕无错字、图片到位。**诚实列出没验证到的部分**。
- 不跑 `premium-talk-edit` 的 `final_check.py`——那个验收单依赖 `cues.json` 和 `bed.wav`（音效），本技能没有音效，套不上。

### 8. 导出 SRT
- `export` 用 `format:"subtitles"`、`subtitleFormat:"srt"`，默认导出到 `Videos/ChatCut`，用户指定路径就传 `outputPath`。文件名按口播主题起，不要用「Untitled」。
- 用户只要 SRT 时：不导视频、不动时间线，避免多做。

## 硬规矩

- 不定风格、不套动画、不加音效/BGM——用户要这些时说清本技能不覆盖，转 `whiteboard-koubo` 或 `premium-talk-edit`。
- 成片只有四样：人声、字幕、静态图片、SRT。
- 画布固定 1080×1920、导出固定 1080p，与素材原始尺寸无关；别人拿到不用判断、照着跑。
- 剪辑点以实际说出来的话为准，脚本里有但没说的不要加。
- 改字幕文字 ≠ 改他说的话。「人说错了」必须单独说明，不静默合成、不静默改字冒充。
- 需要用户判断的事（留哪句、图配哪句、停留几秒、要不要本地不上传）先问再做；机械的活（去填充词、压停顿、导 SRT）直接做。
- 中途检查只抽帧，不要反复导出成片。
- 不要删除文件，要替换就覆盖写。
- 失败、阻塞、需要重试时，用简体中文说清发生了什么、下一步是什么。
