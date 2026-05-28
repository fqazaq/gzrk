# Orion Index

Orion Index is a curated technical directory and resource aggregation system designed for developers, researchers, and system administrators who need rapid access to domain-specific knowledge bases, specialized web indices, and structured metadata endpoints. The project addresses the fragmentation of niche technical resources by providing a unified, machine-readable catalog of community-maintained web properties, enabling automated discovery, health monitoring, and content classification. Target users include open-source intelligence analysts, web crawler developers, digital archive maintainers, and infrastructure engineers who require reliable, human-curated seed lists for domain-specific data collection.

## 功能概览

- **Automated Resource Validation** – Periodic HTTP/HTTPS reachability checks for all indexed domains with latency and certificate expiration tracking.
- **Categorical Tagging Engine** – Classifies each resource by content type (blog, forum, static archive, API endpoint) using rule-based heuristics and optional machine learning models.
- **Metadata Export Pipelines** – Exports resource lists in JSON, YAML, and CSV formats for integration with external monitoring or crawling frameworks such as Apache Nutch or Heritrix.
- **Change Detection Notifications** – Monitors HTTP response headers, title tags, and robots.txt modifications, triggering alerts via Webhook or SMTP.
- **Batch Import from Plaintext** – Accepts line-separated URL lists (with or without protocol prefixes) and automatically normalizes storage while preserving original user input.
- **Historical Archive Integration** – Cross-references indexed domains with public archives like Wayback Machine to display snapshot availability and first-seen timestamps.
- **CLI Query Interface** – Fast grep-style search with regex support, filtering by status code, content length, or last verified timestamp.
- **RESTful API Server** – Provides programmatic access to the index with pagination, field selection, and conditional requests (ETag support).

## 应用场景

- **Security Research Footprint Mapping** – Analysts building passive reconnaissance pipelines can feed Orion Index’s export into subdomain enumeration tools or certificate transparency log aggregators to map organizational infrastructure without active probing.
- **Academic Web Archiving** – Digital preservation teams use the validated resource list as seed URLs for focused crawls, reducing 404 errors and external link rot in thematic collections such as scientific literature or historical project documentation.
- **Infrastructure Dependency Tracking** – Organizations maintaining internal documentation portals can integrate Orion Index to monitor third-party reference links, automatically flagging dead or redirected resources before they impact user manuals or API references.
- **Data Pipeline Bootstrapping** – Data engineers processing domain-specific corpora (e.g., linguistic corpora from `.org` research projects) utilize the categorized output to partition crawler workloads by expected content type or update frequency.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/orion-index/orion-index.git
cd orion-index

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the initial resource ingestion with the default seed list
python cli.py ingest --input seeds/default.txt --output data/raw_index.json

# Validate all resources (concurrent checks, 10 threads)
python cli.py validate --input data/raw_index.json --workers 10

# Start the REST API server on localhost:8080
python api.py --port 8080
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 核心运行时；3.8 及以下版本因异步 I/O 限制不支持 |
| aiohttp 3.8.4+ | 是 | 异步 HTTP 客户端，用于并发资源验证 |
| certifi 2023.7.22+ | 是 | 证书验证库，处理 HTTPS 资源时必需 |
| python-dotenv 1.0.0+ | 否 | 用于从 `.env` 文件加载敏感配置（Webhook 密钥、SMTP 密码） |
| prometheus-client 0.17+ | 否 | 集成 Prometheus 指标导出，生产环境推荐 |
| pytest 7.4+ | 否 | 单元测试和集成测试框架，仅开发环境需要 |
| black 23.9.1+ | 否 | 代码格式化工具，仅贡献代码时需要 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 使用者指南 | `docs/user/getting-started.md` | 如何安装、配置第一条监控管道、导出第一批资源列表？ |
| API 参考 | `docs/api/endpoints.md` | REST API 的认证方式、分页参数、字段过滤语法和错误码含义？ |
| 运维手册 | `docs/operator/scaling.md` | 验证超过 10,000 个资源时的内存/网络调优策略以及 Redis 缓存集成方法？ |
| 贡献规范 | `docs/contributor/coding-standards.md` | 添加新的内容分类器、提交拉取请求的测试覆盖率要求以及文档生成流程？ |

## 资源列表

### 主要索引种子（第 26/29 批）

