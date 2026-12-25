
# Day 2：FastAPI 后端核心知识总结

> 学习目标：理解 FastAPI 后端常见组件的职责、工作原理，以及它们之间如何协作。
>
> 技术栈：FastAPI、Pydantic、SQLAlchemy、PostgreSQL、Redis、SSE、asyncio。

---

# 一、FastAPI 依赖注入（Dependency Injection）

## 1. 什么是依赖注入？

依赖注入（DI）是一种设计模式。

核心思想：

**一个对象需要使用其他对象时，不自己创建，而是由外部提供。**

例如，一个接口需要数据库 Session。

传统方式：

```python
@app.get("/users")
async def get_users():
    db = Database()
    return await db.get_users()
```

问题：
- 每个接口都要自己创建数据库对象。
- 数据库创建方式发生变化时，需要修改多个地方。
- 代码之间耦合较高。
- 资源生命周期不容易统一管理。

使用 FastAPI DI：

```python
from fastapi import Depends

async def get_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/users")
async def get_users(db = Depends(get_db)):
    return await db.execute(...)
```

FastAPI 负责解析依赖，并将依赖结果注入接口。

## 2. Depends 的工作原理

```python
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session
```

`yield` 前：
- 创建 Session。
- 准备资源。

`yield`：
- 将 Session 提供给接口使用。

`yield` 后：
- 执行清理逻辑。
- 释放 Session 等资源。

可以理解为：

```text
请求进入
   ↓
FastAPI 解析依赖
   ↓
创建 DB Session
   ↓
注入 Endpoint
   ↓
Endpoint 执行业务
   ↓
清理依赖资源
```

## 3. 依赖缓存

FastAPI 默认会缓存同一个请求中相同依赖的结果（`use_cache=True`）。

例如：

```python
async def get_db():
    ...

async def service_a(db = Depends(get_db)):
    ...

async def service_b(db = Depends(get_db)):
    ...

@app.get("/")
async def endpoint(
    a = Depends(service_a),
    b = Depends(service_b)
):
    ...
```

在默认缓存行为下，依赖树中相同的 `get_db()` 通常共享同一个结果。

注意：
- 不同 HTTP 请求默认拥有各自独立的 Session。
- `use_cache=False` 可以关闭该依赖结果的请求内缓存。
- 不应该把 Session 当作全局共享对象。

## 4. DI 的应用场景

不只是数据库：

| 依赖 | 用途 |
|---|---|
| Database Session | 数据库访问 |
| Current User | 获取当前登录用户 |
| Permission | 权限校验 |
| Redis | 缓存访问 |
| Service | 业务服务 |
| Config | 配置管理 |

**记忆：DI 主要解决依赖创建、传递和生命周期管理问题。**

---

# 二、Middleware（中间件）

## 1. 什么是 Middleware？

Middleware 是请求进入业务接口之前，以及响应返回客户端之前，可以统一执行的一层处理逻辑。

适合处理横切关注点（Cross-cutting Concerns）。

例如：
- 请求日志
- 请求耗时
- CORS 跨域
- Request ID
- 通用请求拦截

## 2. 基本示例

```python
@app.middleware("http")
async def timing_middleware(request, call_next):

    start = time.time()

    response = await call_next(request)

    duration = time.time() - start

    print(f"耗时: {duration}")

    return response
```

关键：

```python
response = await call_next(request)
```

作用：
1. 将请求交给下一层处理。
2. 等待下游处理完成。
3. 获取响应。
4. 继续执行当前中间件的后续逻辑。

## 3. 洋葱模型

假设注册两个 Middleware：A、B。

```text
请求进入
   ↓
A Start
   ↓
B Start
   ↓
Endpoint
   ↓
B End
   ↓
A End
   ↓
响应返回
```

外层先进入，内层先返回。

注意：FastAPI/Starlette 中间件的具体执行顺序与注册方式有关，理解洋葱模型即可。

## 4. Middleware 和 DI 的区别

| 对比 | Middleware | DI |
|---|---|---|
| 主要目的 | 处理通用请求流程 | 提供业务所需依赖 |
| 作用范围 | 请求/响应链路 | Endpoint 或依赖树 |
| 常见用途 | 日志、耗时、CORS | DB、用户、权限 |
| 是否负责业务依赖注入 | 不是主要职责 | 是 |

