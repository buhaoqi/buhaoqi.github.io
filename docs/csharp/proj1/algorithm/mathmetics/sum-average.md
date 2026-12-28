---
title: 累加与平均值算法
description: 使用循环计算数组总和与算术平均值。
sidebar_label: 累加与平均值
sidebar_position: 3
slug: /csharp/proj1/sum-average
tags: [C#, 项目一, 任务五, 累加, 平均值]
---

# C# 累加与平均值算法——从零开始学习

累加就是把一组数依次相加。平均值则是总和除以数据个数。解决这类问题的共同步骤是：准备累加变量、遍历数据、更新结果。

## 一、计算数组总和

```csharp
static long Sum(int[] nums)
{
    if (nums == null) throw new ArgumentNullException(nameof(nums));
    long sum = 0; // 加法的初始值为 0
    foreach (int number in nums)
        sum += number;
    return sum;
}
```

`sum += number` 等价于 `sum = sum + number`。空数组的总和为 0。

## 二、计算平均值

```csharp
static double Average(int[] nums)
{
    if (nums == null || nums.Length == 0)
        throw new ArgumentException("至少需要一个数", nameof(nums));
    long sum = Sum(nums);
    return (double)sum / nums.Length;
}
```

转换为 `double` 后再除，避免整数除法丢掉小数。例如 `{2, 3, 4}` 的总和是 9，平均值为 3.0。

## 三、计算 1 到 n 的和

```csharp
static long SumTo(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    long sum = 0;
    for (int i = 1; i <= n; i++) sum += i;
    return sum;
}
```

## 四、检查与练习

累加器从 0 开始；平均值不能对空集合计算；大数据累加仍需留意数值类型范围。练习：手动跟踪 `{3, 6, 9}` 的 sum 每次如何变化，并计算平均值。
