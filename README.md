# Claude Mastery Guide

> **A complete, interactive guide to mastering Claude and Agentic AI** — 12 modules, 21 exercises, 45+ tips, a live token cost calculator, and a built-in Claude chat panel for practicing exercises as you read.

![Modules](https://img.shields.io/badge/modules-12-7F77DD) ![Exercises](https://img.shields.io/badge/exercises-21-0F6E56) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## What's Inside

| Module | Topic |
|--------|-------|
| 01 | How Claude works — context window, training, memory |
| 02 | Prompting mastery — the 5-layer framework |
| 03 | Tools & capabilities — search, code, files, MCP |
| 04 | Artifacts & code — React apps, docs, spreadsheets |
| 05 | Agentic workflows — Claude Code, multi-step tasks |
| 06 | Memory & context management — Projects, auto-memory |
| 07 | Multi-agent systems — orchestrators, MCP, Claude-in-Claude |
| 08 | Real-world use cases — writing, analysis, strategy |
| 09 | Expert tips & tricks — meta-prompting, self-critique loops |
| 10 | Tokens, costs & optimization — calculator included |
| 11 | The Claude model family — Haiku, Sonnet 5, Opus 5, Fable 5, thinking & effort |
| **12** | **Agent Skills — package a workflow once, reuse it everywhere** |

### Features
- ✅ **Progress tracking** — check off exercises, auto-complete modules on scroll
- 🌙 **Dark/light mode** — persisted to localStorage
- 💬 **Built-in Claude chat** — practice exercises live in a side panel
- 🧮 **Token cost calculator** — estimate API costs for any workload
- 📱 **Responsive** — works on desktop, tablet, and mobile

---

## Quick Start

### Option 1 — Open locally (no server required)

```bash
git clone https://github.com/bergnirit-hue/claude-mastery-guide.git
cd claude-mastery-guide
open index.html   # macOS
# or: start index.html  (Windows)
# or: xdg-open index.html (Linux)
```

> **Note:** The Claude chat panel makes direct API calls to `api.anthropic.com`. Most modern browsers allow this when the file is opened from disk **if** you add your API key and the browser doesn't block cross-origin requests. If the chat shows a network error, use Option 2 below.

### Option 2 — Local dev server (recommended for chat)

```bash
# Best option — emulates the Vercel serverless proxy locally
npm i -g vercel
cd claude-mastery-guide
vercel dev
# Open: http://localhost:3000

# Simple static server (chat works via direct Anthropic call on localhost)
cd claude-mastery-guide
python3 -m http.server 8080
# Open: http://localhost:8080
```

### Option 3 — Deploy to Vercel (one click, best experience)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fbergnirit-hue%2Fclaude-mastery-guide)

```bash
# Or from CLI:
npm i -g vercel
vercel
```

### Option 4 — Deploy to GitHub Pages

1. Push the repo to GitHub
2. Go to **Settings → Pages → Source → Deploy from branch**
3. Select `main` branch, `/ (root)` folder → Save
4. Your guide will be live at `https://bergnirit-hue.github.io/claude-mastery-guide`

---

## Using the Chat Panel

1. Click **"Practice with Claude"** in the right panel (or the chat bubble on mobile)
2. Enter your **Anthropic API key** (get one at [console.anthropic.com](https://console.anthropic.com))
3. Your key is stored only in your **browser's localStorage** — it is never sent anywhere except directly to Anthropic's API
4. Practice any exercise by pasting its prompt directly into the chat

> **Security note:** This guide makes client-side API calls using the `anthropic-dangerous-allow-browser-usage: true` header, which Anthropic supports for browser-based applications. Your API key is stored locally and never transmitted to any server other than `api.anthropic.com`. Do not share your API key publicly.

---

## Customizing for Your Team

To share a customized version with a pre-filled system prompt or context:

1. Edit the `system` field in the `send()` function in `index.html`
2. Update the hero title, module content, or branding as needed
3. Deploy your customized version

---

## Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | Vanilla HTML/CSS/JS | Zero dependencies, works anywhere |
| Icons | Tabler Icons (CDN) | Free, clean, 5000+ icons |
| Fonts | Inter + JetBrains Mono (Google) | Readable, professional |
| API | Anthropic Messages API | Direct browser calls |
| Storage | localStorage | No backend required |

---

## File Structure

```
claude-mastery-guide/
├── index.html       ← The entire application (single file)
├── api/
│   └── chat.js      ← Vercel serverless proxy (fixes browser CORS for Anthropic API)
├── README.md        ← This file
└── .gitignore       ← Standard web gitignore
```

---

## License

MIT — free to use, share, and modify. If you build something great with it, share it!

---

## Contributing

PRs welcome for:
- New modules or exercises
- Typo / accuracy fixes
- Mobile layout improvements
- New language translations

---

*Built with Claude, for Claude learners.*
