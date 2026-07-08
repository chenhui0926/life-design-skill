# 人生设计 Life Design Skill

基于斯坦福大学最受欢迎的课程《斯坦福大学人生设计课》（*Designing Your Life*），为 [WorkBuddy](https://www.codebuddy.cn/) 打造的 AI 人生设计技能。

## 简介

这个 Skill 将斯坦福大学 Bill Burnett 和 Dave Evans 两位教授的人生设计理论体系，转化为一段深度对话引导流程。通过苏格拉底式追问，陪你像设计师一样设计人生。

> 灵感来源：[《我把斯坦福最火的一门课，做成了Prompt来帮我设计人生》](https://mp.weixin.qq.com/s/VDlBdkspV0SQNFJYLxOogQ)

## 核心流程

整个对话分为四个阶段，全程主问题控制在 6~9 个：

1. **你在这里** — 仪表盘评估（健康/工作/娱乐/爱），看清现状，识别重力问题
2. **你的指南针** — 梳理工作观和人生观，诊断一致性，找到正北方向
3. **寻路** — 回忆心流时刻，绘制能量地图，区分擅长与热爱
4. **奥德赛计划** — 识别锚问题，生成三个完全不同的五年人生版本

对话结束后，生成一份《个人人生设计蓝图》，包含：现状解读、真问题重新定义、指南针诊断、能量地图、三个奥德赛计划、原型行动清单、失败免疫提醒。

## 核心理念

- 人生是设计问题，没有唯一正解
- 重新定义问题比急着给答案更重要
- 区分重力问题（无法改变的）和可设计的真问题
- 好的选择来自很多选择，先逼出足够多的可能性
- 激情是设计的结果，不是前提
- 人生是无限游戏，可以对失败免疫

## 文件结构

```
life-design/
├── SKILL.md                 # 技能主文件（对话引导流程）
└── references/
    └── theory.md            # 人生设计理论参考
```

## 安装方式

### 方式一：WorkBuddy 内安装

将 `life-design` 文件夹复制到：
- 用户级：`~/.workbuddy/skills/life-design/`
- 项目级：`<project>/.workbuddy/skills/life-design/`

### 方式二：手动导入

1. 下载本仓库
2. 将 `life-design` 文件夹放入 WorkBuddy 的 skills 目录
3. 重启 WorkBuddy 即可使用

## 使用方法

在 WorkBuddy 对话中说出类似以下内容即可触发：
- "帮我设计人生"
- "我最近很迷茫，想梳理一下方向"
- "我想做人生规划"
- "帮我探索一下未来的人生可能性"

## 理论渊源

| 理论 | 来源 |
|------|------|
| 设计思维 | 斯坦福 d.school |
| 心流理论 | Mihaly Csikszentmihalyi |
| 积极心理学 | Martin Seligman |
| 苏格拉底式提问 | 古希腊哲学 |

## 致谢

- 原始理论：Bill Burnett & Dave Evans《Designing Your Life》
- Prompt 原作者：卡兹克、tashi
- 原文链接：[微信公众号文章](https://mp.weixin.qq.com/s/VDlBdkspV0SQNFJYLxOogQ)

## License

MIT
