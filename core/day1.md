# Day 1：Python 异步编程与 FastAPI 并发模型

> 学习目标：理解 Python 异步编程的底层运行机制，掌握 asyncio 常用 API，并能够解释 FastAPI 如何处理并发请求。

## 一、核心认知：后端程序是如何运行的？

今天最重要的收获：

**理解了 Process、Thread、Event Loop、Coroutine 之间的关系。**

以前学习后端，容易把 async、await、线程、进程当成独立的语法知识。实际上，它们属于不同的层级。

### 1. Process、Thread、Event Loop、Coroutine

| 概念 | 中文 | 核心作用 |
|---|---|---|
| Process | 进程 | 操作系统分配资源和隔离运行环境的单位 |
| Thread | 线程 | 操作系统调度执行的基本单位 |
| Event Loop | 事件循环 | 调度异步任务 |
| Coroutine | 协程 | 可以挂起和恢复的执行单元 |
| Task | 任务 | 用于包装、调度和管理协程的对象 |

典型 asyncio 结构：

```text
Process（进程）
  └── Thread（线程）
        └── Event Loop（事件循环）
              ├── Task A
              │     └── Coroutine A
              ├── Task B
              │     └── Coroutine B
              └── Task C
                    └── Coroutine C
```

注意：

- 一个进程可以有多个线程。
- 一个线程可以运行一个事件循环，也可以不运行。
- 一个事件循环可以调度多个协程任务。
- 典型 asyncio 程序通常由一个线程中的一个事件循环调度大量协程。

### 2. 如何理解 async def？

```python
async def get_user():
    await asyncio.sleep(1)
    return {"name": "Tom"}
```

这里需要区分三个阶段：

| 阶段 | 发生的事情 |
|---|---|
| 定义 async def | 创建协程函数 |
| 调用 get_user() | 得到协程对象，函数体尚未执行 |
| 通过 await / Task 调度 | 协程开始执行 |

例如：

```python
coro = get_user()

task = asyncio.create_task(coro)

result = await task
```

核心理解：

- `async def` 定义的是协程函数。
- 调用协程函数会得到 Coroutine Object。
- Event Loop 负责调度协程。
- Task 是事件循环管理协程执行的对象。

**记忆口诀：协程是执行单元，事件循环是调度器，线程是执行载体。**

### 3. asyncio 和 JavaScript Event Loop

可以把 Python asyncio 理解为与前端 JavaScript Event Loop 非常相似的异步调度模型。

| 对比 | JavaScript | Python asyncio |
|---|---|---|
| 调度机制 | Event Loop | Event Loop |
| 异步执行单元 | Promise / 回调等 | Coroutine / Task |
| 等待操作 | await | await |
| 典型执行模型 | 单线程事件循环 | 单线程事件循环 |

共同思想：

1. 发起异步操作。
2. 遇到等待时，当前任务挂起。
3. 事件循环调度其他就绪任务。
4. 等待完成后，恢复原任务。

注意：两者的具体事件循环实现、任务模型并不完全相同。

---

## 二、同步、异步、并发、并行

### 1. 同步与异步

**同步：** 当前操作没有完成之前，后续代码需要等待。

```python
import time

def task_a():
    time.sleep(2)

def task_b():
    time.sleep(2)

def main():
    task_a()
    task_b()
```

理论耗时：4 秒。

**异步：** 当前任务遇到可等待的非阻塞操作时，可以挂起，让其他任务继续执行。

```python
import asyncio

async def task_a():
    await asyncio.sleep(2)

async def task_b():
    await asyncio.sleep(2)

async def main():
    await asyncio.gather(
        task_a(),
        task_b()
    )

asyncio.run(main())
```

理论耗时：2 秒。

### 2. 并发与并行

| 概念 | 含义 |
|---|---|
| Concurrency 并发 | 多个任务在一段时间内交替推进 |
| Parallelism 并行 | 多个任务在同一时刻真正同时执行 |

asyncio 的典型单线程事件循环主要实现并发，而不是 CPU 计算的并行执行。

例如：

三个 API 分别需要 2 秒。

- 顺序同步执行：2 + 2 + 2 = 6 秒。
- 异步并发执行：理论上约 2 秒。

---

## 三、time.sleep 和 asyncio.sleep

这是今天容易混淆、但非常重要的知识点。

