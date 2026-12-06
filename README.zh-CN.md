# T1.2 · P-Teardown（系统反拆与积木式学习）

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**把多智能体系统拆成标准模块卡片：角色边界、异常退路与人工验收**

## 想法

系统跑通之后，最容易模糊的是单个模块在出错时的真实行为：授权前置在哪里拦住请求、有哪些异常和超时分支、离开 AI 后人怎么验收。

T1.2 把现有系统拆成统一格式的**模块反拆卡片**，每张卡片固定回答五个问题：
1. 这个单元在整套系统里的角色和边界是什么？
2. 输入与输出分别是什么？
3. 正常主流程怎么走？
4. **报错、超时和拒绝的所有异常分支有哪些？**
5. 不靠 AI，人怎么独立验收它的输出？

卡片双向交付：一头沉淀成 P 系列内部开发者导览文档，另一头脱敏提炼成“正常流 vs 异常兜底”教学案例交给 [C1](https://github.com/Zeeekrom/c0-beyond-code/blob/main/c1-thinking-methods/README.zh-CN.md)。

## 早期实测

2026 年 12 月 4 日，在本地全离线环境下完成了结构化仓库压缩、索引与模块问答验证（分别对两套 P 系列系统建立本地索引，用时约 18–35 秒，模块问答约 72–73 秒）。

## 状态

本地反拆工具链已验证跑通；首批脱敏模块卡片待产出，这里不公开私有源码与内部结构。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 P-Teardown，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
