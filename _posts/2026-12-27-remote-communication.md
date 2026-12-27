---
layout: post
title: "RemoteCommunication ─ C#でTelnet・SSHとFTP・SCPを設定で切り替える"
description: ".NET Framework 4.8向けの通信ライブラリを紹介します。コマンド実行とファイル転送の方式を別々に選べて、実機がないときはモックでアプリをテストできます。"
date: 2026-12-27 00:00:00 +0900
permalink: /articles/remote-communication/
categories: [".NET", "ネットワーク"]
tags: ["RemoteCommunication", "Common.Net", "C#", ".NET Framework 4.8", "Telnet", "SSH", "FTP", "SCP", "Mock"]
---

同じアプリから、旧型の機器にはTelnetとFTPで、新しい機器にはSSHとSCPで接続したい。そんなときに、接続先ごとの違いをXML設定にまとめられるようにしたのが **RemoteCommunication** です。

[GitHub で RemoteCommunication を見る（リポジトリの閲覧権限が必要です）](https://github.com/khf05137/RemoteCommunication)

## コマンド実行とファイル転送を別々に選ぶ

| 操作 | C# の呼び出し口 | 選べる方式 |
|---|---|---|
| シェルでコマンドを実行 | `RemoteShell.OpenAsync` | Telnet、SSH、Mock |
| ファイルを送受信 | `RemoteFileTransfer.OpenAsync` | FTP、SCP、Mock |

例えば、ファイル転送はFTPのまま、コマンド実行だけをSSHに切り替えられます。Telnet・FTP・Mockは本体の `Common.Net.dll` で利用できます。SSH・SCPを使う場合は、`Plugins` フォルダーに `Common.Net.SshNet.dll` とSSH.NETの依存DLLを追加します。

## 実機がないときはモックで試す

シェルの設定ファイル `remote.xml` で、コマンドと応答の組を定義します。

```xml
<Remote Protocol="Mock">
  <Reply Command="pwd">
    <Line>/home/demo</Line>
  </Reply>
</Remote>
```

次のコードをC#の非同期メソッド内で実行すると、機器に接続せずに `/home/demo` と表示されます。ここでは `using Common.Net.Providers;` を指定しています。

```csharp
var settings = RemoteSettings.Load("remote.xml");
using (var shell = await RemoteShell.OpenAsync(settings, null))
{
    var result = await shell.ExecuteAsync("pwd");
    foreach (var line in result.Output)
        System.Console.WriteLine(line);
}
```

実機に接続するときは接続先を設定し、`OpenAsync` の第2引数にパスワードを渡します。`ExecuteAsync` 以降の処理はそのまま使えます。

Telnetでコマンドの出力を受け取る仕組みは、[固定プロンプトを使ったTelnetクライアントの記事]({{ '/articles/telnet-client/' | relative_url }})で紹介しています。
