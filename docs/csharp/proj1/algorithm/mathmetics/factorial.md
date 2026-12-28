---
title: 阶乘算法
description: 用循环和递归理解非负整数阶乘。
sidebar_label: 阶乘
sidebar_position: 4
slug: /csharp/proj1/factorial
tags: [C#, 项目一, 任务五, 阶乘]
---

# C# 阶乘算法——从零开始学习

非负整数 n 的阶乘记作 `n!`，表示从 1 到 n 的正整数相乘。约定 `0! = 1`。例如 `5! = 5×4×3×2×1 = 120`。

## 一、循环实现

```csharp
static long Factorial(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
```

结果从 1 开始，因为 1 是乘法的单位元。n 为 0 或 1 时循环不执行，结果正好是 1。

## 二、递归定义

阶乘也满足 `n! = n × (n-1)!`。递归写法必须有基线条件：

```csharp
static long FactorialRecursive(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n <= 1) return 1;
    return n * FactorialRecursive(n - 1);
}
```

`FactorialRecursive(3)` 展开为 `3 × 2 × 1`。每次参数减少，最终到达 1 并停止。

## 三、注意事项与练习

`long` 也有上限，`20!` 可表示，`21!` 超出 `long` 范围。循环版通常更节省调用栈。练习：分别跟踪循环变量 i 和递归调用，计算 `4!`。
