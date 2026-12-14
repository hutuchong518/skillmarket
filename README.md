# SkillMarket · AI Agent 技能市场

一个 **好用、免费、中文优先** 的 Agent Skills 发现平台。以纯静态单页（`skill.html`）实现，无需后端，可直接用浏览器打开或部署到 GitHub Pages / Gitee Pages。

A useful, free, Chinese-first discovery platform for Agent Skills. Built as a single static page (`skill.html`) with no backend — open it directly in a browser or deploy it to GitHub Pages / Gitee Pages.

---

## 1. 界面作用 / What the interface does

这个页面用来帮助 AI Agent 使用者**快速发现、筛选并安装优质技能**。它把分散在 GitHub、Gitee、Anthropic 官方以及社区推荐中的 Agent Skills 汇总到一处，提供分类浏览、关键词搜索和一键操作。

The page helps AI Agent users **discover, filter and install quality skills quickly**. It gathers Agent Skills scattered across GitHub, Gitee, Anthropic official repos and community recommendations into one place, with category browsing, keyword search and one-click actions.

### 核心功能

- **中英双语切换**：右上角语言按钮可在中文 / English 间实时切换，界面文案、分类、技能描述全部同步，选择会记住在本地。
- **数据总览**：展示精选技能数、分类数、来源数与免费开放状态（当前收录 102 个技能、18 个分类）。
- **关键词搜索 + 热门词**：支持按技能名称或简介搜索（如 PDF、写作、游戏、MCP），并提供常用热门关键词快捷入口。
- **分类筛选**：按办公效率、文档处理、PPT 演示、设计创意、前端开发、编程开发、测试验证、浏览器自动化、游戏开发、视频动画、数据分析、内容写作、研究学习、安全审计、云服务运维、科研学术、机器人具身、元技能等 18 个分类快速过滤。
- **排序切换**：可在「最推荐」（匹配度 + 推荐指数）与「最新」（收录时间）之间切换。
- **技能详情弹窗**：点击卡片查看推荐指数（星级评分）、简介与详细说明、来源、热度、收录时间、标签，以及推荐出处原文链接。
- **一键操作**：访问技能地址、复制地址、复制安装提示词（`帮我安装{url}这个技能`）。
- **维护方式**：技能数据内嵌在 `skill.html` 的 `SKILLS` 数组中，新增或修改条目即可更新，无需数据库。

### Core features

- **Bilingual toggle**: The language button in the top right switches instantly between Chinese and English, updating all UI text, categories and skill descriptions; the choice is remembered locally.
- **Overview stats**: Shows the number of curated skills, categories and sources plus free-access status (currently 102 skills and 18 categories).
- **Keyword search + popular terms**: Search by skill name or description (e.g. PDF, writing, game, MCP), with quick links to common popular keywords.
- **Category filtering**: Quickly filter by 18 categories — Office, Documents, Presentations, Design, Frontend, Development, Testing, Browser Automation, Game Dev, Video & Motion, Data & Analytics, Writing, Research, Security, Cloud & DevOps, Academic, Robotics and Meta Skills.
- **Sorting**: Switch between "Top Rated" (match + recommendation) and "Newest" (date added).
- **Skill detail modal**: Click a card to see the recommendation rating (star score), short and full descriptions, source, popularity, date added, tags, and a link to the original recommendation article.
- **One-click actions**: Visit the skill URL, copy the URL, or copy the install prompt (`帮我安装{url}这个技能`).
- **Maintenance**: Skill data is embedded in the `SKILLS` array in `skill.html`; add or edit entries to update — no database required.

---

## 2. 界面预览 / Screenshots

### 中文界面 / Chinese

![SkillMarket 中文界面](screenshots/skillmarket-zh.png)

### English interface

![SkillMarket English interface](screenshots/skillmarket-en.png)

---

## 3. 作者信息 / Author

| 项目 | 内容 |
| --- | --- |
| 作者 / Author | hutuchong518 |
| 联系方式 / Contact | 272228000@qq.com |
| 数据来源 / Data sources | GitHub、Gitee、百度、必应、今日头条 公开仓库与社区推荐 |
| 推荐指数 / Rating | 依据 Star 数与社区口碑综合评定 |

> 数据整理自公开仓库与社区推荐，所有技能免费开放使用。
> Data is collected from public repos and community recommendations; all skills are free to use.
