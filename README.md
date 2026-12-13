# playbook

智码航提示词工具集(Claude Code 插件)。

## 技能

### prompt-optimizer

把一句没说透的话整理成可直接发送的提示词,固定三步交互:

1. **消歧**:原话有实质歧义时,出选择题让你选定读法(末项"其他"可自由填写);
2. **两道选择题**:覆盖最影响产出的两个未述维度,每道末项"其他"可自由填写;
3. **纯拼接**:原话 + 你的各次选择拼成成品——不扩写、不套模版、不加角色、不编造背景;
4. **交付选择**:成品出来后你选——直接让当前会话照着执行,或自行复制发给目标对象。

面向所有工种,成品可直接发送。

### five-sentence-brief

把一件要办的事按"五句话说清楚"补全成任务简报,同样全程零猜测:

1. **槽位盘点**:我要做什么/给谁用/解决什么问题/基于什么资料/交付成什么样——已说的按原文归位;
2. **只问空槽**:缺的槽位出选择题(末项"其他"可自由填写),明确跳过的整行省略、绝不代填;
3. **五行拼装**:固定骨架 + 你的原话与选择,零扩写零编造;
4. **交付选择**:直接让当前会话照简报执行,或自行复制发送。

### four-part-prompt

把要交办的一件事补全成"目标/背景/输出要求/边界约束"四段式结构化提示词,同样全程零猜测:

1. **槽位盘点**:目标/背景/输出要求/边界约束——已说的按原文归位;
2. **只问空槽**:缺的段落出选择题(末项"其他"可自由填写),明确跳过的整段省略、绝不代填;
3. **四段拼装**:固定骨架 + 你的原话与选择,零扩写零编造;
4. **交付选择**:直接让当前会话照提示词执行,或自行复制发送。

分工:只想把现成一句话理顺 → prompt-optimizer;站在自己角度把要办的事按五句话说清楚 → five-sentence-brief;要一份面向接收方、写明输出要求与边界约束的结构化提示词(或点名四段式)→ four-part-prompt。

### digital-human-video

文本 + 目标时长 + 人像图 → 数字人口播视频(火山引擎·即梦AI):

1. **先出脚本**:分镜表 + 成本表,此轮不花钱;数字人默认只出镜开场收尾,中段用零成本图卡;
2. **确认硬门**:拿到你明确的"开做"才调用计费接口;
3. **制作**:TTS → OmniHuman 数字人 → ffmpeg 竖版合成,显式 AI 角标 + 隐式 aigc_meta 双标识;
4. **交付**:成片路径 + 实际成本。发布一律人工,不在技能内。

肖像须本人授权(或为 AI 合成形象),未确认不制作。

### zmh-short-video-pipeline

智码航短视频采用三步主流程，并提供一个可选评论步骤：

1. **文案确认 → 音频 → Git 推送**：技能先展示将被逐字转成语音的完整文案，等待用户明确确认；确认前不生成试音，确认后用免费 TTS 归档 MP3/WAV，自动核验通过即提交本期文案、音频和核验记录并推送，读回远端验证；不启动视频生成；
2. **源视频＋辅助素材 → 正式发布包**：用户交回做好的口播视频，并为每期提供一份截图、录屏或示意图（三选一即可）；要求继续后，技能按讲解安排素材插入，保持口播声音连续，加完整字幕、关键词高亮与适量轻动效、AI 角标，默认只保留口播音轨、不加 BGM，完成三版封面、质检、正式归档和四平台物料，停在 `PACKAGE_READY`；把成片与视频号物料交给用户手工发布，本步不上传任何平台。
3. **成片确认 → 三平台发布**：用户确认成片可用并要求继续第三步后，技能只发布抖音、B站、YouTube，验证公开 URL 并回填状态；视频号始终排除，抖音默认同步今日头条，YouTube Shorts 使用独立 9:16 图片。三平台公开核验后，在同一会话当天按本机配置把本期登进站外登记表（只做纯插入）；登哪几张表、怎么写由使用方写在 `~/.config/zmh-short-video-pipeline/offsite-registry.local.md`，不进本仓，本机没配置就跳过并在最终回复里说明。
4. **明确要求 → 平台评论（可选）**：只有用户明确说“继续第四步”“给平台加评论”或同等意思，才对已有可靠公开 URL 的平台发送锁定评论、确认公开可见、尝试置顶并回填状态。第三步发布后默认停止；用户说不需要评论时记为 `COMMENTS_WAIVED`，不再追问或补做。

