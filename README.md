# T1.2 · P-Teardown

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Cross-language system teardown: language properties, runtime boundaries and AI failure patterns across real building blocks**

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, diagrams, data and selected code that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-2/)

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
