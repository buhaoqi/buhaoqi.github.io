---
title: 二分查找算法
description: 在有序数组中每次排除一半范围的 C# 查找算法。
sidebar_label: 二分查找
sidebar_position: 2
slug: /csharp/proj1/binary-search
tags: [C#, 项目一, 任务五, 二分查找]
---

# C# 二分查找算法——从零开始学习

二分查找每次检查中间元素，并排除一半不可能的范围。**前提是数组已经按升序排列。**

## 一、代码实现

```csharp
static int BinarySearch(int[] arr, int target)
{
    if (arr == null) return -1;
    int left = 0, right = arr.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

## 二、跟踪过程

在 `{2, 5, 8, 12, 16, 23}` 查找 16：先检查中间值 8，目标较大，左边界移到中点右侧；再检查剩余区间中间值 16，返回其索引。查找不存在的值时，边界最终交错，循环结束并返回 `-1`。

## 三、易错点与效率

升序数组中，中间值较小时设 `left = mid + 1`；较大时设 `right = mid - 1`，这样中点不会重复检查。`left <= right` 表示区间仍可能有元素。最坏时间复杂度 O(log n)，额外空间 O(1)。练习：在 `{1, 3, 5, 7, 9}` 中查找 6，逐步记录 left、right、mid。
