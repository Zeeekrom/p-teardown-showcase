# T1.2 · P-Teardown

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Cross-language system teardown: language properties, runtime boundaries and AI failure patterns across real building blocks**. **Research**: the tools have been tried on two of my own projects; no teardown card is finished yet.

| | |
|---|---|
| **Problem** | AI writes working code in any language in seconds. The hard part is seeing what a module does inside a real system, which way it fails, and where each language's properties help or hurt; and AI cuts corners in different places in each language. |
| **What I built** | A fixed six-question "teardown card" for taking a real module from one of my own projects apart, plus an offline toolchain on my own computer to read the code: Repomix (packs a repository into one file) and deepwiki-open (indexes a repository and answers questions about it), both open source under MIT, with a small model running locally. |
| **Key choice** | Take apart real systems I already run instead of inventing exercises, and keep it offline: code from my private projects never goes to an online service. Each card is designed to include a step that checks the module without AI. |
| **Results** | No teardown results yet: 0 cards finished. What exists is a feasibility test on 4 December: on my computer, with a small local model, indexing a project took 18 to 35 seconds and one architecture question took about 72 to 73 seconds (one run each). The notes say the answers were right but not how that was checked. |
| **My part, AI's part** | An AI coding agent (Antigravity) set up and trial-ran the toolchain and wrote the project plan. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. The plan is to check each card against the code by hand, without AI; no card has reached that step yet. |
| **What went wrong, and limits** | While setting it up, the indexing tool silently dropped batches of long code lines, so no index could be built; it was found at that point and fixed. Limits: no card exists yet, the whole route has not been walked end to end, and the answers were not independently checked. |
| **Tools** | Repomix · deepwiki-open · Ollama · qwen3:4b · Antigravity |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-2/)

## The idea

AI can generate syntactically valid Python, TypeScript, C# or C++ in seconds, yet production systems assign different blocks to different languages for concrete reasons: type guarantees, concurrency models, memory/resource lifecycles and ecosystem fit — and AI introduces distinct blind spots in each language.

Instead of memorising syntax across toy exercises, T1.2 dissects live modules across real multi-language codebases (Python, TypeScript, C#/.NET, C++, etc.) into structured **cross-language building-block cards**.

Outputs serve two destinations: internal developer walkthroughs in the P series, and anonymised cases for [C1](https://github.com/Zeeekrom/c0-beyond-code/blob/main/c1-thinking-methods/README.md).

## Early validation

On 4 December 2026, a fully offline local indexing + Q&A toolchain was validated on two private P-series codebases, completing local indexing in ~18–35 seconds and module Q&A in ~72–73 seconds.

## Status

Local indexing toolchain verified; first batch of anonymised unit teardown cards is pending, and no private system source is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

The card format is available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 P-Teardown. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
