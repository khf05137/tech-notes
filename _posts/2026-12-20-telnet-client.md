---
layout: post
title: "C#で作るTelnetクライアント ─ 固定プロンプトでLinuxのコマンド出力を取得する"
description: ".NET Framework 4.8向け。ログイン時にPS1を一度設定し、受信ログと行単位の出力を分けて取得する。WinFormsのListBox表示例と、1ファイルで使えるC#コードを掲載。"
date: 2026-12-20 00:00:00 +0900
permalink: /articles/telnet-client/
categories: [".NET", "ネットワーク"]
tags: ["Telnet", "C#", "WinForms", "Linux", "WSL2", "PS1", ".NET Framework 4.8"]
---

Linuxの対話シェルで `cd temp`、`ls`、`ls -la` を順に実行し、結果を1行ずつ処理する。ログイン後に一度だけプロンプトを `__READY__> ` に変更する。以降は入力どおりのコマンドを送り、受信文字列の末尾にこのプロンプトが現れたら次のコマンドへ進む。

```text
__READY__> cd temp
__READY__> ls
Book.pdf
__READY__> ls -la
...
__READY__>
```

> Telnetは認証情報も通信内容も平文で送る。この例は同じPCのWSL2上で、ループバックに限定して動かす検証用。ログに残すコマンドや出力にも注意する。

## 使い方

1. .NET Framework 4.8、C# 7.3のプロジェクトに、後半のライブラリ全文を `Telnet.cs` として追加する。外部NuGetパッケージは不要。
2. 接続先をサーバーに合わせる。例では `127.0.0.1:2323` を使う。Linux側でホームディレクトリの下に `temp` を用意し、確認用ファイルを置いておく。
3. 以下を別ファイル `TelnetExample.cs` に貼り付ける。英語の `login:`、`Password:` と、ログイン直後に末尾が `$` のプロンプトを想定する。初期プロンプトが異なる場合は `LoginAsync` の `prompt` 引数に末尾の記号を指定する。

```csharp
using System;
using System.Threading.Tasks;
using KnowledgeCommunication.Telnet;

public static class TelnetExample
{
    public static async Task RunAsync(string user, string password,
                                      Action<string> showLine)
    {
        using (var client = new TelnetClient())
        {
            await client.ConnectAsync("127.0.0.1", 2323);
            if (!await client.LoginAsync(user, password))
                throw new InvalidOperationException("ログイン失敗");

            var shell = await TelnetPromptSession.OpenAsync(client);

            foreach (string command in new[] { "cd temp", "ls", "ls -la" })
            {
                var result = await shell.ExecuteAsync(command, timeoutMs: 10000);
                showLine(TelnetPromptSession.Prompt + command);
                foreach (string line in result.Output)
                    showLine(line);

                System.Diagnostics.Debug.Write(result.RawLog);
            }
        }
    }
}
```

### WinFormsのListBoxに表示する

フォームに `txtUser`、`txtPassword`、`listBox1`、`btnRun` を配置し、パスワード欄の `UseSystemPasswordChar` を有効にする。ボタンのClickイベントから呼び出す。

```csharp
private async void btnRun_Click(object sender, EventArgs e)
{
    btnRun.Enabled = false;
    try
    {
        await TelnetExample.RunAsync(txtUser.Text, txtPassword.Text,
            line => listBox1.Items.Add(line));
    }
    catch (Exception ex)
    {
        listBox1.Items.Add(ex.Message);
    }
    finally
    {
        btnRun.Enabled = true;
    }
}
```

一覧のコマンド行は送信した文字列から組み立てる。実際のエコーは `RawLog` に残る。画面に同じ内容を二度出さないよう、表示には `Output` を使う。

| 取得先 | 用途 |
|---|---|
| `result.Output` | 末尾のプロンプトと、先頭行が送信コマンドに完全一致した場合のエコーを除いた `string[]`。途中の空行も保持する |
| `result.RawLog` | エコーやプロンプトを含む受信テキスト。Telnet制御列は処理済み |
| `client.LogReceived` | 読み取り中の受信断片。1回の通知が1行とは限らない。認証中は通知しない |

