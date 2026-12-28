---
title: 字母倒序替换密码
description: 使用固定映射表完成英文字母替换。
sidebar_label: 字母倒序替换
sidebar_position: 2
slug: /csharp/proj1/substitution-cipher
tags: [C#, 项目一, 任务五, 替换密码, 加密]
---

# C# 字母倒序替换密码——从零开始学习

替换密码按固定映射表逐字符替换。这里采用字母表倒序：A↔Z、B↔Y；小写字母同理。其他字符保持不变。

## 一、代码实现

```csharp
static string ReverseAlphabet(string text)
{
    if (text == null) throw new ArgumentNullException(nameof(text));
    var result = new System.Text.StringBuilder(text.Length);
    foreach (char c in text)
    {
        if (c >= 'A' && c <= 'Z')
            result.Append((char)('Z' - (c - 'A')));
        else if (c >= 'a' && c <= 'z')
            result.Append((char)('z' - (c - 'a')));
        else result.Append(c);
    }
    return result.ToString();
}
```

例如 `ReverseAlphabet("Abc123")` 得到 `Zyx123`。再次执行同一函数会还原 `Abc123`，因为倒序映射的反向映射就是它本身。

## 二、理解过程

字符与字母表起点的差值表示它在字母表中的位置。大写字母从 `'Z'` 减去这个位置，就得到对应的倒序字母。循环逐个处理字符，并把结果追加到 `StringBuilder`。

## 三、注意与练习

本例只映射英文字母；空格、数字和标点不变。简单替换容易被破解，不适合真实保密。练习：写出 `"Hello, World!"` 加密后的结果，并验证再处理一次能否还原。
