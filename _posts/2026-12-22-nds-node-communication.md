---
layout: post
title: "ndsノード間通信"
description: "NDSv3でAD変換データを収集・演算・制御出力する4ノード構成。SubscriptionとReplicationの使い分け、C++ API一覧、スレッドの開始・停止をまとめます。"
date: 2026-12-22 00:00:00 +0900
categories: [NDS]
tags: [NDSv3, NDS3, ITER, CODAC, "C++", EPICS, PV, Subscription, Replication]
---

別々のプロセスで動かしていた収集・演算・出力を、同じNDSプロセスにまとめる例です。**収集から演算、演算から出力への受け渡しには `subscribeTo()` を使います。** 管理ノードでも下位ノードと同じ計測値を公開したいときは `replicateFrom()` を使います。どちらもNDS Coreの機能で、受け渡しにEPICSやソケット通信を介する必要はありません。

APIをすぐ探すには、Cosylabの[クラス一覧][classes]・[メンバー関数索引][members]・[データ入出力][io]・[収集スレッドの実装例][scope]が便利です。

> 本記事はCosylabの公開版NDS3 APIリファレンス（2019年生成）と[ITERの計測システムに関する論文][paper]に基づく設計例です。コードは要点を抜き出したC++の例で、ITERの個別配布版でのビルドや実機動作は未確認です。

## 4つのノードとデータの流れ

| ノード | 役割 | 使用するPVの例 |
|---|---|---|
| SystemNode（管理） | 子ノードの生成・接続、起動停止の順序、異常監視 | 必要に応じて計測値や状態を再公開 |
| AcquisitionNode（収集） | 専用スレッドでAD変換デバイスからデータを読み取る | RawData を発行 |
| CalculationNode（演算） | 計測データを受け取り、演算結果を発行する | InputData で受信、Result を発行 |
| OutputNode（出力） | 演算結果を受け取り、装置に制御値を書き込む | ControlData で受信 |

管理ノードに接続設定をまとめると、演算ノードは収集元の名前を知らずに済みます。計測データは管理ノードを経由せず、以下の2本の接続を通ります。

| 発行元（PV In） | 購読先（PV Out） | データ型の例 |
|---|---|---|
| Acquisition.RawData | Calculation.InputData | `std::vector<double>` |
| Calculation.Result | Output.ControlData | `double` |

表のドットは所属を表します。実際の接続には、ノードツリーに追加したPVの `getFullName()` で内部名を取得します。外部クライアント向けの `getFullExternalName()` とは区別します。

## SubscriptionとReplicationの使い分け

InとOutは制御システムから見た方向です。デバイスが計測値を発行する側が **PV In**、デバイスが値を書き込まれる側が **PV Out** です。接続を登録するメソッドは、いずれも受信側で呼びます。

| 項目 | Subscription（購読） | Replication（複製） |
|---|---|---|
| 接続方向 | PV In → PV Out | PV In → PV In |
| 受信側のAPI | [subscribeTo()][out] | [replicateFrom()][in] |
| 発行元が更新されたとき | 受信先の `write()` が呼ばれる | 受信先の入力PVにも値が反映される |
| 用途 | 演算、制御、キューへの投入、最新値の取得 | 下位の計測値を上位でも公開 |
| 適用範囲 | 同一NDSプロセス内、単方向 | 同一NDSプロセス内、単方向 |

### 受信側のクラスを選ぶ

| やりたいこと | 受信側のクラスと方法 |
|---|---|
| 受信のたびに処理を実行する | [PVDelegateOut][do] に書き込みコールバックを登録して購読 |
| 自分の処理周期で最新値を取得する | [PVVariableOut][vo] で購読して `getValue()` |
| 受信した全フレームを順に演算する | [PVDelegateOut][do] で受けて自前のキューに格納。満杯時の扱いを決める |
| 管理ノードにも同じ計測値を持たせる | [PVVariableIn][vi] に複製 |

最新値を読むだけならSubscriptionで足ります。次の読み取りまでに複数回更新されると、最新値だけでは途中のデータを復元できません。

## 初期化と接続

### ノードを作る

```cpp
nds::Port root("System");
auto acquisition = root.addChild(nds::Node("Acquisition"));
auto calculation = root.addChild(nds::Node("Calculation"));
auto output = root.addChild(nds::Node("Output"));
```

### 送受信するPVを登録する