### 1. time.sleep()

```python
import time

async def api():
    time.sleep(3)
    return "done"
```

虽然函数使用了 `async def`，但 `time.sleep()` 仍然是同步阻塞操作。

它会阻塞当前线程。

如果它运行在 asyncio 事件循环线程中：

- 当前事件循环无法继续调度其他协程。
- 同一个事件循环上的其他异步请求会受到影响。
- 其他 Worker 通常不受影响。

### 2. asyncio.sleep()

```python
async def api():
    await asyncio.sleep(3)
    return "done"
```

它不会阻塞事件循环线程。

执行过程：

1. 当前协程遇到 await。
2. 当前协程挂起。
3. 事件循环调度其他就绪任务。
4. 等待结束后，原协程恢复执行。

### 3. 对比

| 对比 | time.sleep() | asyncio.sleep() |
|---|---|---|
| 是否阻塞当前线程 | 是 | 否 |
| 是否挂起当前协程 | 不会主动挂起 | 是 |
| 是否允许事件循环继续调度 | 否 | 是 |
| 适合 asyncio 异步接口 | 不适合 | 适合 |

**重点：async def 不代表函数内部所有操作都是异步的。**

如果在 async def 中调用同步阻塞函数，依然可能阻塞整个事件循环线程。

---

## 四、Python asyncio 常用 API

### 1. asyncio.run()

创建并运行一个事件循环，执行传入的顶层协程，完成后关闭事件循环。

```python
async def main():
    print("hello")

asyncio.run(main())
```

通常用于 Python 程序的异步入口。

注意：不能在同一线程已经运行的事件循环中再次调用 `asyncio.run()`。

### 2. asyncio.gather()

**用途：并发执行多个异步任务，并收集结果。**

```python
async def get_user():
    await asyncio.sleep(1)
    return "user"

async def get_orders():
    await asyncio.sleep(2)
    return "orders"

async def main():
    results = await asyncio.gather(
        get_user(),
        get_orders()
    )

    print(results)
```

结果：

```python
["user", "orders"]
```

特点：

- 可以同时传入多个 awaitable。
- 配合 await 等待所有结果。
- 返回列表。
- 结果顺序与传入顺序一致，而不是完成顺序。
- 默认一个任务抛出异常时，异常会传播给调用者；其他任务不会仅因此自动全部取消。
- `return_exceptions=True` 可以将异常作为结果返回。

注意：不要把多个协程放进一个列表直接传给 gather。

错误：

```python
await asyncio.gather([
    get_user(),
    get_orders()
])
```

正确：

```python
await asyncio.gather(
    get_user(),
    get_orders()
)
```

### 3. asyncio.create_task()

**用途：将协程包装成 Task，并安排事件循环调度。**

```python
async def get_user():
    await asyncio.sleep(2)
    return "user"

async def main():
    task = asyncio.create_task(get_user())

    print("doing other work")

    result = await task
```

特点：

- 创建 Task 时不等待任务完成。
- 返回 Task 对象。
- 可以先做其他事情，再 await 获取结果。
- 应妥善管理 Task 的生命周期和异常。

### 4. gather 和 create_task 的区别

| 对比 | gather | create_task |
|---|---|---|
| 核心作用 | 并发执行并收集结果 | 创建并调度单个 Task |
| 输入 | 多个 awaitable | 一个协程对象 |
| 返回 | 结果列表 | Task 对象 |
| 典型用途 | 同时请求多个 API | 独立启动任务，稍后等待 |

记忆：

- 多个任务一起执行、一起拿结果：`gather`
- 单独创建一个任务，后续再等待：`create_task`

### 5. asyncio.Semaphore()

**用途：限制并发数量。**

例如 LLM 服务商最多允许 50 个并发请求：

```python
semaphore = asyncio.Semaphore(50)

async def call_llm():
    async with semaphore:
        return await request_llm()
```

工作原理：

1. 同时最多允许 50 个任务进入受保护区域。
2. 超出的任务等待。
3. 有任务完成并释放许可后，其他任务继续进入。

注意：

`asyncio.Semaphore(50)` 只在当前进程内有效。

假设启动 4 个 Worker，每个 Worker 都有自己的 Semaphore(50)：

```text
Worker 1：最多 50
Worker 2：最多 50
Worker 3：最多 50
Worker 4：最多 50

理论总并发：200
```

