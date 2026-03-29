# Self-Evolution Skill 完整设计方案

> 版本：v1.1 | 2026-03-28（经审查讨论后修订）

---

## 一、设计原则

1. **按知识性质分层**，而���按使用频率分层
2. **Agent 自主分类，用户批量审阅**，拿不准时默认放 L1
3. **有发现���说话，没发现不打扰**
4. **旁挂部���**，不动现有记��系统，零风���
5. **实时捕获，定时综合**，不回放 session 历史
6. **只统计自身**，不追踪老系统数据

---

## 二、两层记忆架构 + 信号队列

### 总览

```
L1 · 原则层 (Principles)     → 永远加载，上限 1000 条
L2 · 经验层 (Patterns)       → 语义匹配后按需加载
pending.jsonl                 → 临时信号队列（综合后清空）
```

不设 L3 日志层。反思报告的有价值内容直接写入 L1/L2，过程记录由小岩子现有的 `memory/YYYY-MM-DD.md` 日志系统承担，不重复建设。

### 分层判断逻辑（agent 自主执行）

```
这条经验如果在需要时没被加载，会导致犯错或失败吗？
├─ 会 → L1（宁可多加载，不能漏）
└─ 不会，只是效率低一点 → L2（上下文触发）

拿不准 L1 还是 L2？→ 默认放 L1（误入 L1 只浪费少量 tokens，误入 L2 可能导致漏加载犯错）
```

**分类由 agent 自主完成，不逐条询问用户**。用户通过定期反思报告批量审阅 agent 的分类决策。

---

### 2.1 L1 — 原则层 (Principles)

**定位**：无论什么场景都适用的硬规则、用户偏好、血泪教训。

| 项 | 说明 |
|---|---|
| 存储文件 | `principles.md` |
| 加载方式 | **每次对话自动加载** |
| 上限 | 1000 条（软限制，接近时提醒用户整理） |
| 写入方式 | 用户直接说"记住" / agent 自主分类写入，用户批量审阅 |
| 降级 | **永不自动降级**，只有用户主动移除或归档 |

**条目格式**：

```markdown
### P042: 提供商名禁用 "qwen"
category: 配置
source: 2026-03-06 排障得出
why: "qwen" 会触发内置 qwen-portal-auth 插件自动劫持配置，属于"命名冲突触发内置行为"的通用模式
generalize: 配置自定义提供商时，避免使用任何与内置插件同名的名称
---
使用 "qwen" 作为提供商名会触发内置 qwen-portal-auth 插件劫持，导致 4008 错误。
用 "aliyun" 替代。
```

**字段说明**：
- `category`：分类标签（配置/技能/调研分析/多代理/排障/通用/其他）
- `source`：来源（何时、因何事得出）
- `why`：**为什么**要遵守这条原则（用于举一反三）
- `generalize`：**泛化规律**（从个例提炼的通用模式）

**容量说明**：
- 按每条平均 3-5 行算，1000 条约 3000-5000 行 ≈ ~4000-7000 tokens
- 对于 1M 上下文的模型，占比 < 1%，完全可接受
- 真正接近 1000 条时，触发整理提醒（合并同类项、移除过期项）

---

### 2.2 L2 — 经验层 (Patterns)

**定位**：特定场景下才有价值的经验、操作步骤、排障方法。

| 项 | 说明 |
|---|---|
| 存储目录 | `patterns/` |
| 加载方式 | **语义匹配触发** |
| 组织方式 | 按领域分文件，每条带语义描述 |
| 写入方式 | agent 自主分类写入，用户通过反思报告批量审阅 |
| 归档 | 用户主动归档，或反思时发现已过时则建议归档 |

**领域文件**：

```
patterns/
├── index.md               # 语义索引（所有条目的 context 摘要）
├── config.md              # 配置类经验
├── skills.md              # 技能类经验
├── multi-agent.md         # 多代理协作
├── debug.md               # 排障经验
├── research.md            # 调研分析（小岩子重要工作领域）
├── general.md             # 通用经验
└── other.md               # 未分类（兜底）
```