ここでは収集した1フレームを配列、演算結果をスカラーと仮定します。`onFrame` と `onControl` はアプリケーション側で用意する関数です。

```cpp
using Frame = std::vector<double>;

auto rawData = acquisition.addChild(
    nds::PVVariableIn<Frame>("RawData"));
auto inputData = calculation.addChild(
    nds::PVDelegateOut<Frame>("InputData", onFrame));

auto result = calculation.addChild(
    nds::PVVariableIn<double>("Result"));
auto controlData = output.addChild(
    nds::PVDelegateOut<double>("ControlData", onControl));

rawData.setMaxElements(1024);
inputData.setMaxElements(1024);
```

配列の最大要素数は送受信双方に設定します。1024は例です。実装では、収集ループやコールバックから使うPVを各ノードのメンバーとして保持します。

### 接続する

```cpp
// 収集 → 演算
inputData.subscribeTo(rawData.getFullName());

// 演算 → 制御出力
controlData.subscribeTo(result.getFullName());

// 任意。管理ノードの入力PVにも演算結果を公開する場合
systemResult.replicateFrom(result.getFullName());
```

最後の行を使う場合は、あらかじめ管理ノードに同じ型の入力PV `systemResult` を追加します。ルートで `root.initialize(this, factory)` を呼ぶと子ノードも登録されます。上の断片は接続関係を示したものです。購読登録と `initialize()` の前後関係は利用版の名前解決のタイミングを確認し、接続が完了してから収集を開始します。

## 用途別のC++ API一覧

クラス名のリンクから公開リファレンスの該当箇所を開けます。

### 生成・登録・名前解決

| クラス・資料 | API | 役割 |
|---|---|---|
| [Port][port] | `nds::Port(name)` | この例のルートを生成 |
| [Node][node] | `nds::Node(name)` | 処理ノードを生成 |
| [Node][node] | `addChild(child)` | ノード、PV、StateMachineを追加 |
| [Node][node] | `initialize(this, factory)` | ルートからツリーを登録 |
| [Base][base] | `getComponentName()`、`getFullName()` | 自身の名前、階層を含む内部名を取得 |
| [Base][base] | `getFullExternalName()`、`getPort()` | 外部名、所属Portを取得 |
| [Factory][factory]・[入門例][start] | `NDS_DEFINE_DRIVER` | ドライバー定義用マクロ。既存ドライバーを流用する場合は登録箇所を確認 |

### データの発行・受信

| クラス | API | 役割 |
|---|---|---|
| [PVBaseOut][out] | `subscribeTo(name)` | 発行元の入力PVを購読 |
| [PVBaseIn][in] | `replicateFrom(name)` | 別の入力PVから複製 |
| [PVBaseIn][in] | `push(ts, value)` | 時刻付きで値を発行 |
| [PVVariableIn][vi] | `setValue(value)`、`setValue(ts, value)` | 値を保持して更新を伝達 |
| [PVVariableOut][vo] | `getValue()`、`getValue(&ts, &value)` | 最新値、または時刻と値を取得 |
| [PVDelegateIn][di] | `read(&ts, &value)` | 読み出し要求をユーザー関数で処理 |
| [PVDelegateOut][do] | `write(ts, value)` | 書き込みをユーザー関数で処理。購読時はNDSが呼び出す |
| [PVBase][pv] | `setMaxElements(count)` | 配列や文字列の最大要素数を設定 |
| [PVBaseIn][in] | `setDecimation(count)` | 制御システム向けに発行を間引く。ノード間の流量制御への適用は要確認 |
| [DataAcquisition][daq] | `push(ts, data)` | 収集用PVと状態管理を備えた専用ノードから発行 |

### スレッド・時刻・ログ

| クラス・実装例 | API | 役割 |
|---|---|---|
| [Base][base]・[Thread][thread] | `runInThread(name, function)` | 名前付きスレッドを起動し、戻り値を保持 |
| [収集サンプル][scope] | `join()` | 停止を要求したスレッドの終了を待つ |
| [Base][base] | `getTimestamp()` | 現在時刻を取得 |
| [Base][base] | `setTimestampDelegate()` | 独自の時刻取得関数を登録 |
| [Base][base] | `getLogger(level)` | ログ出力ストリームを取得 |
| [Base][base] | `setLogLevel(level)`、`isLogLevelEnabled(level)` | ログレベルを設定・確認 |

