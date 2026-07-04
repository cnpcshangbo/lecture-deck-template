**English** | [简体中文](README.zh-CN.md)

# Interactive Lecture Deck Template

Replace static PPT slides with **web-based lecture decks that can teach themselves** — one command generates the whole site, with:

- 🔊 **Per-slide voice narration + synced captions** (AI writes the lecture script, a neural voice reads it — fully automated)
- ✅ **In-slide quizzes** — students tap an answer and instantly see right/wrong plus an explanation
- 🐍 **Python labs in the browser** (Pyodide/WebAssembly) — students run real code with zero installs, with an AI teaching assistant beside the editor
- 💬 **Per-slide comments** — students ask questions on any slide; you review them after class
- 📱 Works on phones, tablets, laptops. Sharing one link ships the entire lesson.

Live example (a real high-school AI class built from this stack): <https://courses.hopeembark.org/ai-toolbox/class-02/>

> The whole site is **generated from code**: your content lives in `build.js`, and `node build.js` rebuilds everything. Change a color once — every lesson updates. That's why this beats maintaining 15 PPT files.

---

## Quick start (5 minutes)

Requires [Node.js](https://nodejs.org/) ≥ 18. No npm install — there are zero dependencies.

```bash
git clone https://github.com/<you>/lecture-deck-template.git
cd lecture-deck-template
node build.js       # generate the site (home page + demo lesson)
node server.js      # serve it locally
# open http://localhost:3100 → click into Lesson 01
```

**Lesson 01 demonstrates one component per slide** (title page, concept cards, quiz, story + speak button, flow steps, timeline, video/link page, prompt cards, in-browser Python lab, …). The matching source in `buildLesson01()` inside `build.js` is heavily commented — copy a slide, change the text, done.

## Writing your own lessons (3 steps)

Everything happens in **`build.js`**:

1. **Edit `CATALOG`** (top of the file): site name, course names, lesson titles.
2. **Copy `buildLesson01()`** → rename to `buildLesson02()` → replace the demo content with yours. One `S.push(...)` per slide, using these helpers:

   | Helper | Signature | Use for |
   |---|---|---|
   | Generic slide | `sec(sid, html, "center"?, background?)` | concepts, cases, homework, anything |
   | Quiz | `quizSlide(sid, kicker, question, options[], correctIdx, explanation, notes)` | in-class checks |
   | Video / link | `videoSlide(sid, {era,title,feature,desc,link,qr,posterText,posterGrad}, notes)` | clips, tool sites |
   | Live demo | `demoSlide(sid, {kicker,title,intro,prompts[],link,linkLabel,qr}, notes)` | ChatGPT-style prompt walkthroughs |
   | Python lab | `labSlide(sid, kicker, title, intro, code, packages[], notes)` | run real code in the browser |

   ⚠️ Each slide's `sid` (first argument) is the identity for its comments and narration — **don't rename it after publishing**.
3. **Register & build**: add one line to `DECK_BUILDERS` (bottom of the file), flip the lesson's `status` to `"ready"` in `CATALOG`, then `node build.js`.

## Optional features (each independent)

### 🔊 Speak buttons (single audio clip on a slide)
```bash
pip install edge-tts
edge-tts --voice en-US-AriaNeural --text "text to read" \
         --write-media demo-course/lesson-01/audio/quote.mp3
```
Then in the slide: `<button class="speak" data-audio="audio/quote.mp3">`. Popular voices: `en-US-AriaNeural`, `zh-CN-YunxiNeural`, `zh-CN-XiaoxiaoNeural`.

### 🎧 Full auto-narration (Listen button + CC captions on every slide)
Claude writes a short spoken-lecture script per slide (from the slide text + your presenter notes), edge-tts renders audio with sentence-level caption timing:
```bash
cp .env.example .env        # add your ANTHROPIC_API_KEY (console.anthropic.com)
pip install edge-tts
node narrate.js --deck demo-course/lesson-01
```
Unchanged slides are cached, so re-runs are fast. For non-English decks set `NARRATE_VOICE` and adjust the script prompt in `narrate.js`.

### 💬 Comments & 🤖 lab AI assistant
These need the (zero-dependency) backend in this repo:
```bash
node server.js              # assistant activates automatically if ANTHROPIC_API_KEY is set
```
Comments persist to `data/comments.json`. On purely static hosting both features degrade gracefully and everything else works.

### 📱 QR codes on video/demo slides
```bash
npm install qrcode
npx qrcode -o demo-course/lesson-01/assets/qr-tool.png "https://your-link"
```
Pass the filename (without `.png`) as the `qr` parameter; pass `null` for no QR.

## Deployment options

| Where | Cost | Comments + AI assistant | Setup |
|---|---|---|---|
| **Localhost / classroom LAN** | free | ✅ full | `node server.js` |
| **GitHub Pages** (auto-deploy) | free | ❌ static only | fork → Settings → Pages → Source: **GitHub Actions** — the included workflow does the rest on every push |
| **Netlify** | free tier | ❌ static only | "Import from Git" — [`netlify.toml`](netlify.toml) is preconfigured |
| **Vercel** | free tier | ❌ static only | "Import Project" — [`vercel.json`](vercel.json) is preconfigured |
| **Cloudflare Pages** | free tier | ❌ static only | build command `node build.js`, output dir `/` |
| **Render** | free tier | ✅ full (sleeps when idle; comments reset on redeploy) | "New → Blueprint" — [`render.yaml`](render.yaml) is preconfigured; add `ANTHROPIC_API_KEY` for the assistant |
| **VPS** (any $4–6/mo box) | cheap | ✅ full, persistent | see below |

### GitHub Pages (recommended first deploy)

This repo ships [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml). After forking:

1. Repo **Settings → Pages → Source: GitHub Actions** (one click, one time).
2. Push to `main` (or run the workflow manually from the Actions tab).
3. Your decks are live at `https://<you>.github.io/<repo>/` — rebuilt automatically on every push.

### VPS (full functionality, persistent comments)

```bash
# on the server
git clone https://github.com/<you>/lecture-deck-template.git /opt/lecture-deck
cd /opt/lecture-deck && node build.js
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env       # optional, enables the AI assistant

# run as a service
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

For HTTPS put [Caddy](https://caddyserver.com/) in front (automatic certificates):

```
# /etc/caddy/Caddyfile
decks.your-domain.com {
    reverse_proxy localhost:3100
}
```

(nginx + certbot works identically — proxy_pass to `localhost:3100`.)

## FAQ

- **First "Run" in a Python lab is slow?** Normal — the browser downloads Pyodide (~tens of MB) once, then it's cached. Packages like numpy add a few seconds on first load.
- **Where do reveal.js / Pyodide load from?** The jsDelivr CDN. For fully offline classrooms, download them and point the `REVEAL` / `PYODIDE` constants (bottom of `build.js`) at local copies.
- **Change the theme?** The `C = {...}` palette and `deckCss` at the top of `build.js` restyle every deck at once.
- **Do phones work?** Yes — navigation, quizzes, comments, and narration all work on mobile; code editing is nicer on a laptop.

## License

MIT — use, modify, and redistribute freely. Stars and PRs welcome.

---

*Made with ❤️ by [Bo Shang](https://courses.hopeembark.org) (Merit Point Academy). Extracted from a real 15-class high-school AI research curriculum.*
