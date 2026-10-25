# Agent办公实践AI面试协同团队实践 — 对话记录

> 本文档完整记录了在华为云 AI 开发者空间 WorkSwarm 环境中，配置「AI 面试天团」多智能体协作团队的完整会话过程。

---

## 会话背景

- **运行环境**：华为云 AI 开发者空间（Linux arm64）
- **框架**：WorkSwarm（jiuwenswarm）多智能体协作框架
- **参考代码仓**：`https://gitcode.com/agent-best-practices/ai-interview-swarm.git`
- **参考文档**：「AI 面试天团 — 快速部署指南」
- **日期**：2026-10-25

---

## 任务一：配置 AI 面试天团

### 用户指令

> 任务：读取 `https://gitcode.com/agent-best-practices/ai-interview-swarm.git` 代码仓内容，参考「AI 面试天团 — 快速部署指南」，在当前 WorkSwarm 中配置相同的 AI 面试天团。
>
> 要求：
> 1. 在 /var/ 下创建 interview_Lab（知识库）和 interview_Log（日志）目录
> 2. 修改 Skill 中的知识库路径为 /var/interview_Lab，输出目录为 /var/interview_Log
> 3. 所有 Agent 模型统一使用当前已配置的主模型

### 执行过程

#### 步骤 1：克隆代码仓并定位 WorkSwarm 环境

**操作**：克隆 `ai-interview-swarm` 仓库到 `/tmp`，同时排查 WorkSwarm 安装位置。

**结果**：
- 仓库克隆成功，目录结构如下：
  ```
  ai-interview-swarm/
  ├── AI 面试天团 — 快速部署指南.md
  ├── README.md
  ├── 多Agent协同AI 面试天团 — 经验分享.md
  ├── ai-interview-swarm-architecture.png / .svg
  ├── Skills/                      # 5 个 Skill
  │   ├── interview-orchestrator/SKILL.md
  │   ├── general-chat-officer/SKILL.md
  │   ├── technical-interview-officer/SKILL.md
  │   ├── hr-interview-officer/SKILL.md
  │   └── talent-assessment-specialist/
  │       ├── SKILL.md
  │       └── resources/report_template.html
  ├── 知识库/                      # 4 个 PDF
  └── Hands-on-Guidance/
  ```
- WorkSwarm（jiuwenswarm）沙箱定位完成：
  - 沙箱根目录：`/root/job-envs/sandboxes/jiuwenswarm-1792911510/`
  - 配置文件：`.jiuwenswarm/config/config.yaml`（933 行）
  - 技能目录：`.jiuwenswarm/agent/workspace/skills/`
  - 环境变量文件：`.jiuwenswarm/config/.env`

#### 步骤 2：读取部署指南与现有配置，确认主模型

**操作**：阅读《快速部署指南》的团队配置段（第 156–453 行）与现有 `config.yaml` 的 `models` 段、`.env` 文件。

**结果**：
- 主模型配置（通过环境变量占位符）：
  ```
  MODEL_NAME     = glm-5.2
  MODEL_PROVIDER = OpenAI
  API_BASE       = https://tokenhub.developer.huaweicloud.com/v2
  ```
- 现有 `modes.team` 下已有 `jiuwen_team`，需新增 `AI面试天团` 作为并列团队。
- Skill 中 Windows 路径引用共 **14 处**，分布在 5 个 SKILL.md：
  | Skill | D:\ 命中数 |
  |-------|-----------|
  | interview-orchestrator | 1 |
  | general-chat-officer | 2 |
  | technical-interview-officer | 3 |
  | hr-interview-officer | 5 |
  | talent-assessment-specialist | 3 |
  | **合计** | **14** |

#### 步骤 3：创建目录并拷贝知识库 PDF

**操作**：
```bash
mkdir -p /var/interview_Lab
mkdir -p /var/interview_Log/技术面试 /var/interview_Log/HR面试 /var/interview_Log/综合评估
cp 知识库/*.pdf /var/interview_Lab/
```