例如：
- 记录每个请求的耗时：Middleware。
- 获取当前登录用户：DI。
- 检查用户是否有某项业务权限：通常可以通过 DI 完成。

认证和权限也可以在 Middleware 中做通用拦截，具体取决于架构设计。

**记忆：Middleware 关注请求流程，DI 关注业务依赖。**

---

# 三、Pydantic（数据校验与序列化）

## 1. 什么是 Pydantic？

Pydantic 是一个基于 Python 类型注解的数据校验和数据解析库。

Python 类型注解本身默认不会强制进行运行时校验。

例如：

```python
def add(a: int, b: int):
    return a + b

add("1", "2")
```

Python 不会仅仅因为标注了 `int` 就自动拒绝字符串。

Pydantic 可以利用类型注解进行运行时解析和校验。

## 2. BaseModel

```python
from pydantic import BaseModel, Field

class UserCreate(BaseModel):
    name: str
    age: int = Field(ge=1, le=120)
    email: str
```

它可以检查：
- name 是否符合字符串类型要求。
- age 是否能够解析为整数。
- age 是否处于 1～120 之间。
- email 是否提供。

如果需要邮箱格式校验，可以使用 `EmailStr`。

## 3. Pydantic 的常见操作

```python
user = UserCreate(
    name="Tom",
    age="25",
    email="tom@example.com"
)
```

默认非严格模式下，Pydantic 可能将 `"25"` 解析为整数 `25`。

注意：类型转换取决于字段类型和校验模式，并非任何输入都能转换。

模型转字典：

```python
data = user.model_dump()
```

普通数据解析为模型：

```python
user = UserCreate.model_validate(data)
```

## 4. Request Schema 和 Response Schema

实际项目中，通常分开定义输入和输出模型。

```python
class UserCreate(BaseModel):
    name: str
    password: str

class UserResponse(BaseModel):
    id: int
    name: str
```

接口：

```python
@app.post("/users", response_model=UserResponse)
async def create_user(data: UserCreate):
    ...
```

为什么分开？

因为数据库中的用户对象可能包含：

```text
id
name
password_hash
email
created_at
```

但客户端不应该获得密码哈希等敏感字段。

`response_model` 可以对返回数据进行验证、序列化和字段过滤。

## 5. Optional 的区别

Pydantic v2：

```python
email: str | None
```

表示允许 `None`，但字段仍然必填。

```python
email: str | None = None
```

表示字段允许为 `None`，同时也可以省略。

**记忆：Pydantic 负责数据解析、校验和序列化，不负责业务数据库操作。**

---

# 四、SQLAlchemy 与数据库

## 1. ORM 是什么？

ORM：Object Relational Mapping，中文叫对象关系映射。

核心思想：

**将 Python 对象与关系数据库中的表、记录建立映射。**

例如：

数据库表：

```text
users
----------------
id | name | age
1  | Tom  | 25
```

Python ORM 模型：

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    age: Mapped[int]
```

ORM 会将对象操作转换成 SQL。

例如：

```python
user = User(name="Tom", age=25)
session.add(user)
```

SQLAlchemy 会在适当时机生成对应的 SQL 操作。

注意：ORM 并不意味着不需要理解 SQL，复杂查询和性能优化仍然需要 SQL 知识。

## 2. SQLAlchemy 核心对象

| 对象 | 作用 | 生命周期 |
|---|---|---|
| Engine | 管理数据库连接池 | 通常应用生命周期 |
| Connection | 实际数据库连接 | 按需借用和归还 |
| Session | ORM 工作单元 | 通常每个请求独立 |
| Transaction | 事务边界 | 按业务操作管理 |

理解它们的关系：

```text
Application
    |
  Engine
    |
Connection Pool
    |
 Connection
    |
 Transaction
    |
  Session
