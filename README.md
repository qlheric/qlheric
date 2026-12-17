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

### 🧩 四大工程主线

1. **Coding Agent 全生命周期治理（`dsh-code-atlas` → `dsh-cvm` → `dsh-eight-step-gate`）**  
   不改宿主内核，沿 DeepSeek Harness 官方插件接缝落地「**读得准 → 跑得稳 → 交得过**」三段式闭环：先建符号地图省上下文，运行期检测侧与唯一行动侧解耦防打转/防假完成，交付期 6 道只读门禁卡死硬编码密钥、SQL 拼接与假断言。
2. **EvalOps 评测体系与数据治理（`zh-agent-bench` + `zhclean`）**  
   覆盖办公精确计算（整数分 + `Decimal`）、企业无答案诚实拒答与有状态写沙箱（`must_not_change` 陷阱防误改），配套 Judge 偏置校准（位置 5.0% / 长度 1.7% / 抗空话 100%）与反刷榜门禁；前置中文脏数据清洗守住 RAG 检索入口。
3. **跨语言执行内核与大型自研系统（`班底 Bandi` · `AI 漫剧平台` · `quant-lens v2.1`）**  
   - **班底（[`bandi-core`](https://github.com/qlheric/bandi-core) · 持续迭代中）**：AI 员工经营与 FDE 交付执行内核——Java 21 无 Spring 控制面（76 类）+ Python 3.12 编排层，内核 **1,431+ 测全绿**（离线备用机 4/4 + 5/5），飞书长连接免公网审批；当前重点演进 **append-only SHA-256 事件账/只读对账（TASK-093~095）**、**只读索引优化顾问合成闭环（TASK-090/092/096）** 与 **Client Portal**。  
   - **AI 漫剧自动化生产平台**：Java 25（Spring Boot 4.1）+ Python 3.14（LangGraph 29 Agent），**4,296 测全绿**，138 条机械判据前置拦废片、YuNet/SFace 三层跨镜防换脸与 513 积分/集幂等对账。  
   - **quant-lens v2.1 & stock-tool**：82 表 PIT `asof(t)` **8/8 能红防泄漏宪法门** + 每日 SHA-256 只读物理快照；千万级行 SQL 治理将涨停池扫描从 **0.53s 压至 0.05s（10×）**。
4. **多栈前端架构与 3D 交互工作台（[`frontend-showcase`](https://github.com/qlheric/frontend-showcase) · [在线 3D 展台](https://qlheric.github.io/frontend-showcase/)）**  
   - **Forge（Nuxt 4 SSR）**：Three.js 3D 执行星核 + 首屏 3 场景活沙箱 + Nitro BFF 确定性 SSE 流式对话 + DOMPurify/Shiki 双消毒高亮 + `@xyflow/vue` 脉冲工作流画布。  
   - **Pulse（React 19 + TS 7）**：WebGL 3D 边缘拓扑球体（节点点击联动全局筛选）+ 160 evt/s Web Worker 遥测流 + 时间轴倒带回放 + Container Query 2560×1440 大屏。  
   - **Ops Console（Vue 3.5）**：TanStack Virtual 10 万行虚拟表格 + JSON Schema 审批表单 + 按钮级 RBAC + ⌘K 命令面板 + 294 枚 DTCG 2025.10 令牌与 19 个 Reka UI 组件（axe 0 违规）。

---

### ⚙️ 工程信条与技术栈

- **核心技术栈**：`Java 21/25` · `SpringBoot 4 / SpringCloudAlibaba / SpringAI` · `Python 3.12+ / FastAPI / LangGraph / MCP` · `Vue 3.5 / React 19 / Nuxt 4 / TypeScript 7 / Three.js / WebGL / DTCG Tokens / Playwright` · `Milvus / PgVector / bge-m3` · `MySQL / ShardingSphere / Redis / RabbitMQ / ES / DuckDB / SQLite WAL` · `Node.js / tree-sitter WASM` · `Docker / Nginx SSE`
- **四条工程纪律**：
  1. **记录即真相**：没落库、没进测试日志的声称一律不算发生。
  2. **能红才算绿**：没有经过阴性对照验证会判红的门禁与测试，都是假绿。
  3. **假红的代价大于漏报**：每条报错必须读上下文、认好实践，绝不让人去改本来就对的代码。
  4. **协议先于实现**：先冻结跨语言 Schema 与状态转移黑名单，再谈双端互操作。

---

<sub>📬 开放沟通 **AI Agent / Harness 研发 · FDE / AI 解决方案架构师 · Java+AI 平台后端** 机会（支持全程线上视频面试与现场共享屏幕复现）｜Email: **qinlihang@163.com** ｜ Showcase: **[qlheric.github.io](https://qlheric.github.io)**</sub>