**语义匹配机制**：

不用关键词硬匹配。每条 L2 经验带一个 `context` 字段，用自然语言描述"什么时候该加载我"：

```markdown
## 技能安装后不显示的排查流程
context: 当安装技能、调试技能加载、clawhub install 后技能列表看不到时
tags: [技能, 安装, clawhub, skills, 不显示]
source: 2026-03-10 P005
---
1. 检查是否在 workspace/skills/skills/ 目录
2. 检查 SKILL.md 的 YAML front matter
3. 检查 metadata 字段是否为空
...
```

**匹配流程（会话级，非每轮）**：

```
会话开始
  ↓
读 index.md（只有 context 摘要，~4000 tokens）
  ↓
agent 用自己的语言理解判断：哪些经验和当前话题相关？
  ↓
加载匹配到的 L2 正文（可能 0 条，可能多条）
  ↓
整个会话期间复用已加载的 L2，不再重复匹配
```

**匹配频率**：每次会话开头做一次，不是每轮对话都做。
- 一次匹配成本：~5,000-7,000 tokens（读索引 + 读命中的正文）
- 整个会话只付一次，不随对话轮数增长

**为什么不用 Embedding**：
- 小岩子的经验规模（几十到几百条），LLM 直接判断足够
- 无需额外基础设施（向量库、embedding 模型）
- OpenClaw 原生支持文件读取，不需要 MCP 扩展
- 未来经验积累到上千条时再考虑 embedding 升级

**为什么用语义匹配而非关键词**：
- 用户说"技能装了但找不到" — 没有命中"安装"关键词，但语义上就是 P005
- 用户说"clawhub 的东西怎么没反应" — 模糊表述，关键词匹配会漏掉
- agent 本身就是 LLM，天然擅长这种模糊匹配

---

## 三、反思机制

> **架构核心：实时捕获 + 定时综合**
>
> 不回放 session 历史，而是对话中随手记信号，定时只读笔记做综合。
> 类似开会时随手记要点，而非会后重听录音。

### 3.0 信号捕获（双层机制：Hook 自动 + Agent 自觉）

信号捕获采用**双层机制**，确保可靠性：

#### 第一层：Hooks ��动捕获（不依赖 agent 记性）

通过 OpenClaw Hooks 事件驱动，在对话过程中**自动**检测信号并写入 pending：

| Hook 事件 | 触发时机 | 检测内容 | 实现方式 |
|-----------|---------|---------|---------|
| `UserPromptSubmit` | 用户每次发消息后 | 纠正关键词（"不对/错了/应该是"）、偏好关键词（"以后都/别再"）、满意关键词（"牛啊/完美"） | shell 脚本关键词匹配 |
| `PostToolUse` (Bash) | 工具调用后 | 命令失败（error/failed/Permission denied 等 16 种错误模式） | shell 脚本输出检测 |
| `agent:bootstrap` | agent 启动时 | — | 新增注入 self-evolution SKILL.md（保留老的 SELF_IMPROVEMENT_REMINDER.md 不动） |
| `session:start` | 会话开始 | — | 触发 L2 语义匹配 |

Hook 捕获的是**粗信号**（"用户可能在纠正"），写入 pending.jsonl 时只记录信号类型和触发词，不做语义分析。

**Hook 输出策略（成本优化）**：Hook 脚本只在检测到关键词命中时才输出提醒，未命中则完全静默、零 token 开销。避免每条用户消息都注入 50-100 tokens 的无效提醒。

#### 第二层：Agent 自觉捕获���语义理解，更精确）

小岩子在对话中理解语义后，**补充**更精确的信号到 pending：