```

补充：
- Engine 通常在应用启动时创建。
- Session 通常在每个请求中创建。
- Connection 按需从连接池获取。
- Transaction 负责事务操作。
- AsyncSession 不应该被多个并发 Task 共享。

## 3. Session 的作用

Session 不是数据库本身，也不是数据库连接。

它是 ORM 的工作单元，负责：
- 管理 ORM 对象。
- 跟踪对象状态变化。
- 组织数据库操作。
- 与事务交互。

常见操作：

```python
session.add(user)
```

将对象加入 Session 管理，不保证 SQL 已经发送。

```python
await session.flush()
```

将待执行 SQL 刷入数据库，但事务尚未提交。

```python
await session.commit()
```

提交事务，通常会先执行必要的 flush。

```python
await session.rollback()
```

回滚当前尚未提交的事务。

## 4. Flush 和 Commit 的区别

这是数据库非常重要的概念。

| 操作 | 含义 | 是否提交事务 |
|---|---|---|
| add | 将对象加入 Session | 否 |
| flush | 将 SQL 发送到数据库 | 否 |
| commit | 提交事务 | 是 |
| rollback | 回滚未提交的事务 | 否 |

为什么需要 flush？

例如创建订单，需要先获取数据库生成的订单 ID，再创建订单详情：

```python
session.add(order)

await session.flush()

print(order.id)

session.add(order_detail)

await session.commit()
```

flush 后可以取得数据库生成的 ID，但还没有提交事务。

## 5. Transaction 和 ACID

事务用于保证一组数据库操作的整体性。

例如用户购买商品：

```text
扣减库存
    ↓
创建订单
    ↓
创建支付记录
    ↓
提交事务
```

如果中间失败，则回滚当前事务。

ACID：

| 特性 | 含义 |
|---|---|
| Atomicity | 原子性：全部成功或全部回滚 |
| Consistency | 一致性：满足数据约束 |
| Isolation | 隔离性：并发事务互不产生不允许的干扰 |
| Durability | 持久性：提交后的数据具有持久性 |

注意：ACID 的隔离性具体程度取决于数据库的隔离级别。

## 6. Async SQLAlchemy

常见创建方式：

```python
engine = create_async_engine(
    DATABASE_URL
)

AsyncSessionLocal = async_sessionmaker(
    engine,
    expire_on_commit=False
)
```

每次创建新的 Session：

```python
session = AsyncSessionLocal()
```

FastAPI 中常见依赖：

```python
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session
```

应用关闭时：

```python
await engine.dispose()
```

释放 Engine 管理的连接资源。

## 7. 数据库连接池

连接池（Connection Pool）用于复用数据库连接，避免每次请求都重新建立数据库连接。

假设：

```text
pool_size = 10
```

有 100 个 HTTP 请求同时进入 FastAPI：

- 100 个请求可以进入应用。
- 最多 10 个请求同时占用这 10 个池内连接。
- 其他需要连接的请求可能等待连接释放。
- 如果配置了 `max_overflow`，还可以临时增加连接数量。

总连接上限通常需要考虑：

```text
pool_size + max_overflow
```

还需要考虑 `pool_timeout` 等连接池参数。

异步数据库操作等待连接时，Event Loop 可以继续调度其他就绪任务。

**记忆：连接池限制的是数据库连接资源，不是 FastAPI 的 HTTP 请求数量。**

---

# 五、Redis

## 1. Redis 是什么？

Redis 是一个以内存为主要数据存储介质的高性能数据存储系统。

它不仅可以作为缓存，还可以承担一部分业务数据存储和操作。

Redis 的两种常见角色：

### 角色一：缓存层

PostgreSQL 保存权威业务数据，Redis 保存热点数据副本。

例如：
- 用户信息
- 商品详情
- 系统配置

### 角色二：业务数据层

Redis 直接参与业务逻辑。

例如：
- 排行榜
- 计数器
- 实时在线用户
- 限流计数

## 2. Key-Value

Redis 基础存储模型：

```redis
SET user:1001 Tom

GET user:1001
```

Key：

```text
user:1001
```

Value：

```text
Tom
```

类似 Python 字典：

```python
cache = {
    "user:1001": "Tom"
}
```

## 3. TTL（过期时间）

TTL = Time To Live。

用于控制 Key 的有效时间。

```redis
SET user:1001 Tom EX 300
```

表示 300 秒后过期。

注意：
- Redis Key 过期，不代表 PostgreSQL 数据被删除。
- TTL 和内存淘汰是不同的机制。

## 4. Cache Aside（旁路缓存）

常见缓存读取策略：

```python
async def get_user(user_id: int):

    # 先查询 Redis
    user = await redis.get(f"user:{user_id}")

    if user:
        return user

    # 缓存未命中，查询数据库
    user = await db.get_user(user_id)

    # 写入 Redis
    await redis.set(f"user:{user_id}", user)

    return user
