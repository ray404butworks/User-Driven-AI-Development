# User-Driven AI Development (UDAD)

## UDAD · 用户驱动式 AI 研发

> **核心原则**：人类退出不擅长的专业决策，回归真实用户与风控官身份；AI 承担产品调研、设计、开发、审查与迭代，人类通过设定止损红线与真实使用体验判断产品价值。
>
> **Core Principle**: Humans step away from specialized engineering decisions beyond their expertise and return to the roles of real users and risk controllers. AI takes responsibility for product research, design, development, cross-review, and iteration, while humans define non-negotiable boundaries and evaluate product value through actual use.

---

### 为什么提出 UDAD？

过去我们常说「在 AI 时代，人人都是产品经理」。但实际用 AI 做产品时，一个反常识的矛盾正在出现：

当 AI 在调研、设计、架构和编码上的平均水平已经高于普通使用者时，非技术背景的人拼命去学提示词技巧、前端框架、数据库和架构术语，往往不仅学习周期漫长，**还会用自己有限的审美和认知，锁死 AI 原本更大的解空间**。

UDAD 提出一次身份降维与分工重构：**AI 时代，人类不必先成为开发者，甚至不必成为产品经理——只需要回归「真实用户 + 风控官」**。

- **对外（体验侧）**：以零基础真实用户的身份使用产品，把自己的困惑、卡点和操作障碍当成最高信噪比的反馈信号。
- **对内（风险侧）**：像大公司的风控部或交易员一样，不啃底层代码，但死死守住价值底线与最大止损线。

---

### 五大核心支柱

1. **外行干预悖论 & 无知资产化**：外行的微观技术干预会拉低产品上限；反过来，零基础视角摆脱了「知识的诅咒」，恰恰是面向大众产品最稀缺的可用性测试资产。
2. **需求锚点原则**：Idea 必须由真实人类发起。AI 存在「需求幻觉」，脱离真实人类痛点会虚构出大量伪需求。
3. **风控与撞击原则**：人类用零技术术语的「红线清单」划定止损边界；验收不靠读代码，而是引入**空白记忆的三方审查 AI**做**破坏性演示（Crash Test）**。
4. **不进后厨原则**：用户只当食客、只报真实症状（看不懂、找不到、不醒目），不进后厨教厨师怎么炒菜；把大白话翻译成技术改动是 AI 团队的本分。
5. **二分破局与群体演化**：有成熟竞品就向「大饭店」学习校准；无成熟竞品就利用 AI 低成本「抽卡」出多版样板，小范围免费投放给真实大众试用，用**统计学**抓最大痛点，靠**习惯论**守住基本盘。

---

### 协作闭环

```text
[1. 人类提出 Idea 与红线]  —— 锚定真实需求，划定资金/隐私/不可逆/合规止损线
            │
            ▼
[2. 多 AI 调研、设计与开发] —— 取长补短分工实现，交付可实际运行的 Demo
            │
            ▼
[3. 空白记忆三方审查 AI]    —— 不看开发上下文，照着红线做「破坏性演示」
            │
            ▼
[4. 人类以真实用户试用]     —— 不进后厨，只报真实任务中的困惑、卡点与障碍
            │
            ▼
[5. 返工瘦身 / 外部破局]    —— 持续清理冗余代码；遇僵局则「学大饭店」或「抽卡公测」
            │
            └─────────────────── 统计学筛最大痛点，循环迭代 ───────────────────┘
```

---

### 文档导航（可扩展结构）

本仓库按「理论 → 实操 → 边界 → 真实案例」分层维护，后续将随着 Ray 的实际 AI 研发实践持续演进：

- [理论深度篇 · docs/THEORY.md](docs/THEORY.md) — 完整阐述 UDAD 的核心命题、角色分工与演化逻辑
- [实操工作流 · docs/WORKFLOW.md](docs/WORKFLOW.md) — 零术语「5 条红线清单」、空白记忆三方破坏性审查规范、迭代瘦身与反馈筛选
- [适用边界与自我挑刺 · docs/BOUNDARIES.md](docs/BOUNDARIES.md) — 明确不适用领域、已知脆弱点与当前回应
- [真实案例库 · cases/README.md](cases/README.md) — 面向未来实战的案例索引与标准化记录模板（持续扩充）

---

### 提出与记录

- **提出者**：Ray（[@ray404butworks](https://github.com/ray404butworks)）
- **首次记录日期**：2026-11-27
- **当前版本**：v0.2（随真实项目实践持续更新）
- **说明**：这套方法论是从我作为一个普通 AI 使用者的真实实践里长出来的，不是象牙塔里的论文，还在边用边改。欢迎拿去试、欢迎直接来挑刺，也欢迎用真实项目里的踩坑把它一起磨扎实。

*Note: UDAD grew out of real-world practice as an everyday AI user, not an ivory-tower paper. It is a living framework—try it, challenge it, and help sharpen it with real cases.*