如果 LLM 服务商要求全局最多 50 个并发，需要使用 Redis 分布式协调、集中任务队列等机制。

### 6. asyncio.to_thread()

**用途：把同步阻塞函数交给线程执行，避免阻塞事件循环。**

```python
async def api():
    result = await asyncio.to_thread(
        blocking_database_query
    )
    return result
```

适用场景：

- 第三方库只有同步接口。
- 某些同步 I/O 操作需要在线程中执行。

注意：

- 它不是把同步函数变成真正的原生异步函数。
- 对纯 Python CPU 密集任务，受 GIL 影响，通常不能依靠多线程获得理想的多核并行效果。
- CPU 密集任务通常考虑进程池。

---

## 五、GIL 与线程、进程

### 1. 什么是 GIL？

GIL：Global Interpreter Lock，全局解释器锁。

在传统的 CPython 构建中，同一个进程内通常只有一个线程能够同时执行 Python 字节码。

### 2. 为什么多线程适合 I/O，不适合 CPU 密集任务？

**I/O 密集型：**

例如：

- HTTP 请求。
- 数据库查询。
- 文件读取。
- 网络通信。

线程等待 I/O 时，底层操作通常会释放 GIL，其他线程可以继续执行。

所以多线程适合处理大量 I/O 等待任务。

**CPU 密集型：**

例如：

- 大量 Python 数学运算。
- 图片处理中的纯 Python 计算。
- 大量循环计算。

线程持续需要执行 Python 字节码，受 GIL 限制，多线程通常无法充分利用多核 CPU。

通常考虑：

- `multiprocessing`
- `ProcessPoolExecutor`

补充：Python 3.13 起提供可选的 free-threaded 构建，不应把传统 GIL 机制理解为所有 Python 运行环境永远不变。

---

## 六、FastAPI 异步执行模型

### 1. def 和 async def 的区别

FastAPI 对两种接口采用不同的执行方式。

```python
@app.get("/sync")
def sync_api():
    time.sleep(3)
    return {"message": "sync"}


@app.get("/async")
async def async_api():
    await asyncio.sleep(3)
    return {"message": "async"}
```

| 接口 | 执行方式 |
|---|---|
| def | 默认交给线程池中的工作线程执行 |
| async def | 在当前 Worker 的事件循环线程中执行 |

注意：

`async def` 并不意味着自动异步。

如果 async 接口内部使用：

```python
time.sleep(3)
```

就会阻塞当前事件循环线程。

### 2. FastAPI Worker 结构

例如：

```bash
uvicorn main:app --workers 4
```

可以粗略理解为：

```text
FastAPI Server
  ├── Worker Process 1
  │     └── Event Loop
  ├── Worker Process 2
  │     └── Event Loop
  ├── Worker Process 3
  │     └── Event Loop
  └── Worker Process 4
        └── Event Loop
```

每个 Worker 是独立进程，通常拥有自己的事件循环。

这也解释了为什么：

- 进程内 Semaphore 不能限制所有 Worker 的总并发。
- 进程内变量默认不能作为多个 Worker 之间的共享状态。
- 多 Worker 部署需要考虑共享缓存、分布式锁和全局限流。

---

## 七、FastAPI 异步并发实战

今天完成了一个简单的用户查询接口。

### 需求

- 接收 user_id。
- 模拟查询 PostgreSQL，耗时 1 秒。
- 模拟查询 Redis，耗时 0.5 秒。
- 两个任务并发执行。
- 返回查询结果。

### 完整代码

```python
import asyncio
from fastapi import FastAPI

app = FastAPI()


async def get_database(user_id: int):
    await asyncio.sleep(1)
    return {"user_id": user_id}


async def get_redis(user_id: int):
    await asyncio.sleep(0.5)
    return {"user_id": user_id}


@app.get("/user/{user_id}")
async def get_user_data(user_id: int):
    database_result, redis_result = await asyncio.gather(
        get_database(user_id),
        get_redis(user_id)
    )

    return {
        "user_id": user_id,
        "database": database_result,
        "redis": redis_result
    }
```

### 本次代码 Review 发现的问题

错误一：路由路径缺少 `/`

```python
@app.get("user/{user_id}")
```

正确：

```python
@app.get("/user/{user_id}")
```

错误二：gather 传入列表。

错误：