## 完了判定の仕組みと制限

`OpenAsync` はシェルに次の1行を送る。

```bash
export PS1='__READY__''> '
```

シェルが隣接する引用部分をつなげるので、設定値は `__READY__> ` になる。末尾の半角スペースも含めて照合する。設定コマンド自体には完成形が含まれず、エコーが途中で分割されても設定完了と誤認しにくい。設定ファイルは変更しない。

- プロンプトは次の入力を受け付ける目安。コマンドの成功や終了コードは分からない。標準エラーも端末出力に含まれる。例えば `cd` が失敗しても例のループは続く。
- 出力中に同じ文字列が現れてちょうど受信の区切りになると、早期に完了と判定し得る。対話入力を待つプログラムやプロンプトを変更するコマンドには向かない。
- エコー無効の環境では `shell.ExecuteAsync("ls", stripEcho: false)` を使う。端末が長いコマンドを再描画した場合はエコーが出力に残ることがある。
- 同じ接続で独立した受信ループを並行使用しない。実行中のタイムアウト後は新しいクライアントで接続・ログインし直す。相手側の実行状態が分からないため自動再送はしない。

## ライブラリ全文（Telnet.cs）

次のコードブロック全体を1ファイルにコピーする。TelnetClient が接続と認証、TelnetProtocol がオプション交渉と文字の復元、TelnetPromptSession が固定プロンプトによる応答の切り出しを担当する。

