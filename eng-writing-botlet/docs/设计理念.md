你现在是一名顶级的 AI 架构师与高级语言导师。请为我初始化一个专注于“英语写作指导”的微型智能体应用，我们称这一类轻量化、冷热隔离的架构为 **agentic-cli-botlet**。

这个 botlet 必须严格遵循“平时读取热配置、交互生成冷日志、人类指令下才离线整算”的冷热分离架构，以保证极高的运行稳定性和极低的 Token 消耗。

请用中文为我完整生成该系统的核心配置文件、系统设计文档以及三个标准 Skill 的伪代码实现。

---

### 一、 目录结构定义 (Directory Structure)

整个 botlet 的根目录结构必须严格按照以下目录树建立：
eng-writing-botlet/
├── CLAUDE.md                   # 治理宪法（锁定工具边界与调用红线）
├── AGENTS.md                   # 行动SOP（锁定会话启动例程与交互协议）
├── data/                       # 统一数据与配置仓
│    ├── config.json            # 【热数据】当前激活的辅导策略与参数控制中心
│    ├── writing_outline.md     # 【唯一信任根】英语写作核心大纲与核心句式库
│    ├── test_history.log       # 【冷日志】Append-Only 写作练习与批改足迹
│    ├── state_adaptation.log   # 【冷日志】Append-Only 学习状态与策略调整流水
│    └── progress.log           # 【冷日志】Append-Only 进度流水日志
└── skills/                     # 标准化无状态 Skill 容器
     ├── db-tool/               # 数据治理与大纲同步工具
     ├── writing-timer/         # 视觉限时写作计时器工具
     └── review-planner/        # 离线策略整算与复习排期工具

---

### 二、 核心控制中心配置 (`data/config.json`)

请生成初始化的全局唯一控制参数文件，包含以下基础业务指标：
{
  "timer": {
    "writing_limit_mins": 30,
    "review_limit_mins": 15
  },
  "strategy": {
    "correction_strictness": "MEDIUM",
    "vocabulary_expansion_count": 3,
    "grammar_focus": ["sentence_structure", "tense_consistency"]
  },
  "version": "1.0.0"
}

---

### 三、 核心治理憲法 (`CLAUDE.md`)

必须包含以下底层红线，约束 Agent 行为：
1. **唯一信任源**：`data/writing_outline.md` 是英语写作知识点的绝对事实来源。
2. **冷热隔离红线**：日常交互会话中，Agent **绝对禁止主动读取** `data/` 下的任何 `.log` 文件。启动时仅读取一次 `data/config.json` 作为行为指南。
3. **严格仅追加 (Append-Only)**：所有 `.log` 文件对 AI 而言属于只读不改资产。所有写入必须一律采用 Append（追加到文件尾部）方式，严禁重写、删除或随机定位修改历史记录。

---

### 四、 行动 SOP 指南 (`AGENTS.md`)

必须定义标准的会话启动例程与 2 天微型写作闭环：
1. **启动例程**：读取 `data/config.json` 载入当前写作指导策略（如词汇扩展数量、语法关注点）。
2. **2天写作闭环（PD½C + ½CA 泛化版）**：
   - **Day 1 (输入与产出)**：给出写作范文或结构拆解（PD），引导用户在限时番茄钟内手写/盲打出第一稿初稿（½C），追加日志。
   - **Day 2 (批改与重构)**：针对昨天的初稿，调用高级导师人设进行语法盲批、高级词汇替换（A），形成对比卡片，更新进度。

---

### 五、 系统设计说明书 (`data/system_design.md`)

请在这个文件中详细记录：
1. **5大数据资产的存储与利用规范**（表格化陈述大纲、配置、事实表、冷日志的读写范式）。
2. **冷热分离全时段数据流向图**：描述日常复习时大模型“不读冷日志、只写冷日志”的高信噪比流向；以及在人类显式发出“*请根据近期写作记录重新评估我的写作短板*”指令时，Agent 破例读取冷日志、进行综合短板描述分析、并将最新策略刷新覆写进 `data/config.json` 的“离线批处理”流向。
3. **三大标准 Skill（db-tool, writing-timer, review-planner）的输入输出 JSON Schema 契约规范**。

---

请根据以上宏观架构蓝图，采用清晰、带有高可读性 Markdown 格式的中文，为我完整输出这套英语写作指导 botlet 的全套初始化文件内容。