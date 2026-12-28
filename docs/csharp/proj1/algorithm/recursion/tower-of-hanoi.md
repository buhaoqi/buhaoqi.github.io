---
title: 汉诺塔递归算法
description: 使用递归拆解汉诺塔移动问题。
sidebar_label: 汉诺塔
sidebar_position: 5
slug: /csharp/proj1/tower-of-hanoi
tags: [C#, 项目一, 任务五, 递归, 汉诺塔]
---

# C# 汉诺塔递归算法——从零开始学习

汉诺塔有三根柱子和 n 个大小不同的圆盘。目标是把所有圆盘从起始柱移到目标柱，每次只移动一个圆盘，并且不能把大盘放在小盘上。

## 一、把大问题拆小

要把 n 个盘从 A 移到 C，借助 B：

1. 先把上面 n-1 个盘从 A 移到 B，借助 C。
2. 把最大的盘从 A 移到 C。
3. 再把 n-1 个盘从 B 移到 C，借助 A。

当只有 1 个盘时，直接移动即可，这是基线条件。

## 二、C# 实现

```csharp
static void Hanoi(int n, char from, char spare, char to)
{
    if (n <= 0) return;
    if (n == 1)
    {
        Console.WriteLine($"将圆盘从 {from} 移到 {to}");
        return;
    }
    Hanoi(n - 1, from, to, spare);
    Console.WriteLine($"将圆盘从 {from} 移到 {to}");
    Hanoi(n - 1, spare, from, to);
}
```

调用 `Hanoi(2, 'A', 'B', 'C')` 会输出三步：A→B、A→C、B→C。

## 三、移动次数与练习

移动次数满足 `T(n)=2T(n-1)+1`，因此最少需要 `2ⁿ-1` 次。递归深度为 O(n)，总移动步骤为 O(2ⁿ)。练习：画出 n=3 时三次子任务的先后关系，并计算最少移动次数。