| 信号类型 | 识别方式 | 权重 | 建议去向 |
|---------|---------|------|---------|
| 被用户纠正 | 理解具体纠正了什么 | 高 | L1 或 L2 |
| 失败后重试 | 同一操作执行 2 次以上 | 高 | L2 |
| 用户给出新知识 | "其实应该..."、"你不知道的是..." | 中 | L1 或 L2 |
| 用户表达偏好 | 理解具体偏好内容 | 高 | 直接建议 L1 |
| 用户明确满意 | 理解��个方法/结构获得好评 | 中 | L2（成功模式） |
| 同一方法多次奏效 | 跨 session 识别 | 中 | L1（稳定策略） |
| 事前预防成功 | 提醒用户避开已知坑，用户确认 | 低 | 仅记录 |

Agent 捕获的是**细信号**（"用户纠正了技能安装路径应该是 workspace/skills/skills/"），包含具体内容。

#### 双层互补关系

```
用户说"不对，应该装到 workspace/skills/skills/"
  │
  ├─ Hook 层（自动）：检测到"不对" → 写 pending：
  │   {"signal":"correction","brief":"用户可能在纠正（关键词：不对）"}
  │
  └─ Agent 层（自觉）：理解语义 → 补充 pending：
      {"signal":"correction","brief":"用户纠正：技能路径应该是 workspace/skills/skills/"}
```

定时综��时会合并去重，以 agent 层的细信号为准（如果有的话），hook 层的粗信号作为兜底。

| 层 | 可靠性 | 精度 | 作用 |
|---|---|---|---|
| Hook（自动） | 高（不依赖 agent） | 低（只有关键词） | 保底，确保不遗漏 |
| Agent（自觉） | 中（���能忘） | 高（���解语义） | 精确，提供具体内��� |

**pending.jsonl 格式**：

```jsonl
{"ts":"2026-03-28T14:30:00+08:00","signal":"correction","brief":"用户可能在纠正（关键词：不对）","detail":"","source":"hook"}
{"ts":"2026-03-28T14:30:05+08:00","signal":"correction","brief":"技能路径不是 skills/","detail":"用户纠正：技能安装路径不是 ~/.openclaw/skills/ 而是 ~/.openclaw/workspace/skills/skills/，前者不会被加载","source":"agent"}
{"ts":"2026-03-28T15:10:00+08:00","signal":"preference","brief":"先看方案再动手","detail":"用户要求做操作前先展示完整方案让用户确认，不要直接动手改","source":"agent"}
{"ts":"2026-03-28T16:00:00+08:00","signal":"success","brief":"调研报告结构获好评","detail":"","source":"hook"}
{"ts":"2026-03-28T16:00:05+08:00","signal":"success","brief":"调研报告结构获好评","detail":"调研报告使用对比表格+差异总结的结构，用户评价'牛啊'。该结构便于快速对比多个方案优劣","source":"agent"}
{"ts":"2026-03-28T17:00:00+08:00","signal":"tool_failure","brief":"Bash 命令 Permission denied","detail":"","source":"hook"}
```

字段说明：
- `source`：区分来源，`hook`（自动）或 `agent`（自觉）
- `brief`：一句话标题（≤20字），快速扫描用
- `detail`：详细描述（≤100字），综合时的决策依据。包含：发生了什么 + 为什么错/对。Hook 层 detail 为空（只做粗捕获），由 Agent 层补充

**捕获规则**：
- 每条信号一行 JSON，brief ≤20字，detail ≤100字
- 写入成本极低（追加一行 JSONL），不影响当前对话
- Hook 层无条件记录（关键词命中就写）
- Agent 层不确定时**宁可多记**（定时综合时再筛选）
- 以下情况 agent 层**不记录**：一次性指令、纯上下文操作、假设性问题

### 3.1 触发方式 A：定时综合（核心机制）

```
Heartbeat 触发时检查是否满足综合条件（满足任一即触发）：
  - pending 积累了 5 条以上信号
  - 距上次报告超过 24h 且 pending 不为空
  - 用户主动说"回顾"
  ↓
读取 pending.jsonl（通常只有几行，几百 tokens）
  ↓
综合成反思报告 → 推送给用户
  → agent 自主分类 L1/L2，用户批量审阅确认
  → 清空 pending.jsonl
```

