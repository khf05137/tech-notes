---
layout: post
title: "WinForms TextBoxのはみ出した文字列をToolTipで表示する"
description: "ファイル名やパスがTextBoxの幅を超える場合だけ全文を表示するC#実装。多数の既存TextBoxへの一括登録と継承方式を紹介する。"
date: 2026-12-17 00:00:00 +0900
updated: 2026-12-17 00:00:00 +0900
categories: [".NET"]
tags: ["C#", WinForms, TextBox, ToolTip, ".NET Framework 4.8"]
---

## 対象環境

- C# / Windows Forms / .NET Framework 4.8
- 単一行の TextBox にファイル名やファイルパスを表示する場合

## 結論

文字列が表示領域を超える場合だけ ToolTip に全文を設定する。標準の ToolTip がマウスホバーと表示時間を管理するため、MouseHover / MouseLeave を自前で処理する必要はない。

| 方式 | 適した用途 |
|---|---|
| 共通ヘルパー + フォーム単位の ToolTip | 既存の TextBox が多数ある場合。型の置き換え不要 |
| TextBox を継承したカスタムコントロール | 新規画面、デザイナーで部品として使い回す場合 |
| UserControl | 複数部品を組み合わせる場合。単純な TextBox 拡張には過剰 |
| IExtenderProvider | 既存コントロールにデザイナーから有効/無効を指定する拡張コンポーネントを作る場合（発展案） |

既存画面に100個程度の TextBox がある場合は、フォームに一つの ToolTip を置き、必要な TextBox だけに共通処理を登録する方法を優先する。

## 1. 最小構成

デザイナーで ToolTip コンポーネント（toolTip1）を追加し、以下のように設定するだけでも、常に全文を表示できる。

```csharp
toolTip1.SetToolTip(textBox1, textBox1.Text);
```

ただし、Text が変化した場合は再設定が必要であり、文字列が収まっていても表示される。以下の共通実装で改善する。

## 2. 共通実装：はみ出し判定と一括登録

次のソースを OverflowToolTip.cs として追加する。TextRenderer.MeasureText の IDeviceContext を受け取るオーバーロードに NoPadding / NoPrefix / SingleLine を指定する。固定値で余白を引く代わりに、標準の Win32 Edit コントロールの EM_GETMARGINS で実際の左右余白を取得する。

```csharp
using System;
using System.Drawing;
using System.Runtime.InteropServices;
using System.Windows.Forms;

public static class OverflowToolTip
{
    private const int EM_GETMARGINS = 0x00D4;

    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    private static extern IntPtr SendMessage(
        IntPtr hWnd, int msg, IntPtr wParam, IntPtr lParam);

    public static bool IsOverflow(TextBox textBox)
    {
        if (!textBox.IsHandleCreated ||
            textBox.IsDisposed || textBox.Disposing ||
            textBox.Multiline || textBox.PasswordChar != '\0' ||
            textBox.UseSystemPasswordChar ||
            string.IsNullOrEmpty(textBox.Text))
        {
            return false;
        }

        long margins = SendMessage(
            textBox.Handle, EM_GETMARGINS,
            IntPtr.Zero, IntPtr.Zero).ToInt64();

        int left = (int)(margins & 0xFFFF);
        int right = (int)((margins >> 16) & 0xFFFF);
        int available = Math.Max(0,
            textBox.ClientSize.Width - left - right);

        using (var g = textBox.CreateGraphics())
        {
            int width = TextRenderer.MeasureText(
                g, textBox.Text, textBox.Font,
                new Size(int.MaxValue, int.MaxValue),
                TextFormatFlags.SingleLine |
                TextFormatFlags.NoPadding |
                TextFormatFlags.NoPrefix).Width;

            return width > available;
        }
    }

    public static void Update(ToolTip toolTip, TextBox textBox)
    {
        if (textBox.IsDisposed || textBox.Disposing)
            return;

        string caption = IsOverflow(textBox)
            ? textBox.Text : string.Empty;

        // 無駄な再登録を避ける。
        if (toolTip.GetToolTip(textBox) != caption)
            toolTip.SetToolTip(textBox, caption);
    }

    // フォームの初期化時に各 TextBox へ一度だけ登録する。
    // ToolTip と TextBox が同じフォームの寿命であることが前提。
    public static void Register(ToolTip toolTip, TextBox textBox)
    {
        EventHandler update = (s, e) => Update(toolTip, textBox);

        textBox.HandleCreated += update;
        textBox.TextChanged += update;
        textBox.SizeChanged += update;
        textBox.FontChanged += update;
        textBox.MultilineChanged += update;

        Update(toolTip, textBox);
    }

    // Panel / GroupBox / TabPage 等も再帰的に処理する。
    public static void RegisterAll(
        ToolTip toolTip, Control parent, Predicate<TextBox> filter)
    {
        foreach (Control child in parent.Controls)
        {
            var textBox = child as TextBox;
            if (textBox != null && filter(textBox))
                Register(toolTip, textBox);

            RegisterAll(toolTip, child, filter);
        }
    }
}
```

