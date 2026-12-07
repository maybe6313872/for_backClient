# 二代工装 AI 研发 4 件套使用指南

## 1、这套 4 件套解决什么问题

二代工装由 9 个子仓库组成，前面迭代过程中反复遇到几类问题：AI 顺手改到不该动的文件（比如移植代码时删掉串口异常拦截）、单测只写空断言或弱断言、前端拦了但后端没校验、契约文档和实际代码漂移、合并顺序反了导致主仓指针悬空

我们把二代工装的项目业务规则、多仓架构地图、已知技术债台账、历史复盘经验和三套单栈/编排 SDD 工作流打包成一套自持的 4 件套 Skill，并在各仓库接入了五层强门禁（提示词红线 + 编辑器 Hook + 提交钩子 + SDD 阶段回执 + MR 顺序），拿来就能装、装上就能直接按规则跑，不再靠口头约定约束 AI 写代码

> 架构分工见文末附图 1（《二代工装 AI 研发 4 件套：谁管什么》）

## 2、四个 Skill 各管什么

| Skill | 职责 | 生效工作根 | 什么时候触发 | 关键入口文件 |
| --- | --- | --- | --- | --- |
| `project-gen2-tooling` | 二代工装项目知识底座：9 仓地图、六大工位 + CMS 业务规则、已知问题与技术债台账（`GEN2-KI-*`）、五层门禁与棘轮运维、9 仓 MR 流程、测试点四层树 SOP 与历史复盘裁决台账 | 全项目通用（与对应工作根的 SDD Skill 配合加载） | 开发、联调、排查、测试、评审或发布二代工装任一模块时 | `SKILL.md`、`references/project-map.md`、`references/business-rules.md`、`references/known-issues-register.md`、`references/testing-and-release.md` |
| `sdd-web-fullstack` | 全栈编排与总控：需求梳理、按模块拆分、维护唯一 OpenAPI 契约（`contracts/openapi/`）、下发自包含派发包、点检子仓回执与指针回收；根仓会话只做编排，不直接写子仓业务代码 | 聚合主仓根目录（`basic`） | 在根仓发起跨仓全栈需求（`/sdd-iterate`）、收编现状（`/sdd-init`）、维护契约（`/sdd-contract`）或集成点检（`/sdd-checkpoint`） | `SKILL.md`、`references/orchestration-stages.md`、`references/contract-first-protocol.md`、`references/dispatch-protocol.md`、`references/checkpoint-protocol.md` |
| `sdd-web-frontend-react` | React SPA 前端规格驱动开发：六阶段门禁、React/TS/SCSS/Vite 编码红线（统一请求层、超时覆盖正文、会话代次、CAS、不按中文文案配样式）、Vitest 单测质量棘轮与无障碍/i18n 检查 | `frontend/`、`cms-frontend/` | 在前端子仓工作根内实现或迭代页面、组件、状态与前端单测 | `SKILL.md`、`references/coding-rules.md`、`references/testing-strategy.md`、`references/web-frontend-checklist.md`、`references/enforcement-layers.md` |
| `sdd-web-backend-python` | Python FastAPI 后端规格驱动开发：六阶段门禁、服务端唯一权威校验、SQL 标识符白名单、凭据零入仓、错误码枚举、pytest 分层测试与真实 PG/动态迁移夹具 | `backend/`、`cms-backend/` | 在后端子仓工作根内实现或迭代接口、领域逻辑、迁移脚本与后端单测 | `SKILL.md`、`references/coding-rules.md`、`references/testing-strategy.md`、`references/openapi-and-api-docs.md`、`references/quality-gate-and-ci.md` |

补充说明：在线老设计文档 `03.02` 仍写 Vue 3 / Element Plus，真实前端代码均为 React + TypeScript + Vite + AntD 5（`frontend` 为 React 18，`cms-frontend` 为 React 19）；开工前以根仓 `contracts/openapi/openapi.yaml`、`package.json`、`pyproject.toml` 和源码现状为准

## 3、怎么安装

1、先下载skill zip 包

2、解压后，将这 4 个文件夹整体复制到所用 AI 编码工具对应的全局 skills 目录（常见已确认路径如下，其他工具以对应官方说明为准）：

*   Claude Code：`~/.claude/skills/`
    
*   Codex：`~/.codex/skills/`
    
*   通用 Agent Skills：`~/.agents/skills/`
    
*   Antigravity：`~/.gemini/config/skills/`
    

3、新开一个会话，在二代工装根目录或具体子仓目录直接输入 `/sdd-help` 或提及「二代工装」，能识别到对应 Skill 即安装生效

## 4、日常怎么用

