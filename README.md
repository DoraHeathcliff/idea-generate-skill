# 科研选题与技术路线共创

一个中文 Codex 技能。给出研究方向后，和 Codex 一起读文献、选问题、比较技术路线，再设计能尽早发现假设不成立的小规模实验。每轮都由你决定下一步。

## 从一个方向开始

```text
$idea-generate-skill 我想研究大语言模型的结构泛化。
先查近两年的顶会论文和经典工作，找出最值得验证的问题。
```

## 三轮讨论

| 阶段 | 你会拿到什么 | 一起决定什么 |
| --- | --- | --- |
| [文献与研究空白](skills/idea-generate-skill/references/evidence.md) | 约 20 篇最新与经典论文的链接及阅读笔记，原文证据、后续进展与反例 | 哪个问题仍然存在，哪部分可以验证 |
| [技术路线](skills/idea-generate-skill/references/routes.md) | 多条路线的原理、最初用途、演进、优劣与参考论文 | 哪种机制最能解释失败，哪些部件值得一起验证 |
| [No-Go 实验](skills/idea-generate-skill/references/no-go.md) | 1–2 版小规模实验，每步的理由、对照和判据 | 哪些结果支持继续，哪些意味着停止，哪些仍然无法判断 |

例如，加入 A 能多答对 20 题，加入 B 能多答对 15 题，两者合用多答对 35 题。即使组合成绩最高，现有数字也只能说明收益相加。要主张两者互相增强，还要验证加入 A 后，B 的收益是否变大。

## 安装与使用

1. 下载或克隆此仓库，将 [`skills/idea-generate-skill`](skills/idea-generate-skill) 整个文件夹复制到 Codex 用户技能目录 `$CODEX_HOME/skills/`（默认 `~/.codex/skills/`）。
2. 确认技能入口位于 `~/.codex/skills/idea-generate-skill/SKILL.md`，自定义目录时相应替换路径。打开新的 Codex 会话，输入上方示例。
3. 已有明确选题或路线时，可以直接指定从第二轮或第三轮开始。

文献调研需要联网检索和原文访问。期刊优先考虑学科内 JCR Q1，并核对影响因子及年份。会议按领域认可度和正式发表记录筛选。全文或指标无法核实时，技能要求标明证据缺口。

[查看完整技能说明](skills/idea-generate-skill/SKILL.md)
