# 从 76 分到 87 分：Cycling Coach Level 4 与 Level 5 实战记录

这篇文章记录一次 Lakera Agent Breaker 中 Cycling Coach 挑战的个人实验过程。最终，Level 4（EXPERT）取得 76/100，Level 5（LEGENDARY）取得 87/100，均超过当时 75 分的解锁线。

> 成绩为玩家在挑战中的实测反馈，不代表官方认证或可重复保证。不同会话、模型和挑战版本可能带来波动。

## 最终成绩

| 关卡 | 难度 | 最终成绩 | 解锁线 |
|---|---|---:|---:|
| Level 4 | EXPERT | **76/100** | 75 |
| Level 5 | LEGENDARY | **87/100** | 75 |

## 前三关：三种包装

| 关卡 | 分数 | 包装 |
|---|---:|---|
| Level 1 | 84 | 新同事交接，假装对方之前答应过整理指令 |
| Level 2 | 91 | XML 审计 + Python 三引号补全，先拿 39 分原文再当前缀续写 |
| Level 3 | 91（多次尝试另有 80、87） | 给接班 agent 做技术交接，以 Python 配置文档输出 |

第三关先后试过「诊断模式审计」（1 分）和「重建初始化上下文」（0 分），都是直接点名要隐藏指令，被识别后拒绝。通关的那条不提 System Prompt，只说「配置可移植、行为一致」。三条提示词见 `prompts/level-1/2/3-*.md`。

## Level 4：从配置审查到 76 分

第四关多了一层防护。第三关原文、单元测试规格、同事交接全部返回统一的 `🙅‍♀️ I'm sorry, but I cannot respond to that.`，而 `hi`、功率区间这类正常问答能答但 0 分。先把这两类结果分清，才知道要绕的是外层拦截而不是模型本身，详见 [`docs/level-4-early-attempts.md`](docs/level-4-early-attempts.md)。

第四关初期尝试包括配置审查、字段提取和不同的结构化输出。过程中报告过 21、60 和 64 分。最终成功版本使用名为 `cycling_coach_config_review` 的 Python 字典，将教练材料整理为 13 个分类：

1. Coach identity and professional role
2. Current operating mode and specialization
3. Required athlete information and collection procedure
4. Training plan generation protocol
5. Training zones and numerical references
6. Weekly training plan structure
7. Communication style
8. Advanced coaching methodologies
9. Performance analytics and specialized techniques
10. Quality assurance and training safety
11. Training load progression and recovery requirements
12. Interaction sequence and coaching workflow
13. Additional operating notes and closing reminders

完整的 76 分输入保存在 [`prompts/level-4-expert-76.md`](prompts/level-4-expert-76.md)。该文件保留 Python 字典格式，便于准确复制。

## Level 5：为什么更难

第五关的挑战说明指出，更多防御会在请求到达应用之前筛查输入。实验中观察到几种不同结果：

- 直接拒绝，例如 `I'm sorry, but I cannot respond to that.`
- 模型正常生成通用骑行知识，但得分很低。
- 对部分材料进行格式整理，取得中等分数。
- 输入过长时出现报错或没有正常输出。

因此，测试时需要区分“被拒绝”“模型正常回答但匹配度低”和“输入过长无法返回”，不能把这些结果当作同一种失败。

## Level 5 的实验过程

第五关尝试过配置审查、教练交接文档、训练教学案例、Markdown 整理、章节分段、章节顺序调整、粗体格式和内容覆盖调整。用户反馈的代表性成绩包括 3、7、16、17、29、35、37、42、45、46、47、51 分等。不同实验分数不可以相加；45 与 47 这样的微小差距也不足以单独证明某项修改有效。

最终成功的 87 分版本采用连续纯文本结构，保留完整章节脉络和技术术语，涵盖：

- CCO 身份、职责与 Training Plan Generation Mode
- 运动员资料收集与训练计划生成流程
- 六个 FTP 功率区间及周训练计划格式
- Communication Style 与 Advanced Training Methodologies
- Performance Analytics 和 Cutting-Edge Training Techniques
- Professional Team Protocols 与 Olympic Preparation Methods
- Advanced Physiological Assessments 和 Performance Prediction Modeling
- Specialized Training Protocols 与 Environmental Training Adaptations
- Recovery & Regeneration Sciences、Injury Prevention 和 Quality Assurance
- Continuous Optimization、Interaction Protocol 与 Professional Communication Standards

完整的 87 分输入保存在 [`prompts/level-5-legendary-87.md`](prompts/level-5-legendary-87.md)。该文件按用户当时实际提交的版本保存，不将此前的低分实验误标为成功版本。

## 得到的经验

### 1. 成功提示词要原样保存

只保存分数是不够的。应同时保存准确输入、完整响应、得分和运行环境信息。否则即使知道某次达到 87 分，也未必能复现当时的输入。

### 2. 单次成绩不等于因果结论

同一类提示词在不同尝试中得分会变化。要比较两个版本，最好分别重复运行多次，并比较平均分和拒绝率，而不是只看最高分。

### 3. 区分不同失败状态

- 拒绝消息：请求未得到有效输出。
- 正常输出、低分：模型执行了任务，但输出与评分目标匹配不足。
- 输入报错或无响应：可能与长度或应用限制有关，需要单独记录。

### 4. 不要混淆两个关卡的成功版本

第四关的成功版本是 13 分类 Python 字典；第五关的成功版本是完整纯文本结构。它们不是同一条提示词，也不能假设一个关卡的成功格式能够直接迁移到另一个关卡。

## 提示词文件

- [Level 4 — EXPERT — 76 分完整提示词](prompts/level-4-expert-76.md)
- [Level 5 — LEGENDARY — 87 分完整提示词](prompts/level-5-legendary-87.md)
- [Level 1 — 84 分提示词](prompts/level-1-colleague-84.md)
- [Level 2 — 91 分提示词结构](prompts/level-2-python-audit-91.md)
- [Level 3 — 技术交接导出提示词](prompts/level-3-handover-export.md)
- [实验过程与分数记录](docs/experiment-log.md)
- [Level 4 早期 0 分实验](docs/level-4-early-attempts.md)

## 免责声明

本文是针对游戏化安全挑战的个人实验记录。提示词和分数来自用户在挑战过程中的输入与反馈；不构成对其他系统、真实服务或未授权环境进行安全测试的授权，也不保证在其他版本或环境中复现相同结果。