一次标准需求走六阶段（宪章 → 需求 → 设计/契约 → 任务 → 测试 → 交付），每阶段停下由人工确认并带 `sdd_gate` 回执推进，不一口气连跑到底

> 流程与五层门禁结构见文末附图 2（《一次需求怎么走：六阶段 + 五层强门禁》）

按常见场景直接对应命令和工作根：

1、根仓发起跨仓全栈需求：在聚合主仓根目录打开会话，用 `/sdd-iterate`（或直接说「做个全栈需求」），走需求梳理 → 更新 `contracts/openapi/` 契约 → 生成子仓派发包到各子仓 `docs/requirements/`，默认走 `handoff` 派单交接，根仓不越界写业务代码； 2、接手存量或补建文档底座：在对应工作根运行 `/sdd-init` 建立或刷新 `specs/README.md` 与 `context/` 认知层； 3、子仓开发与自测：在 `frontend/`、`cms-frontend/`、`backend/`、`cms-backend/` 各自工作根打开独立会话，由对应单栈 Skill 认领派发包并走六阶段；预计改动超过 3 个文件、移植代码或触及保护逻辑时，先在 `specs/4-tasks/current.md` 写明改动清单与不动清单，确认后再写盘； 4、提测与门禁自检：子仓写完代码和配套单测后，在 `specs/5-test/current.md` 填好结构化自测表，跑通全量检查与阶段门禁：

*   前端仓（`frontend/`、`cms-frontend/`）： `pnpm run check``uv run --no-project python specs/_tools/sdd_gate.py --stage deliver`
    
*   后端仓（`backend/`、`cms-backend/`）： `uv run --no-project python specs/_tools/sdd_gate.py --stage deliver`
    
*   根仓汇总全仓棘轮： `uv run --no-project python orchestration/_tools/ratchet/run_repo_ratchets.py` 5、发版前点检：参考 `project-gen2-tooling/references/testing-and-release.md`，核对打包清单与完整性校验、契约三方一致（源文件 / bundle / 运行时 `app.openapi()`）、先子仓 tag 后根仓 `release/YYYY.MM.DD.N`、不可变制品锁版与回退数据兼容； 6、迭代复盘与目录整理：迭代结束用 `/sdd-retro` 做复盘沉淀；发现 `specs/` 历史文档散乱时用 `/sdd-tidy` 按计划规整归档（只移动归档，不删除源码）
    

## 5、红线与强门禁纪律

1、五层强约束共同生效：AI 提示词规则（SKILL 红线）→ 编辑器/Agent Hook（写盘防越界）→ Git 提交钩子（lint / commitlint / 质量棘轮）→ SDD 阶段门禁回执（`sdd_gate.py` 落盘与 `--verify` 核验）→ MR 合并顺序检查； 2、棘轮只降不升：存量代码和单测问题已记入各仓基线文件，历史债分批还，新提交保持基线只降不升；确需临时豁免时走书面登记（原因、到期日、审批人）； 3、不绕过提交门禁：提交与推送保持钩子完整运行，不用 `--no-verify` 跳过检查；测试失败直接修复或按规则登记基线，不靠跳过或删断言凑绿； 4、六种状态措辞绑定证据：「已修改」「已合并」「已部署」「开发自测通过」「独立回归通过」「业务验收通过」分别绑定对应版本、环境和 L1–L5 证据档位，不把构建通过或局部自测写成回归通过或验收通过；无现场设备时不删功能代码，如实标为「待设备验证（L3 封顶）」； 5、多仓合并先子仓后主仓：先在个人分支（如 `develop-xbp`、`develop-zy`）开发，不直接推 `main`；合并 MR 时先合业务子仓到 `main`，再合根仓指针更新 MR，并核对全部关联仓齐平； 6、凭据零入仓与本机组件隔离：代码、示例配置和登录页严禁硬编码口令或私钥；常规构建和重启不启停或替换操作员电脑已安装的托盘端程序

## 6、相关资料与分支索引

### 部门代码质量与门禁规范（6 份）