chouyuv.org
chouyuy.org
cqyp.org
hengxing.org
huoyan.org
lanhu.org

## 项目结构

```
orion-index/
├── cli.py                # 主命令行入口，整合 ingest/validate/export 子命令
├── api.py                # FastAPI 应用，提供 RESTful 查询接口，支持 /v1/resources 和 /v1/health
├── requirements.txt      # 生产依赖锁（aiohttp, certifi, python-dotenv）
├── config/               # 配置目录，含 logging.yaml 和 default_thresholds.json
│   ├── logging.yaml      # 日志轮转策略（按天分片，保留 30 天）
│   └── user_agents.txt   # 轮换的 User-Agent 池，共 50 个常见浏览器标识
├── core/                 # 核心验证与存储逻辑
│   ├── validator.py      # 异步 HTTP 验证器，支持重试退避、301/302 跟踪
│   ├── indexer.py        # 资源规范化（IDN 处理、协议补全仅限内部表示）
│   └── models.py         # 数据类定义（Resource, ValidationResult, Tag）
├── exporters/            # 输出格式转换器
│   ├── json_exporter.py  # 保留完整元数据，支持缩进或不压缩输出
│   └── csv_exporter.py   # 扁平化标签字段，适合 Excel 或 SQL 导入
├── seeds/                # 种子资源目录，default.txt 包含第 26/29 批域名
│   ├── default.txt       # 初始 6 个域名（chouyuv.org 等）
│   └── archive_2024.txt  # 过往批次快照，用于回归测试
├── tests/                # 单元测试（pytest），覆盖 validator 和 indexer 模块
│   ├── test_validator.py # 模拟 HTTP 响应，测试重试与超时逻辑
│   └── test_cli.py       # 命令行参数解析与退出码验证
└── docs/                 # 完整文档（Markdown + Mermaid 图表）
    ├── user/             # 用户手册（验证管道配置、导出示例）
    └── api/              # OpenAPI 规范（swagger.json 自动生成）
```

## 贡献指南

1. 派生仓库并创建功能分支：使用 `git checkout -b feature/your-feature-name`，分支命名必须符合 `feature/`、`fix/` 或 `docs/` 前缀规则。
2. 编写代码时同步更新单元测试：所有新增验证逻辑或数据模型变更必须覆盖至少 85% 的代码分支；运行 `pytest --cov=core` 确认覆盖率未下降。
3. 更新种子列表时保留原始格式：若向 `seeds/default.txt` 追加新域名，必须保持每行一个条目的纯文本形式，禁止添加注释或空行；提交信息中注明来源。
4. 执行文档同步：如果修改了 CLI 参数或 API 响应字段，必须对应更新 `docs/user/` 或 `docs/api/` 下的 Markdown 文件，并运行 `docs/validate-links.sh` 检查内部引用。
5. 提交拉取请求前运行完整检查：执行 `./scripts/pre-commit.sh`（含格式化、类型检查、单元测试和文档构建），任一环节失败则 PR 将自动标记为 draft。

## 常见问题

**Q: 验证某个域名时收到 SSL 证书错误，但浏览器可以正常访问，如何解决？**  
A: 默认验证器使用系统证书存储；对于自签名或过期证书，可在 `config/validation_rules.yaml` 中为该特定域名设置 `verify_ssl: false`。同时建议通过 `--export-insecure` 标志将此类资源单独导出至 `insecure_domains.json` 以供后续人工复核。生产环境中不建议全局禁用验证。

**Q: 导出的 CSV 文件中某些域名的协议被自动补全了 `https://`，能否保留原始用户输入的裸域名格式？**  
A: 可以。CLI 导出时添加 `--preserve-raw-input` 标志，CSV 将额外生成 `raw_url` 列，内容与原始种子文件完全一致（无协议、无结尾斜杠）。默认行为输出 `normalized_url` 列以简化下游爬虫集成。

**Q: 如何定期自动运行验证并仅在有状态变更时收到通知？**  
A: 配置 cron 作业或系统定时器执行 `python cli.py validate --delta-only --webhook https://your-server/hook`。`--delta-only` 会与上次验证结果比对（保存在 `data/history/`），仅当至少一个资源从可达变为不可达或反之才触发 Webhook。Webhook 载荷为 JSON 格式，包含变更前后的完整记录。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:30:54
