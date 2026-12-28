---
title: 递归算法入门
description: 理解递归函数、基线条件和递归步骤。
sidebar_label: 递归入门
sidebar_position: 1
slug: /csharp/proj1/recursion-basics
tags: [C#, 项目一, 任务五, 递归]
---

# C# 递归算法——从零开始学习

递归是函数在执行过程中调用自身。它把一个较大的问题拆成更小、结构相同的问题，直到问题足够简单可以直接回答，再逐层返回结果。

## 一、递归的两个关键部分

每个递归算法都要有：

1. **基线条件**：最简单情况的答案，满足时停止递归。
2. **递归步骤**：把问题规模缩小，并调用函数解决较小的问题。

若没有基线条件，或每次调用没有更接近基线，函数会不断调用自己，最终导致栈溢出。

## 二、用倒数输出理解调用和返回

```csharp
static void CountDown(int n)
{
    if (n <= 0) return;       // 基线条件
    Console.Write(n + " ");
    CountDown(n - 1);         // 问题规模缩小
}
```

调用 `CountDown(3)` 会输出 `3 2 1`。调用顺序是 3、2、1、0；当 n 为 0 时停止。

如果把输出放到递归调用之后：

```csharp
static void CountUp(int n)
{
    if (n <= 0) return;
    CountUp(n - 1);
    Console.Write(n + " ");
}
```

调用 `CountUp(3)` 会输出 `1 2 3`。这是因为输出发生在函数返回阶段。

## 三、跟踪递归的办法

以 `CountDown(3)` 为例，先向下展开调用直到基线，再观察返回：

```text
CountDown(3) → CountDown(2) → CountDown(1) → CountDown(0) 停止
```

要检查三件事：基线是否覆盖边界输入；参数是否逐步靠近基线；返回值或输出是否在正确的调用阶段处理。

## 四、递归的特点

递归写法适合自然分解成相同子问题的场景，例如阶乘、树的遍历和汉诺塔。每次调用都要占用调用栈；递归过深可能栈溢出。有些递归还会重复计算，实际使用时可改用循环或缓存。

## 五、练习

写 `PrintNumbers(int n)`：当 n 小于等于 0 时停止；否则先递归调用 `PrintNumbers(n - 1)`，再输出 n。调用 `PrintNumbers(4)` 应输出 `1 2 3 4`。
