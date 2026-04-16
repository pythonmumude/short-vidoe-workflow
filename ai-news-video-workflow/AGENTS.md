# AI 科技新闻短视频工作流

将 24 小时内的 AI/科技新闻，自动加工成公众号长文、短视频口播稿、标题方案，并可生成语音。

---

## 工作流总览

```
新闻抓取 → 卡兹克长文 → 压缩短视频 → DBS 三件套优化 → 生成语音（可选）
```

---

## 第一步：抓取 24 小时 AI 科技新闻

**技能：** `news-aggregator-skill-main`

**触发条件：** 用户说"今天有什么新闻"、"做一期新闻"、"帮我看看AI新闻"

**执行命令：**

```bash
# 综合抓取（推荐）
python3 skills/news-aggregator-skill-main/scripts/fetch_news.py \
  --source hackernews,36kr,github,producthunt \
  --keyword "AI,LLM,GPT,Agent,OpenAI,Anthropic,DeepSeek,大模型,芯片,算力" \
  --limit 20 --deep

# 只抓英文源
python3 skills/news-aggregator-skill-main/scripts/fetch_news.py \
  --source hackernews,github,producthunt \
  --keyword "AI,LLM,GPT,Agent" --limit 15 --deep

# 只抓中文源
python3 skills/news-aggregator-skill-main/scripts/fetch_news.py \
  --source 36kr,v2ex \
  --keyword "AI,大模型,芯片,GPU,算力" --limit 15 --deep
```

**输出：** 按热度排序的中文新闻速递（Markdown 格式），呈现给用户选择。

**依赖：** `pip install requests beautifulsoup4 lxml`

---

## 第二步：卡兹克文风写长文

**技能：** `khazix-writer`

**触发条件：** 用户从新闻列表中指定了一条新闻，说"写一篇"、"用卡兹克风格写"

**核心规则：**

- **禁止标点：** 不用冒号（用逗号）、不用破折号、不用双引号（用「」或不加）
- **禁止词汇：** "说白了"、"意味着什么"、"本质上"、"换句话说"、"不可否认"
- **禁止结构：** 不用"首先...其次...最后"、不用 bullet point 罗列、不加小标题
- **必须做到：** 口语化转场、一句话自成段、文化升维、句式断裂、亲自下场感

**输出：** 1000-1500 字的公众号长文，保存到桌面。

**四层自检：** 写完后按 L1（硬性规则）→ L2（风格一致性）→ L3（内容质量）→ L4（活人感）逐层检查。

---

## 第三步：压缩为短视频口播稿

**技能：** `long-to-short-video`

**触发条件：** 用户说"压缩成短视频"、"300字版本"、"转成口播稿"

**四步压缩法：**

1. **钩子：** 第一句话让中学生听懂，用数字冲击/反常识/场景代入/提问
2. **事实炮弹：** 2-4 个数据/事件，每句控制在 20 字以内
3. **逻辑点透：** 一句话解释"为什么会这样"
4. **金句收尾：** 一个字、一个反问、一个感叹，留下记忆点

**字数：** 200-400 字（中文）

**自检清单：**
- [ ] 第一句话中学生能听懂吗？
- [ ] 有没有具体的数字或事件？
- [ ] 字数在 200-400 字之间？
- [ ] 每句话是否控制在 20 字以内？
- [ ] 有没有 AI 套话？
- [ ] 收尾有没有记忆点？

---

## 第四步：DBS 三件套优化

依次执行以下三个技能：

### 4a. dbs-hook（短视频开头优化）

**触发条件：** 用户说"优化开头"、"开头怎么写"

**诊断维度：** 独立性 / Hook / 悬念 / 可信度 / 口播友好 / 匹配度

**输出：** 10-15 条开头方案，分为素材提取、素材增补、悬念制造三类，附 Top 3 推荐。

### 4b. dbs-xhs-title（小红书标题公式）

**触发条件：** 用户说"起标题"、"小红书标题"、"帮我起个标题"

