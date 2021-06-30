## Why Asynchronous ?
* To achieve non blocking operations with limited infra.

## What is the main logic of asynchronous programming?
* Do not block the CPU when not in use.

## How Asynchronous work?
* It is single threaded architecture.
* We have a concept called event loop and task queue.
* We assign async tasks to the task queue via `asyncio.create_task(task)`
* We `await` the result later via  asyncio.gather(task). Task is executed by event loop when CPU is free.
* When we `await` a task, code below in that coroutine is blocked. Task in event loop/task queue are not blocked.

## What is coroutine?
* It is a async function which is executed as tasks.

## When is asyncio best?
* Multiple IO intensive tasks. 
* It is maintained by python no dependence on OS.

## Limitations 
* We need to use async alternatives we can't use blocking logic.
* asyncio.sleep(), aoihttp for server and client.
* CPU intensive activity.

## Common flow of asyncio program
* create tasks.
* await results inside tasks, make sure of non blocking functions/module.
* await gather results when we need them.
* check this [code](https://github.com/pogo420/Python_Basics/blob/master/AsyncIoDetails/async_intro.py) for basic understanding.

## How to wrap a blocking call into on blocking.
* We get an event loop.
* Use `run_in_executor` sending the blocking function as parameter.
* `run_in_executor` returns a `awaitable` we can wait it.
* If we have collection of `awaitable` we can gather them.
* check this [code](https://github.com/pogo420/Python_Basics/blob/master/AsyncIoDetails/client.py) for details.
