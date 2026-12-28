---
title: 顺序查找算法
description: 从头到尾逐个比较，学习 C# 顺序查找。
sidebar_label: 顺序查找
sidebar_position: 1
slug: /csharp/proj1/sequential-search
tags: [C#, 项目一, 任务五, 顺序查找]
---

# C# 顺序查找算法——从零开始学习

顺序查找又叫线性查找：从第一个元素开始，逐个与目标值比较，找到就返回下标；全部看完仍未找到则返回 `-1`。数据不必预先排序。

## 一、代码实现

```csharp
static int SequentialSearch(int[] arr, int target)
{
    if (arr == null) return -1;
    for (int i = 0; i < arr.Length; i++)
        if (arr[i] == target) return i;
    return -1;
}
```

例如在 `{5, 3, 8, 4}` 中查找 8，依次比较 5、3、8，返回索引 2。注意数组下标从 0 开始。

## 二、代码要点

循环变量 `i` 同时表示当前位置和返回下标。找到目标后立即 `return`，无需继续检查。空数组不会进入循环，最后返回 `-1`。若数组中目标重复，此实现返回第一次出现的位置。

## 三、效率与练习

最坏需要检查 n 个元素，时间复杂度 O(n)，额外空间 O(1)。练习：跟踪查找目标 6 在 `{2, 4, 6, 8}` 与 `{2, 4, 8}` 中的比较过程，并写出返回值。