```python
asyncio.gather([
    get_database(user_id),
    get_redis(user_id)
])
```

正确：

```python
asyncio.gather(
    get_database(user_id),
    get_redis(user_id)
)
```

错误三：没有 await gather。

正确：

```python
data = await asyncio.gather(...)
```

否则拿到的是等待中的 Future，而不是最终结果。

### 理论耗时

数据库：1 秒。

Redis：0.5 秒。

并发执行：

```text
总耗时 ≈ max(1, 0.5) = 1 秒
```

前提：两个操作是真正的非阻塞异步 I/O，且没有额外的连接池等待等开销。

---

## 八、面试高频问题与标准回答

### Q1：asyncio 如何实现高并发？

通过事件循环调度多个协程。当协程遇到非阻塞 I/O 等待时，会挂起并让出控制权，事件循环可以调度其他就绪任务。因此能够在较少线程的情况下处理大量 I/O 并发任务。

### Q2：async def 是否意味着异步？

不意味着。async def 定义协程函数，但内部如果调用同步阻塞函数，例如 time.sleep()，依然可能阻塞事件循环。

### Q3：gather 和 create_task 有什么区别？

gather 适合并发执行多个异步任务并收集结果；create_task 用于创建并调度单个 Task，可以先执行其他逻辑，之后再等待任务完成。

### Q4：如何限制 LLM 并发请求？

可以使用 asyncio.Semaphore 限制单个进程内的并发数量。如果存在多个 Worker 或 Pod，需要 Redis 等分布式协调机制实现全局限流。

### Q5：为什么 FastAPI 推荐使用 async def？

对于原生异步 I/O 操作，async def 可以利用事件循环调度多个请求，减少大量线程阻塞等待，提高 I/O 密集型应用的并发处理能力。

### Q6：同步函数如何在异步接口中调用？

优先选择原生异步库；如果第三方库只有同步 I/O 接口，可以使用 asyncio.to_thread() 将阻塞操作放到线程中执行。CPU 密集任务则考虑进程池。

---

## 九、Day 1 知识地图

```text
Python 异步编程
│
├── 运行基础
│   ├── Process
│   ├── Thread
│   ├── Event Loop
│   ├── Coroutine
│   └── Task
│
├── 并发模型
│   ├── 同步 / 异步
│   ├── 并发 / 并行
│   ├── I/O 密集型
│   └── CPU 密集型
│
├── asyncio API
│   ├── asyncio.run()
│   ├── asyncio.sleep()
│   ├── asyncio.gather()
│   ├── asyncio.create_task()
│   ├── asyncio.Semaphore()
│   └── asyncio.to_thread()
│
├── Python 并发
│   ├── GIL
│   ├── 多线程
│   └── 多进程
│
└── FastAPI
    ├── def / async def
    ├── Worker
    ├── Event Loop
    └── 异步并发接口
```

## 十、Day 1 自我检查

复习时尝试不看答案，自己解释：

- [ ] Process、Thread、Event Loop、Coroutine 有什么区别？
- [ ] async def 调用后发生了什么？
- [ ] 为什么 await asyncio.sleep() 不会阻塞事件循环？
- [ ] 为什么 time.sleep() 会阻塞事件循环？
- [ ] gather 和 create_task 有什么区别？
- [ ] Semaphore 如何控制并发？
- [ ] 为什么多个 Worker 会导致 Semaphore 的总并发超过限制？
- [ ] 为什么多线程适合 I/O 密集型任务？
- [ ] FastAPI 的 def 和 async def 有什么区别？
- [ ] 如何在异步接口中安全地调用同步阻塞函数？

---

## Day 1 最重要的总结

今天真正需要记住的不是十几个 API，而是这条逻辑：

**进程提供运行环境，线程承载代码执行，事件循环调度协程，协程通过 await 挂起和恢复，从而实现高并发 I/O。**

而 FastAPI、数据库连接池、Redis、LLM 限流等工程技术，都是围绕任务调度、资源管理和并发控制展开的。

学习后端不要只记语法，要理解：

1. 代码在哪里执行？
2. 任务如何被调度？
3. 等待时能否让其他任务执行？
4. 资源有限时如何控制并发？
5. 多进程部署后如何协调资源？

**Day 1 完成。下一阶段：FastAPI 工程实践、PostgreSQL Async、Redis Async。**