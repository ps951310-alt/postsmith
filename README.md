# Postsmith

**Draft LinkedIn posts in a style you pick, on topics you care about — then review and post them yourself.**

Postsmith is a single-page web app that uses Claude to turn a topic and your own points into several distinct LinkedIn post drafts. No server, no sign-up, no build step: open `index.html` or use the hosted version.

👉 **Try it:** https://ps951310-alt.github.io/postsmith/

## Why

Most "AI post generators" produce the same generic, hype-filled posts. Postsmith is built around three ideas:

1. **Your substance, AI's structure.** You supply the story, number or opinion; Claude shapes it. If you give no personal story, it won't invent one.
2. **Pick a style, don't paste samples.** Five presets (Blunt storyteller, Practical mentor, Data-driven analyst, Contrarian take, Founder diary) cover most professional voices.
3. **You stay in control.** Postsmith never logs in to LinkedIn or posts for you. It writes drafts; you edit and publish.

## Features

- 1–3 drafts per run, each from a different angle
- Audience targeting: tech & AI, finance, career & leadership, founders, sales & GTM
- Short / medium / long lengths, with a live 3,000-character LinkedIn limit check
- Optional web search for fresh context on trending topics
- One-click copy, or download all drafts as a Markdown file
- Light and dark mode

## Quick start

1. Get an Anthropic API key at https://console.anthropic.com/
2. Open the [hosted app](https://ps951310-alt.github.io/postsmith/) — or download this repo and open `index.html` in your browser
3. Paste your key, enter a topic and your points, choose a style, and click **Generate drafts**

## Privacy

Your API key and inputs go directly from your browser to `api.anthropic.com`. Nothing is sent anywhere else. The key is saved in your browser only if you tick "Remember on this device".

> Because the key is used from the browser, use a key with a spending limit, and don't use Postsmith on shared computers.

## Roadmap

- [ ] Save and reuse your own custom style presets
- [ ] "Trending now" topic suggestions per audience
- [ ] Hook-line A/B variants
- [x] Export drafts to Markdown
- [ ] Hindi and other language support

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and the issues labelled **good first issue**.

## License

[MIT](LICENSE)

---

Built with help from Claude Code.
