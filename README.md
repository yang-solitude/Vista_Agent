# Vista 见物 · 智能选购 Agent

用自然语言描述用途、预算与收货地，让 Agent 检索商品、比较候选并生成交易确认单；通过长期偏好和个人 Skill 延续选购习惯。

基于 **AgentScope 2.x + FastAPI + AG-UI + React** 的全栈 Agent 应用，围绕多轮任务实现工具编排、分层上下文治理、持久事件重放、人工审批和评测机制。内部工程名为 `globex-agent`。

[产品展示](#产品展示) · [工程亮点](#工程亮点) · [技术架构](#技术架构) · [评测与证据](#评测与证据) · [快速开始](#快速开始) · [完整工程指南](GUIDE.md)

![Vista 选购工作区：对话、商品、收藏、订单、偏好、扩展与自动化](assets/readme/globex-app-overview.png)

> 当前使用版本化样例商品目录与本地订单账本，尚未接入真实电商供给、支付或物流。部分正式质量与收益门禁仍有未通过项，已实现能力与实测效果分别说明。

## 产品展示

```mermaid
flowchart LR
    A[输入用途 / 预算 / 收货地] --> B[澄清需求 / 检索商品]
    B --> C[流式回答 / 商品卡 / 比较]
    C --> D[生成交易确认单]
    D --> E[买家明确批准]
    E --> F[执行本地订单事务]
```

| 能力 | 可体验的行为 |
| --- | --- |
| 多轮选购 | 需求澄清、商品检索、规格详情、2～3 件比较与收藏 |
| 过程可见 | 流式回答、工具步骤与执行状态；供应商返回时展示公开思考流 |
| 长期偏好 | 保存“喜欢 / 避免”，语义召回正向偏好，保留负向约束；Agent 修改需审批 |
| 个人 Skill | 页面编写 Markdown 步骤，输入 `/` 选择，服务端按版本加载正文 |
| 上下文工作区 | 查看窗口用量估算与选购摘要，手动整理工作上下文 |
| 模型工作区 | 管理模型连接、默认项、窗口档位与会话模型版本 |
| 自动化 | 按计划绑定模型与 Skill 查询分析，保存运行记录；交易仍需确认 |
| 历史恢复 | 从服务端恢复会话、商品批次、待确认操作和已保存执行记录 |

推荐体验：发送“预算 300 元以内，找一个寄到中国的轻便背包”，查看检索步骤和商品卡；再修改预算、比较候选并刷新页面，检查历史恢复。也可从“旅行好物，一起挑”体验大类检索。价格与库存以重新查询为准，实际候选数量取决于约束和检索结果。

## 工程亮点

### 按任务复杂度编排 Agent

MainAgent 直接使用业务工具完成简单任务，需要隔离上下文或处理复杂链路时，通过 `task_dispatch` 派发 SearchAgent / TradeAgent。主、子 Agent 复用业务工具装配，领域端口与模型、存储适配分离。

[编排入口](app/application/agents/orchestrator.py) · [统一装配](app/composition.py) · [应用层](app/application/)

### 将完整证据与模型工作上下文分开

保存完整工具结果，再为模型生成决策所需投影；满足读取与保护条件后裁剪旧结果，必要时摘要，并通过引用回查证据。预算、选中商品、报价与最新需求需要保留，整理上下文不删除完整聊天和商品卡，也不把会话摘要自动写成长期偏好。

策略可配置、可回滚；页面用量是估算口径，实际收益需通过包含摘要与回查调用的对照实验验证。

[上下文治理](app/infrastructure/context_governance.py) · [压缩实现](app/infrastructure/context_compaction.py) · [证据存储](app/infrastructure/persistence/context_evidence.py) · [相关测试](tests/test_context_governance.py)

### 持久事件驱动的流式 UI 与恢复

官方 AG-UI Client 消费结构化消息、商品与确认数据，服务端保存运行和事件日志，支持游标重连。刷新仅断开订阅，服务端本轮继续执行；点击停止才取消。API 重启后未完成运行标记为中断，可恢复已保存内容，不恢复模型内部执行栈。

[事件日志](app/infrastructure/ag_ui_journal.py) · [前端实现](frontend/src/) · [日志测试](tests/test_ag_ui_journal.py)

### 让业务约束与审批成为执行条件

检索使用 embedding → Qdrant → HTTP reranker，支持向量排序与关键词降级；预算等硬约束由代码过滤，精确商品 / SKU 从权威目录查找。下单、取消及 Agent 发起的长期偏好修改需要明确确认；个人 Skill 指导现有工具，不扩大权限。

[确认用例](app/application/usecases/confirmation_service.py) · [确认接口](app/presentation/confirmations.py) · [向量索引](app/infrastructure/vector/qdrant_product_index.py) · [审批测试](tests/test_native_memory_confirmation.py)

### 为策略变更保留评测证据

评测区分确定性契约、真实模型冒烟和正式质量 / 成本 / 延迟门禁。保留冻结场景、原始调用账本、失败样本与源码指纹，支持基线 / 候选对照和证据一致性检查。离线策略提炼产生待审核候选，不自动训练或发布。

[Harness 场景](eval/harness/v1/suite.json) · [评测入口](Makefile) · [检索评测标准](eval/retrieval/README.md) · [评测工作流](.github/workflows/harness-eval.yml)

## 技术架构

```mermaid
flowchart TD
    UI[React / TypeScript 选购工作区] -->|AG-UI / SSE / 游标重连| API[FastAPI / 持久运行日志]
    API --> Orch[Orchestrator：身份 / 会话 / 模型 / 偏好 / Skill]
    Orch --> Main[MainAgent]
    Main --> Tools[检索 / 知识 / 偏好 / 交易工具]
    Main -->|按需派发| Sub[SearchAgent / TradeAgent]
    Sub --> Tools
    Tools --> Search[Embedding / Qdrant / Reranker]
    Tools --> DB[(SQLite：会话 / 确认 / 订单 / 偏好)]
    API --> Journal[(运行与事件日志)]
    Orch -. OTLP .-> Trace[Langfuse / OTel Collector]
```

| 层次 | 技术与职责 |
| --- | --- |
| 前端与协议 | React 18、TypeScript、Vite、官方 AG-UI Client、结构化商品与审批组件 |
| Agent 与服务 | AgentScope 2.0.8、FastAPI、DDD 洋葱分层与依赖装配 |
| 检索与知识 | Qdrant、embedding、HTTP reranker、Markdown 品类知识；BM25 / RRF 可选策略 |
| 持久化与模型 | SQLite、不可变版本绑定、模型档案与加密凭据 |
| 可选基础设施 | Redis 缓存 / 限流 / 旧意图队列、独立 worker、自动化调度、OTel / Langfuse |
| 验证与交付 | pytest、Vitest、冻结评测集、对照报告、Docker Compose |

最小本机模式不依赖 Redis、Docker 或 Langfuse。队列入口和独立 worker 的完整请求路径见[工程指南](GUIDE.md#技术架构与请求路径)。

## 评测与证据

| 专项 | 已有证据与状态 | 阅读入口 |
| --- | --- | --- |
| 分层上下文 | 历史 36 次长对话完整成本复核记录实际输入下降 35.85%，包含摘要与回查消耗；仅适用于该批实验，不代表当前版本收益，原始报告保留本地 | [完整实验口径](GUIDE.md) |
| 检索优化 | 已定义 NDCG@5、Recall@5、精度与约束门槛；当前模型基线仍待测，keyword / BM25 诊断不能证明向量主链收益 | [标准与方法](eval/retrieval/README.md)、[当前状态](GUIDE.md#商品检索优化标准与可视化) |
| Skill 分场景 | 已构建 600 条参数化用例、60 个家族，开发 240 条 / 留出 360 条；规模不等于已执行或统计独立样本 | [冻结用例](eval/learning/skill-cases-v2.json)、[执行档位与局限](GUIDE.md#skill-600-条分场景评测) |
| 前端回归入口 | 提供工作区、运行日志、上下文与审批相关测试；当前执行结果需本地复现 | [前端测试](frontend/tests/)、[构建配置](frontend/package.json) |

本次文档整理未重新运行上述实验。真实服务可用、当前代码回归和效果门禁需分别检查；正式质量与收益尚有未通过项。

```bash
# 后端回归：隔离真实 Langfuse 项目，以下为 Bash 语法
LANGFUSE_BASE_URL='' LANGFUSE_PUBLIC_KEY='' LANGFUSE_SECRET_KEY='' uv run python -m pytest -q
npm --prefix frontend test
npm --prefix frontend run build
uv run python -m scripts.eval.validate_datasets

# 安全契约 + 真实模型冒烟；需凭据并产生费用，每次使用新目录
make eval-harness HARNESS_RUN_DIR=eval/verification/NEW_HARNESS_SMOKE
```

正式门禁、基线比较、源码核验和测试跳过说明见[验证与排错](GUIDE.md#验证与排错)。

## 快速开始

需要 Python 3.11～3.13、uv、Node.js 22 / npm，以及支持 OpenAI 兼容协议、工具调用与流式输出的模型服务。命令均在包含 `pyproject.toml` 的工程根目录执行。

### 1. 安装依赖与配置模型

```bash
uv sync --frozen
npm --prefix frontend ci
```

首次将 `.env.example` 复制为 `.env`，已有文件直接编辑。至少配置以下字段，模型名需为账户实际可用的名称：

```dotenv
LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
LLM_API_KEY=填写你的真实密钥
LLM_MODEL=qwen3-max
LLM_FALLBACK_MODEL=qwen-plus
EMBEDDING_MODEL=text-embedding-v4
```

Embedding 默认复用模型网关与密钥，不兼容时另配 `EMBEDDING_BASE_URL` / `EMBEDDING_API_KEY`。首次启动尝试建立向量索引，会产生 embedding 调用费用。首次最小体验可不配置 Redis、Qdrant 服务端或 Langfuse；已有配置与数据应保留。

### 2. 分别启动后端与前端

```bash
# 终端一：本地 Qdrant 使用单进程，避免目录锁冲突
uv run python -m uvicorn app.presentation.server:app --host 127.0.0.1 --port 8000 --workers 1
```

```bash
# 终端二
npm --prefix frontend run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

访问 [Vista 工作区](http://127.0.0.1:5173)、[健康检查](http://127.0.0.1:8000/health)、[API 文档](http://127.0.0.1:8000/docs)。健康检查成功后，再发送一次选购请求检查模型与检索链路。

演示默认买家 ID 为 `pao-coder`，页面显示名为 Yangx，无需登录；这不是完整账号认证系统。会话与偏好保存在服务端，清理浏览器缓存不会切换该身份。不要删除 `data/` 排错。

Docker、独立 worker、模型连接、密钥保管、备份与常见问题见[完整工程指南](GUIDE.md)。

## 源码导航

```text
app/domain/          领域实体与仓储、检索、会话等端口
app/application/     Agent 编排、业务工具、用例与 Harness
app/infrastructure/  模型、检索、存储、上下文、缓存及观测适配
app/presentation/    FastAPI、AG-UI、买家工作区及审批接口
app/composition.py   API 与 worker 依赖装配
frontend/            React 工作区、协议客户端与前端测试
configs/             模型迁移模板及配置
knowledge/           品类知识与来源清单
tests/               后端回归测试
eval/                冻结用例、评测标准与验证证据
scripts/             评测、版本管理及运行验证 CLI
docker/              全栈 Compose 配置
```

## 当前边界与后续方向

- 商品来自样例目录，本地订单不代表真实购买；演示身份不等于登录 / SSO。
- BM25 / RRF Hybrid 已实现但默认关闭，优化收益尚未证明。
- API 重启后恢复已保存事件，不恢复模型内部执行；跨子品类分批检索目前以最后一批作为当前候选。
- 策略提炼仅生成待审核候选，发布门槛尚未与真实评测报告强制绑定，不宣称自动学习闭环。
- 后续优先完成可比的检索基线、当前版本正式门禁与独立标注审计，再讨论默认策略启用和生产集成。

配置边界与完整命令保留在 [GUIDE.md](GUIDE.md)。历史改动记录与原始运行报告在本地保留，不随本次文档整理公开。