```

两个重要概念：

- Cache Hit：缓存命中。
- Cache Miss：缓存未命中。

常见更新策略：

```python
async def update_user(user_id: int, name: str):

    # 更新数据库
    await db.update_user(user_id, name)

    # 删除缓存
    await redis.delete(f"user:{user_id}")
```

下次查询时重新从数据库加载并缓存。

为什么通常删除缓存，而不是直接修改缓存？

因为 PostgreSQL 通常是权威数据源。删除缓存可以避免缓存长期保留旧数据。

注意：数据库更新成功但缓存删除失败、并发读写等情况仍可能导致不一致，生产环境还需要重试、消息机制或其他一致性方案。

## 5. Redis 数据类型

| 类型 | 类似 Python | 常见用途 |
|---|---|---|
| String | str | 用户信息、验证码、计数器 |
| Hash | dict | 用户对象、商品属性 |
| List | list | 消息列表、队列 |
| Set | set | 去重、共同好友 |
| Sorted Set | 排序集合 | 排行榜、积分排名 |

### String

```redis
SET name Tom
GET name
```

### Hash

类似 Python dict：

```redis
HSET user:1001 id 1001 name Tom age 25

HGET user:1001 age

HSET user:1001 age 26

HGETALL user:1001
```

适合需要单独操作对象字段的场景。

### Sorted Set

排行榜：

```redis
ZADD leaderboard 100 Tom
ZADD leaderboard 250 Jerry
ZADD leaderboard 180 Alice
```

常见操作：

```redis
# 从高到低查询排行榜
ZREVRANGE leaderboard 0 9 WITHSCORES

# 查询积分
ZSCORE leaderboard Tom

# 增加积分
ZINCRBY leaderboard 50 Tom

# 查询排名（从低到高）
ZRANK leaderboard Tom
```

## 6. Redis 持久化

Redis 主要使用内存，但也支持将数据持久化到磁盘。

两种主要机制：

### RDB（快照）

定期将某个时间点的数据状态保存到磁盘。

```text
Redis 内存
    ↓
生成快照
    ↓
dump.rdb
```

特点：
- 文件通常比较紧凑。
- 恢复通常较快。
- 可能丢失最近一次快照之后的数据。

### AOF（追加写日志）

记录修改数据的写操作。

例如：

```redis
SET user:1001 Tom
INCR article:views
ZADD leaderboard 100 Tom
```

Redis 重启时，可以通过 AOF 中的记录恢复数据。

AOF 刷盘策略：

| 策略 | 含义 |
|---|---|
| always | 每次写操作都尝试同步刷盘 |
| everysec | 通常每秒刷盘一次 |
| no | 由操作系统决定刷盘时机 |

`everysec` 下，突发断电可能导致最近约 1 秒尚未刷盘的数据丢失。

注意：
- 命令在内存中执行成功，不代表已经安全写入磁盘。
- 写入 AOF 缓冲区，不等于已经完成 fsync。
- 开启 AOF 时，Redis 恢复通常优先使用 AOF。
- 混合持久化可以将 RDB 快照与 AOF 增量记录结合起来。

## 7. Redis 内存管理

配置内存上限：

```redis
maxmemory 1gb
```

达到内存上限时，根据淘汰策略处理。

常见策略：

| 策略 | 含义 |
|---|---|
| noeviction | 不淘汰 Key，无法满足内存需求的写操作报错 |
| allkeys-lru | 所有 Key 中淘汰最近最少使用的 |
| allkeys-lfu | 所有 Key 中淘汰访问频率最低的 |
| volatile-lru | 只在设置过期时间的 Key 中淘汰最近最少使用的 |
| volatile-lfu | 只在设置过期时间的 Key 中淘汰访问频率最低的 |
| allkeys-random | 随机淘汰 |
| volatile-ttl | 优先淘汰剩余 TTL 较短的 Key |

LRU 和 LFU：

- LRU：关注最近多久没有访问。
- LFU：关注访问频率有多低。

注意：Redis 使用近似算法，并非严格对所有 Key 进行精确排序。

### TTL 和 Eviction 的区别

| 对比 | TTL | Eviction |
|---|---|---|
| 触发原因 | 到期 | 内存压力 |
| 目的 | 控制数据有效期 | 释放内存 |
| 是否需要内存达到上限 | 不需要 | 通常需要 |

**记忆：Redis 既可以缓存数据库数据，也可以利用自身数据结构直接实现业务能力。**

---

# 六、SSE（Server-Sent Events）

## 1. 什么是 SSE？

SSE 是一种基于 HTTP 的服务器推送机制。

它允许服务器在一个持续的 HTTP 响应中，不断向客户端发送事件。

典型场景：
- AI 流式输出
- 实时通知
- 任务执行进度
- 服务端状态推送

## 2. 普通 HTTP 和 SSE 的区别

普通 HTTP：

```text
Client           Server
   |                 |
   |---- Request --->|
   |                 |
   |<--- Response ---|
   |                 |
   |    响应结束      |
