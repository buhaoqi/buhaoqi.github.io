---
title: 递归求阶乘
description: 通过基线条件和递归步骤计算阶乘。
sidebar_label: 递归求阶乘
sidebar_position: 2
slug: /csharp/proj1/recursive-factorial
tags: [C#, 项目一, 任务五, 递归, 阶乘]
---

# C# 递归求阶乘——从零开始学习

非负整数 n 的阶乘满足 `0! = 1`，以及 `n! = n × (n-1)!`。这个定义直接给出递归算法。

## 一、代码实现

```csharp
static long Factorial(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n == 0 || n == 1) return 1; // 基线条件
    return n * Factorial(n - 1);    // 递归步骤
}
```

## 二、手动跟踪

`Factorial(4)` 的调用展开：

```text
Factorial(4) = 4 × Factorial(3)
             = 4 × 3 × Factorial(2)
             = 4 × 3 × 2 × Factorial(1)
             = 4 × 3 × 2 × 1
             = 24
```

函数先不断调用，遇到 `Factorial(1)` 后停止；随后从最深处开始逐层计算乘积。

## 三、边界与效率

负数不属于阶乘定义范围，因此抛出参数异常。递归深度为 O(n)，时间复杂度 O(n)。`long` 可表示的阶乘范围有限，`20!` 可表示，`21!` 会溢出。练习：写出 `Factorial(5)` 的完整展开和返回计算过程。