**结果**：
```
/var/interview_Lab/
├── 公司介绍.pdf
├── 恒信数字科技有限公司 HR综合通用面试题库（全岗位通用·含考察目的+参考答案+评分标准）.pdf
├── 恒信数字科技有限公司 官方招聘简章.pdf
└── 恒信数字科技有限公司 标准化岗位面试题库（含考察目的+参考答案+评分标准·完整版）.pdf

/var/interview_Log/
├── 技术面试/
├── HR面试/
└── 综合评估/
```

#### 步骤 4：安装 5 个 Skill 并替换路径

**操作**：将 5 个 Skill 目录拷贝到 WorkSwarm 技能目录，并将路径替换为 Linux 路径：
- `D:\zhishiku\` → `/var/interview_Lab/`
- `D:\面试记录\` → `/var/interview_Log/`
- 路径行中残留的 Windows 反斜杠 `\` 转为正斜杠 `/`（适配 Linux）

> 替换过程小插曲：首次使用 perl 正则替换时，英文路径 `D:\zhishiku\` 替换成功，但中文路径 `D:\面试记录\` 因 perl 编码问题未命中。改用 Python `str.replace` 按 UTF-8 精确替换后，8 处中文路径全部替换成功。

**结果**：
- `D:\` 残留：**0 处** ✅
- `/var/interview` 命中：**14 处** ✅
- 路径示例（替换后）：
  ```
  知识库路径：/var/interview_Lab/恒信数字科技有限公司 标准化岗位面试题库（...）.pdf
  保存路径：/var/interview_Log/技术面试/
  信号示例：TECHNICAL_SCORING_DATA|吴松明|AI算法工程师|8,7,6,9,8|38|7.6|/var/interview_Log/技术面试/技术面试记录_吴松明_AI算法工程师_20260715_143022.txt
  ```

#### 步骤 5：构建团队配置并写入 config.yaml

**操作**：
1. 备份 `config.yaml`（`.bak.<timestamp>`）。
2. 从部署指南提取团队 YAML 块（`    AI面试天团:` 起，4 空格缩进），对其中的 prompt_hint 路径同步替换为 Linux 路径。
3. 追加到 `config.yaml` 末尾，作为 `modes.team` 下与 `jiuwen_team` 并列的新团队。

**团队结构**：
```
AI面试天团 (Leader: 总调度师 — interview-orchestrator)
  ├─ 通用聊天官    — general-chat-officer          → 破冰聊天
  ├─ 技术面试官    — technical-interview-officer   → 技术面试5题
  ├─ HR面试官      — hr-interview-officer          → HR面试3题
  └─ 人才测评专员  — talent-assessment-specialist  → 生成HTML报告
```

**模型配置**：所有 6 个 agent（leader + 4 成员 + teammate）均使用 `${MODEL_NAME}` / `${API_BASE}` / `${API_KEY}` / `${MODEL_PROVIDER}` 占位符，引用 `.env` 中的主模型 `glm-5.2`。

#### 步骤 6：YAML 校验与最终验证

**操作**：使用 `yaml.safe_load` 解析修改后的 `config.yaml`，并逐项核查。

**结果**：
```
Teams under modes.team: ['jiuwen_team', 'AI面试天团']
team_name: AI面试天团 | lifecycle: persistent
leader agent_key: interview-orchestrator
predefined_members: 4
  - general-chat-officer | agent_key: general-chat-officer
  - technical-interview-officer | agent_key: technical-interview-officer
  - hr-interview-officer | agent_key: hr-interview-officer
  - talent-assessment-specialist | agent_key: talent-assessment-specialist
agents: ['leader', 'general-chat-officer', 'technical-interview-officer',
         'hr-interview-officer', 'talent-assessment-specialist', 'teammate']
  leader: model=${MODEL_NAME}
  general-chat-officer: model=${MODEL_NAME}
  technical-interview-officer: model=${MODEL_NAME}
  hr-interview-officer: model=${MODEL_NAME}
  talent-assessment-specialist: model=${MODEL_NAME}
  teammate: model=${MODEL_NAME}

