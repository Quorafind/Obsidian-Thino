<div align="center">
  <a href="https://thino.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Quorafind/Obsidian-Thino/main/media/hero-atelier-dusk.webp">
      <img alt="Thino — Catch ideas as they come." src="https://raw.githubusercontent.com/Quorafind/Obsidian-Thino/main/media/hero-atelier-light.webp" width="100%">
    </picture>
  </a>

  <br />

  <a href="https://thino.app">
    <img src="https://raw.githubusercontent.com/Quorafind/Obsidian-Thino/main/media/thino-mark.svg" alt="Thino" width="56" height="56" />
  </a>

  <h1>Thino</h1>

  <p><strong>Catch ideas as they come.</strong><br />
  A calm, fast capture space for Obsidian — now connected with <strong>Thino Desktop</strong> and <strong>Thino Web</strong>.</p>

  <p>
    <a href="https://thino.app">Website</a> ·
    <a href="https://my.thino.app">Web App</a> ·
    <a href="https://thino.app/download/">Download (Windows / Android)</a> ·
    <a href="https://thino.app/docs/en/">Docs</a> ·
    <a href="https://thino.app/pro/">Pro & Pricing</a> ·
    <a href="https://thino.app/changelog/">Changelog</a>
  </p>

  <p>
    <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a>
  </p>
</div>

---

## One Flow Across Obsidian, Desktop & Web

Thino started inside Obsidian so every fleeting thought stays in plain Markdown files you own. With **[thino.app](https://thino.app)**, your capture flow now extends beyond Obsidian whenever inspiration strikes:

| Platform | Best for | Availability |
| --- | --- | --- |
| **Thino for Obsidian** *(this plugin)* | Local-first Markdown capture, multi-source vault views, FSRS review, local API, Super AI | Obsidian Desktop & Mobile (1.12.2+) |
| **[Thino Web](https://my.thino.app)** | Instant browser workspace, web clipping, full-text search, two-way sync with Obsidian, AI workflows (Pro) | Any modern browser |
| **[Thino Native Apps](https://thino.app/download/)** | Lightweight native capture that works **completely offline locally** — sign in only when you want cross-device sync | Windows (Desktop) & Android *(Beta)* |

> Want two-way sync between Obsidian, Web, and native apps? Connect your account inside **Thino Settings → General → Sync service** (powered by our incremental sync engine with offline queue).

---

## Why Thino for Obsidian

- **Local-first Markdown storage**: Built-in **Journal mode** (daily, weekly, monthly, or yearly notes — no third-party periodic plugin required), plus Pro multi-source support for single file, multi-file folders, and Canvas organizer.
- **Frictionless capture**: Stream-style Live Preview editor, global floating editor, quick capture hotkeys, custom completions, and local HTTP API with the **Thino Capture** browser extension.
- **Rich views & queries**: Start in the **Thino 4.0 Desktop Workbench** two-column layout (with collapsible sidebar, oil-painting stats card & heatmap, and one-click switch back to Modern, Classic, or Focus), plus Masonry/Gallery, Moments, Chat, Calendar, and Table views. Embed dynamic `thino` code-block queries (`list`, `table`, `cloud`, `chart`) anywhere in your vault.
- **Review & share**: Built-in **FSRS spaced-repetition daily review** and random resurface to turn fleeting notes into lasting ideas; export polished note cards as crisp images (1×–3× scale).
- **Super AI (BYOK)**: Semantic search and conversational Q&A over your own notes using your own OpenAI-compatible / embedding providers.

---

## Free vs Pro

Core capture and review stay free forever. Upgrade to **Thino Pro** to unlock multi-source storage, advanced views, cross-device sync, and power workflows — see full pricing and Web Pro plans at **[thino.app/pro](https://thino.app/pro/)**.

| Capability | Free | Pro |
| --- | :---: | :---: |
| Built-in Journal mode (daily / weekly / monthly / yearly) | ✅ | ✅ |
| Global editor, quick search, tags & filters | ✅ | ✅ |
| Daily review (FSRS) & random review | ✅ | ✅ |
| Share memos as styled images (1×–3× export scale) | ✅ | ✅ |
| `thino` code-block queries (`list`, `table`, `cloud`, `chart`) | ✅ | ✅ |
| Multi-source storage (single file, multi-file, Canvas organizer) | — | ✅ |
| Extra views (Masonry / Gallery, Moments, Chat, Calendar, Table) | — | ✅ |
| Custom activity heatmap & daily progress bar | — | ✅ |
| Two-way sync with [Thino Web](https://my.thino.app) & native apps | — | ✅ |
| Local HTTP API, Chrome clipper & global capture hotkey | — | ✅ |
| Super AI semantic search & chat (bring your own API key) | — | ✅ |
| Content masking / privacy lock & desktop WeChat integration | — | ✅ |

---

## Quick Start

1. **Install Thino** from the Obsidian Community Plugin directory (search for **Thino**).
2. Open Thino from the ribbon icon or command palette — by default, entries are stored cleanly in your Markdown Journal files (for example `- 12:00 Your fleeting thought #idea`).
3. Explore the [English Documentation](https://thino.app/docs/en/) or [中文文档](https://thino.app/docs/) for Journal setup, multi-source workflows, queries, and sync.

### Installation Options

| Source | How to install |
| --- | --- |
| **Obsidian Community Plugins** *(Recommended)* | Open **Settings → Community plugins → Browse**, search **Thino**, and click Install. |
| **[PKMer Plugins](https://pkmer.net/obsidian/plugins)** | Install directly via PKMer plugin market (recommended for users in mainland China). |
| **[GitHub Releases](https://github.com/Quorafind/Obsidian-Thino/releases)** | Download `main.js`, `manifest.json`, and `styles.css` into `<vault>/.obsidian/plugins/obsidian-memos/`. |
| **BRAT** | Add `Quorafind/Obsidian-Thino` to BRAT for early testing. |

---

## License & disclosure

> [!warning]
> Since v2.0.0, Thino (formerly *Obsidian Memos*) is commercial, closed-source software. Core capture features remain free to use, while advanced features require a Pro license.

- **Closed source**: Thino is commercial, closed-source software distributed under the [Thino Proprietary License](./LICENSE) (all rights reserved). This repository ships the compiled plugin for the Obsidian community directory. The legacy v1 codebase remains open-source under the MIT license at [Quorafind/Obsidian-Memos (v1)](https://github.com/Quorafind/Obsidian-Memos/tree/v1).
- **Payment**: Core capture, Journal storage, review, image sharing, and code-block queries are free. Pro features (multi-source storage, extra views, Thino Web sync, local HTTP API, Super AI) require a paid license from [thino.app/pro](https://thino.app/pro/) (or [pkmer.cn/products/thino](https://pkmer.cn/products/thino)).
- **Network services**: The plugin operates locally by default (all bundled UI artwork is loaded offline). It contacts remote endpoints only for license activation/verification (PKMer), optional Thino Web sync when you explicitly connect your account, optional in-app changelog lookup, and optional AI providers configured with your own API keys. None of your notes are sent anywhere unless you explicitly enable sync or AI features.

---

## Community & Support

- **Website & Docs**: [thino.app](https://thino.app) · [Documentation](https://thino.app/docs/en/) · [Changelog](https://thino.app/changelog/)
- **Forum & Discussion**: [forum.pkmer.cn](https://forum.pkmer.cn)
- **Issues & Feedback**: [Obsidian-Thino Issues](https://github.com/Quorafind/Obsidian-Thino/issues) · [Thino Web Issues](https://github.com/PKM-er/Thino-Web/issues)
