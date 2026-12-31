# T1.2 · P-Teardown（反拆自己的系统）

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**把自己项目里的真实模块拆开看：它管什么，出错往哪走，为什么用这门语言**。**研究**：刚起步，读代码的工具试通了。

| | |
|---|---|
| **问题** | AI 几秒钟就能用任何语言写出能跑的代码。难的是看懂一个模块在真实系统里管什么、出错往哪条路走，还有每门语言的特性在哪里帮忙、在哪里添乱。 |
| **我做了什么** | 一张固定的六问「反拆卡」，用来拆我自己项目里的真实模块；再配一套在我自己电脑上跑的读代码工具：把整个仓库打成一个文件，建索引，再回答架构问题，用的模型也在本机。 |
| **关键取舍** | 拆我自己做的真实系统，不自己编练习题；读代码的工具全在本机跑，不用在线的读代码服务。每张卡都设计了一步「不靠 AI 验收」。 |
| **结果** | 反拆卡目前是 0 张。已有的是 12 月 4 日的可行性测试：在我的电脑上用本地小模型，给一个项目建索引用了 18 到 35 秒，回答一个架构问题用了 72 到 73 秒（两个项目各跑一次）。 |
| **我做的，AI 做的** | AI 编程智能体（Antigravity）搭起并试跑了这套工具，写了项目计划；规格、规则、怎么检查，以及每次接受或拒绝，由我定。 |
| **出过的问题和局限** | 搭建时，索引工具遇到很长的代码行会悄悄丢掉整批数据，结果建不出索引；当场发现，调了设置后正常。局限：整条流程还没从头走过一遍，工具给的答案对不对也没有独立核对过。 |
| **用了什么** | Repomix · deepwiki-open · Ollama · qwen3:4b · Antigravity |

<a href="images/poster.zh.jpg"><img src="images/poster.zh.jpg" width="300" alt="一页海报"></a>

**一页海报** · [English](images/poster.en.jpg)

> [!IMPORTANT]
> **想看完整的项目材料？** 设计说明、结构图、数据和关键代码都在里面。如果你有我的简历，点简历里的“Project notes”就能直接查看；也可以留个邮箱，我给你开通。
>
> [![找我要项目材料](https://img.shields.io/badge/%E6%89%BE%E6%88%91%E8%A6%81%E9%A1%B9%E7%9B%AE%E6%9D%90%E6%96%99-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已经开通？登录 →](https://img.shields.io/badge/%E5%B7%B2%E7%BB%8F%E5%BC%80%E9%80%9A%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t1-2/)

## 想法

会写语法，不等于看得懂系统。

T1.2 不另找玩具题目背语法，而是像游戏策划拆核心玩法一样，拆自己真实系统里的模块（Python、TypeScript、C# 等），每个都做成一张格式一样的卡，再把不同语言里做同一件事的模块放在一起比。想弄清楚两件事：这门语言在这里帮了什么忙，AI 写它的时候容易在哪里偷懒。

## 状态

- **做完的**：读代码的工具在两个项目上试通了。
- **下一步**：做出第一张反拆卡。

这里不公开源码和内部结构。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

卡片格式可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 31 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 P-Teardown，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
