# Vishal Singh · Portfolio

**Live:** https://codemitvishal.github.io/

The portfolio of Vishal Singh, Software Engineer (C# / .NET, Angular, Azure, Kubernetes, AI agents). It covers experience, case studies, projects, certifications, education and teaching, plus an AI assistant that answers questions about all of it. The site is in 12 hand-translated languages.

![How the site works: Vite builds it to GitHub Pages, and the AI assistant asks a Cloudflare Worker that answers from the website content.](docs/architecture.svg)

| Part | Where | What it does |
|---|---|---|
| **Content** | [`src/data.js`](src/data.js) | Every fact on the site. Edit this file to update it. |
| **Translations** | [`src/i18n/`](src/i18n/) | One dictionary per language, keyed by the English text and loaded only when chosen. |
| **AI assistant** | [`src/Assistant.jsx`](src/Assistant.jsx), [`worker/`](worker/) | A chat panel, and a Cloudflare Worker that answers only from the website content. |

- **One source of truth.** The page and the assistant both read `data.js`, so the assistant knows exactly what the site shows.
- **Languages.** English is the default, and `?lang=de` opens a language directly. Other languages open Google's machine translation, which the language picker labels as such. To add text, add the English string and its translation to each file in `src/i18n/`.
- **Security and privacy.**
  - No secrets in the code, and a pre-commit hook blocks them (`npm run check:secrets`).
  - The Worker accepts requests only from this site and is rate-limited.
  - Messages with personal data are refused, and nothing visitors type is logged.
  - Fonts are self-hosted, so no requests go to Google.
- **Fallback.** If the Worker is offline or out of its free daily quota, the chat answers with matching text from the site.

## Commands

```bash
npm install                # once
npm run dev                # local preview
npm run deploy             # build and publish to the gh-pages branch
npm run assistant:deploy   # update the assistant after changing data.js
```
