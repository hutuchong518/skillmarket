# SkillMarket · AI Agent Skill Market

A useful, free, Chinese-first discovery platform for Agent Skills. Built as a single static page (`skill.html`) with no backend — open it directly in a browser or deploy it to GitHub Pages / Gitee Pages.

---

## 1. What the interface does

The page helps AI Agent users **discover, filter and install quality skills quickly**. It gathers Agent Skills scattered across GitHub, Gitee, Anthropic official repos and community recommendations into one place, with category browsing, keyword search and one-click actions.

### Core features

- **Bilingual toggle**: The language button in the top right switches instantly between Chinese and English, updating all UI text, categories and skill descriptions; the choice is remembered locally.
- **Overview stats**: Shows the number of curated skills, categories and sources plus free-access status (currently 102 skills and 18 categories).
- **Keyword search + popular terms**: Search by skill name or description (e.g. PDF, writing, game, MCP), with quick links to common popular keywords.
- **Category filtering**: Quickly filter by 18 categories — Office, Documents, Presentations, Design, Frontend, Development, Testing, Browser Automation, Game Dev, Video & Motion, Data & Analytics, Writing, Research, Security, Cloud & DevOps, Academic, Robotics and Meta Skills.
- **Sorting**: Switch between "Top Rated" (match + recommendation) and "Newest" (date added).
- **Skill detail modal**: Click a card to see the recommendation rating (star score), short and full descriptions, source, popularity, date added, tags, and a link to the original recommendation article.
- **One-click actions**: Visit the skill URL, copy the URL, or copy the install prompt ("Help me install the skill at {url}").
- **Maintenance**: Skill data is embedded in the `SKILLS` array in `skill.html`; add or edit entries to update — no database required.

---

## 2. Screenshots

### Chinese interface

![SkillMarket Chinese interface](screenshots/skillmarket-zh.png)

### English interface

![SkillMarket English interface](screenshots/skillmarket-en.png)

---

## 3. Author

| Item | Details |
| --- | --- |
| Author | hutuchong518 |
| Contact | 272228000@qq.com |
| Data sources | Public repos and community recommendations from GitHub, Gitee, Baidu, Bing and Toutiao |
| Rating | Based on stars and community reputation |

> Data is collected from public repos and community recommendations; all skills are free to use.