**核心机制：** 从 75 个验证过的爆款公式中匹配最适合的，按 12 类心理触发器分类：
认知冲突 / 好奇缺口 / 恐惧损失 / 身份代入 / 数字锚定 / 结果承诺 / 社会证明 / 争议挑衅 / 场景条件 / 行动号召 / 权威借力 / 互动测试

**输出：** 5-8 个标题方案，每个标注公式编号、原始爆款举例、推荐理由，附 Top 3。

### 4c. dbs-ai-check（AI 写作特征检测）

**触发条件：** 用户说"检测一下"、"有没有 AI 味"、"看看 AI 特征"

**检测范围：** 22 个 AI 写作指纹特征，按严重度分级：
- 🔴 强信号（几乎只有 AI 会这样做）
- ⚠️ 中信号（AI 高频但人也可能做）
- 💡 弱信号（需结合体裁判断）

**输出：** 逐处检测报告，引用原文 + 问题说明 + 特征编号 + 严重度。

---

## 第五步：生成语音（可选）

**技能：** `mimo-tts`

**触发条件：** 用户说"生成语音"、"读一下"、"帮我配音"

**执行命令：**

```bash
python3 skills/mimo-tts/mimo_tts.py "文案内容" "风格描述" --output ~/Desktop/文件名.mp3
```

**常用风格：**
- 科技新闻播报男声，快节奏
- 沉稳男声，纪录片旁白
- B站UP主，热情洋溢

**依赖：** 需要 `MIMO_API_KEY` 环境变量（可在 `~/.nanobanana.env` 中配置）。

---

## 安装指南

### 1. 复制 skills 到技能目录

```bash
# 如果使用 Hermes Agent（~/.hermes/skills/）
cp -r skills/news-aggregator-skill-main ~/.hermes/skills/
cp -r skills/khazix-writer ~/.hermes/skills/
cp -r skills/long-to-short-video ~/.hermes/skills/creative/
cp -r skills/dbs-hook ~/.hermes/skills/
cp -r skills/dbs-xhs-title ~/.hermes/skills/
cp -r skills/dbs-ai-check ~/.hermes/skills/
cp -r skills/mimo-tts ~/.hermes/skills/

# 如果使用 OpenClaw Agent（~/.agents/skills/）
cp -r skills/* ~/.agents/skills/
```

### 2. 安装依赖

```bash
pip install requests beautifulsoup4 lxml
```

### 3. 配置 API Key（可选，仅语音生成需要）

```bash
# 在 ~/.nanobanana.env 中添加
MIMO_API_KEY=your_key_here
```

### 4. 验证安装

```bash
# 测试新闻抓取
python3 ~/.agents/skills/news-aggregator-skill-main/scripts/fetch_news.py \
  --source hackernews --limit 5 --keyword "AI"

# 测试语音生成
python3 ~/.agents/skills/mimo-tts/mimo_tts.py "测试语音" "科技新闻男声"
```

---

## Skills 目录结构

```
ai-news-video-workflow/
├── AGENTS.md                    ← 你正在看的这个文件
└── skills/
    ├── news-aggregator-skill-main/   ← ① 新闻抓取
    │   ├── SKILL.md
    │   ├── scripts/fetch_news.py
    │   └── ...
    ├── khazix-writer/                ← ② 卡兹克长文
    │   ├── SKILL.md
    │   └── references/
    ├── long-to-short-video/          ← ③ 压缩短视频
    │   └── SKILL.md
    ├── dbs-hook/                     ← ④a 短视频开头优化
    │   └── SKILL.md
    ├── dbs-xhs-title/                ← ④b 小红书标题公式
    │   └── SKILL.md
    ├── dbs-ai-check/                 ← ④c AI味检测
    │   └── SKILL.md
    └── mimo-tts/                     ← ⑤ 语音生成（可选）
        ├── SKILL.md
        └── mimo_tts.py
```

---

## 一键触发话术

告诉 Agent 以下任意一句话，即可自动执行完整工作流：

- "帮我做一期 AI 新闻短视频"
- "今天有什么 AI 科技新闻"
- "用卡兹克风格写一篇新闻稿"
- "做一期短视频，从新闻抓取开始"

Agent 会自动按 ① → ② → ③ → ④ 的顺序执行，在每一步与你确认后再进入下一步。