### 使用例

フォームに専用の ToolTip コンポーネント（toolTip1）をデザイナーで追加する。対象となる TextBox の Tag に FilePath を設定しておけば、一括登録できる。既存の Tag を別用途に使っている場合は、別の選択条件や個別 Register を使用する。

```csharp
public Form1()
{
    InitializeComponent();

    toolTip1.StripAmpersands = false;
    toolTip1.InitialDelay = 500;
    toolTip1.AutoPopDelay = 10000;

    OverflowToolTip.RegisterAll(
        toolTip1, this,
        tb => Equals(tb.Tag, "FilePath"));

    // 個別に登録する場合は以下を使用（重複登録しない）。
    // OverflowToolTip.Register(toolTip1, textBox1);
}
```

ファイル名専用の Panel であれば、その Panel を起点に条件を tb => true としてもよい。フォーム全体を無条件で対象にすることは推奨しない。デザイナーで追加した ToolTip はフォームの components によって破棄される。

## 3. TextBox 継承方式

新規画面で再利用する場合は、次のソースを AutoToolTipTextBox.cs として追加する。上記の OverflowToolTip.cs も必要。ビルド後にデザイナーのツールボックスから配置するか、コードで生成する。

```csharp
using System;
using System.Windows.Forms;

public class AutoToolTipTextBox : TextBox
{
    private ToolTip _toolTip = new ToolTip
    {
        StripAmpersands = false,
        InitialDelay = 500,
        AutoPopDelay = 10000
    };

    protected override void OnHandleCreated(EventArgs e)
    {
        base.OnHandleCreated(e);
        RefreshOverflowToolTip();
    }

    protected override void OnTextChanged(EventArgs e)
    {
        base.OnTextChanged(e);
        RefreshOverflowToolTip();
    }

    protected override void OnSizeChanged(EventArgs e)
    {
        base.OnSizeChanged(e);
        RefreshOverflowToolTip();
    }

    protected override void OnFontChanged(EventArgs e)
    {
        base.OnFontChanged(e);
        RefreshOverflowToolTip();
    }

    protected override void OnMultilineChanged(EventArgs e)
    {
        base.OnMultilineChanged(e);
        RefreshOverflowToolTip();
    }

    private void RefreshOverflowToolTip()
    {
        if (_toolTip != null && !IsDisposed && !Disposing)
            OverflowToolTip.Update(_toolTip, this);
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

この簡易継承版は TextBox ごとに ToolTip インスタンスを生成する。多数の既存部品に対しては前節の共有方式の方が管理しやすい。

## 4. 確認項目

| 条件 | 期待結果 |
|---|---|
| 短いファイル名 | ホバーしても表示しない |
| 長いファイル名・パス | ホバーすると全文を表示 |
| Text の変更 | 新しい文字列に追従 |
| ウィンドウ拡大・縮小 | 表示幅に応じて切り替え |
| フォント変更・DPI変更 | 表示幅を再評価できるか確認 |
| 日本語・空白・アンパサンドを含む名前 | 文字が欠落せずに表示されるか確認 |
| 空文字 | 表示しない |
| Panel / TabPage 内の対象 | 一括登録される |

## 5. 注意点

- 標準の単一行 TextBox を対象とする。複数行や RichTextBox、独自描画には別の判定が必要。
- TextRenderer による測定は描画幅の推定であり、実際の Edit コントロールの描画と完全一致する保証はない。境界付近や高DPI環境は実機で確認する。
- 文字列全体が表示領域に入るかを判定する。キャレット移動による一時的な水平スクロール位置を追跡するものではない。
- ファイル名・パス専用の ToolTip を使い、他の説明用 ToolTip と競合させない。
- 一括登録は初期配置済みコントロールを対象とする。動的に追加する場合はその時点で個別登録する。登録は一度だけ行い、ToolTip を途中で破棄したり別フォームへ再利用したりしない。動的な解除が必要ならイベント解除を管理するコンポーネントへ発展させる。
- パスワード入力や機密文字列を扱う TextBox は最初から登録対象外とする。パスワード設定を動的に切り替える用途には対応していない。
- 長大なパスは標準 ToolTip の表示範囲に依存するため、必要ならコピー機能などを併設する。
- Windows上でのビルド・実機テストは未実施。上記は公式API仕様を参照した実装例であり、確認項目は期待結果である。

## 参考資料

- [ToolTip クラス（.NET Framework 4.8）](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.tooltip?view=netframework-4.8)
- [ToolTip.SetToolTip](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.tooltip.settooltip?view=netframework-4.8)
- [TextRenderer.MeasureText](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.textrenderer.measuretext?view=netframework-4.8)
- [EM_GETMARGINS メッセージ](https://learn.microsoft.com/ja-jp/windows/win32/controls/em-getmargins)
- [IExtenderProvider インターフェイス](https://learn.microsoft.com/ja-jp/dotnet/api/system.componentmodel.iextenderprovider?view=netframework-4.8)