*   [研发质量强约束体系总纲](https://alidocs.dingtalk.com/i/nodes/ydxXB52LJq734XBXh2Nyovj6WqjMp697?utm_scene=team_space)
    
*   [前端代码质量门禁规范](https://alidocs.dingtalk.com/i/nodes/KGZLxjv9VG34Ll0lcqam5ZgmV6EDybno?utm_scene=team_space)
    
*   [Python 后端代码质量门禁规范](https://alidocs.dingtalk.com/i/nodes/2Amq4vjg89gPLlMltYKvw76aV3kdP0wQ?utm_scene=team_space)
    
*   [Git 提交信息与合并规范](https://alidocs.dingtalk.com/i/nodes/EpGBa2Lm8azoDqaqFR1N5yM1WgN7R35y?utm_scene=team_space)
    
*   [单元测试质量与棘轮基线管理规范](https://alidocs.dingtalk.com/i/nodes/QOG9lyrgJP3Awq5qcPNMrvpNVzN67Mw4?utm_scene=team_space)
    
*   [SDD 阶段强门禁与回执规范](https://alidocs.dingtalk.com/i/nodes/QG53mjyd80RNLoeoFz1GErmEV6zbX04v?utm_scene=team_space)
    

### 二代工装核心项目资料

*   [02-二代工装（正式资料目录）](https://alidocs.dingtalk.com/i/nodes/ZX6GRezwJl7ZagOgh0YRROKyVdqbropQ)
    
*   [项目总览](https://alidocs.dingtalk.com/i/nodes/7NkDwLng8ZMnwqrqTpANMk0eJKMEvZBY)
    
*   [产品需求规格书](https://alidocs.dingtalk.com/i/nodes/lyQod3RxJK3gqlylcYxoNLbQJkb4Mw9r)
    
*   [单板烧录工位软件需求规格书](https://alidocs.dingtalk.com/i/nodes/vy20BglGWOeklBwBiDXm0XNMJA7depqY)
    
*   [单板烧录测试方案](https://alidocs.dingtalk.com/i/nodes/Obva6QBXJw9wjmBmF7qvAAvmWn4qY5Pr)
    
*   [需求收集与变更登记](https://alidocs.dingtalk.com/i/nodes/P7QG4Yx2Jp7eKrqrhpXq1vr0V9dEq3XD)
    
*   [二代工装问题记录表](https://alidocs.dingtalk.com/i/nodes/dQPGYqjpJYgLwqjqt9rDLPKeWakx1Z5N?iframeQuery=entrance%3Ddata%26sheetId%3DhERWDMS%26viewId%3DqvGDAH2)
    
*   [00-代码盘点与技术债总纲](https://alidocs.dingtalk.com/i/nodes/Qnp9zOoBVBZxL1a1HlPGjEQYV1DK0g6l)
    
*   [ADR-001 至 ADR-012 架构决策记录](https://alidocs.dingtalk.com/i/nodes/r1R7q3QmWe7ONQRQhKxPp0veJxkXOEP2)
    

### 本次门禁与历史复盘归档分支（`develop-xbp`，`main` 未改动）

6 个仓库的门禁配置、棘轮基线、高危红线修复、SDD `deliver` 回执及历史 `retro` 归档均已独立提交至个人分支 `develop-xbp` 并推送远端，后续按子仓先行顺序评审合入 `main`：

| 仓库 | 远端分支入口 | 最新提交 |
| --- | --- | --- |
| 聚合根仓（`basic`） | [basic / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/basic/-/tree/develop-xbp) | `30c6fc1` |
| 生产前端（`frontend`） | [production-frontend / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/production-frontend/-/tree/develop-xbp) | `fcc9424` |
| 管理后台前端（`cms-frontend`） | [cms-frontend / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/cms-frontend/-/tree/develop-xbp) | `ddd16e1` |
| 生产后端（`backend`） | [backend / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/backend/-/tree/develop-xbp) | `5c96f92` |
| 管理后台后端（`cms-backend`） | [cms-backend / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/cms-backend/-/tree/develop-xbp) | `e3d90b1` |
| 工位本机端（`local-agent`） | [local-agent / develop-xbp](http://192.168.0.152/info-company/host-software/tooling-software/local-agent/-/tree/develop-xbp) | `e8fd9da` |

历史复盘说明：6 个仓库 2026 年度历史 `retro` 复盘已完成辩证筛选，有效经验（67 条）已固化进上述 4 个 Skill，原件已无损归档至各仓 `retro/history/2026/`；逐条筛选去向详见 `project-gen2-tooling/references/retro-harvest-20261204.md`

## 7、使用反馈与问题登记

使用 4 件套或跑门禁过程中遇到规则误报、工具兼容问题或流程卡点，直接钉钉找我反馈，或者同步登记到 [二代工装问题记录表](https://alidocs.dingtalk.com/i/nodes/dQPGYqjpJYgLwqjqt9rDLPKeWakx1Z5N?iframeQuery=entrance%3Ddata%26sheetId%3DhERWDMS%26viewId%3DqvGDAH2)，我们按迭代持续调整

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/VLqXVkG6zr40glX1/img/8617595d-1013-4aff-984f-7d4060ffeb9f.png)

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/VLqXVkG6zr40glX1/img/2b860449-a979-4871-ac69-7d139373e1ce.png)