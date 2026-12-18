<p align="right"><a href="https://github.com/Tasselszcx">English</a> &nbsp;·&nbsp; <strong>简体中文</strong></p>

[![张宸旭 · Chenxu Zhang — 智能体强化学习、在线策略蒸馏与 Agent harness](images/chenxu.svg)](https://tasselszcx.github.io/)

<p align="center">
  <a href="https://tasselszcx.github.io/" title="学术主页"><img src="./images/icons/homepage.svg" width="17" height="17" align="texttop" alt="">&nbsp;主页</a>&nbsp; <a title="Google Scholar" href="https://scholar.google.com/citations?user=gBtvdO8AAAAJ&amp;hl=en"><img src="./images/icons/googlescholar.svg" width="17" height="17" align="texttop" alt="">&nbsp;Scholar</a>&nbsp; <a href="mailto:cz3625@ic.ac.uk"><img src="./images/icons/mail.svg" width="17" height="17" align="texttop" alt="">&nbsp;邮箱</a>&nbsp; <a href="https://www.xiaohongshu.com/user/profile/66eaf504000000001d030537"><img src="./images/icons/rednote.svg" width="17" height="17" align="texttop" alt="">&nbsp;小红书</a>
</p>

你好，我是**张宸旭（Chenxu Zhang）** 👋

我在[美团 LongCat](https://longcat.ai/) 实习，研究智能体强化学习。我想弄清楚，智能体做了很多步才收到反馈时，怎样判断哪一步起了作用、哪一步出了错。

我本科就读于**同济大学**智能制造工程专业，随后在**帝国理工学院**攻读应用机器学习硕士学位。在[北京大学 OpenDCAI](https://github.com/OpenDCAI) 实习期间，我与字节跳动团队合作研究智能体工作流和视觉技能。我也曾在 Momenta 和西门子实习。

**ICLR 2027** · [MCGPO](https://tasselszcx.github.io/?lang=zh#zhang2026mcgpo)、[CreativeBench2.0](https://tasselszcx.github.io/?lang=zh#wang2027creativebench) 和 [EGAS](https://tasselszcx.github.io/?lang=zh#guo2027egas) 三篇论文获录用。

**ISSTA 2026** · 在 [CodeOCR](https://tasselszcx.github.io/?lang=zh#shi2026codeocr) 中，我们研究视觉语言模型能否通过压缩后的代码图像，用更少的词元读懂代码。

## 研究方向

- **Agentic RL** · 在 [MCGPO](https://arxiv.org/abs/2610.13755) 中，我们比较智能体在相似状态、相近任务进度下做出的不同选择，研究哪些动作更有助于完成任务。
- **On-policy distillation** · [MinCPSD](https://arxiv.org/abs/2612.17933) 让教师模型针对学生的推理错误给出简短提示。[SkillLens](https://arxiv.org/abs/2608.10775) 用图文技能卡教模型操作软件界面。
- **Agent harness** · [TeachRSI²](https://arxiv.org/abs/2611.38690) 交替改进智能体的操作指令和模型的视觉推理能力。[SkillLifeBench](https://github.com/Tasselszcx/SkillLifeBench) 检验智能体选中的技能版本与实际执行的代码是否一致。

我也参与了 [HEART-Bench](https://arxiv.org/abs/2605.30058)，研究智能体能否根据角色的过往经历，预测角色在新情境下会做出什么选择。

<a href="https://tasselszcx.github.io/#publications"><img src="./images/icons/papers.svg" width="17" height="17" align="texttop" alt="">&nbsp;代表论文</a> &nbsp;&nbsp; <a href="https://tasselszcx.github.io/#news"><img src="./images/icons/news.svg" width="17" height="17" align="texttop" alt="">&nbsp;近期动态</a>

## 开源贡献

<a href="https://github.com/datawhalechina/hello-agents"><img src="./images/icons/datawhale.png" width="22" height="22" align="absmiddle" alt="">&nbsp;<strong>Hello-Agents</strong></a> &nbsp; <a href="https://github.com/datawhalechina/hello-agents/stargazers"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fdatawhalechina%2Fhello-agents&amp;query=%24.stargazers_count&amp;logo=github&amp;label=Stars&amp;style=social" height="20" align="absmiddle" alt="Hello-Agents stars"></a>

在 Datawhale《从零开始构建智能体》第十一章（Agentic RL）中，我和其他作者共同牵头设计了 [**GRPO 训练模块**](https://github.com/datawhalechina/hello-agents/blob/main/docs/chapter11/%E7%AC%AC%E5%8D%81%E4%B8%80%E7%AB%A0%20Agentic-RL.md#114-grpo-%E8%AE%AD%E7%BB%83)。在实战示例中，模型为同一道数学题生成 4 个答案，再根据组内相对奖励更新策略。我还贡献了监督微调和奖励建模的训练示例，并编写了[用 Dify 和 MCP 搭建个人助手的教程](https://github.com/datawhalechina/hello-agents/pull/119)。

欢迎通过 [cz3625@ic.ac.uk](mailto:cz3625@ic.ac.uk) 交流研究想法或讨论合作。

<p align="right">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=Tasselszcx.Tasselszcx&amp;left_text=Profile%20views" height="20" alt="主页浏览次数">
</p>
