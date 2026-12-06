# T1.2 · P-Teardown

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Cross-language system teardown: language properties, runtime boundaries and AI failure patterns across real building blocks**

## The idea

AI can generate syntactically valid Python, TypeScript, C# or C++ in seconds, yet production systems assign different blocks to different languages for concrete reasons: type guarantees, concurrency models, memory/resource lifecycles and ecosystem fit — and AI introduces distinct blind spots in each language.

Instead of memorising syntax across toy exercises, T1.2 dissects live modules across real multi-language codebases (Python, TypeScript, C#/.NET, C++, etc.) into structured **cross-language building-block cards**, each answering six fixed questions:

1. **Language role & property fit:** why this block is written in this language (type system, async/concurrency semantics, resource ownership, runtime trade-offs).
2. **Contracts & boundaries:** what is guaranteed at compile time vs what must still be guarded at runtime.
3. **Normal control flow:** module inputs, outputs and system-level responsibilities.
4. **Language-specific traps, AI shortcuts & fallback paths:** typical model shortcuts per language (such as dynamic typing/broad exception swallowing in Python, unsafe casts across JSON boundaries in TypeScript, missing cancellation or disposal in C#, lifetime bugs in C++) plus **every error, timeout and rejection branch**.
5. **Independent human verification:** minimal tests, static checks or fault probes to verify behaviour without trusting AI.
6. **Cross-language comparison:** how the same engineering block (input guarding, bounded loops, timeout/cancellation) maps onto primitives across different languages.

Outputs serve two destinations: internal developer walkthroughs in the P series, and anonymised "language boundary + normal flow vs fallback" cases for [C1](https://github.com/Zeeekrom/c0-beyond-code/blob/main/c1-thinking-methods/README.md).

## Early validation

On 4 December 2026, a fully offline local compression + indexing + Q&A toolchain was validated on two private P-series codebases (P1 and P9), completing local indexing in ~18–35 seconds and module Q&A in ~72–73 seconds.

## Status

Local indexing toolchain verified; first batch of anonymised unit teardown cards is pending, and no private system source is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 P-Teardown. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