### 状態管理

[nds::StateMachine][sm] を `addChild()` で登録します。各処理ノードにも状態管理が必要かどうかは、個別に起動・停止したいかで決めます。

| API | 用途 |
|---|---|
| `setState(state)` | 状態遷移を要求 |
| `canChange(state)` | 遷移可能か確認 |
| `getLocalState()` | 自ノードの状態を取得 |
| `getGlobalState()` | 自ノードと子孫のうち優先度が最も高い状態を取得 |

コンストラクタの第1引数 `bAsync` は状態遷移処理の同期・非同期を指定します。購読コールバックの実行スレッドを指定する設定ではありません。

| 登録するコールバックの例 | アプリケーション側の処理 |
|---|---|
| `switchOn` | デバイスを開き、バッファを確保 |
| `start` | 受信準備、収集スレッドの開始 |
| `stop` | 停止要求、読み取り待ちの解除、終了待機 |
| `switchOff` | デバイスを閉じ、リソースを解放 |
| `recover` | 異常原因の解消を確認して復旧 |
| `allowStateChange` | 遷移を許可する条件を判定 |

## 収集から出力までの処理例

[Cosylabのオシロスコープ実装例][scope]では、`runInThread()` で収集ループを起動し、収集専用ノードの `push()` でデータを発行します。以下は汎用ノードと `PVVariableIn` を使い、最新値も保持する場合の抜粋です。

```cpp
// メンバー変数
nds::Thread m_thread;
std::atomic<bool> m_stop{false};

void AcquisitionNode::start()
{
    m_stop = false;
    m_thread = m_node.runInThread("Acquisition", [this] {
        std::vector<double> frame(1024);
        while (!m_stop) {
            if (!readDevice(frame)) {
                // 実装時は停止に伴う解除と読み取り異常を区別する
                break;
            }
            if (m_stop) break;
            m_rawData.setValue(m_node.getTimestamp(), frame);
        }
    });
}

void AcquisitionNode::stop()
{
    m_stop = true;
    cancelDeviceRead();  // デバイス固有の待ち解除処理
    m_thread.join();
}
```

`readDevice()` と `cancelDeviceRead()` は説明用の関数です。読み取りが無期限にブロックする場合、停止フラグだけでは `join()` が完了しません。ドライバーのキャンセル機能やタイムアウトを利用します。

演算と出力の書き込みコールバックは、次のように時刻と値を受け取ります。ここでは演算結果にも元データの時刻を引き継ぎます。ハードウェアの計測時刻が得られる場合、読み取り完了時刻とは区別して扱います。

```cpp
void CalculationNode::onFrame(
    const timespec& ts, const std::vector<double>& frame)
{
    m_result.setValue(ts, calculate(frame));
}

void OutputNode::onControl(const timespec& ts, const double& value)
{
    // 出力許可、データの鮮度、値の範囲を装置仕様に従って確認
    writeDeviceIfAllowed(ts, value);
}
```

メンバー関数をPVに登録する場合は、対象インスタンスをラムダ式や `std::bind` で結び付けます。`calculate()` と `writeDeviceIfAllowed()` はアプリケーション側の実装です。

## 起動・停止と統合後の確認

1. **初期化**　ノードとPVを登録し、2本の購読が成立していることを確認します。
2. **開始**　出力、演算、収集の順で準備します。下流の準備完了を待ってから収集を開始します。装置への出力許可は別途判定します。
3. **運転**　デバイス読み取り、RawData発行、演算、Result発行、制御出力の順でデータが渡ります。
4. **通常停止**　収集を止めて終了を待ち、未処理データの扱いを決めて演算・出力を停止します。異常時の出力制御は装置固有の安全仕様に従います。

### プロセスを統合するときの注意点

公開APIには、発行元の更新から購読先の `write()` が呼ばれることが記載されています。どのスレッドで実行されるかは利用版で確認してください。収集スレッド上で演算や装置出力まで同期実行される場合、その処理時間が次の読み取りに影響します。

| 確認項目 | 確認方法 |
|---|---|
| 実行スレッド | 発行直前と各コールバックで `std::this_thread::get_id()` を記録 |
| 収集周期への影響 | 発行前後の所要時間と読み取り間隔を測り、統合前と比較 |
| 欠落・順序 | 試験データに連番を付け、収集・演算・出力の各段で照合 |
| 非同期処理の必要性 | 時間のかかる処理は専用スレッドへ移し、キュー容量と満杯時の方針を決定 |
| 配列の寿命 | コールバック終了後も使う配列はコピーするか、所有権を管理したバッファに保存 |
| 停止・再開 | 読み取り待ち中にも停止できるか、再開時に古い制御値が残らないか確認 |