```

SSE：

```text
Client           Server
   |                 |
   |---- Request --->|
   |                 |
   |<---- Event 1 ---|
   |<---- Event 2 ---|
   |<---- Event 3 ---|
   |<---- Event 4 ---|
   |                 |
   |    持续连接      |
```

## 3. SSE 的响应格式

响应头：

```http
Content-Type: text/event-stream
```

事件数据：

```text
data: Hello

data: World

data: This is SSE

```

每个事件以一个空行结束。

## 4. FastAPI 实现 SSE

```python
import asyncio

from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.get("/stream")
async def stream():

    async def generate():
        for i in range(5):
            yield f"data: {i}\n\n"
            await asyncio.sleep(1)

    return StreamingResponse(
        generate(),
        media_type="text/event-stream"
    )
```

核心概念：

| 代码 | 作用 |
|---|---|
| StreamingResponse | 流式响应 |
| yield | 逐段产生数据 |
| text/event-stream | SSE 响应类型 |
| asyncio.sleep | 异步等待，不阻塞 Event Loop |

注意：生产环境还要考虑代理缓冲、心跳、断线重连、事件 ID、客户端断开和生成任务取消等问题。

## 5. SSE 和 WebSocket

| 对比 | SSE | WebSocket |
|---|---|---|
| 通信方向 | 单向 | 双向 |
| 底层协议 | HTTP | WebSocket |
| 数据形式 | 文本事件 | 文本和二进制 |
| 自动重连 | 浏览器 EventSource 支持 | 通常需要自行实现 |
| 典型用途 | AI 流式输出、通知 | 实时聊天、在线游戏 |

## 6. SSE 和异步编程

假设 100 个用户同时建立 SSE 连接。

异步场景下：

```text
Worker
   |
Event Loop
   |
   +-- SSE Request 1
   +-- SSE Request 2
   +-- SSE Request 3
   +-- ...
   +-- SSE Request 100
```

当某个请求等待 LLM 返回数据时：

1. 当前协程遇到 await。
2. 当前协程挂起。
3. Event Loop 调度其他就绪任务。
4. LLM 返回数据后，当前协程恢复。
5. 生成器产生数据并发送给客户端。

因此不需要每个 SSE 请求都占用一个独立线程。

但每个连接仍然需要消耗连接、请求状态和其他系统资源。

**记忆：SSE 解决的是持续推送问题，asyncio 解决的是异步任务调度问题。**

---

# 七、异常处理（Exception Handling）

## 1. Python 异常处理

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    print("不能除以零")

finally:
    print("执行清理")
```

核心概念：

- try：执行可能出现异常的代码。
- except：捕获异常。
- finally：执行清理逻辑。

异常可以继续向上层传播。

## 2. 异常继承关系

```text
BaseException
    |
    +-- Exception
           |
           +-- HTTPException
           +-- ValueError
           +-- TypeError
```

注意：

```python
except Exception:
```

会捕获 HTTPException、ValueError、TypeError 等常见应用异常。

## 3. FastAPI HTTPException

```python
from fastapi import HTTPException

@app.get("/users/{user_id}")
async def get_user(user_id: int):

    user = await db.get_user(user_id)

    if not user:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return user
```

常见 HTTP 状态码：

