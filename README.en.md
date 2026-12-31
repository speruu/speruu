[简体中文](README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

## Hi, I'm speruu 👋

One person running a whole AI team.

I do design work, and I like figuring out how to hand the repetitive parts to AI. Recently I put together a multi-agent team on Windows with DS Bot — they split the work of writing code, reviewing plans, poking holes, running tests and generating images. I set the requirements, make the calls, and send back whatever isn't good enough to be redone.

Right now I'm exploring how far one person can push a product with AI.

## 🚀 What I'm building

### Infinite Canvas

[![DSB Stars](https://img.shields.io/github/stars/speruu/dsb-canvas?style=flat-square&logo=github&label=DSB%20Stars)](https://github.com/speruu/dsb-canvas)
[![DSH Stars](https://img.shields.io/github/stars/speruu/dsh-dsbcanvas?style=flat-square&logo=github&label=DSH%20Stars)](https://github.com/speruu/dsh-dsbcanvas)
[![Build](https://img.shields.io/github/actions/workflow/status/speruu/dsb-canvas/ci.yml?style=flat-square&logo=githubactions&label=Build)](https://github.com/speruu/dsb-canvas/actions)
[![License](https://img.shields.io/github/license/speruu/dsb-canvas?style=flat-square)](https://github.com/speruu/dsb-canvas/blob/main/LICENSE)

It started as a way to stop switching apps, re-uploading the same references and retyping prompts while making product images and detail pages.

It kept growing, and turned into a full AI creation workbench.

![Canvas: comparing four fragrance packaging images side by side, with one shared brief below](https://raw.githubusercontent.com/speruu/dsb-canvas/main/docs/assets/canvas.png)

*The demo uses synthetic test assets; no generation service was called.*

- **Infinite canvas** · asset organization, free layout, image editing, batch layout
- **Node workflows** · chain copy, images, video and audio, run batch creation tasks
- **AI images** · multi-image references, outpainting, style transfer, local protection, high-res output
- **Video** · first/last frames, multi-image references, standalone voice-over, storyboard editing and export
- **Model center** · custom channels, model management, price sync and cost estimates

One core codebase, two hosts, packaged separately, and projects migrate between them.

| Host | Repository |
| --- | --- |
| DS Bot | [dsb-canvas](https://github.com/speruu/dsb-canvas) |
| DeepSeek Harness | [dsh-dsbcanvas](https://github.com/speruu/dsh-dsbcanvas) |

Still iterating. I hope it becomes handy for people doing e-commerce, photography, illustration, film and media.

Issues are welcome — especially the needs I'd never run into myself.

## 🛠️ Things I've tinkered with

- DS Bot / DSH plugin development and dual-host support
- Multi-agent division of labour, long-term memory and token cost control
- Multimodal model integration, 24 image, video and audio interface templates
- Large asset handling, async generation queues, failure recovery and duplicate-charge protection
- AI-assisted development, automated tests and GitHub Actions

I also answer configuration questions in DS Bot and DeepSeek Harness Issues and Discussions — if you see the speruu ID, that's me.

## 🧰 Daily tools

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-111111?style=flat-square)
![DS Bot](https://img.shields.io/badge/DS_Bot-536DFE?style=flat-square)
![DSH](https://img.shields.io/badge/DSH-405DE6?style=flat-square)

## ☕ The model route I use

The team runs mostly on **ModelGo**, one API key for Claude, GPT, Grok, DeepSeek, Gemini and others, so I'm not juggling a different platform for every model.

People ask which provider I use, so it lives here.

👉 [ModelGo · my invite link](https://console.modelgo.ai/signup?aff=KA28DST9)

With third-party relays I've always topped up small and often. Signing up through this link comes with signup and first top-up offers; check the platform for the current terms, and pick whatever fits your needs.

Infinite Canvas also works with other compatible channels — it isn't tied to this one.

---

<sub>Open-sourcing what I happen to use. Still tinkering.</sub>