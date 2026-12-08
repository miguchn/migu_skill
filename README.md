<div align="center">

**中文** · [English](./README_EN.md)

# 🧰 migu_skill

#### 独立开发者 MiguCHN（小黑）的开源 Agent Skills 合集

[![License](https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-7-10B981?style=for-the-badge)](#-skills)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-8B5CF6?style=for-the-badge)](https://agentskills.io)

![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97706?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-Skill-10B981?style=flat-square&logo=openai&logoColor=white)

</div>

这里收录我在开发、写作、调研和创作中积累的 Agent Skills，持续审查、精简和改进。我也通过自己的微信公众号「**别动生产库**」分享 AI 工具与工程实践。

采用 [Agent Skills](https://agentskills.io) 开放标准的目录结构，可用于 Claude Code、Codex 等支持该标准的 Agent；具体能力取决于运行环境提供的工具与权限。

---

## 📋 目录

按首次发布倒序排列，最新在前；已有 skill 的修订不改变顺序。

| 名字 | 一句话 |
|---|---|
| 🏷️ [**chat-tidy（会话标题整理）**](#chat-tidy) | 根据会话内容整理清楚、可搜索的标题，按授权范围改名并逐条回读校验 |
| ✍️ [**natural-writing（自然写作）**](#natural-writing) | 中文稿去模板腔，保留事实、判断和作者声音；正式报告也能用 |
| 🎨 [**palette-postcard（旅行色卡水彩研究页）**](#palette-postcard) | 每张旅行照独立生成照片、水彩观察稿、档案文字和三枚源图色卡组成的收藏级研究页 |
| 🏅 [**photo-travel-badge（旅行纪念珐琅徽章）**](#photo-travel-badge) | 保留旅行照中的主体、必要环境与地标文字，重新设计成有真实金属厚度的珐琅纪念徽章 |
| 🎨 [**minimal-paper-cover（极简纸感手绘封面）**](#minimal-paper-cover) | 把照片或主题提炼成小主体、大留白、鲜明丙烯色块的纸感封面插画 |
| 🛡️ [**safe-scout（调研保险协议）**](#safe-scout) | 国产模型后端做调研时，防内容审查污染：事前隔离、事中识别、事后救援，降低会话中断风险 |
| 🔭 [**hv-analysis-lite（横纵分析法·轻量快速版）**](#hv-analysis-lite) | 想搞懂一个产品/项目/概念，丢给它，30-60 分钟出带实时来源的框架性调研报告 |

---

## 📦 安装方式

在 Claude Code、Codex 等支持 Agent Skills 的工具里，直接说：

```
帮我安装这个 skill：https://github.com/miguchn/migu_skill/tree/main/hv-analysis-lite
```

支持技能安装的 Agent 可按其安装流程处理；目标目录和权限以工具自身说明为准。手动安装示例（先 clone 本仓库并进入仓库根目录）：

```bash
# Codex、Cursor、GitHub Copilot、Gemini CLI 的通用用户级目录
mkdir -p ~/.agents/skills
cp -R hv-analysis-lite ~/.agents/skills/

# Claude Code 用户级目录
mkdir -p ~/.claude/skills
ln -s "$(pwd)/hv-analysis-lite" ~/.claude/skills/   # Claude Code 示例，软链随仓库更新
# 或 cp -r hv-analysis-lite ~/.claude/skills/
```

Agent 不支持 Skill 也没关系：把 `SKILL.md` 全文当项目规则文件或直接贴进对话使用；自动发现和工具能力取决于具体环境，效果不保证一致。

---

## ✨ Skills

<a id="-skills"></a>

<table>
<tr><td>

<a id="chat-tidy"></a>

### 🏷️ chat-tidy（会话标题整理）

> 根据内容起标题，让会话更好找。

整理含糊、编号占位、误译、直接照搬提示词或暴露隐私的会话标题。先明确范围，再读取足够的会话内容，提炼主题和可搜索关键词；清楚的标题保留，无实质内容的会话不强行命名。

默认交付可审阅的改名清单；用户已明确授权执行时，按授权范围继续。改名前检查完整 ID、当前标题和平台限制，使用平台支持的工具、API 或 CLI，改后逐条回读，报告成功、失败和未核实项。只保留必要记录，避免导出会话正文或在清单中重复敏感信息。

**适合**

- 为积累的会话标题做一次检查，先看建议再决定
- 在已授权的范围内批量整理标题，保留改前记录以便恢复

**使用条件**

- 运行环境须能列出和读取目标会话；执行改名还须有平台支持的改名能力
- 不修改会话正文，不归档或删除会话；单个标题改名无需整批审查流程

**怎么触发**

```
整理一下会话标题，先给我审核清单
用 chat-tidy 检查这个项目的会话标题
Clean up my chat titles with a review list first
```

→ [SKILL.md](./chat-tidy/SKILL.md)

</td></tr></table>

<table>
<tr><td>

<a id="natural-writing"></a>

### ✍️ natural-writing（自然写作）

> 去模板腔，保留事实、判断和作者声音。

把中文稿里绕、空、重复的表达改得自然清楚，保住作者已有的态度和情绪。文章可以轻松，报告可以正式；不靠添加亲历或虚构细节制造“人味”，也不承诺通过 AI 检测。

**能做什么**

- **保真润色**：保护数字、术语、引用、主体、否定、因果和确定性，不把“可能”改成“大概率”
- **13 类表达检查**：识别套话、黑话、翻译腔、空总结及机械节奏；按语义处理，不机械删词
- **按范围改稿**：普通润色直接去冗余；结构重写、严格保句、只审不改分别处理
- **保留作者声音**：参考样本的表达方式，不搬运样本里的经历和数据；交付前对照原稿检查信息漂移

**适合**

- 公众号、博客、帖子或报告去 AI 腔、去模板腔
- 多轮修改后，希望恢复原有语气的中文稿件

**不适合**

- 判断文本是否由 AI 生成、保证检测分下降
- 替代事实核查、逐字翻译，或修改代码与日志本体

**怎么触发**

```
帮这篇文章去 AI 味，保留我的判断和语气
这份报告太模板了，改自然一些，保持正式
用 natural-writing 润色，一句都别删
先指出模板腔问题，不改写
```

→ [SKILL.md](./natural-writing/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="palette-postcard"></a>

### 🎨 palette-postcard（旅行色卡水彩研究页）

> *“照片负责保存现场，水彩负责留下记忆。”*

把每张旅行照片分别整理成一张 2:3 竖版观察页：顶部保留高保真原照，下部把同一场景裁切、删减并重组为轻盈的水彩研究，旁边配一列克制的旅行档案文字，以及恰好三枚从当前照片重新提取的手绘色卡。整页一次生成，不做代码拼接，也不把多张照片塞进同一张海报。

**效果展示**

使用雪中角楼照片的一次生成测试结果。

<p align="center">
  <img src="./assets/palette-postcard/winter-mirror-palette-postcard.png" alt="palette-postcard 雪中角楼 WINTER MIRROR 测试结果" width="420">
</p>

**适合**

- 把旅行照、建筑、自然风景、街景、人物或旅行物件做成收藏级水彩研究页
- 需要同一系列保持纸张和排版秩序，同时让每张照片拥有独立水彩提炼与真实色卡

**不适合**

- 普通水彩滤镜、写实水彩复刻或通用配色信息图
- 多图拼贴、像素级原图排版、后期代码合成或满版装饰海报

**怎么触发**

```
用 palette-postcard 处理这些旅行照片
把这张照片做成旅行色卡水彩研究页，保留顶部原照和三枚源图色卡
Create a separate palette postcard for each travel photo
```

→ [SKILL.md](./palette-postcard/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="photo-travel-badge"></a>

### 🏅 photo-travel-badge（旅行纪念珐琅徽章）

> *“提炼不是把主体从环境中孤立出来，而是保留让地点可被认出的关系。”*

从旅行照片中找出最值得记住的视觉主体，同时保留支撑它成立的少量环境关系、代表性色彩和地标原有文字，再重新设计成金色金属边、微浮雕与珐琅填色的实体纪念徽章。输出采用 3:2 横版、小主体、大留白和深色粗麻布背景；用户需要时，还可以把地名、年份或短文字作为克制的底部收口。

**效果展示**

上方为生成的徽章，下方为原始旅行照。

<p align="center">
  <img src="./assets/photo-travel-badge/jiefangge-before-after.jpg" alt="photo-travel-badge 解放阁生成效果与原图对照" width="420">
</p>

**适合**

- 把旅行照、地标建筑、城市装置或特色景物做成有收藏感的珐琅徽章
- 希望保留主体与必要环境、原图地标文字，并按需加入底部纪念文字

**不适合**

- 扁平贴纸、2D 矢量 Logo、普通描边图标
- 完整写实场景复刻、卡通化或满版构图

**怎么触发**

```
把这张旅行照做成金属珐琅纪念徽章
保留地标和必要环境，底部写 JI NAN
Create a gold-metal enamel travel badge from this photo
```

→ [SKILL.md](./photo-travel-badge/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="minimal-paper-cover"></a>

### 🎨 minimal-paper-cover（极简纸感手绘封面）

> *“线条负责提示，色块负责成立。”*

把照片或主题中最有辨识度的主体、动作和空间关系提炼出来，删掉写实细节，只用细而轻的手绘线条与 2-4 种醒目丙烯色块重新表达。主体控制在画面的 10%-20%，其余交给粗糙白纸和留白，做出安静、克制、童趣又有封面感的小幅插画。

**效果展示**

左侧为原图，右侧为使用该 skill 生成的效果；下图将自动轮播三组测试结果。

<p align="center">
  <img src="./assets/minimal-paper-cover/examples-carousel.gif" alt="minimal-paper-cover 三组生成效果自动轮播" width="420">
</p>

**适合**

- 把旅行照、人物照、建筑或日常物件做成极简封面插图
- 只有一个主题，希望生成纸感、手绘、强提炼的视觉

**不适合**

- 写实复刻、照片转线稿、复杂满版场景
- 水彩、彩铅、蜡笔、厚重油画、3D 或光滑商业插画

**怎么触发**

```
把这张照片画成极简纸感封面
用“雨天等公交”做一张小主体、大留白的丙烯手绘插画
Create a minimal paper-textured cover from this photo
```

→ [SKILL.md](./minimal-paper-cover/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="safe-scout"></a>

### 🛡️ safe-scout（调研保险协议）

> 识别持续失败，保存进度，按平台能力恢复任务。

当模型后端的输入审查反复拒绝携带同一段历史的请求时，会话可能持续失败。这个 skill 针对已知存在此类故障的后端，或已出现对应错误证据的会话，提供内容读取与任务恢复流程：

**事前控制读取范围**：必要输出保存到获准位置，优先提取相关结构化字段；可用时由隔离子 agent 阅读长文，但不保证主会话免受影响

**事中识别**：错误签名表（DataInspectionFailed 等）+ "连续同类审查错误需排查上下文污染" 判定

**事后恢复**：停止重复失败请求 → 保存进度 → 平台支持时恢复上下文并探测 → 仍失败时交付恢复检查点，尽量减少进度损失

**适合**

- 已知后端存在输入审查故障，或出现 `DataInspectionFailed` 等对应错误的调研任务

**不适合**

- 没有对应故障证据的普通调研；抓网页或读 README 本身不构成启用条件

**怎么触发**

```
出现 DataInspectionFailed 类连续 400 时，按启用条件自动生效
也可显式说：用 safe-scout 协议做这次调研
```

→ [SKILL.md](./safe-scout/SKILL.md)

</td></tr>
</table>

<table>
<tr><td>

<a id="hv-analysis-lite"></a>

### 🔭 hv-analysis-lite（横纵分析法·轻量快速版）

> *"纵向追时间深度，横向追同期广度，最终交汇出判断。"* —— 方法借鉴自 [数字生命卡兹克](https://github.com/KKKKhazix/khazix-skills) 开源的横纵分析法。原版产出 1-3 万字 + PDF 的重型深度报告；**本版是轻量完整版：30-60 分钟、结构化 Markdown、实时来源**——小但闭环完整。要重型报告请用原版。

想搞懂一个产品 / 项目 / 技术 / 概念到底是怎么回事，丢给它就行。纵轴从诞生讲到当下、追出路径依赖；横轴把同期竞品摆上同一组维度对比；两轴交叉，给出未来路径和预警信号。全程带**证据硬规则**：一手来源优先、来源标日期、事实/推断/观点三分离、查不到就写"暂未核实"——防幻觉是这套方法的命。

**我们这版有什么不同**

- **轻量但完整闭环**：实时搜索层（最多两波：第一波 4 次并行检索，第二波只补会改变结论的缺口；学术对象才查 arXiv；现状事实看近 12 个月，历史起源用早期一手来源）→ 双轴分析 → 交汇判断 → 结构化 Markdown 交付 → 质检。完整报告仍可能需要一段时间，检索本身不再按轮数加长
- **开源项目型对象走 gh 结构化元数据协议**（stars/活跃度/license/releases），比读 README 更抗噪音——这是我们 scout 调研实战攒下的
- 路径依赖纵轴一次问透，综合阶段不重复问
- 未来路径 1-3 条视情况，不凑数
- 篇幅分级 2000-8000 字，简单对象不注水

**适合**

- 技术选型 / 开源项目调研 / 竞品分析 / 行业研究的快速框架
- 写深度稿前的素材准备

**不适合**

- 查个名词解释——杀鸡用牛刀
- 1-3 万字重型深度报告 + PDF——那是原版的活，直接用 [原版](https://github.com/KKKKhazix/khazix-skills)

**怎么触发**

```
研究一下 MoneyPrinterTurbo 这个项目
帮我做个竞品分析
这个产品到底是怎么回事
用横纵分析法调研一下
```

→ [SKILL.md](./hv-analysis-lite/SKILL.md)

</td></tr>
</table>

---

## 🌟 关于

我是独立开发者 **MiguCHN（小黑）**。这个仓库分享我在日常开发与创作中积累的 Agent Skills，关注明确的任务边界、实用的流程和可检查的结果。

我也在自己的微信公众号「**别动生产库**」分享 AI 工具与工程实践。微信搜索即可找到；欢迎通过仓库 Issue 反馈使用中的问题。

收录原则：任务明确、指令精简、结果可检查。当前 skill 的核心指令均在单个 `SKILL.md` 中；实际执行可能需要联网、图像生成或会话管理等工具，不代表所有平台均已验证。

图像类 skill（minimal-paper-cover / photo-travel-badge / palette-postcard）会处理你上传的照片，请仅在有权使用的图片上使用；含可识别人物的照片注意肖像权。

---

<div align="center">

[MIT License](./LICENSE) · 自由使用 / 修改 / 再分发

Made by MiguCHN（小黑）

</div>