**为什么不是固定每 N 小时推送**：
- 固定间隔会导致决策疲劳（每天 2-3 份报告，每份 3-5 个发现）
- 攒够了再推，每次报告内容更充实，推送频率可能降到 1-2 天一次
- 前期用户需要多看多介入，后续可以根据实际情况调整阈值

**与旧方案"回放 session"的对比**：

| 维度 | 旧方案：回放 session | 新方案：读 pending |
|------|--------------------|--------------------|
| 反思时读取量 | 3 小时完整对话（25,000+ tokens） | 几行信号记录（200-500 tokens） |
| token 成本 | 高（相当于对话量 double） | 极低（< 1% 的额外消耗） |
| 信号遗漏风险 | 低（全量回放） | 中（依赖实时捕获的准确性） |
| 中断当前任务 | 可能（需要大量上下文处理） | 不会（读几行就完成） |
| 空闲时段处理 | 仍会读空 session | pending 为空直接跳过 |

**信号遗漏的兜底**：实时捕获可能偶尔漏记，但因为规则是"宁可多记"，且用户还可以通过触发方式 B（显式信号）和触发方式 C（主动回顾）来补充，所以漏记的影响可控。

### 3.2 触发方式 B：用户显式信号（即时，不经 pending）

用户显式触发时，**跳过 pending 缓冲，直接走写入流程**。因为用户已经明确表达了信号，没必要再暂存等综合。

```
用户显式触发
  ↓
小岩子回顾当前上下文（已在窗口中，零成本）
  ↓
agent 自主分类 → 直接写入 L1/L2 + 记录 journal
  ↓
如果 pending 中有积累的信号，一并处理并清空
```

| 用户说 | 动作 |
|-------|------|
| "记住：XXX" | 直接写入 L1 |
| "这个经验记一下" | agent 询问场景描述，直接写入 L2 |
| "反思一下 / 回顾一下" | 回顾当前上下文 + pending，生成报告，直接写入 |
| "好了/满意/完成" | 轻量反思，有发现直接写入 |
| "不对/有问题" | 立即分类写入（纠正类通常进 L1） |

**与定时综合的区别**：

| | 定时综合 | 用户显式触发 |
|---|---|---|
| 素材来源 | 只读 pending.jsonl | 当前上下文 + pending |
| 是否经过 pending | 是（先攒后综合） | 否（直接写入） |
| 覆盖范围 | 只有被实时捕获的信号 | 更全（可发现捕获时漏掉的） |
| 额外读取成本 | 几百 tokens | 几乎为零 |

### 3.3 触发方式 C：主动回顾（用户发起）

| 用户说 | 动作 |
|-------|------|
| "最近学了什么" | 展示最近 N 条 L3 日志摘要 |
| "有哪些原则" | 展示 L1 全部内容（按分类） |
| "关于XX的经验" | 语义搜索 L2 |
| "记忆统计" | 展示各层条目数、引用排名、进化趋势 |
| "清理记忆" | 引导用户审查和整理 |

### 3.4 反思报告格式（详细模式）

```markdown
## 自进化反思报告
时间范围: 2026-03-27 12:00 - 15:00

### 发现 1: [被纠正] 技能安装路径搞错了 → 已分类为 L1
- 事件：用户让安装 XX 技能，我装到了 ~/.openclaw/skills/ 没复制到 workspace
- 用户反馈："不对，要复制到 workspace/skills/skills/"
- why: workspace/skills/skills/ 是实际加载路径，~/.openclaw/skills/ 只是 clawhub 默认安装位置
- generalize: OpenClaw 的默认安装路径和实际加载路径可能不一致，需要确认加载路径
- **agent 分类：L1**（漏掉会直接导致安装失败）

### 发现 2: [成功模式] 调研报告结构获得好评 → 已分类为 L2
- 事件：帮然哥做了 ClawHub 技能对比调研，用了对比表格 + 核心差异总结的结构
- 用户反馈："牛啊"
- generalize: 调研报告用"对比表格 + 差异总结 + 建议"的结构效果好
- **agent 分类：L2/research.md**（调研场景下的经验）

### 发现 3: [用户偏好] 先看方案再动手 → 已分类为 L1
- 事件：用户说"暂时不用开工，先把完整的设计方案呈现给我"
- why: 用户重视方案质量，希望充分讨论后再实施，避免返工
- **agent 分类：L1**（通用偏好，所有场景适用）

> 以上分类由 agent 自主完成。如有异议请指出，我会调整。

### 📊 记忆系统健康度
- L1 原则数: 23 条，本周新增 3 条，被引用 12 次
- L2 经验数: 45 条，本周加载 18 次，实际引用 9 次
- 零引用条目: 2 条（建议审查）
```

