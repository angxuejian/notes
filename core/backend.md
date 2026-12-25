# Backend

1、[Day 1 Python 异步编程与 FastAPI 并发模型](./day1.md)

2、[Day 2 FastAPI 后端核心知识总结](./day2.md)

---

| 模块 | 掌握内容 | 说明 |
|--------|---------|------|
| API 服务 | RESTful API、HTTP协议、状态码、请求/响应、路由设计 | 理解客户端与服务端通信机制，能够设计规范的接口 |
| 数据持久化 | PostgreSQL/MySQL、数据建模、表设计、索引设计 | 数据存储基础，理解关系型数据库设计原则 |
| 数据库操作 | SQLAlchemy ORM、Session管理、CRUD、事务处理 | 实现数据库增删改查和事务控制 |
| 数据库迁移 | Alembic、Migration脚本、版本管理、数据初始化 | 管理数据库结构变更，支持团队协作和生产环境升级 |
| 参数校验/数据模型 | Pydantic、字段校验、序列化/反序列化、Schema设计 | 保证接口输入输出数据合法且规范 |
| 配置管理 | 环境变量、.env、Pydantic Settings、多环境配置 | 开发、测试、生产环境配置隔离 |
| 身份认证 | JWT、Access Token、Refresh Token、密码加密 | 实现用户登录和接口鉴权 |
| 权限控制 | RBAC、角色权限设计、资源授权 | 控制不同用户访问不同资源 |
| 日志系统 | logging、Loguru、日志分级、日志文件管理 | 记录系统运行状态，便于问题排查 |
| 异常处理 | 全局异常捕获、自定义异常、统一响应格式 | 提升系统稳定性和用户体验 |
| 中间件 | 请求日志、中间件机制、跨域(CORS)、限流 | 统一处理请求和响应流程 |
| 异步任务 | Celery、Redis、BackgroundTasks、定时任务 | 处理耗时任务，避免阻塞主线程 |
| 缓存 | Redis、缓存策略、缓存失效、分布式缓存 | 提升系统性能，减少数据库压力 |
| 文件存储 | 本地存储、OSS、MinIO、文件上传下载 | 实现文件管理能力 |
| 容器化部署 | Docker、Docker Compose、镜像构建、容器网络 | 实现环境一致性和快速部署 |
| 反向代理 | Nginx、负载均衡、静态资源代理、HTTPS | 对外提供统一访问入口 |
| 服务部署 | Gunicorn、Uvicorn、多进程部署 | 提高服务并发处理能力 |
| 消息队列 | RabbitMQ、Redis Stream、Kafka（了解） | 系统解耦和异步通信 |
| 测试 | Pytest、单元测试、集成测试、接口测试 | 保证代码质量和功能正确性 |
| 安全 | SQL注入防护、XSS、CSRF、密码加密、HTTPS | 提升系统安全性 |
| 监控运维 | Prometheus、Grafana、健康检查 | 监控服务状态和性能指标 |
| CI/CD | GitHub Actions、GitLab CI、自动部署 | 实现自动测试和持续交付 |

---

| 分类    | 通用概念               | Python            | Java              | Go             | Node.js          |
| ----- | ------------------ | ----------------- | ----------------- | -------------- | ---------------- |
| API服务 | HTTP、REST、路由       | FastAPI           | Spring Boot       | Gin/Fiber      | Express/NestJS   |
| 参数校验  | DTO、Schema         | Pydantic          | Bean Validation   | validator      | class-validator  |
| ORM   | ORM思想              | SQLAlchemy        | JPA/Hibernate     | GORM           | Prisma/TypeORM   |
| SQL   | SQL语法、索引、事务        | PostgreSQL        | PostgreSQL        | PostgreSQL     | PostgreSQL       |
| 数据迁移  | Migration          | Alembic           | Flyway            | golang-migrate | Prisma Migration |
| 认证    | JWT/OAuth2         | PyJWT             | Spring Security   | jwt-go         | jsonwebtoken     |
| 权限    | RBAC、ABAC          | Casbin            | Spring Security   | Casbin         | Casbin           |
| 缓存    | Redis              | redis-py          | Spring Data Redis | go-redis       | ioredis          |
| 异步任务  | MQ、Job             | Celery            | Quartz/RabbitMQ   | Asynq          | BullMQ           |
| 日志    | Structured Logging | Loguru            | Logback           | Zap            | Winston          |
| 配置    | ENV配置              | pydantic-settings | application.yml   | viper          | dotenv           |
| 容器化   | Docker             | Docker            | Docker            | Docker         | Docker           |
| 反向代理  | Nginx              | Nginx             | Nginx             | Nginx          | Nginx            |
| 消息队列  | RabbitMQ/Kafka     | pika/kafka-python | Spring Kafka      | sarama         | kafkajs          |
| 测试    | 单元测试               | pytest            | JUnit             | testing        | Jest             |
| 监控    | Metrics/Tracing    | Prometheus        | Prometheus        | Prometheus     | Prometheus       |
| CI/CD | 自动化部署              | GitHub Actions    | GitHub Actions    | GitHub Actions | GitHub Actions   |



<!-- | 前端概念       | 后端对应            |
| ---------- | --------------- |
| Vue 组件     | API 路由          |
| composable | service         |
| axios 拦截器  | middleware      |
| store      | fake_db / cache |
| props 校验   | Pydantic        |
| router     | FastAPI 路由      | -->

