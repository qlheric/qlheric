# Hi, I'm 秦莉杭 (qlheric) 👋

**AI Agent Harness & EvalOps 研发工程师 · FDE 解决方案架构师 · Java 21/25 + Python 3.12 双栈（5 年全职研发）**

> 把大模型的非确定性，收敛成**可观测、可回放、可核验**的确定性工程系统。  
> **先让系统能自证，再谈自动化 —— 没红过的绿，都是假绿。**

[![bandi-core Stars](https://img.shields.io/github/stars/qlheric/bandi-core?style=for-the-badge&logo=github&label=bandi-core&color=f59e0b)](https://github.com/qlheric/bandi-core)
[![Interactive Showcase](https://img.shields.io/badge/Live%20Showcase-qlheric.github.io-0891b2?style=for-the-badge&logo=githubpages&logoColor=white)](https://qlheric.github.io)
[![3D Frontend Showcase](https://img.shields.io/badge/3D%20Frontend%20Lab-Live%20Demo-ff6b2c?style=for-the-badge&logo=threedotjs&logoColor=white)](https://qlheric.github.io/frontend-showcase/)
[![Automated Tests](https://img.shields.io/badge/Automated%20Tests-6%2C100%2B%20Green-10b981?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/Open%20Source-MIT-4f46e5?style=for-the-badge)]()
[![Email](https://img.shields.io/badge/Email-qinlihang%40163.com-1e293b?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:qinlihang@163.com)

---

### 📊 核心开源与可复现证据总览（Clone 即跑 · CI 全绿）

| 开源仓库 | 解决的核心工程难题 | 实测硬指标 / 实验发现 | 自动化验证与复现 |
| :--- | :--- | :--- | :--- |
| **[bandi-core](https://github.com/qlheric/bandi-core)** 🔥 | AI 员工经营系统执行内核：`dispatch⇄run` 翻译、危险动作审批、八步交付门禁与 FDE 生命周期治理 | 正在持续演进：**append-only SHA-256 事件账 + 只读对账/迁移预检**、**只读索引优化顾问闭环**（合成基准 + 目录包导入，0 DB 连接 / 0 DDL）、飞书长连接免公网与 fail-closed 三态治理 | 内核 **1,431+ passed** + FDE 阶段新增 **300+ 测**；离线备用机 **4/4 + 5/5** 两级验收 |
| **[dsh-cvm](https://github.com/qlheric/dsh-cvm)** | 强模型长程 Coding 广度打转、改完未验宣称完成 | 20 次/组 A/B 削打转 **−48%**（跨文件 **−51% / sd −70%**），真实加权成本仅 **+2.2%**；用 `cacheReadRatio` 证伪破 KV Cache 并标定最优窗口 `T=5` | 零 Key 离线回放 `node eval/replay-demo.mjs` + GitHub CI |
| **[zh-agent-bench](https://github.com/qlheric/zh-agent-bench)** | 公开基准缺中文精确办公计算、无答案诚实拒答与有状态写沙箱 | 550 题三场景（纯 Python 3.12 零依赖）；Judge 双标一致 **88.9%（κ=0.801）**、MAE 0.019；三模型横评抓出 B 场景拒答 **3 倍差距**（两款国产模型不可回答均 **0/30**） | **931/931** pytest（6.12s）+ SHA-256 防篡改清单 |
| **[dsh-eight-step-gate](https://github.com/qlheric/dsh-eight-step-gate)** | AI 代码自查 64.5% 盲区、假测试断言、静默跳过当通过 | 6 道零依赖只读确定性门链（RC/EC/DP/AT/OR/SG）；四档退出码 `ERROR(4)>RED(2)>MANUAL(3)>GREEN(0)`；`realpath+SHA-256` 封堵自豁免绕过 | **249 测全绿** + 8/8 规则自检 + 7 门阴性 `exit 2` |
| **[dsh-code-atlas](https://github.com/qlheric/dsh-code-atlas)** | Coding Agent 进陌生大仓盲翻读爆上下文窗口 | tree-sitter WASM 零原生编译，每文件一行 `F/R/A/S` 符号地图；隔离点目录与符号链接从 9.46s 压至 **0.82s（252 文件 / 2,723 符号）** | **20/20** 单测 + 解析异常正则降级兜底 |
| **[agent-run-semantics-contract](https://github.com/qlheric/agent-run-semantics-contract)** | Agent 外部写操作失联后盲目重试导致重复副作用与双扣费 | 公开跨语言契约提案 **v0.5.0**：9 态状态机 + 黑名单禁边 `outcome_unknown→running` + 整数 `micro-USD` 账本 + RFC 8785 JCS 审计哈希链 | Java 21 / Python 3.12 **35/35 逐字节对拍** + 14/14 合法/非法 |
| **[zhclean](https://github.com/qlheric/zhclean)** | 企业 RAG 入库前中文业务表格脏数据污染检索 | 人名/地址/电话/公司/金额/日期/身份证/邮箱 8 类字段规范化与去重；0.95/0.1 双档置信度（**宁可漏改，绝不改坏**） | `dry-run` 清洗报告 + Checksum 校验回滚 |
| **[frontend-showcase](https://github.com/qlheric/frontend-showcase)** | AI Agent 与数据平台前端缺真实工程深度、3D 空间交互与无障碍规范 | pnpm Monorepo 三栈合一（**Nuxt 4 SSR AI 工作台 + React 19/TS 7 WebGL 3D 指挥舱 + Vue 3.5 10 万行中后台**）；共享 **294 枚 DTCG 令牌**与 **19 个 Reka UI 组件** | 5 包单测 + **axe 0 违规** + Playwright 桌面/平板/4K E2E 全绿 + [3D 在线展台](https://qlheric.github.io/frontend-showcase/) |

> 👉 **推荐 60 秒速览**：打开在线交互战报站 **[qlheric.github.io](https://qlheric.github.io)** 或 **[3D 多栈前端交互展台](https://qlheric.github.io/frontend-showcase/)**，直接拖拽体验 3D 架构星环、A/B 实验图表与三模型统一评测榜单。

---

### 🏗️ 全栈 AI 工程生态全景（从 3D 交互台到跨语言确定性执行内核）

```mermaid
flowchart LR
  subgraph L1["🎨 交互与触达层"]
    FE["frontend-showcase<br/>Nuxt 4 3D · React 19 WebGL · Vue 3.5"]
    FS["飞书长连接 & Client Portal<br/>免公网审批 · 交付回执"]
  end

  subgraph L2["🧠 认知监督与评测闭环"]
    AT["dsh-code-atlas<br/>0.82s WASM 符号图谱"] --> CVM["dsh-cvm<br/>削打转 −48% · 成本 +2.2%"]
    CVM --> GATE["dsh-eight-step-gate<br/>6 道只读交付门禁 · 249 测"]
    BENCH["zh-agent-bench + zhclean<br/>550 题三场景 · κ=0.801 · 931 测"]
  end

  subgraph L3["⚙️ 跨语言确定性执行内核"]
    BANDI["bandi-core · 16+ ★<br/>Java 21 + Python 3.12 · 1,431+ 测<br/>FDE SHA-256 事件账 · 索引顾问"]
    SPEC["agent-run-semantics v0.5.0<br/>35/35 逐字节对拍 · 禁边黑名单"]
    BIZ["大型业务引擎<br/>AI 漫剧 4,296 测 · quant-lens 8/8 宪法门"]
  end

  FE --> BANDI
  FS --> BANDI
  AT -.-> BANDI
  GATE --> BANDI
  BENCH -.-> CVM
  BANDI <--> SPEC
  BANDI --> BIZ
```

---

### 🧩 四大工程主线（硬核实战矩阵）

<table>
  <tr>
    <td width="50%" valign="top">

#### 🔥 01 · 跨语言执行内核与 FDE 交付治理
**核心仓**：[`bandi-core`](https://github.com/qlheric/bandi-core) · [`agent-run-semantics-contract`](https://github.com/qlheric/agent-run-semantics-contract)

- **班底 Bandi（持续迭代中）**：Java 21 无 Spring 控制面（76 类）+ Python 3.12 编排层，内核 **1,431+ 测全绿**，离线备用机从零复验 **4/4 + 5/5**，飞书长连接免公网审批。
- **FDE 演进方向（TASK-090~096）**：落地 **append-only SHA-256 事件账 + 只读对账/迁移预检**、**只读索引优化顾问合成闭环**（目录包同 `input_sha256`，0 DB / 0 DDL）与 **Client Portal**。
- **跨语言契约 v0.5.0**：9 态状态机 + 黑名单禁边 `outcome_unknown→running` + RFC 8785 JCS 审计链，Java/Python **35/35 逐字节对拍一致**。

</td>
    <td width="50%" valign="top">

#### 🛡️ 02 · Coding Agent 全生命周期治理
**核心仓**：[`dsh-code-atlas`](https://github.com/qlheric/dsh-code-atlas) → [`dsh-cvm`](https://github.com/qlheric/dsh-cvm) → [`dsh-eight-step-gate`](https://github.com/qlheric/dsh-eight-step-gate)

- **不改宿主内核**：沿 DeepSeek Harness 官方插件接缝，落地「**读得准 → 跑得稳 → 交得过**」三段闭环。
- **读得准（Atlas）**：tree-sitter WASM 零原生编译，252 文件 / 2,723 符号压缩至 **0.82s**，每文件一行 `F/R/A/S` 省上下文。
- **跑得稳（CVM）**：检测侧与唯一行动侧解耦，20 次/组 A/B 削打转 **−48%**（跨文件 **−51% / sd −70%**），加权成本仅 **+2.2%**。
- **交得过（8-Step Gate）**：6 道只读确定性门禁（**249 测全绿** + 7 门阴性 `exit 2`），`realpath+SHA-256` 封堵自豁免绕过。

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

#### 📐 03 · EvalOps 评测体系与大型业务引擎
**核心仓**：[`zh-agent-bench`](https://github.com/qlheric/zh-agent-bench) · [`zhclean`](https://github.com/qlheric/zhclean) · 自研业务系统

- **中文 Agent 评测（550 题 / 931 测）**：覆盖整数分 + `Decimal` 办公计算、无答案诚实拒答与 `must_not_change` 写沙箱；Judge 双标一致 **88.9%（κ=0.801）**，抓出模型拒答 **3 倍差距**。
- **AI 漫剧自动化生产平台**：Java 25（Spring Boot 4.1）+ Python 3.14（LangGraph 29 Agent），**4,296 测全绿**，138 条机械判据拦废片、YuNet/SFace 三层跨镜防换脸与 513 积分/集幂等对账。
- **quant-lens v2.1 & stock-tool**：82 表 PIT `asof(t)` **8/8 能红防泄漏宪法门** + 每日 SHA-256 只读快照；千万级行 SQL 治理提速 **10×（0.53s → 0.05s）**。

</td>
    <td width="50%" valign="top">

#### 🚀 04 · 3D 交互与多栈前端架构
**核心仓**：[`frontend-showcase`](https://github.com/qlheric/frontend-showcase) · [🌐 在线 3D 交互展台](https://qlheric.github.io/frontend-showcase/)

- **Forge（Nuxt 4 SSR）**：炽焰激光橙视觉，**Three.js 3D 执行星核** + 首屏 3 场景活沙箱 + Nitro SSE 流式对话 + DOMPurify/Shiki 双消毒 + `@xyflow/vue` 脉冲工作流。
- **Pulse（React 19 + TS 7）**：航天荧光青视觉，**WebGL 3D 边缘拓扑球体**（点击区域联动全局筛选）+ 160 evt/s Web Worker + 时间轴倒带 + 2560×1440 大屏。
- **Ops Console（Vue 3.5）**：翠玉玻璃企服风，3D 磁吸 KPI 卡 + 10 万行虚拟表格 + JSON Schema 审批 + 按钮级 RBAC；共享 **294 枚 DTCG 令牌**与 19 个 Reka UI 组件（**axe 0 违规 · CI 4/4 全绿**）。

</td>
  </tr>
</table>

---

### 🎬 实机 3D 交互与工程渲染预览（点击直达在线 3D 展台）

| 🔥 Forge · 3D 管线星核与脉冲工作流 | 🛰️ Pulse · WebGL 3D 实时拓扑指挥舱 | 💎 Ops Console · 100k 虚拟表企服台 |
| :---: | :---: | :---: |
| [![Forge 3D Agent Workbench](https://raw.githubusercontent.com/qlheric/frontend-showcase/main/portfolio/assets/agent-landing.png)](https://qlheric.github.io/frontend-showcase/) | [![Pulse 3D WebGL Telemetry](https://raw.githubusercontent.com/qlheric/frontend-showcase/main/portfolio/assets/console-live.png)](https://qlheric.github.io/frontend-showcase/) | [![Ops Console Enterprise Dashboard](https://raw.githubusercontent.com/qlheric/frontend-showcase/main/portfolio/assets/admin-dashboard.png)](https://qlheric.github.io/frontend-showcase/) |

---

### 🛠️ 技术栈矩阵

<p>
  <strong>AI Agent &amp; EvalOps</strong><br/>
  <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-Protocol-6D28D9?style=flat-square&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Spring_AI-Alibaba-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring AI" />
  <img src="https://img.shields.io/badge/Milvus_%2F_PgVector-Hybrid_RAG-00A1EA?style=flat-square&logoColor=white" alt="Vector DB" />
  <img src="https://img.shields.io/badge/vLLM_%2F_LoRA-Inference-FF6B2C?style=flat-square&logoColor=white" alt="vLLM" />
  <img src="https://img.shields.io/badge/EvalOps-Rubric_Judge-0EA5E9?style=flat-square&logoColor=white" alt="EvalOps" />
</p>

<p>
  <strong>后端控制面与高并发引擎</strong><br/>
  <img src="https://img.shields.io/badge/Java_21%2F25-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Python_3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Node.js_22-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/tree--sitter-WASM-2563EB?style=flat-square&logoColor=white" alt="tree-sitter" />
</p>

<p>
  <strong>3D 交互与多栈前端工程</strong><br/>
  <img src="https://img.shields.io/badge/Vue_3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3.5" />
  <img src="https://img.shields.io/badge/Nuxt_4_SSR-00DC82?style=flat-square&logo=nuxtdotjs&logoColor=white" alt="Nuxt 4" />
  <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript_6%2F7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Three.js_%2F_WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Playwright-E2E_%2B_axe-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
</p>

<p>
  <strong>数据存储与基础设施</strong><br/>
  <img src="https://img.shields.io/badge/MySQL_%2F_ShardingSphere-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch" />
  <img src="https://img.shields.io/badge/DuckDB_%2F_SQLite_WAL-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Docker_%2F_Nginx_SSE-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

---

### ⚡ 四条工程铁律

| ① 记录即真相 | ② 能红才算绿 | ③ 假红代价大于漏报 | ④ 协议先于实现 |
| :--- | :--- | :--- | :--- |
| 没落库、没进测试日志的声称，一律不算发生。 | 未经阴性对照验证会判红的门禁与测试，都是假绿。 | 每条报错必须读上下文、认好实践，绝不让人改对的代码。 | 先冻结跨语言 Schema 与禁边黑名单，再谈双端互操作。 |

---

<sub>📬 开放沟通 **AI Agent / Harness 研发 · FDE / AI 解决方案架构师 · Java+AI 平台后端** 机会（支持全程线上视频面试与现场共享屏幕复现）｜Email: **qinlihang@163.com** ｜ 战报站: **[qlheric.github.io](https://qlheric.github.io)** ｜ 3D 前端展台: **[qlheric.github.io/frontend-showcase](https://qlheric.github.io/frontend-showcase/)**</sub>
