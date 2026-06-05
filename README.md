# CET-6 Writing Judge

Claude Code 技能：基于全国大学英语六级考试（CET-6）官方评分标准，对英语作文进行逐档对标批改。

## 功能

- **评分定档** — 对照 CET-6 五个档次（14/11/8/5/2 分档）精确评分
- **差距分析** — 与上一档次范文对比，指出具体提升方向
- **逐句修改** — 逐句给出修改版本和修改理由，保留作者原意
- **升档路径** — 给出可操作的升级行动清单

## 安装

将本仓库克隆到 Claude Code 的技能目录：

```bash
git clone https://github.com/Eureka-KK/cet-6-writing-judge.git ~/.claude/skills/cet-6-writing-judge
```

## 使用

发送六级作文题目 + 自己的作文即可触发批改，关键词包括：批改作文、六级作文、CET-6 writing、作文评分。

**示例：**

```
题目：For this part, you are allowed 30 minutes to write an essay
commenting on the saying "If you cannot do great things, do small
things in a great way."

我的作文：
Everyone has his value in his position. An army can't win battle if
has only a general but no soldiers. If you are a soldier, just do
your best, stay in your position and everyone will respect you...
```

## 评分标准

| 档次 | 分数 | 核心标准 |
|------|------|----------|
| 14分档 | 13-15 | 切题，表达清楚，**基本上无语言错误** |
| 11分档 | 10-12 | 切题，表达清楚，**少量语言错误** |
| 8分档 | 7-9 | 基本切题，**语言错误相当多，含严重错误** |
| 5分档 | 4-6 | 基本切题，**较多严重语言错误** |
| 2分档 | 1-3 | 条理不清，**语言支离破碎** |

## 文件结构

```
cet-6-writing-judge/
├── SKILL.md                      # 技能主文件（评分标准 + 批改流程 + 输出格式）
└── references/
    └── scoring-samples.md        # 五档官方评分样卷与判例
```

## 批改原则

- 严格对标官方评分标准，不打感觉分
- 逐句修改只改有问题的部分，保留原意
- 修改目标为升一档，而非直达满分
- 批注用中文，作文修改保持英文