| 状态码 | 含义 |
|---|---|
| 200 | 请求成功 |
| 400 | 请求错误 |
| 401 | 未认证 |
| 403 | 已认证但无权限 |
| 404 | 资源不存在 |
| 422 | 请求数据校验失败 |
| 500 | 服务器内部错误 |

## 4. 全局异常处理

```python
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def global_exception_handler(
    request: Request,
    exc: Exception
):
    logger.exception("Unhandled exception")

    return JSONResponse(
        status_code=500,
        content={
            "code": 500,
            "message": "Server Error"
        }
    )
```

作用：
- 统一异常响应格式。
- 记录错误日志。
- 避免将内部错误细节直接暴露给客户端。

注意：HTTPException 等预期异常应该保留正确的状态码，不应该全部变成 500。

## 5. 异常捕获顺序

```python
try:
    ...

except ValueError:
    ...

except Exception:
    ...
```

Python 从上往下匹配，找到第一个符合条件的 except 就执行。

因此具体异常应该放在通用异常前面。

错误示例：

```python
try:
    ...

except Exception:
    ...

except ValueError:
    ...
```

`ValueError` 已经会被前面的 `Exception` 捕获。

## 6. 数据库事务和异常处理

```python
async def purchase():

    try:
        await reduce_stock()
        await create_order()

        await session.commit()

    except Exception:
        await session.rollback()
        raise
```

为什么需要 rollback？

因为扣减库存、创建订单等操作可能处于同一个事务中。

如果中途失败，需要撤销尚未提交的数据库修改。

`raise` 的作用是重新抛出异常，让上层继续处理。

**记忆：异常处理负责识别和传递错误，事务负责保证数据库操作的整体性。**

---

# 八、Day 2 知识之间的关系

这一部分最重要：理解一个完整请求如何经过这些组件。

假设开发一个 AI 对话系统：

```text
                Client
                   |
                   | HTTP Request
                   ↓
              Middleware
          日志 / 耗时 / Request ID
                   |
                   ↓
              FastAPI Router
                   |
                   ↓
             Pydantic 校验
                   |
                   ↓
              Dependency
           获取用户 / DB / Redis
                   |
                   ↓
              Service Layer
              业务逻辑处理
                   |
          +--------+--------+
          |                 |
          ↓                 ↓
      PostgreSQL          Redis
      持久化数据          缓存/状态
          |
          ↓
        LLM API
          |
          ↓
      StreamingResponse
          |
          ↓
          SSE
          |
          ↓
         Client
```

异常处理贯穿整个过程：

```text
任何环节出现异常
        |
        ↓
  局部异常处理
        |
        ↓
  全局异常处理器
        |
        ↓
  记录日志 / 返回错误
```

注意：SSE 开始发送响应头和部分内容之后，通常就不能再像普通 JSON 响应那样修改 HTTP 状态码。此时需要通过 SSE 事件协议传递应用级错误信息。

---

# 十、Day 2 最终学习目标

完成本阶段后，应该能够：

- [ ] 解释 FastAPI DI 的原理和使用场景。
- [ ] 理解 Middleware 的洋葱模型。
- [ ] 使用 Pydantic 定义 Request / Response Schema。
- [ ] 理解 ORM、Engine、Session、Connection、Transaction。
- [ ] 解释 flush、commit、rollback 的区别。
- [ ] 理解数据库连接池和异步请求之间的关系。
- [ ] 使用 Redis 完成基础缓存操作。
- [ ] 区分 Redis 缓存数据与 Redis 原生业务数据。
- [ ] 理解 Redis 的 RDB、AOF 和内存淘汰。
- [ ] 使用 FastAPI StreamingResponse 实现 SSE。
- [ ] 理解 SSE 与 asyncio 的关系。
- [ ] 使用 HTTPException 和全局异常处理器。
- [ ] 理解异常处理与数据库事务回滚的关系。

---

**Day 2 核心总结：**

Day 1 主要解决 Python 异步执行模型的问题。

Day 2 开始理解后端系统的组件如何协作：

- DI 管理依赖。
- Middleware 管理请求流程。
- Pydantic 管理数据校验。
- SQLAlchemy 管理数据库访问。
- Redis 管理缓存和部分业务状态。
- SSE 管理服务端流式推送。
- Exception Handler 管理错误处理。

从单个 Python 函数，逐渐过渡到理解一个完整后端系统的运行过程。