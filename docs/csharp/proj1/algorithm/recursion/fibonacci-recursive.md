---
title: 递归求斐波那契数
description: 用递归关系计算斐波那契数列，并理解重复计算。
sidebar_label: 递归求斐波那契
sidebar_position: 4
slug: /csharp/proj1/recursive-fibonacci
tags: [C#, 项目一, 任务五, 递归, 斐波那契]
---

# C# 递归求斐波那契数——从零开始学习

本文采用 `F(0)=0`、`F(1)=1`，且 `F(n)=F(n-1)+F(n-2)`（n≥2）。每一项由前两项相加得到。

## 一、直接递归实现

```csharp
static long Fibonacci(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n == 0) return 0; // 基线条件一
    if (n == 1) return 1; // 基线条件二
    return Fibonacci(n - 1) + Fibonacci(n - 2);
}
```

`Fibonacci(4) = Fibonacci(3) + Fibonacci(2) = 2 + 1 = 3`。

## 二、为什么直接递归慢

计算 `Fibonacci(5)` 时，多个分支会重复计算 `Fibonacci(3)`、`Fibonacci(2)` 等结果。朴素递归时间复杂度约为 O(2ⁿ)，不适合较大的 n。可以使用循环或记忆化保存已算结果；迭代版时间 O(n)，额外空间 O(1)。

## 三、练习

画出 `Fibonacci(4)` 的调用树，并圈出重复出现的函数调用。再用前两项不断更新的方式手动算出 `F(6)=8`。
