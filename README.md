# SmartService-Agent · AI 多智能体对话平台

[![CI](https://github.com/gee427/smartservice-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/gee427/smartservice-agent/actions/workflows/ci.yml)

基于 Spring Boot 3 的多智能体对话服务：意图路由 → Agent 编排 → Function Calling 工具调用，支持 SSE 流式对话、会话记忆、认证限流、审计与可观测性。模型经 **OpenAI 兼容协议**接入本地 LM Studio（自建轻量 HTTP 客户端 `LlmClient`，不依赖第三方 AI SDK），改 `base_url` 即可切换到任意兼容端点。

## 架构

```
浏览器（聊天端 / 管理后台）
      │ HTTP / SSE
      ▼
AgentController ──► AgentOrchestrator ──► RouterAgent（意图路由）
                          │                    ├─► ChatAgent    （通用对话）
                          │                    ├─► WeatherAgent ─► ToolExecutor → open-meteo
                          │                    └─► CalcAgent    ─► ToolExecutor → Calculator
                          ▼
                   LlmClient（OpenAI 兼容协议 / ReAct 最多 3 轮）
                          │
        LM Studio 本地模型 · Redis（会话 + 限流）· Actuator/Prometheus
```

## 技术亮点

1. **多 Agent 编排**：`BusinessAgent` 统一契约 + `AbstractLlmAgent` 抽象基类，Chat / Weather / Calc 三类 Agent 由 Spring 容器自动注册为 `Map<bean 名, Agent>`，`RouterAgent` 轻量路由、`AgentOrchestrator` 统一编排与异常降级——**新增 Agent 只需加一个 `@Component`，路由代码零改动**。
2. **Function Calling + ReAct**：自建 OpenAI 兼容 `LlmClient`，定义 Weather / Calculator 工具 Schema，实现「思考 → 调用 → 观察」循环（**最多 3 轮**）。差异化 `tool_choice`：计算场景强制 `required` 杜绝模型心算，天气场景放开由模型决策、避免编造必填参数。
3. **流式对话**：SSE 逐 token 推送 + 前端打字机渲染；**工具调用阶段走非流式**（需要完整 JSON 才能解析），最终回答走流式，兼顾下游解析稳定性与响应体验。
4. **会话记忆**：多轮历史（system + user/assistant）组装 + Redis 持久化，**24h TTL** 到期清理，超出 `max-history: 10` 自动截断，控制 token 成本与请求延迟。
5. **安全与成本**：JWT（HS256）+ BCrypt 认证与登录拦截；Redis **Lua 脚本**实现固定窗口限流（对话 10 次/分、登录 5 次/分）保证分布式计数原子性；敏感操作落独立审计日志，保留 90 天。
6. **工程质量**：35 个单元测试 · Checkstyle 门禁（`mvn verify` 违规即构建失败）· GitHub Actions 四路并行（双模块测试 / Python 原型 / 镜像推送 GHCR）· 多阶段 Dockerfile · Prometheus 指标与 4 条告警规则。

**规模**：35 个主代码类 + 8 个测试类，约 2,900 行 Java。

## 项目结构

```
SmartService-Agent/
├── python-prototype/          # 阶段一：Python 原型验证（Agent / 记忆 / RAG）
│   ├── day1_single_agent.py   # 单 Agent + 工具调用
│   ├── day2_memory_agent.py   # 加入对话记忆
│   ├── day3_rag_agent.py      # RAG 知识库
│   ├── product_manual.txt     # 产品手册（自动生成）
│   └── requirements.txt       # Python 依赖
│
├── java-agent-core/           # 阶段二：Java 核心模块（单 Agent + 工具调用 + 记忆）
│   ├── src/main/java/com/smartservice/
│   │   ├── agent/             # Agent 核心
│   │   ├── rag/               # RAG 服务
│   │   ├── memory/            # 会话管理
│   │   └── tools/             # 工具定义
│   ├── src/main/resources/
│   │   └── application.yml    # 配置文件
│   └── pom.xml                # Maven 配置
│
├── java-agent-platform/       # 阶段三/四：平台工程化（认证·限流·审计·监控·CI）
│   ├── src/main/java/com/smartservice/
│   │   ├── api/               # REST API + 统一响应/异常
│   │   ├── auth/              # P2-1 认证（JWT + BCrypt）
│   │   ├── orchestrator/      # Agent 编排 + 轻量路由（通用对话/天气/计算）
│   │   ├── workflow/          # 业务流程（当前以通用对话为主）
│   │   ├── metrics/           # P3-4 监控指标 + P3-3 健康组件
│   │   ├── audit/             # P4-4 审计日志
│   │   ├── ratelimit/         # P2-2 限流
│   │   ├── security/          # JWT 工具 + 拦截器
│   │   └── config/            # 配置类（CORS/OpenAPI/WebMvc）
│   ├── src/main/resources/
│   │   ├── application.yml      # P4-1 公共配置（默认 dev）
│   │   ├── application-dev.yml  # 开发环境（LM Studio + 本机 Redis）
│   │   ├── application-test.yml # 测试环境（surefire 自动激活）
│   │   ├── application-prod.yml # 生产环境（全环境变量注入）
│   │   ├── static/              # 前端：聊天端 + 管理后台（原生 HTML/JS）
│   │   └── logback-spring.xml   # P3-3 日志 + P4-4 审计日志轮转
│   ├── src/test/java/         # 单元测试（35 个）
│   ├── Dockerfile             # 容器化
│   └── pom.xml
│
├── config/
│   └── checkstyle.xml         # P4-3 代码质量门禁规则（mvn verify 强制）
│
├── docs/
│   ├── PRD.md                 # P4-5 产品需求文档
│   ├── ARCHITECTURE.md        # P4-5 架构设计文档（Mermaid 图）
│   └── OPERATIONS.md          # P4-8 操作手册（模块说明 + 启动指引）
│
├── scripts/
│   ├── health-check.sh        # P3-3 健康告警：actuator 三层探针，退出码 0/1/2/3
│   ├── smoke-test.sh          # P4-6 E2E 冒烟：注册→对话→SSE→管理→健康
│   └── load-test.sh           # P4-6 并发压测：P50/P95/成功率报告
│
├── monitoring/                # P3-4 监控对接
│   ├── prometheus.yml         # 抓取 /actuator/prometheus（15s，9090 端口）
│   ├── alert-rules.yml        # 告警规则：AgentDown/RedisDown/LlmDown/HighErrorRate
│   └── alertmanager.yml       # 企业微信 webhook 通知
│
├── .github/
│   ├── workflows/ci.yml       # GitHub Actions CI/CD（4 job 并行 + GHCR）
│   ├── dependabot.yml         # P4-2 依赖自动更新
│   ├── PULL_REQUEST_TEMPLATE.md  # P4-2 PR 模板
│   └── ISSUE_TEMPLATE/        # P4-2 Bug/Feature 模板
└── README.md
```

## 快速开始

### 1. 环境准备
- VS Code + 扩展（Python, Extension Pack for Java, Spring Boot Extension Pack）
- Python 3.10+
- JDK 17
- Maven 3.8+
- LM Studio（本地 LLM）

### 2. 启动 LM Studio
1. 打开 LM Studio
2. 下载 Qwen2.5-7B-Instruct-GGUF 模型
3. 启动 Local Server（默认 http://localhost:1234）

> **LM Studio 鉴权（可选）**：若在 LM Studio 的 Local Server 设置里填了 **Server API Key**，本应用需通过环境变量 `LLM_API_KEY` 提供同名 key（请求自动带 `Authorization: Bearer`），否则返回 401、聊天报"AI 服务暂时不可用"。
> - 默认（不设 Server API Key）：**零配置开箱即用**，无需任何环境变量。
> - 设置方式（PowerShell）：`$env:LLM_API_KEY='你的key'` 后再 `mvn spring-boot:run`。key 仅存在于运行环境，绝不写进代码/配置文件（配置里是 `${LLM_API_KEY:}` 占位符）。

### 3. 运行 Python 原型
```bash
cd python-prototype
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python day1_single_agent.py
```

### 4. 运行 Java 项目
```bash
cd java-agent-core
mvn spring-boot:run
```

### 5. 访问入口（platform 8080，监控 9090）
- 聊天端：http://localhost:8080/
- 管理后台：http://localhost:8080/admin.html（注册/登录后使用）
- **Swagger API 文档（P3-5）**：http://localhost:8080/swagger-ui/index.html
- 健康探针（P3-3/P3-6）：http://localhost:9090/actuator/health（监控独立端口）
- Prometheus 指标（P3-4/P3-6）：http://localhost:9090/actuator/prometheus
- **E2E 冒烟（P4-6）**：`bash scripts/smoke-test.sh`
- **操作手册（P4-8）**：`docs/OPERATIONS.md`（模块详解 + 启动步骤 + 故障排查）

### 6. 多环境（P4-1）
```bash
# 开发（默认）：LM Studio + 本机 Redis
mvn spring-boot:run
# 生产：环境变量注入后
java -jar target/java-agent-platform-1.0.0.jar --spring.profiles.active=prod
# 测试：mvn verify 由 surefire 自动激活 test profile
```

## 日常开发与代码更新（Git 工作流）

### 首次推送（一次性配置）
1. GitHub 网页新建**空仓库**（不要勾选 README / .gitignore / license，本地已有）
2. 配置远端并推送：
```bash
git remote add origin https://github.com/gee427/smartservice-agent.git
git push -u origin main
```
3. ⚠️ GitHub 已于 2021 年禁用密码认证，推送必须用 **Personal Access Token（PAT）**：
   - 生成：GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - 权限（Scopes）勾选 `repo` + `workflow`
   - 首次用 `git credential approve` 将 token 存入 Windows 凭据库后，**后续推送永久免密**
   - ⚠️ token 视同密码：不要提交进代码/仓库/聊天记录；泄漏后立即到 GitHub 页面 Revoke

### 日常更新（每次改完代码执行这四步）
```bash
git add .                        # ① 暂存所有改动
git commit -m "描述改动原因"      # ② 生成提交快照（写"为什么"而非"改了什么"）
git pull --rebase                # ③ 先同步远端（网页/他人改动），避免推送冲突
git push                         # ④ 推送上线，CI 自动开始检查
```
> ⚠️ **先 pull 再 push，顺序不能反**——若远端已有新提交而先 push，会被拒绝。
> 推送后 GitHub Actions 自动运行：Java 编译 + 35 测试 + Checkstyle 质量门禁 + 覆盖率 + Docker 镜像构建。
> 查看结果：https://github.com/gee427/smartservice-agent/actions （红叉请查看失败 job 日志排查）

## 技术栈

- **LLM**: OpenAI 兼容协议（默认本地 LM Studio + Qwen2.5/Llama，可切任意兼容端点）
- **Agent 机制**: 多 Agent 编排（Router + Orchestrator）、Function Calling 工具调用、ReAct 循环、SSE 流式
- **Python**: LangChain, OpenAI SDK, Chroma
- **Java**: Spring Boot 3, Redis, springdoc-openapi（Swagger）
- **部署**: Docker, Docker Compose, GitHub Actions（CI/CD：测试 + 覆盖率 + GHCR 镜像）
- **运维**: Actuator + Micrometer/Prometheus（P3-4），logback 滚动日志（P3-3），健康告警脚本
