# T1.2 · P-Teardown

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Taking real modules from my own projects apart: what each one does, how it fails, and why it is in that language**. **Research**: early days; the code-reading tools work.

| | |
|---|---|
| **Problem** | AI writes working code in any language in seconds. The hard part is seeing what a module does inside a real system, which way it fails, and where the language's own properties help or get in the way. |
| **What I built** | A fixed six-question "teardown card" for taking a real module from one of my own projects apart, plus tools on my own computer to read the code: pack a repository into one file, index it, then answer questions about its architecture, with the model running locally too. |
| **Key choice** | Take apart real systems I built instead of inventing exercises, and run the code-reading tools on my own computer rather than use an online code-reading service. Each card is designed to include a step that checks the module without AI. |
| **Results** | 0 cards finished so far. What exists is a feasibility test on 4 December: on my computer, with a small local model, indexing a project took 18 to 35 seconds and one architecture question took 72 to 73 seconds (two projects, one run each). |
| **My part, AI's part** | An AI coding agent (Antigravity) set up and trial-ran the tools and wrote the project plan. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. |
| **What went wrong, and limits** | During setup, the indexing tool silently dropped whole batches when code lines were very long, so no index could be built; it was caught on the spot and a settings change fixed it. Limits: the whole route has not been walked end to end, and the tools' answers were not independently checked. |
| **Tools** | Repomix · deepwiki-open · Ollama · qwen3:4b · Antigravity |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-2/)

## The idea

Writing the syntax is not the same as understanding the system.

Instead of practising syntax on toy exercises, T1.2 takes apart modules from my own real systems (Python, TypeScript, C# and so on), the way a game designer takes apart a core mechanic. Each module becomes one card in the same format, and modules that do the same job in different languages are then compared side by side. Two questions: what does this language do for the module, and where does AI tend to cut corners when writing it?

## Status

- **Done:** the code-reading tools were tried on two projects and work.
- **Next:** finish the first teardown card.

No source code or internal structure is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

The card format is available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 31 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 P-Teardown. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