## NDSのAPIリファレンスが公開されている背景
{: #nds-publication }

NDSは、データ収集機器やタイミング機器のドライバー実装を標準化するため、Cosylabが当初から推進したオープンソースプロジェクトです。[2019年のIAEA技術会議の発表要旨](https://conferences.iaea.org/event/180/contributions/14290/)では、初期のNDSはEPICS向けの開発を簡略化し、NDSv3ではさまざまな制御システムやアプリケーションから使えるように設計を広げたと説明されています。

例えば、機器が異なっても計測値をPVとして受け取れるようにすると、演算側は機器ごとの読み取りAPIを意識せずに済みます。異なるチームが収集側と演算側を開発するときも、[公開APIリファレンス][classes]を参照しながら、接続するPVの型や更新方法を決められます。

### ITERでの成果共有と一般公開の範囲

[ITER協定（PDF）](https://www.iter.org/sites/default/files/media/2023-05/iteragreement.pdf)第10条と情報・知的財産に関する附属書は、プロジェクトで生まれた情報や知的財産を適切な範囲で広く普及させる方針を定めています。科学的成果は、権利保護に必要な合理的な期間を置いたうえで広く公開するのが原則です。一方、参加極の間で利用条件を定めて共有する技術や、機密として保護されるノウハウもあります。詳細は[ITER公式の知的財産に関する解説](https://www.iter.org/industry/intellectual-property)で確認できます。

**参加極間で共有される情報が、すべて一般公開されるわけではありません。** Cosylab版のAPIが公開されていても、個別の配布版に加えた拡張、装置固有の制御ロジック、受注企業の設計書などを公開できるかどうかは、各資料の利用条件や契約に沿って個別に確認します。

## 公開資料

- [Cosylab NDS3 入門][start]、[クラス一覧][classes]、[メンバー関数索引][members]、[サンプル一覧][examples]
- [マルチチャンネルオシロスコープのC++実装][scope] — `Channel::start`、`Channel::acquisitionLoop`、`Channel::stop` を検索すると収集処理を追えます。
- [Nominal Device Support (NDSv3) as a Software Framework for Measurement Systems in Diagnostics（PDF）][paper] — `subscription`、`replication`、`NDS Systems` と図4を参照。
- [ITER CODAC Core System Overview（PDF）](https://www.iter.org/sites/default/files/media/2026-03/codac_core_system_overview_34sdz5_v7_5.pdf) — 7.9節「Nominal Device Support (NDSv3)」。

[paper]: https://inspirehep.net/files/cfc0db38f54556f082ca18e676707172
[classes]: https://cosylab.github.io/nds3/master/html/annotated.html
[members]: https://cosylab.github.io/nds3/master/html/functions.html
[io]: https://cosylab.github.io/nds3/master/html/group__datareadwrite.html
[scope]: https://cosylab.github.io/nds3/master/html/oscilloscope_multi_channel_2oscilloscope_multi_channel_8cpp-example.html
[examples]: https://cosylab.github.io/nds3/master/html/examples.html
[start]: https://cosylab.github.io/nds3/master/html/getting_started.html
[port]: https://cosylab.github.io/nds3/master/html/classnds_1_1_port.html
[node]: https://cosylab.github.io/nds3/master/html/classnds_1_1_node.html
[factory]: https://cosylab.github.io/nds3/master/html/classnds_1_1_factory.html
[sm]: https://cosylab.github.io/nds3/master/html/classnds_1_1_state_machine.html
[base]: https://cosylab.github.io/nds3/master/html/classnds_1_1_base.html
[thread]: https://cosylab.github.io/nds3/master/html/classnds_1_1_thread.html
[daq]: https://cosylab.github.io/nds3/master/html/classnds_1_1_data_acquisition.html
[pv]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_base.html
[in]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_base_in.html
[out]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_base_out.html
[do]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_delegate_out.html
[di]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_delegate_in.html
[vi]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_variable_in.html
[vo]: https://cosylab.github.io/nds3/master/html/classnds_1_1_p_v_variable_out.html
