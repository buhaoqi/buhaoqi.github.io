---
title: 凯撒密码
description: 学习英文字母循环移位加密与解密。
sidebar_label: 凯撒密码
sidebar_position: 1
slug: /csharp/proj1/caesar-cipher
tags: [C#, 项目一, 任务五, 凯撒密码, 加密]
---

# C# 凯撒密码——从零开始学习

凯撒密码把字母按固定偏移量在英文字母表中移动。偏移量为 3 时，a→d、X→A、Z→C。非英文字母在本例中保持不变。

## 一、加密与解密

```csharp
static string Caesar(string text, int key)
{
    if (text == null) throw new ArgumentNullException(nameof(text));
    int shift = ((key % 26) + 26) % 26;
    var result = new System.Text.StringBuilder(text.Length);
    foreach (char c in text)
    {
        if (c >= 'A' && c <= 'Z')
            result.Append((char)('A' + (c - 'A' + shift) % 26));
        else if (c >= 'a' && c <= 'z')
            result.Append((char)('a' + (c - 'a' + shift) % 26));
        else result.Append(c);
    }
    return result.ToString();
}
```

`Caesar("abcXYZ", 3)` 得到 `defABC`。解密时用相反偏移量：`Caesar("defABC", -3)` 得到原文。把偏移量规范到 0 至 25，能正确处理负数和较大的偏移。

## 二、理解公式

`c - 'a'` 将小写字母转换成 0 到 25 的位置；加上偏移量后用 `% 26` 循环回字母表，再加 `'a'` 转回字符。大写字母同理。

## 三、注意

`StringBuilder` 用于逐字符构造结果。此算法仅适合学习字符变换，不能用于真实信息保密。练习：手动加密 `"Hello!"`，偏移量为 2。
