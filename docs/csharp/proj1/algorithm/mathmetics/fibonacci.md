---
title: 斐波那契数列算法
description: 用迭代方式生成斐波那契数列并计算指定项。
sidebar_label: 斐波那契数列
sidebar_position: 5
slug: /csharp/proj1/fibonacci
tags: [C#, 项目一, 任务五, 斐波那契]
---

# C# 斐波那契数列算法——从零开始学习

本文采用从第 0 项开始的定义：`F(0)=0`、`F(1)=1`，从第 2 项开始 `F(n)=F(n-1)+F(n-2)`。数列开头是 `0, 1, 1, 2, 3, 5, 8...`。

## 一、迭代计算第 n 项

```csharp
static long Fibonacci(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    long previous = 0, current = 1;
    for (int i = 0; i < n; i++)
    {
        long next = previous + current;
        previous = current;
        current = next;
    }
    return previous;
}
```

初始两个变量对应 `F(0)` 与 `F(1)`。每轮算出下一项并向前更新。`Fibonacci(10)` 返回 55。

## 二、输出前 n 项

```csharp
static void PrintFibonacci(int count)
{
    long a = 0, b = 1;
    for (int i = 0; i < count; i++)
    {
        Console.Write(a + (i == count - 1 ? "" : ", "));
        long next = a + b;
        a = b;
        b = next;
    }
}
```

## 三、注意事项与练习

迭代算法时间复杂度 O(n)，只保存前两项，额外空间 O(1)。简单递归会重复计算许多项，不适合较大的 n。`long` 范围有限。练习：写出计算 `F(5)` 时每轮 a、b 的值。