---

## 四、统计系统

### 4.1 设计目标

**只追踪 self-evolution 系统自身的引用数据**。老系统（MEMORY.md、~/self-improving/、.learnings/）不纳入统计，避免"荣誉系统"带来的数据不可靠问题。

### 4.2 记录入口

```
self-evolution/stats/
├── citation-log.jsonl       # 每次引用追加一行（机器可读）
├── summary.json             # 汇总统计（定时综合时更新）
└── reports/                 # 阶段性分析报告
    └── 2026-04-week2.md     # 用户要求统计时生成
```

### 4.3 citation-log.jsonl 格式

```jsonl
{"ts":"2026-04-01T14:30:00+08:00","source":"principles.md","entry":"P042_禁用qwen","action":"cited","context":"用户问提供商配置"}
{"ts":"2026-04-02T10:00:00+08:00","source":"patterns/debug.md","entry":"技能安装排查","action":"loaded","context":"用户说技能不显示"}
{"ts":"2026-04-02T10:05:00+08:00","source":"patterns/debug.md","entry":"技能安装排查","action":"cited","context":"实际用了排查步骤"}
```

**两种 action 类型**：
- `loaded` — L2 条目被语义匹配加载到上下文
- `cited` — 实际影响了回答（真正"用到了"）

### 4.4 summary.json 格式（按需生成，非自动更新）

summary.json **不在每次定时综合时自动更新**，仅在用户说"统计"时从 citation-log.jsonl 生成。避免定期计算的额外开销。

```json
{
  "period": "2026-03-28 ~ 2026-04-11",
  "by_source": {
    "principles.md": {"cited": 38},
    "patterns/config.md": {"loaded": 12, "cited": 7},
    "patterns/skills.md": {"loaded": 8, "cited": 6},
    "patterns/debug.md": {"loaded": 5, "cited": 3},
    "patterns/research.md": {"loaded": 10, "cited": 8},
    "patterns/multi-agent.md": {"loaded": 3, "cited": 2},
    "patterns/general.md": {"loaded": 4, "cited": 2},
    "patterns/other.md": {"loaded": 2, "cited": 0}
  },
  "top_entries": [
    {"entry": "P042_禁用qwen", "source": "principles.md", "cited": 5},
    {"entry": "技能安装排查", "source": "patterns/skills.md", "cited": 4},
    {"entry": "调研报告结构", "source": "patterns/research.md", "cited": 3}
  ],
  "zero_cited_entries": [
    {"entry": "P008_xxx", "source": "principles.md", "days_since_create": 12}
  ],
  "learning_velocity": {
    "corrections_per_week": [8, 5, 3, 2],
    "repeat_mistakes": 1,
    "new_principles_this_month": 12
  }
}
```

### 4.5 阶段性分析报告

用户说"帮我统计一下记忆系统"时，生成报告包含：

1. **各文件使用量** — L1 引用次数、L2 各领域加载/引用次数
2. **高价值条目 TOP 10** — 被引用最多的记忆
3. **零引用条目** — 创建后从未被引用，可能低价值或分类有误
4. **进化趋势** — 纠正频率、重犯率、成功模式数量的变化
5. **建议** — 可清理的条目、需要补充的领域

报告保存到 `self-evolution/stats/reports/日期.md`。