```csharp
using System.Collections.Generic;
using System.IO;
using System.Net.Sockets;
using System.Text.RegularExpressions;
using System.Text;
using System.Threading.Tasks;
using System.Threading;
using System;

namespace KnowledgeCommunication.Telnet
{
    // One instance owns one interactive POSIX shell session.
    public sealed class TelnetClient : IDisposable
    {
        readonly TcpClient tcp = new TcpClient();
        readonly SemaphoreSlim gate = new SemaphoreSlim(1, 1);
        readonly SemaphoreSlim writeGate = new SemaphoreSlim(1, 1);
        readonly SemaphoreSlim wire = new SemaphoreSlim(1, 1);
        readonly Encoding encoding;
        readonly byte[] buffer = new byte[4096];
        readonly TelnetProtocol protocol;
        readonly int maxChars;
        NetworkStream stream;
        volatile bool closed;
        bool ready;

        public event Action<string> LogReceived;
        public event Action<string> CommandSent;

        public TelnetClient(Encoding encoding = null, int maxResponseChars = 4194304)
        {
            if (maxResponseChars <= 0) throw new ArgumentOutOfRangeException(nameof(maxResponseChars));
            this.encoding = encoding ?? new UTF8Encoding(false);
            protocol = new TelnetProtocol(this.encoding, buffer.Length);
            maxChars = maxResponseChars;
        }

        public async Task ConnectAsync(string host, int port, int timeoutMs = 10000,
            CancellationToken cancellationToken = default(CancellationToken))
        {
            await Run(async () =>
            {
                if (stream != null) throw new InvalidOperationException("Already connected.");
                await tcp.ConnectAsync(host, port).ConfigureAwait(false);
                stream = tcp.GetStream();
                await stream.WriteAsync(new byte[] {255, 251, 0, 255, 253, 0}, 0, 6).ConfigureAwait(false);
                return true;
            }, timeoutMs, cancellationToken).ConfigureAwait(false);
        }

        public Task<bool> LoginAsync(string username, string password, string prompt = "$",
            int timeoutMs = 15000, CancellationToken cancellationToken = default(CancellationToken))
        {
            CheckLine(username);
            CheckLine(password);
            if (string.IsNullOrWhiteSpace(prompt)) throw new ArgumentException(nameof(prompt));
            return Run(async () =>
            {
                if (stream == null || ready) throw new InvalidOperationException("Connect first.");
                await ReadPrompt(@"login:[ \t]*\z").ConfigureAwait(false);
                await SendLine(username).ConfigureAwait(false);
                await ReadPrompt(@"password:[ \t]*\z").ConfigureAwait(false);
                await SendLine(password).ConfigureAwait(false);
                var ok = new Regex(Regex.Escape(prompt) + @"[ \t]*\z");
                var failed = new Regex(@"(?i)login incorrect|authentication failure|login:[ \t]*\z");
                string response = await Receive(s => ok.IsMatch(s) || failed.IsMatch(s), false)
                    .ConfigureAwait(false);
                ready = ok.IsMatch(response) && !failed.IsMatch(response);
                if (!ready) Dispose();
                return ready;
            }, timeoutMs, cancellationToken);
        }

        Task<string> ReadPrompt(string pattern)
        {
            var regex = new Regex(pattern, RegexOptions.IgnoreCase | RegexOptions.CultureInvariant);
            return Receive(regex.IsMatch, false);
        }

        internal void RequireLogin()
        {
            if (!ready) throw new InvalidOperationException("Login first.");
        }

        internal void NotifySent(string line) => CommandSent?.Invoke(line);

        // Send only the supplied line and the Telnet line ending.
        public Task WriteLineAsync(string line, int timeoutMs = 5000,
            CancellationToken cancellationToken = default(CancellationToken))
        {
            CheckLine(line);
            return Run(async () =>
            {
                if (stream == null) throw new InvalidOperationException("Connect first.");
                await SendLine(line).ConfigureAwait(false);
                NotifySent(line);
                return true;
            }, timeoutMs, cancellationToken, writeGate);
        }

        // One decoded chunk, not necessarily a complete line.
        public Task<string> ReadAsync(int timeoutMs = 30000,
            CancellationToken cancellationToken = default(CancellationToken))
        {
            return Run(() => Receive(_ => true, true), timeoutMs, cancellationToken);
        }

        public Task<string> SendLineAndReadUntilAsync(string line, Regex terminator,
            int timeoutMs = 5000, CancellationToken cancellationToken = default(CancellationToken))
        {
            CheckLine(line);
            if (terminator == null) throw new ArgumentNullException(nameof(terminator));
            return Run(async () =>
            {
                if (stream == null) throw new InvalidOperationException("Connect first.");
                await SendLine(line).ConfigureAwait(false);
                NotifySent(line);
                return await Receive(terminator.IsMatch, true).ConfigureAwait(false);
            }, timeoutMs, cancellationToken);
        }

        internal static void CheckLine(string value)
        {
            if (value == null || value.IndexOfAny(new[] { '\r', '\n', '\0' }) >= 0)
                throw new ArgumentException("Expected a single line.");
        }

        internal Task SendLine(string line)
        {
            var bytes = new List<byte>();
            foreach (byte b in encoding.GetBytes(line + (protocol.Binary ? "\r" : "\r\n")))
            {
                bytes.Add(b);
                if (b == 255) bytes.Add(b);
            }
            return WriteBytes(bytes.ToArray());
        }

        // Negotiation replies and user data must not interleave on the wire.
        async Task WriteBytes(byte[] bytes)
        {
            await wire.WaitAsync().ConfigureAwait(false);
            try { await stream.WriteAsync(bytes, 0, bytes.Length).ConfigureAwait(false); }
            finally { wire.Release(); }
        }

        internal async Task<string> Receive(Func<string, bool> complete, bool log, int overlap = -1)
        {
            if (stream == null) throw new InvalidOperationException("Connect first.");
            var text = new StringBuilder();
            var reply = new List<byte>();
            while (true)
            {
                int n = await stream.ReadAsync(buffer, 0, buffer.Length).ConfigureAwait(false);
                if (n == 0) throw new EndOfStreamException("Telnet peer closed.");
                reply.Clear();
                string chunk = protocol.Decode(buffer, n, reply);
                if (reply.Count != 0)
                    await WriteBytes(reply.ToArray()).ConfigureAwait(false);
                if (chunk.Length == 0) continue;
                if (log) LogReceived?.Invoke(chunk);
                if (text.Length + chunk.Length > maxChars)
                    throw new InvalidDataException("Response limit exceeded.");
                text.Append(chunk);
                int offset = overlap < 0 ? 0 : Math.Max(0, text.Length - chunk.Length - overlap);
                if (complete(text.ToString(offset, text.Length - offset))) return text.ToString();
            }
        }

        // Framework NetworkStream does not reliably interrupt pending reads on cancellation.
        internal async Task<T> Run<T>(Func<Task<T>> operation, int timeoutMs, CancellationToken token,
            SemaphoreSlim operationGate = null)
        {
            if (timeoutMs <= 0) throw new ArgumentOutOfRangeException(nameof(timeoutMs));
            var mutex = operationGate ?? gate;
            await mutex.WaitAsync(token).ConfigureAwait(false);
            try
            {
                if (closed) throw new ObjectDisposedException(nameof(TelnetClient));
                using (var limit = CancellationTokenSource.CreateLinkedTokenSource(token))
                {
                    limit.CancelAfter(timeoutMs);
                    try
                    {
                        T result;
                        using (limit.Token.Register(Dispose))
                            result = await operation().ConfigureAwait(false);
                        limit.Token.ThrowIfCancellationRequested();
                        return result;
                    }
                    catch (Exception ex)
                    {
                        Dispose();
                        token.ThrowIfCancellationRequested();
                        if (limit.IsCancellationRequested) throw new TimeoutException("Telnet timeout.", ex);
                        throw;
                    }
                }
            }
            finally { mutex.Release(); }
        }

        public void Dispose()
        {
            closed = true;
            tcp.Close();
        }
    }
}

namespace KnowledgeCommunication.Telnet
{
    // Keep both parser and character decoder state across TCP reads.
    internal sealed class TelnetProtocol
    {
        const byte Iac = 255, Do = 253, Dont = 254, Will = 251, Wont = 252;
        const byte Echo = 1, SuppressGoAhead = 3, TerminalType = 24;
        enum State { Text, Command, Option, Sub, SubCommand }
        State state;
        byte verb, subOption, subValue;
        int subLength;
        readonly bool[] remote = new bool[256], local = new bool[256];
        readonly Decoder decoder;
        readonly char[] chars;

        bool pendingLocal = true, pendingRemote = true;
        internal bool Binary => local[0];
        internal TelnetProtocol(Encoding encoding, int size)
        {
            decoder = encoding.GetDecoder();
            chars = new char[encoding.GetMaxCharCount(size)];
        }

        internal string Decode(byte[] buffer, int count, List<byte> reply)
        {
            int length = 0;
            for (int i = 0; i < count; i++)
            {
                byte b = buffer[i];
                switch (state)
                {
                    case State.Text:
                        if (b == Iac) state = State.Command;
                        else buffer[length++] = b;
                        break;
                    case State.Command:
                        state = State.Text;
                        if (b == Iac) buffer[length++] = b;
                        else if (b == 250) { subLength = 0; state = State.Sub; }
                        else if (b >= Will && b <= Dont) { verb = b; state = State.Option; }
                        break;
                    case State.Option:
                        Negotiate(b, reply);
                        state = State.Text;
                        break;
                    case State.Sub:
                        if (b == Iac) state = State.SubCommand;
                        else if (subLength < 3)
                        {
                            if (subLength == 0) subOption = b;
                            else subValue = b;
                            subLength++;
                        }
                        break;
                    case State.SubCommand:
                        if (b == 240)
                        {
                            if (local[TerminalType] && subLength == 2 &&
                                subOption == TerminalType && subValue == 1)
                                reply.AddRange(new byte[] { Iac, 250, TerminalType, 0,
                                    (byte)'d', (byte)'u', (byte)'m', (byte)'b', Iac, 240 });
                            state = State.Text;
                        }
                        else { subLength = 3; state = State.Sub; }
                        break;
                }
            }
            return new string(chars, 0, decoder.GetChars(buffer, 0, length, chars, 0, false));
        }

        void Negotiate(byte option, List<byte> reply)
        {
            bool peer = verb == Will || verb == Wont;
            bool[] active = peer ? remote : local;
            bool enable = verb == Will || verb == Do;
            if (option == 0 && (peer ? pendingRemote : pendingLocal))
            {
                if (peer) pendingRemote = false; else pendingLocal = false;
                active[0] = enable;
                return; // Acknowledgement of our initial BINARY request.
            }
            bool supported = option == 0 || option == SuppressGoAhead ||
                (peer ? option == Echo : option == TerminalType);
            if (active[option] == enable) return;
            active[option] = enable && supported;
            reply.Add(Iac);
            reply.Add(peer ? (active[option] ? Do : Dont) : (active[option] ? Will : Wont));
            reply.Add(option);
        }
    }
}

namespace KnowledgeCommunication.Telnet
{
    // One interactive shell. The caller owns and disposes the underlying client.
    public sealed class TelnetPromptSession
    {
        public const string Prompt = "__READY__> ";
        // Adjacent quoted strings form one shell word. Even a fragmented input
        // echo cannot contain the complete prompt during setup.
        const string Setup = "export PS1='__READY__''> '";
        readonly TelnetClient client;

        TelnetPromptSession(TelnetClient client)
        {
            this.client = client;
        }

        public static async Task<TelnetPromptSession> OpenAsync(TelnetClient client,
            int timeoutMs = 5000, CancellationToken cancellationToken = default(CancellationToken))
        {
            if (client == null) throw new ArgumentNullException(nameof(client));
            var session = new TelnetPromptSession(client);
            await session.ExchangeAsync(Setup, timeoutMs, cancellationToken).ConfigureAwait(false);
            return session;
        }

        public async Task<TelnetPromptResult> ExecuteAsync(string command, int timeoutMs = 5000,
            bool stripEcho = true, CancellationToken cancellationToken = default(CancellationToken))
        {
            TelnetClient.CheckLine(command);
            string raw = await ExchangeAsync(command, timeoutMs, cancellationToken).ConfigureAwait(false);
            return new TelnetPromptResult(raw, command, stripEcho);
        }

        Task<string> ExchangeAsync(string line, int timeoutMs, CancellationToken token)
        {
            return client.Run(async () =>
            {
                client.RequireLogin();
                await client.SendLine(line).ConfigureAwait(false);
                client.NotifySent(line);
                return await client.Receive(
                    s => s.EndsWith(Prompt, StringComparison.Ordinal), true, Prompt.Length)
                    .ConfigureAwait(false);
            }, timeoutMs, token);
        }
    }

    public sealed class TelnetPromptResult
    {
        public string RawLog { get; }
        public string[] Output { get; }

        internal TelnetPromptResult(string raw, string command, bool stripEcho)
        {
            RawLog = raw;
            string body = raw.Substring(0, raw.Length - TelnetPromptSession.Prompt.Length);
            var lines = new List<string>();
            using (var reader = new StringReader(body))
            {
                string line;
                bool first = true;
                while ((line = reader.ReadLine()) != null)
                {
                    if (!first || !stripEcho || line != command) lines.Add(line);
                    first = false;
                }
            }
            Output = lines.ToArray();
        }
    }
}
```

## 動作確認

掲載用の1ファイルをLinux上のMonoでコンパイルし、GNU Inetutils 2.6とBusyBox 1.37.0のtelnetdに接続した。テスト用ログイン処理からBashを起動し、ディレクトリ移動、ファイル一覧、日本語、途中の空行、末尾に改行のない出力、出力なしを確認した。Windows上の.NET Framework 4.8、WinForms画面、実ユーザー認証はこの試験に含まない。

## 参考資料

- [RFC 854 — Telnet Protocol Specification](https://www.rfc-editor.org/rfc/rfc854.html)
- [GNU Bash Manual — Controlling the Prompt](https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html)
- [Microsoft Learn — TcpClient](https://learn.microsoft.com/ja-jp/dotnet/api/system.net.sockets.tcpclient?view=netframework-4.8)
