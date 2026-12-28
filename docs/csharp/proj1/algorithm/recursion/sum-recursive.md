---
title: 递归求和
description: 递归计算从 1 到 n 的整数和。
sidebar_label: 递归求和
sidebar_position: 3
slug: /csharp/proj1/recursive-sum
tags: [C#, 项目一, 任务五, 递归, 累加]
---

# C# 递归求和——从零开始学习

把 `1 + 2 + ... + n` 拆成 `n + (1 + 2 + ... + n-1)`，就得到递归关系：`SumTo(n) = n + SumTo(n-1)`。当 n 为 0 时，和为 0。

## 一、代码实现

```csharp
static int SumTo(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n == 0) return 0;       // 基线条件
    return n + SumTo(n - 1);    // 递归步骤
}
```

## 二、手动跟踪

`SumTo(4)`：

```text
4 + SumTo(3)
= 4 + 3 + SumTo(2)
= 4 + 3 + 2 + SumTo(1)
= 4 + 3 + 2 + 1 + SumTo(0)
= 10
```

每次 n 减少 1，最终到达基线 0。若改为求数组元素和，也可以用“当前元素 + 剩余元素之和”拆分问题。

## 三、复杂度与练习

时间复杂度 O(n)，递归调用栈空间 O(n)。n 较大时循环实现更稳妥。练习：写出 `SumTo(3)` 的调用展开，并指出哪一行是基线条件。
