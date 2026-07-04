[English](README.md) | **简体中文**

# 互动网页课件模板 · Interactive Lecture Deck Template

把 PPT 换成**会自己讲课的网页课件**：一条命令生成整站，内置——

- 🔊 **每页语音讲解 + 逐句字幕**（AI 写讲稿，微软神经语音朗读，全自动）
- ✅ **随堂选择题**：学生点击立刻显示对错和解析
- 🐍 **浏览器内 Python 实验**：学生不装任何软件，点 Run 就能跑真代码，还带 AI 助教
- 💬 **每页评论**：学生在任何一页留言提问，老师课后统一查看
- 📱 手机、平板、电脑都能看；发一个链接就是发了整套课件

在线效果示例：<https://courses.hopeembark.org/ai-toolbox/class-02/>（需 Google 登录）

> 整套课件是**代码生成**的：内容写在 `build.js` 里，跑一下就出整站。
> 改一处样式，所有课全部统一更新 —— 这正是它比 PPT 省力的地方。

---

## 一、快速开始（5 分钟）

需要 [Node.js](https://nodejs.org/)（≥ 18，免费）。

```bash
git clone https://github.com/<你的用户名>/lecture-deck-template.git
cd lecture-deck-template
node build.js       # 生成整站（首页 + 示例课）
node server.js      # 启动本地服务器
# 打开 http://localhost:3100 → 点进 Lesson 01
```

示例课 **Lesson 01 一页演示一种组件**（标题页、概念卡片、测验、故事+语音、
流程图、时间线、视频页、演示提示词、Python 实验……），
每页上方的注释就写在 `build.js` 的 `buildLesson01()` 里 —— 照着复制改文字即可。

## 二、写你自己的课（三步）

全部工作都在 **`build.js`** 一个文件里：

1. **改 `CATALOG`**（文件开头）：站点名、课程名、每一课的标题。
2. **复制 `buildLesson01()`** 改名为 `buildLesson02()`，把示例内容换成你的。
   每页一个 `S.push(...)`，可用的组件：
   | 组件 | 写法 | 用途 |
   |---|---|---|
   | 普通页 | `sec(sid, html, "center"?, 背景?)` | 概念、案例、作业、任意排版 |
   | 测验页 | `quizSlide(sid, 角标, 题目, 选项[], 答案下标, 解析, 备注)` | 随堂检查 |
   | 视频/外链页 | `videoSlide(sid, {...}, 备注)` | 课堂视频、工具网站 |
   | 演示页 | `demoSlide(sid, {prompts:[...]}, 备注)` | 演示 ChatGPT 等工具的提示词 |
   | Python 实验 | `labSlide(sid, 角标, 标题, 导语, 代码, 包名[], 备注)` | 浏览器内跑真代码 |

   ⚠ 每页的 `sid`（第一个参数）是评论和语音的"身份证"，**定稿后不要改名**。
3. **注册 + 构建**：在文件底部 `DECK_BUILDERS` 加一行，把 `CATALOG` 里
   对应课的 `status` 改成 `"ready"`，然后 `node build.js`。完成。

## 三、可选功能（都不是必需的）

### 🔊 单页朗读按钮（Speak）
```bash
pip install edge-tts
edge-tts --voice zh-CN-YunxiNeural --text "要朗读的文字" \
         --write-media demo-course/lesson-01/audio/quote.mp3
```
幻灯片里 `<button class="speak" data-audio="audio/quote.mp3">` 即可播放。
常用声音：`zh-CN-YunxiNeural`（男）、`zh-CN-XiaoxiaoNeural`（女）、`en-US-AriaNeural`（英文）。

### 🎧 整套课自动讲解（Listen 按钮 + 字幕）
每页由 Claude 根据幻灯片内容+备注写一段"教授讲解词"，再自动配音、生成逐句字幕：
```bash
cp .env.example .env       # 填入 ANTHROPIC_API_KEY（console.anthropic.com 申请）
pip install edge-tts
node narrate.js --deck demo-course/lesson-01
```
跑完后课件右下角自动出现 **▶ Listen** 与 **CC** 字幕按钮。内容没改的页会走缓存，重跑很快。
中文课建议 `NARRATE_VOICE=zh-CN-YunxiNeural node narrate.js ...`（并把 narrate.js 里的讲稿提示词改成中文要求）。

### 💬 评论 & 🤖 实验页 AI 助教
需要一个小后端（本仓库自带，零依赖）：
```bash
node server.js             # .env 里有 ANTHROPIC_API_KEY 时 AI 助教自动启用
```
评论存在 `data/comments.json`。**纯静态托管（如 GitHub Pages）时**这两项自动隐藏/降级，其余功能全部照常。

### 📱 二维码
```bash
npm install qrcode
npx qrcode -o demo-course/lesson-01/assets/qr-tool.png "https://你的链接"
```
然后把文件名传给 `videoSlide`/`demoSlide` 的 `qr` 参数（不带 `.png`）。

## 四、发布上线（按需选一种）

| 部署到哪 | 费用 | 评论 + AI 助教 | 怎么做 |
|---|---|---|---|
| **本机 / 教室局域网** | 免费 | ✅ 全功能 | `node server.js` |
| **GitHub Pages（自动部署）** | 免费 | ❌ 仅静态 | fork 后：Settings → Pages → Source 选 **GitHub Actions**，之后每次 push 自动重建上线 |
| **Netlify** | 免费额度 | ❌ 仅静态 | "Import from Git"，仓库自带 `netlify.toml`，零配置 |
| **Vercel** | 免费额度 | ❌ 仅静态 | "Import Project"，仓库自带 `vercel.json`，零配置 |
| **Cloudflare Pages** | 免费额度 | ❌ 仅静态 | 构建命令 `node build.js`，输出目录 `/` |
| **Render** | 免费额度 | ✅ 全功能（闲置会休眠；重新部署后评论清零） | "New → Blueprint" 指向你的仓库，自带 `render.yaml`；填 `ANTHROPIC_API_KEY` 即启用助教 |
| **VPS 云服务器**（每月 3–5 美元级） | 便宜 | ✅ 全功能 + 评论持久保存 | 见下 |

**GitHub Pages 自动部署**（推荐的第一站）：仓库已内置 `.github/workflows/deploy-pages.yml`。
fork 之后只需一次设置 —— Settings → Pages → Source 选 **GitHub Actions**；
此后每次 push 到 `main`，课件自动重建并发布到 `https://<用户名>.github.io/<仓库名>/`。

**VPS 部署**（全功能，评论持久保存）：

```bash
git clone https://github.com/<你>/lecture-deck-template.git /opt/lecture-deck
cd /opt/lecture-deck && node build.js
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env   # 可选，启用 AI 助教

# 注册成系统服务，开机自启
sudo tee /etc/systemd/system/lecture-deck.service >/dev/null <<'UNIT'
[Unit]
Description=Lecture deck site
After=network.target
[Service]
WorkingDirectory=/opt/lecture-deck
ExecStart=/usr/bin/node server.js
Restart=always
Environment=PORT=3100
[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl enable --now lecture-deck
```

要 HTTPS 域名，前面挂一个 [Caddy](https://caddyserver.com/)（自动签证书）：
`decks.你的域名.com { reverse_proxy localhost:3100 }`；用 nginx + certbot 反代到 3100 也一样。

## 五、常见问题

- **Python 实验第一次点 Run 很慢？** 正常——首次要下载 Pyodide（约几十 MB），之后有缓存。用到 numpy 等包会再多等几秒。
- **reveal.js / Pyodide 从哪加载？** jsDelivr CDN（国内一般可访问）。想完全离线，把 `build.js` 底部的 `REVEAL`/`PYODIDE` 常量改成本地路径并自行下载文件。
- **想换配色/字体？** `build.js` 开头的 `C = {...}` 调色板和 `deckCss` 全局生效，一处改全站变。
- **学生手机能用吗？** 能。测验、翻页、评论、听讲解都可以；写代码建议电脑。

## License

MIT — 随意使用、修改、分发；欢迎 Star / PR。

---

*Made with ❤️ by [Bo Shang](https://courses.hopeembark.org) · Merit Point Academy。这套模板从我给高中生上的《AI Toolbox》课程里提炼而来。*