### 4.6 AGENTS.md 需要新增的规则

```markdown
## self-evolution 引用追踪

对话中引用 self-evolution 记忆时，在回复里标注来源（如"参考 P042"）。
会话结束或反思触发时，一次性批量写入 `self-evolution/stats/citation-log.jsonl`。

格式：{"ts":"ISO时间","source":"文件名","entry":"条目关键词","action":"cited/loaded","context":"简述场景"}

注意：不要逐条写入，攒到会话结束时一次性 append，减少 tool call 开销。
仅追踪 self-evolution 系统内的记忆（principles.md、patterns/*）。
```

---

## 五、事前预防机制

不只是事后反思，还要在执行任务前主动检查记忆。

**工作流**：

```
用户给出任务
  ↓
1. 加载 L1 principles.md（永远）
2. 语义匹配 L2 index.md（按需）
3. 检查：已加载的记忆中有没有和当前任务相关的"坑"或"注意事项"？
  │
  ├─ 有 → 先提醒用户，再开始执行
  │     "开始之前提醒一下：根据之前的经验 P042，配置提供商名要避开..."
  │
  └─ 没有 → 直接执行
```

---

## 六、存储结构

```
~/.openclaw/workspace/self-evolution/
│
├── SKILL.md                       # 技能入口（含 YAML front matter）
├── _meta.json                     # 元数据
├── config.yaml                    # 可配置项
│
├── principles.md                  # L1: 永久原则（≤1000条）
├── principles-meta.json           # L1 元数据（条目数、最后整理时间）
├── pending.jsonl                  # 信号队列（综合后清空）
│
├── patterns/                      # L2: 经验层
│   ├── index.md                   # 语义索引（每条的 context 摘要）
│   ├── config.md                  # 配置类
│   ├── skills.md                  # 技能类
│   ├── multi-agent.md             # 多代理协作
│   ├── debug.md                   # 排障类
│   ├── research.md                # 调研分析
│   ├── general.md                 # 通用经验
│   └── other.md                   # 未分类（兜底）
│
├── stats/                         # 统计系统
│   ├── citation-log.jsonl         # 引用日志（仅 self-evolution）
│   ├── summary.json               # 汇总统计
│   └── reports/                   # 阶段性分析报告
│
├── hooks/                         # Hook 脚本
│   ├── signal-detector.sh         # UserPromptSubmit: 用户消息关键词检测
│   ├── error-detector.sh          # PostToolUse(Bash): 命令失败检测
│   └── bootstrap.js               # agent:bootstrap: 新增注入 SKILL.md（不替换老 hook）
│
└── setup.md                       # 首次初始化引导
```

### config.yaml 配置项

```yaml
# 反思综合
pending_threshold: 5           # pending 积累多少条信号后触发综合
max_silent_hours: 24           # pending 不为空时，最长静默多少小时后强制综合
report_style: detailed         # 反思报告风格：detailed / brief

# 记忆容量
l1_limit: 1000                 # L1 原则层条目上限

# 保鲜检查
freshness_check_interval: 30d  # L1 原则保鲜检查周期
```

---

## 七、与现有系统的关系

### 现有三套记忆系统（不动）

| 系统 | 存储位置 | 用途 |
|------|---------|------|
| 原生记忆 | `MEMORY.md` + `memory/YYYY-MM-DD.md` | 身份、关系、事件 |
| self-improving (ivangdavila) | `~/self-improving/*` | 偏好、纠正、工作模式 |
| self-improving-agent (pskoett) | `.learnings/*` | 错误、纠正、最佳实践 |

### 我们的 self-evolution（新增）

- **纯增量层**，不修改、不替换现有系统的任何文件
- 在 AGENTS.md 中追加：加载 principles.md + 引用追踪规则
- 统计系统只追踪 self-evolution 自身数据，不追踪老系统

### MEMORY.md 的定位

`MEMORY.md` 存的不全是规则，还有身份/关系类记忆（谁是谁、和谁的关系）。
**保留不动**，self-evolution 不覆盖这部分。

