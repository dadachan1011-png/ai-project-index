# AI 项目共享索引

这个仓库是 AI 基建与业务智能项目的总入口。它不承载具体项目代码，而是作为项目地图：集中说明可分享仓库、项目背景、核心能力、安全边界和推荐阅读顺序。

对团队分享时，建议先分享这个索引仓库，再从这里跳转到具体项目。

## 项目地图

### AI 基建

| 项目 | 仓库 | 当前状态 | 适合看什么 |
| --- | --- | --- | --- |
| Skill + MCP 控制台共享版 | [skill-mcp-console-share](https://github.com/dadachan1011-png/skill-mcp-console-share) | 已发布 | AI skill 与 MCP 资产盘点、风险提示、白名单治理、只读分享版设计 |
| OT Channel Template | [ot-channel-template](https://github.com/dadachan1011-png/ot-channel-template) | 已发布 | 钉钉/Lark 本地 Agent 通道、任务分流框架、BI 查询工具、分层 memory 模板 |

### 业务分析

| 项目 | 仓库 | 当前状态 | 适合看什么 |
| --- | --- | --- | --- |
| 经营分析平台 | 待整理 | 规划中 | 业务模块化分析、报告生成、指标治理 |
| 业务知识库流水线 | 待整理 | 规划中 | 飞书/资料沉淀、知识抽取、主题沉淀 |

### 方法论与工作流

| 项目 | 仓库 | 当前状态 | 适合看什么 |
| --- | --- | --- | --- |
| Prompt 与工作流案例库 | 待整理 | 规划中 | 分析提示词、协作流程、复盘模板 |

## 推荐阅读顺序

1. 先看本索引仓库，了解项目分组和整体目标。
2. 再看具体项目仓库的 `README.md`。
3. 如果项目有 `SECURITY.md` 或隐私说明，先确认分享版与真实运行版的边界。
4. 需要本地预览或运行时，再按具体项目的 Quick Start 操作。

## 当前重点项目

### Skill + MCP 控制台共享版

这是一个面向个人 AI 基建治理的控制台原型。

它包含两个控制台：

- Skill Console：技能清单、来源分层、风险提示、更新状态、评分结果、快照和回滚概念。
- MCP Console：MCP 服务清单、传输类型、目标地址、来源可信度、可用性、模型访问判断、白名单状态和问题建议。

分享版仓库已经做了安全收敛：只保留界面、数据结构、治理语言和 mock 数据，不读取真实本机 `.codex`，不枚举真实 MCP，也不执行任何真实操作。

仓库地址：
[https://github.com/dadachan1011-png/skill-mcp-console-share](https://github.com/dadachan1011-png/skill-mcp-console-share)

### OT Channel Template

这是一个可复用的本地 Agent 通道模板，用于把钉钉/Lark 消息接入本地 Hub，再分流到聊天、快速工具、Codex 规划任务或本机执行。

它重点分享三类能力：

- 任务分流框架：硬命令、普通聊天、`fast_lookup`、`planned_task`、`direct_action` 的路由边界。
- BI 操作与知识库索引：用 `BI_KNOWLEDGE_FILES` 或 `memory/kb/bi/` 接入团队自己的 BI 元数据，支持字段/报表来源快速定位。
- 分层 memory 结构：全局 prompt、个人 profile、群 profile、短期 session、pending memory、业务知识库模板。

分享版不包含任何真实个人信息、OT 人设、聊天日志、memory、DingTalk ID、密钥、公司 BI 快照或本机运行状态。

仓库地址：
[https://github.com/dadachan1011-png/ot-channel-template](https://github.com/dadachan1011-png/ot-channel-template)

## 分享原则

为避免暴露个人环境、业务敏感信息或本地工具能力，所有项目进入共享前都应先做分享化处理：

- 用示例数据替代真实业务数据。
- 用 `.env.example` 替代真实 `.env`。
- 删除或忽略日志、runtime、缓存、截图、下载文件、历史状态。
- 去掉本地绝对路径、账号名、token、secret、内网地址。
- 把真实执行动作改成 dry-run、mock 或清晰的权限边界。
- 在 `SECURITY.md`、README 或 docs 中说明哪些能力被收敛，哪些内容不会公开。

## 后续计划

- 增加经营分析平台分享版。
- 增加业务知识库流水线分享版。
- 增加 Prompt 与工作流案例库。
- 给每个项目补充统一的安全检查清单。