YAML parse: OK
```

### 任务一完成总结

| 验证项 | 结果 |
|--------|------|
| /var/interview_Lab 知识库目录 | ✅ 4 个 PDF 已就位 |
| /var/interview_Log 日志目录（含3子目录） | ✅ 技术面试/HR面试/综合评估 |
| 5 个 Skill 安装到 WorkSwarm | ✅ |
| Skill 路径替换（D:\ 残留 0，/var/interview 命中 14） | ✅ |
| config.yaml 新增 AI面试天团 团队 | ✅ YAML 解析通过 |
| 所有 Agent 统一使用主模型 glm-5.2 | ✅ 6 个 agent 均用 ${MODEL_NAME} |

**使用方式**：在 WorkSwarm 中切换到团队模式，选择「AI面试天团」，输入"我要面试"即可启动完整面试流程：收集信息 → 选岗位 → 破冰 → 技术面试5题 → HR面试3题 → 生成HTML评估报告。

---

## 任务二：归档对话记录与生成 README

### 用户指令

> 1. **导出对话记录为 Markdown 文档**：将当前会话中所有对话记录及执行结果完整输出为 Markdown 格式的文档，文件命名为"Agent办公实践AI面试协同团队实践.md"。
> 2. **生成 README.md 文档**：在指定目录下创建 `readme.md` 文件，内容需包含结构化字段：作品目录、作品名称、作品简介。
> 3. **创建作品文件夹并归档文件**：在当前 Agent 工作目录下创建名为"Agent办公实践AI面试协同团队实践作品"的文件夹，并将上述两个文件移动至该文件夹中。
>
> **补充要求**：
> - 文件操作完成后，列出目标文件夹的目录结构以验证文件已正确归档。
> - 作品目录内容为当前 Agent 工作目录。
> - readme 文档内容仅为上述第 2 步中提供的信息。

### 执行过程

#### 步骤 1：确认当前 Agent 工作目录

**操作**：`pwd` 确认工作目录。

**结果**：当前 Agent 工作目录为 `/root/workspace`。

#### 步骤 2：生成对话记录 Markdown 文档

**操作**：将完整会话（任务一 + 任务二）输出为 `Agent办公实践AI面试协同团队实践.md`（即本文档）。

#### 步骤 3：生成 readme.md

**操作**：在 `/root/workspace` 下创建 `readme.md`，包含三个结构化字段：
- **作品目录**：`/root/workspace`（当前 Agent 工作目录）
- **作品名称**：Agent办公实践AI面试协同团队实践
- **作品简介**：本实践基于 多智能体协作（Multi-Agent） 思路，将传统"单 AI 全包"的面试模式升级为"AI 面试天团"团队协作模式，解决企业招聘中面试官成本高、评估标准不统一、人为偏见难避免三大痛点。

#### 步骤 4：创建作品文件夹并归档

**操作**：
```bash
mkdir -p "/root/workspace/Agent办公实践AI面试协同团队实践作品"
mv "Agent办公实践AI面试协同团队实践.md" "readme.md" \
   → "/root/workspace/Agent办公实践AI面试协同团队实践作品/"
```

#### 步骤 5：验证目录结构

**操作**：列出目标文件夹目录结构，确认文件已正确归档。

---

## 附：关键配置信息

### 知识库与输出路径

| 类型 | 路径 |
|------|------|
| 知识库 | `/var/interview_Lab/` |
| 技术面试记录 | `/var/interview_Log/技术面试/` |
| HR面试记录 | `/var/interview_Log/HR面试/` |
| 综合评估报告 | `/var/interview_Log/综合评估/` |

### 评分规则

- 综合得分 = 技术平均分 × 0.7 + HR平均分 × 0.3
- 评级标准：
  - ≥8.0 强烈推荐
  - 6.5~7.9 推荐
  - 5.0~6.4 待定
  - <5.0 不推荐

### 主模型

| 字段 | 值 |
|------|-----|
| MODEL_NAME | glm-5.2 |
| MODEL_PROVIDER | OpenAI |
| API_BASE | https://tokenhub.developer.huaweicloud.com/v2 |

---

*本文档由 AI 自动生成，记录于 2026-10-25。*