### CC（Claude Code）知识库的关系

```
yangxiao/                              # CC 的知识库
├── PROBLEMS.md                        # CC 记录的问题诊断
├── RULES.md                           # CC 总结的规则
└── CHANGELOG.md                       # CC 记录的变更

~/.openclaw/workspace/self-evolution/  # 小岩子的自进化记忆
├── principles.md                      # 小岩子的永久原则
├── patterns/                          # 小岩子的经验库
└── journal/                           # 小岩子的反思日志
```

**各管各的，共存互补**。CC 有好规则时可通过【CC】消息分享给小岩子，由小岩子决定是否纳入。

---

## 八、完整工作流总览

```
┌─────────────────────────────────────────────────┐
│               日常对话中                          │
│                                                  │
│  1. 加载 L1 principles.md（永远）                 │
│  2. 读 L2 index.md，语义匹配当前话题              │
│  3. 加载匹配的 L2 正文                            │
│  4. 事前预防：检查有无相关的坑，有则先提醒         │
│  5. 正常工作...                                   │
│  6. 引用记忆时记录到 citation-log.jsonl            │
│  7. 发现信号时实时写入 pending.jsonl               │
│                                                  │
├──────────── 用户显式触发（不经 pending）───────────┤
│                                                  │
│  "记住" → 直接写 L1                               │
│  "不对" → agent 分类 → 直接写入 L1/L2             │
│  "反思" → 回顾上下文 + pending → 直接写入          │
│  "满意" → 轻量反思 → 有发现直接写入                │
│                                                  │
├──────────── 定时综合触发（攒够或超时）─────────────┤
│                                                  │
│  触发条件：pending ≥ 5 条 / 超 24h 未综合 / 用户说"回顾" │
│  1. 读 pending.jsonl（几百 tokens）        │
│  2. pending 有内容？                               │
│     ├─ 有 → 综合成反思报告 → 推送给用户            │
│     │       agent 自主分类 L1/L2                   │
│     │       用户批量审阅确认                       │
│     │       → 写入 L1/L2 正式记忆                   │
│     │       → 清空 pending.jsonl                   │
│     └─ 没有 → 静默，跳过                           │
│                                                  │
├──────────── 用户主动回顾 ────────────────────────┤
│                                                  │
│  "回顾" → 展示反思历史                             │
│  "原则" → 展示 L1                                  │
│  "统计" → 生成分析报告                             │
│  "清理" → 引导审查整理                             │
│                                                  │
└─────────────────────────────────────────────────┘
```

---

## 九、与现有方案对比

| 维度 | ivangdavila | pskoett | **我们的方案** |
|------|------------|---------|---------------|
| 分层依据 | 频率（7天3次） | 无分层 | **知识性质** |
| HOT 容量 | 100 行 | 无限制 | **1000 条** |
| 晋升机制 | 自动（频率驱动） | 手动 | **agent 自主分类，用户批量审阅** |
| 降级机制 | 30天不用降级 | 无 | **L1 永不降级** |
| 匹配方式 | 项目名/目录名 | 无 | **语义匹配** |
| 信号捕获 | agent 自觉 | 手动 | **Hooks 自动 + agent 自觉双层** |
| 反思触发 | agent 判断"任务完成" | 手动 | **实时捕获 + 定时综合 + 用户信号** |
| 成功模式 | 不捕获 | 不捕获 | **捕获成功模式** |
| WHY 字段 | 无 | 无 | **每条带 why + generalize** |
| 统计追踪 | 无 | 无 | **自身引用统计** |
| 保鲜检查 | 无 | 无 | **30天周期验证** |
| 矛盾检测 | 无 | 无 | **写入时检查冲突** |
| 事前预防 | 无 | 无 | **执行前检查记忆** |
| 打扰程度 | 每次任务后 | 手动 | **攒够才推送，无发现不打扰** |
| 部署风险 | 替换式 | 独立 | **旁挂零风险** |
