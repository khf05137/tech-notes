---
layout: post
title: ".NET 開発リファレンス"
description: "C#、WinForms、WPFなど.NET開発で参照する技術情報・再利用可能なコードスニペット集。"
date: 2026-12-17 00:00:00 +0900
updated: 2026-12-17 00:00:00 +0900
permalink: /articles/dotnet-reference/
categories: [".NET"]
tags: [".NET", "C#", WinForms, TextBox, ToolTip, ".NET Framework 4.8"]
---

.NET開発で使う参考情報やコードスニペットを、分野別にまとめるページ。

## WinForms

### TextBoxのはみ出した文字列をToolTipで表示（AutoToolTipTextBox）

単一行のTextBoxに文字列が収まらない場合だけ、マウスホバーで全文を表示する。C# / .NET Framework 4.8 向け。

```csharp
using System;
using System.Drawing;
using System.Runtime.InteropServices;
using System.Windows.Forms;

public class AutoToolTipTextBox : TextBox
{
    private const int EM_GETMARGINS = 0x00D4;

    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    private static extern IntPtr SendMessage(
        IntPtr hWnd, int msg, IntPtr wParam, IntPtr lParam);

    private ToolTip _toolTip = new ToolTip
    {
        StripAmpersands = false,
        InitialDelay = 500,
        AutoPopDelay = 10000
    };

    protected override void OnHandleCreated(EventArgs e)
    {
        base.OnHandleCreated(e);
        UpdateToolTip();
    }

    protected override void OnTextChanged(EventArgs e)
    {
        base.OnTextChanged(e);
        UpdateToolTip();
    }

    protected override void OnSizeChanged(EventArgs e)
    {
        base.OnSizeChanged(e);
        UpdateToolTip();
    }

    protected override void OnFontChanged(EventArgs e)
    {
        base.OnFontChanged(e);
        UpdateToolTip();
    }

    protected override void OnMultilineChanged(EventArgs e)
    {
        base.OnMultilineChanged(e);
        UpdateToolTip();
    }

    private void UpdateToolTip()
    {
        if (_toolTip == null || !IsHandleCreated ||
            IsDisposed || Disposing)
            return;

        if (Multiline || string.IsNullOrEmpty(Text) ||
            PasswordChar != '\0' || UseSystemPasswordChar)
        {
            _toolTip.SetToolTip(this, string.Empty);
            return;
        }

        // TextBoxの左右の余白を取得する。
        long margins = SendMessage(Handle, EM_GETMARGINS,
            IntPtr.Zero, IntPtr.Zero).ToInt64();

        int left = (int)(margins & 0xFFFF);
        int right = (int)((margins >> 16) & 0xFFFF);
        int available = Math.Max(0,
            ClientSize.Width - left - right);

        using (var g = CreateGraphics())
        {
            int width = TextRenderer.MeasureText(
                g, Text, Font,
                new Size(int.MaxValue, int.MaxValue),
                TextFormatFlags.SingleLine |
                TextFormatFlags.NoPadding |
                TextFormatFlags.NoPrefix).Width;

            _toolTip.SetToolTip(this,
                width > available ? Text : string.Empty);
        }
    }

    protected override void Dispose(bool disposing)
    {
        if (disposing && _toolTip != null)
        {
            _toolTip.Dispose();
            _toolTip = null;
        }

        base.Dispose(disposing);
    }
}
```

プロジェクトに `AutoToolTipTextBox.cs` として追加し、通常のTextBoxの代わりに使用する。

※ ファイル名・パス表示用。パスワード入力への転用は対象外。描画幅は推定値であり、Windows実機での動作確認は未実施。

参考：[ToolTip](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.tooltip?view=netframework-4.8) / [TextRenderer.MeasureText](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.textrenderer.measuretext?view=netframework-4.8) / [EM_GETMARGINS](https://learn.microsoft.com/ja-jp/windows/win32/controls/em-getmargins)