选辅助画面时优先用可溯源的实际画面（官方视频片段、官方图片、真实界面截图或录屏），图卡留给关键数字和口径；默认人物口播路线仍以用户提供的那一份素材为准，不自行额外下载。符合 [实拍素材＋图卡路线的适用条件](skills/zmh-short-video-pipeline/references/storyboard-motion.md#71-适用条件与路线选择) 时，经用户确认改走该路线：拆解参考样片；每次下载官方素材前取得同意，并按素材权利记录写明权利依据，没有依据就改用图卡或暂停受影响平台的发布；每段官方画面不超过 3 秒并标注来源（这是剪辑规矩，不是授权依据）；不需要在 PC 生成人物镜头。

Claude Code 中可显式调用 `/zmh-short-video-pipeline`。第二步固定交付发布包并停止；只有用户确认新成片可用并启动第三步后，才发布抖音、B站、YouTube，第三步结束后不会自动发表评论。第四步必须另有明确指令。用户说视频不行、要重做或“等我做好了再发”时，旧包立即停用，必须等新源片重新走完第二步（实拍素材＋图卡路线不等新源片，按意见重剪）。用户明确说只预览、只发部分平台、私密、定时或不需要评论时，以本轮指令覆盖默认值。每个已授权步骤完成后默认自动 commit / push 本期文件并核验远端，无需另发口令：第一步音频，第二步成片与发布包，第三步发布记录，第四步另获明确授权后的评论记录。部分平台审核中或受阻时，也归档真实结果；只生成本地、不提交或不推送等本轮明确指令覆盖默认。只提交本期改动，保护原有修改与暂存区，不夹带无关待推送提交，不强推；Git 不扩大平台发布或评论授权。

### digital-human-video-init

配置上面那个技能的凭据:火山 API 密钥、可选豆包 TTS、素材服务器,写入 `~/.config/zmh-dhv/env`(600),用假 task_id 做零成本连通性验证。首次使用或换钥时跑一次即可。

### marketing

对营销站按 SEO/GEO/SEM 任务清单做扫描与整改:

1. **双向核对**:线上 `curl` 实态 + 仓库源码,每条结论带证据(URL+状态码、文件路径:行号);
2. **四类判定**:已达标 / 可自动整改 / 需人工 / 不适用;
3. **只改代码层**:metadata、JSON-LD、sitemap、llms.txt、内链、埋点等;部署、投放、第三方发布一律列待办;
4. **固定结构报告**:自动完成 / 等你确认 / 需人工 / 清单之外的发现 / 已达标项。

**首次使用需填站点档案**——⚠️ **必须放在插件目录之外**:

```
mkdir -p ~/.config/zmh-marketing
cp skills/marketing/references/sites.md ~/.config/zmh-marketing/sites.local.md
chmod 600 ~/.config/zmh-marketing/sites.local.md
```

按模板填入你的站点仓库路径、线上 URL、部署方式、收录渠道等。

技能按 `~/.config/zmh-marketing/sites.local.md` → 本技能目录 `references/sites.local.md` 的顺序取第一个存在的。
**别放技能目录里**:装成插件后技能是从 `~/.claude/plugins/cache/<插件>/<版本>/` 加载的,而 `*.local.md`
被 .gitignore 挡在版本库外、永远进不了缓存,放那儿等于没放;就算从仓库直接跑,下次 `plugin update`
换版本目录也会连它一起丢。服务器地址、衡量 ID、密钥位置这类信息只写在 local 文件里,不会进版本库。

### SEO 技能组(六件,2026-11-05 版)

SEO / GEO 的通用工作方法,技能本身中性、不带任何品牌、站点数据和口径条款;各站自己的情况写进「站点档案」。六件分工互不重叠,各自 description 里写明了让位对象,直接说要做的事即可,不用点名技能:

| 技能 | 管什么 | 自带脚本(Node 18+,无第三方依赖) |
|---|---|---|
| `seo-keyword-research` 关键词研究与筛选 | 找候选词、看五个指标、清洗分类(意图 × 属性 × 范围 × 热度)、聚类打分,交付带来源和日期的关键词表;B2B 料号词、中文词、AI 搜索问题集 | `kw_table.mjs` |
| `seo-keyword-mapping` 关键词布局与站点结构 | 一页一个主题、关键词—页面对照表、站点层级与导航、主题集群、内链;诊断和处理抢词、重复页 | `map_check.mjs`、`click_depth.mjs` |
| `seo-audit-remediation` 诊断与整改 | 全站或单页体检,沿抓取→收录→排名→展示→点击→转化六环找卡点,问题按 P0–P3 定级;技术 SEO、结构化数据;整改方案、本地预览、上线核对、按同一评分表复测 | `seo_measure.mjs`(`--render` 需本机装有 Chrome)、`build_report.mjs` |
| `seo-tdk-page-elements` TDK 与页面要素 | 标题、描述、H1–H3、网址、alt、锚文本;中英文写法、批量模板、低点击率诊断 | `tdk_check.mjs` |
| `seo-content-writing` 页面与文章撰写 | 选题;按搜索意图写分类页、产品页、文章;E-E-A-T 与证据;AI 辅助写作的边界;可被 AI 引用的写法;审稿;更新与合并 | `draft_check.mjs` |
| `seo-analytics-reporting` 数据分析与报告 | GSC、必应、百度、GA4 的统计口径与对账;涨跌诊断;周报月报、KPI;询盘归因;AI 搜索监测;改动效果复查 | `gsc_queries.mjs`、`ratio_ci.mjs` |

一般顺序:选词 → 定词归哪页 → 写标题描述和正文 → 体检核对 → 看数据写报告。抢词由「诊断」发现定级、「布局」定处理方案、技术实现回到「诊断」;改完由「诊断」同尺复测,第 28 / 56 / 90 天的平台数据复查交给「数据报告」。

**首次使用先建站点档案**:让 AI「按技能里的站点档案模板,和我一起填一份本站的站点档案」,模板在每个技能的 `references/site-profile-template.md`;填好的 `站点档案.md` 放在站点工作目录,不放插件目录。每个技能都附同一套共用附录(`seo-basics.md` 原理与底线、`glossary.md` 术语、`offsite-links.md` 站外与外链、`site-profile-template.md`),逐字节相同,改一处要同步六处。`agents/openai.yaml` 是 Codex 侧的中文显示名,Claude 用不到、留着无害。

和旧版的关系:`seo-audit-remediation` 由 2026-10-28 版升级而来,名字不变——定级从三级改为 P0–P3,新增技术 SEO、结构化数据与各引擎抓取收录检查,评分表升到 v2(关键词密度不再计分,字数改为内部口径、阈值可在站点档案里设),关键词布局和写作细节移交给对应的新技能。用旧版打出的分和新版不可直接比较。

和 `marketing` 的分工:`marketing` 是按清单扫自家营销站、能改代码的直接改;SEO 技能组是方法,管怎么选词、布局、写、诊断和看数。

## 安装

```
/plugin marketplace add ZhiMaHang/playbook
/plugin install playbook@playbook
```

## 回归测试

改完 SKILL.md 后跑:

```
bash evals/run.sh          # 全部用例
bash evals/run.sh 消歧     # 按名字过滤
```

每个用例 = `evals/cases/<名字>/prompt.txt`(输入) + `rubric.md`(判分标准);脚本无头跑真插件、haiku 判分,全 PASS 退出码 0。只覆盖首轮行为,多轮交互(回"都行"、拒答、部分作答)仍需手测。

## 本地开发测试

不发布也能装,任选其一:

```
claude --plugin-dir /path/to/playbook          # 直接加载,免安装
/plugin marketplace add /path/to/playbook      # 走完整市场流程
/plugin install playbook@playbook
```

## 维护方与配套公开资源

本仓库由[智码航](https://zhimahang.com/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=home)维护。配套的在线免费工具、模板与实测数据：

- [AI 爬虫放行自查](https://zhimahang.com/tools/ai-crawler-check/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=crawler_check)：粘贴 `robots.txt`，浏览器本地检查 14 个抓取器是否放行
- [llms.txt 在线检测与生成器](https://zhimahang.com/tools/llms-txt-generator/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=llmstxt)：粘贴现有 `llms.txt` 跑 8 项规范体检，或按规范一键生成并下载（本地计算）
- [GEO 监测题库自测生成器](https://zhimahang.com/tools/question-set-builder/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=qset)：选行业模板起草 15～20 道分层监测题，导出标准 8 列 CSV（本地计算）
- [网页 AI 可引用性快检](https://zhimahang.com/tools/geo-page-checklist/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=geochecklist)：粘贴 HTML 源码或文章草稿，本地跑 10 项直出、结构、Schema 与合规快检
- [GEO 资料下载（CSV 模板）](https://zhimahang.com/resources/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=resources)：题库模板、周报样例、发布登记与整改清单模板
- [中文 AI 引擎信源月榜](https://zhimahang.com/data/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=data)（开源数据集：[ZhiMaHang/chinese-ai-engine-sources](https://github.com/ZhiMaHang/chinese-ai-engine-sources)）
- [引见 YinJen](https://zhimahang.com/tools/yinjen/?utm_source=github&utm_medium=readme&utm_campaign=playbook&utm_content=yinjen)：覆盖 12 个 AI 引擎的品牌可见度监测平台
