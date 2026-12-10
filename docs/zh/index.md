---
title: AsyncQueue 异步队列
description: 多生产者多消费者（MCMP）异步队列：for await 逐条消费、takeAll 按批取走并可传过滤条件，自带输入/输出阀门与背压控制。
outline: deep
---

# AsyncQueue 异步队列

专为高并发异步编程设计的多生产者多消费者队列（MCMP）。实现 `Symbol.asyncIterator`，可用 `for await` 逐条消费；`takeAll(filter?)` 一次取走一批并可传入过滤条件。输入/输出阀门（`pauseInput()` / `pauseOutput()`）与 `backpressure(max)` 提供背压控制，避免快生产者淹没慢消费者。它也是 [`ai-zen/agents`](https://github.com/ai-zen/agents) 中事件驱动 Agent 的 inbox 队列。

## 核心特性

- **异步迭代**：实现 `Symbol.asyncIterator`，可直接 `for await (const v of queue)`。
- **多消费者 / 竞争消费者模式**：多个消费者可共享同一个队列，每个值只会被其中一个消费者拿到，天然支持并发限流。
- **背压控制**：提供简易的 `backpressure(max)` 方法，可在入队前等待，避免队列长度超过阈值。
- **输入 / 输出闸**：`pauseInput()` 让 `push()` 抛 `QueueInputPausedError`、一个都不入队；`pauseOutput()` 让消费者停在闸上等放行，而投递照收照排队、放行后按原顺序取出；`clear()` 作废存量，两道闸都拦不住它。两道闸幂等且互不影响。
- **零依赖**：底层用自实现的链表（`LinkedQueue`）存储，无第三方运行时依赖。

## 环境要求

- Node.js 运行时（需支持 `Symbol.asyncIterator` 与 `for-await-of`，Node 10+ 可用；开发环境基于 Node 20）。
- 包以 ESM + CJS 双格式发布，内置 `.d.ts` 类型声明，TypeScript 可直接使用。

## 安装

```bash
npm install @ai-zen/async-queue
# 或
pnpm add @ai-zen/async-queue
```

## 快速示例

```ts
import AsyncQueue from "@ai-zen/async-queue";

const queue = new AsyncQueue<number>();

(async () => {
  for (const v of [1, 2, 3]) {
    queue.push(v);
  }
  queue.done();
})();

for await (const v of queue) {
  console.log(v); // 1 2 3
}
```

更完整的用法见 [快速开始](./getting-started.md) 与 [API 参考](./api/index.md)。

## 参考

- [快速开始](./getting-started.md) —— 安装、创建实例、单/多消费者示例、背压示例。
- [API 参考](./api/index.md) —— `constructor`、`push`、`shift`、`takeAll`、`asTakeAll`、`snapshot`、`done`、`pauseInput` / `resumeInput` / `pauseOutput` / `resumeOutput`、`clear`、`size`、`backpressure`、`QueueInputPausedError` 等。
