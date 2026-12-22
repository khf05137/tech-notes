---
layout: post
title: "ndsノード間通信"
description: "NDSv3のPV・PV名・SDN Topicの関係を電圧、電流、電力の例で解説します。ノード間の購読、C++ API一覧、DAN・SDNプラグインの設定と移行手順まで。"
date: 2026-12-22 00:00:00 +0900
categories: [NDS]
tags: [NDSv3, NDS3, ITER, CODAC, "C++", EPICS, PV, Topic, PubSub, Subscription, Replication, NDS-DAN, NDS-SDN, XML]
---

NDSv3で収集・演算・出力を同じプロセスにまとめるとき、どの名前を指定すると、どの値がどこへ届くのでしょうか。電圧と電流を測り、電力を計算して別のPCへ配信する例で追っていきます。

[PVとTopicの基本](#pv-and-topic) ／ [コールバックと処理時間](#pv-callback) ／ [用途別C++ API一覧](#nds-api) ／ [DAN・SDNプラグイン](#nds-plugins)

APIをすぐ探すには、Cosylabの[クラス一覧][classes]・[メンバー関数索引][members]・[データ入出力][io]・[収集スレッドの実装例][scope]が便利です。

> 本記事はCosylabの公開版NDS3 APIリファレンス（2019年生成）と[ITERの計測システムに関する論文][paper]に基づく設計例です。コードは要点を抜き出したC++の例で、ITERの個別配布版でのビルドや実機動作は未確認です。

## PV・PV名・Topicの関係
{: #pv-and-topic }

電圧を測ると、画面に `12.3 V` と表示されました。このとき、設定ファイルに書くのは `12.3` でしょうか。それとも `Voltage` でしょうか。

設定で決めるのは、**どの測定項目を、どの配信データの、どの欄に入れるか**です。電圧が12.3 Vから12.4 Vに変わっても、接続設定はそのままです。変わるのは運転中に受け渡す値とその時刻です。

| 用語 | この例での名前・値 | 何を表すか |
|---|---|---|
| Node | `Acquisition` | 計測を担当する機能のまとまり |
| PV（Process Variable） | 電圧を表す `Voltage` | ノードが読み書きや更新通知のために公開するデータ項目 |
| PV名 | `System-Acquisition-Voltage` | どのノードのどのPVかを指定する内部名の例 |
| 値 | `12.3` | 今回の計測で得られた数値。単位はV |
| Topic | `MeasurementData` | SDNで一緒に配信するデータのまとまりとその定義 |
| Field | `VoltageV` | Topicの中で電圧を格納する欄 |
| Subscription | 演算側が電圧の更新を購読 | どのデータの更新を受け取るかを登録する仕組み |

### C#のプロパティからPVを考える

C#で収集処理を書くと、次のように測定値をプロパティに持たせることがあります。

```csharp
class AcquisitionNode
{
    public double Voltage { get; set; }
    public double Current { get; set; }
}
```

`acquisition.Voltage` は取得したい項目を指定する式で、そこから読み出した `12.3` が値です。ほかの処理が値の変化を知るには、定期的に読みに行くか、更新を通知する仕組みを追加します。

NDSのPVは、このプロパティに名前を付け、型や単位、説明、タイムスタンプ、更新通知を扱えるようにしたものと考えると理解しやすくなります。WPFで、バインディング元のプロパティを指定しておくと更新通知に応じて表示先に値が渡る感覚に近いでしょう。

[PVの入出力リファレンス][io]では、値を内部に保持する `PVVariable` と、読み書きを利用者の関数に委ねる `PVDelegate` が区別されています。したがって、PVがあっても常にどこかに最新値が保存されているとは限りません。

### 同じVoltageでも、どのノードの電圧かを区別する

例えば、電源と負荷の両方に `Voltage` があるとします。ファイル名が同じでもフォルダーが違えば区別できるのと同じように、PVも親ノードを含めて指定できます。

| 所属 | 短い名前 | 階層を含む内部名の例 |
|---|---|---|
| 電源側 | `Voltage` | `System-Supply-Voltage` |
| 負荷側 | `Voltage` | `System-Load-Voltage` |

C++のメンバー変数名、NDSに登録する名前、外部クライアントが使う名前はそれぞれ別に確認します。

```cpp
auto m_voltage = acquisition.addChild(
    nds::PVVariableIn<double>("Voltage"));

auto name = m_voltage.getComponentName();     // Voltage
auto full = m_voltage.getFullName();          // System-Acquisition-Voltage の例
auto external = m_voltage.getFullExternalName();
```

ここで `m_voltage` はC++コード上の変数名です。これを `voltagePV` に書き換えても、登録名の `"Voltage"` は変わりません。一方、親ノードを変更すると内部名も変わり得ます。プロセス統合でノードの階層を変えたら、以前のXMLから参照しているPV名も見直します。詳細は[Baseの名前取得API][base]を参照してください。

### Subscriptionで名前を使うのはいつか

電圧と電流を測り、演算ノードで直流電力を求めます。収集側の電圧PVを `voltage`、演算側で受け取るPVを `inputVoltage` とします。

```cpp
// 接続時。受け手が発行元のPV名を指定する
inputVoltage.subscribeTo(voltage.getFullName());
inputCurrent.subscribeTo(current.getFullName());

// 運転時。収集側が計測時刻と値を発行する
voltage.setValue(ts, 12.3);
current.setValue(ts, 1.5);
```

1. 演算側が `subscribeTo()` で「このPVの更新を受け取る」と登録します。
2. 収集側が `setValue()` で電圧を更新すると、NDSが購読先の `write()` を呼び出します。収集側で送信先を列挙する必要はありません。
3. 受信側が `PVDelegateOut` ならコールバックで処理し、`PVVariableOut` なら保持した値を後から読み出せます。
4. 同じ計測回の電圧と電流がそろったら、演算側は 12.3 V × 1.5 A = **18.45 W** を求め、`power.setValue(ts, 18.45)` で発行します。

[subscribeTo()][out] に渡すのは発行元のPV名です。演算のたびにその名前を検索して値を取りに行くコードを書く必要はありません。

> **2回の更新を1組として扱うには**　電圧だけが先に更新された瞬間、電流は前回の値かもしれません。時刻や計測番号を照合してから演算するか、収集時点で両方を一つの配列にまとめて発行します。後の例で使う `RawData` は、このように1回分をまとめて渡す方法です。

### SDNのTopicは何をまとめるのか

電圧、電流、電力を別のPCへ一緒に送りたいとします。UDP通信のプログラムで送信データの項目をC++の構造体にまとめると、次のような形です。

```cpp
struct MeasurementData
{
    double voltageV;
    double currentA;
    double powerW;
};
```

この例で、構造体全体に相当する配信単位がTopic、各メンバーに相当するものがFieldです。Topicの定義は繰り返し使い、発行するたびにその回の値を載せます。上の構造体は項目の関係を説明する例で、実際のSDNの通信形式やバイト配置は利用するTopic定義に従います。

MQTTの経験があれば、「名前を指定して、必要な配信を購読する」という考え方は共通です。SDNの設定を読むときは、Topic名に加えて、どのような型のフィールドが並ぶかにも注目します。

### XMLでPVとTopicを結び付ける

`MeasurementData` という一つのTopicに、2つのノードから3つのPVを集めます。次の表の左側がNDSの名前、右側がSDNの定義と、ある計測回の値です。

| NDSの発行元PV | SDNのField | 型の例 | 今回の値 |
|---|---|---|---:|
| `System-Acquisition-Voltage` | `VoltageV` | double | 12.3 |
| `System-Acquisition-Current` | `CurrentA` | double | 1.5 |
| `System-Calculation-Power` | `PowerW` | double | 18.45 |

PV名、Topic名、Field名を同じ文字列にそろえる必要はありません。XMLで、例えば「演算ノードのPowerを、MeasurementDataのPowerWに入れる」という対応を指定します。[NDSプラグインの論文・図3][plugins-paper]では、各フィールドにNDS PVを購読で接続し、更新時または設定周期でTopicを発行する仕組みが説明されています。

ここで重要なのは、**PVが3回更新されることと、Topicが何回配信されるかは別の問題**だという点です。電圧が届いた直後に配信すると、電力はまだ前回の値かもしれません。演算完了を配信の契機にする場合でも、同じ計測回の電圧・電流が配信側に反映済みかを確認します。

### 同じSubscribeでも、何を購読するのか

<figure style="max-width:500px;margin:1.5em auto">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 375" role="img" aria-label="収集ノードの電圧と電流を演算ノードとNDS-SDNが購読し、演算結果もNDS-SDNへ渡る。NDS-SDNは3項目をまとめたTopicを受信PCへ配信する。" style="width:100%;height:auto;display:block">
<defs><marker id="nds-flow-tip" markerWidth="7" markerHeight="7" refX="6" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#296380"/></marker></defs>
<rect x="2" y="2" width="416" height="258" rx="13" fill="#eff5fa"/>
<g font-family="sans-serif" text-anchor="middle" font-size="15" fill="#163b54">
<text x="210" y="26" font-weight="bold">同一プロセス内で PV を購読</text>
<rect x="14" y="43" width="165" height="67" rx="8" fill="white" stroke="#81a6be"/>
<rect x="241" y="43" width="165" height="67" rx="8" fill="white" stroke="#81a6be"/>
<text x="96" y="68" font-weight="bold">収集ノード</text><text x="96" y="92">12.3 V ／ 1.5 A</text>
<text x="323" y="68" font-weight="bold">演算ノード</text><text x="323" y="92">18.45 W</text>
<path d="M179 77H240" stroke="#296380" stroke-width="2" marker-end="url(#nds-flow-tip)"/>
<path d="M96 110V162" stroke="#296380" stroke-width="2" marker-end="url(#nds-flow-tip)"/>
<path d="M323 110V162" stroke="#296380" stroke-width="2" marker-end="url(#nds-flow-tip)"/>
<text x="145" y="141">電圧・電流</text><text x="351" y="141">電力</text>
<rect x="21" y="163" width="378" height="81" rx="9" fill="#134b61"/>
<g fill="white"><text x="210" y="187" font-weight="bold">NDS-SDN プラグイン</text>
<text x="210" y="210">Topic　MeasurementData</text>
<text x="210" y="232">VoltageV：12.3　CurrentA：1.5　PowerW：18.45</text></g>
<path d="M210 244V321" stroke="#296380" stroke-width="2" marker-end="url(#nds-flow-tip)"/>
<text x="150" y="291">SDN で配信</text>
<rect x="56" y="322" width="308" height="48" rx="8" fill="#e0f4ec"/>
<text x="210" y="352" font-weight="bold">受信側の PC が Topic を購読</text>
</g>
</svg>
</figure>

| 比較する点 | NDS内の購読 | SDN上の購読 |
|---|---|---|
| 購読対象 | 個々のPV | Topic |
| この例の発行者 | 収集ノード、演算ノード | NDS-SDNプラグイン |
| この例の購読者 | 演算ノード、NDS-SDNプラグイン | 別PCの受信アプリケーション |
| 何が届くか | 電圧や電力などのPV更新。配列も可 | 電圧・電流・電力をまとめた配信データ |
| 接続の範囲 | 同一NDSプロセス内 | SDNネットワーク上 |

**NDS-SDNは、NDS側から見るとSubscriber（購読者）、SDN側から見るとPublisher（発行者）です。** この境目を意識すると、資料で「Subscribe」とだけ書かれていても、引数や設定項目がPV名なのかTopic名なのかで読み分けられます。

同じ演算結果を保存したいときは、NDS-DANも電力のPVを購読し、保存用のStreamerに渡します。DANに保存するために、いったんSDNのTopicを受信し直す必要はありません。

### C#風の擬似コードで全体を振り返る

次の例は接続設定と運転時の役割を示す架空のAPIです。実際のNDS-SDNでは、下の `Map` に相当する対応をXMLに記述します。

```csharp
// 接続時。演算側は2つの測定値を購読する
Subscribe("System-Acquisition-Voltage", OnVoltage);
Subscribe("System-Acquisition-Current", OnCurrent);

// SDN側。3つのPVを1つのTopicに集める
var topic = new Topic("MeasurementData");
topic.Map("VoltageV", "System-Acquisition-Voltage");
topic.Map("CurrentA", "System-Acquisition-Current");
topic.Map("PowerW",   "System-Calculation-Power");

// 運転時。収集側が今回の値を発行する
PublishPV("System-Acquisition-Voltage", ts, 12.3);
PublishPV("System-Acquisition-Current", ts, 1.5);

// 演算側。両方の値がそろった時点で呼ばれる想定
void OnPairReady(DateTime time, double volts, double amps)
{
    PublishPV("System-Calculation-Power", time, volts * amps);
}

// SDN側。設定した送信条件が成立したときに実行する
void OnPublishTrigger() => topic.Publish();
```

ここからは収集データを配列の `RawData`、演算結果を `Result` と呼びます。まず装置に直接出力する4ノードの例を示し、後半の[プラグインの節](#nds-plugins)で出力先をDANとSDNに置き換えます。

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
| 発行元が更新されたとき | 受信先の `write()` が呼ばれる | 複製先の入力PVに転送する。[発行方法による違い](#pv-callback)に注意 |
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

## PVDelegateOutのコールバックと処理時間
{: #pv-callback }

**収集スレッドで `rawData.setValue(ts, frame)` を呼ぶと、購読先の演算コールバックもその収集スレッドで動きます。** Cosylab公開版の [`b64d8a85`](https://github.com/Cosylab/nds3/tree/b64d8a85b4316e2412f420330c50273e61b6088a) で、発行から受信までのC++実装を追った結果です。ITER配布版の実装やDAN・SDNプラグイン内部のスレッド構成は別途確認が必要です。

### ポーリングが必要なのはどこか

購読を設定すれば、どちらの受信クラスにもNDSが値を届けます。違いは、受け取った値をアプリケーションがいつ使うかです。

| 動作 | PVVariableOut | PVDelegateOut |
|---|---|---|
| 発行元が更新したとき | 最新値と時刻を内部に保存 | 登録した関数をその場で呼び出す |
| アプリケーションが値を使うとき | 自分の周期や別のイベントで `getValue()` を呼ぶ | コールバックの引数を使う |
| 2回の読み取りの間に3回更新された場合 | 次の読み取りで得られるのは最新の1件 | 通常は更新ごとに計3回呼ばれる |
| 適した用途 | 画面更新や周期処理で最新値を参照 | フレームごとに演算する、またはキューに渡す |

例えば、1 msごとの測定値を100 msごとに画面に表示するだけなら、表示タイマーで最新値を読めば十分です。全フレームを積算する処理なら、更新ごとにコールバックで受け取る方が自然です。

### setValue()から演算処理まで

| 順序 | 呼び出しと実装ソース | 発行スレッドで進む処理 |
|---|---|---|
| 1 | [PVVariableIn::setValue()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableIn.cpp#L45-L59) | 時刻と値を内部実装へ渡す |
| 2 | [PVVariableInImpl::setValue()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableInImpl.cpp#L47-L66) | 値と時刻を保存し、保存用のロックを解放する |
| 3 | [購読先の走査](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableInImpl.cpp#L59-L66) | 購読先一覧をロックし、各受信先の `write()` を順に呼ぶ |
| 4 | [PVDelegateOutImpl::write()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvDelegateOutImpl.cpp#L62-L65) | 登録済みの `m_writer(timestamp, value)` を呼ぶ |
| 5 | アプリケーションの `onFrame()` | 演算して戻る。残りの購読先の処理も終わると、一覧のロックが解放されて発行元に戻る |

この経路でNDSが受信用スレッドを起動したり、非同期キューを経由したりする処理はありません。**コールバックを呼ぶ部分は関数呼び出しに近くても、発行元が待つ時間にはコールバックの中身まで含まれます。**

例えば `onFrame()` が演算結果を `result.setValue()` で発行すると、その購読先の処理も呼び出しに含まれます。DANとSDNの両方が同じResultを購読していれば、NDSは両者の `write()` を順番に呼びます。どちらを先に呼ぶかに依存しない設計にします。各プラグインが送信処理を別スレッドに渡す場合、ここで待つのは受け渡しまでです。保存やネットワーク送信の完了時点は各プラグインの実装で決まります。

> **再入に注意**　購読先一覧のロックはコールバック中も保持されます。例えばAの更新でBを呼び、Bから同じAへ同期的に再発行すると、同じスレッドが再び同じmutexを取得しようとしてデッドロックするおそれがあります。長時間のI/O待ちや、循環する購読経路も避けます。

### AD変換データのコピーはどこで発生するか

`double` が8バイトの環境で `std::vector<double>` に10,000要素を格納すると、要素だけで80,000バイトになります。1回の呼び出しで何回この配列をコピーするかを、送信と受信に分けて確認します。

| 箇所 | 公開版での配列の扱い |
|---|---|
| 発行側の [PVVariableIn::setValue()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableInImpl.cpp#L47-L66) | 内部保存用に `m_value = value` でコピー |
| 受信側の [PVDelegateOut::write()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvDelegateOutImpl.cpp#L62-L65) | `const T&` で登録関数へ渡す。この引き渡し自体で要素のコピーは発生しない |
| 受信側の [PVVariableOut::write()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableOutImpl.cpp#L46-L52) | 受信値用のmutexを取得し、内部保存用にコピー |
| [PVVariableOut::getValue()](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableOutImpl.cpp#L70-L87) | 保存値を戻り値または呼び出し元の変数へコピー |

受信関数も `const std::vector<double>&` で受け取り、その場で演算を終えれば、受信側の追加コピーを抑えられます。**参照渡しで済む範囲はコールバック中です。** 収集ループが同じ配列を再利用する場合、要素へのポインターだけをキューに残すと次の読み取りで内容が変わります。非同期化する場合はキュー側にコピーするか、処理が終わるまで再利用しないバッファを用意します。

### 1 ms周期に収まるかを測る

仮に読み取りが100 µs、演算が300 µs、DANとSDNの受信処理がそれぞれ200 µsと100 µsなら、合計は700 µsです。1 ms周期の残りは300 µsで、ここに配列コピー、購読先の走査、ロック待ち、OSによる実行の遅れなどが加わります。各数値は同じ時間を重複して含めない説明用の仮定で、NDSの実測値ではありません。

```cpp
// #include <chrono>
using Clock = std::chrono::steady_clock;

const auto begin = Clock::now();
rawData.setValue(ts, frame);
const auto end = Clock::now();

const double elapsedUs =
    std::chrono::duration<double, std::micro>(end - begin).count();
```

この `elapsedUs` は同期的に呼ばれた演算と下流の処理を含みます。別に測った演算時間を再度足すと二重計上になります。呼び出し部分だけの負荷を見積もるには、同じ配列長と発行周期で次を比較します。

1. 購読先なしで、発行側の保存などにかかる時間を測る。
2. 空の `PVDelegateOut` コールバックを1件接続し、購読先の走査と関数呼び出しによる増分を見る。
3. 実際の演算と下流の購読先を順に追加し、どこで処理時間が増えるかを調べる。

測定値は事前確保した領域に記録し、ループ外で集計します。平均だけでなく、最大値、99パーセンタイル、収集の開始間隔、周期超過回数も確認します。処理時間のばらつきで収集周期を守れない場合は、コールバックでは容量を決めたキューへの受け渡しまでにとどめ、演算を別スレッドに移します。キューが満杯になった場合の扱いも決めておきます。

### setValue()とpush()で複製の扱いが異なる点

[公開APIのreplicateFrom()][in] は `push()` と `setValue()` の両方に言及しています。一方、上記コミットの [setValue()の実装](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvVariableInImpl.cpp#L47-L77) は購読先の出力PVだけを走査し、[push()の実装](https://github.com/Cosylab/nds3/blob/b64d8a85b4316e2412f420330c50273e61b6088a/src/pvBaseInImpl.cpp#L94-L122) は購読先に加えて複製先の入力PVにも転送します。管理ノードに値を複製する場合は、利用版で発行方法ごとに複製先の更新をテストしてください。`push()` には制御システムへの通知処理もあるので、両方を続けて呼ぶと購読先に二重通知するおそれがあります。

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

最後の行は複製先の登録例です。後述の `setValue()` で複製されるかは[利用版の実装を確認](#pv-callback)してください。登録時は、あらかじめ管理ノードに同じ型の入力PV `systemResult` を追加します。ルートで `root.initialize(this, factory)` を呼ぶと子ノードも登録されます。上の断片は接続関係を示したものです。購読登録と `initialize()` の前後関係は利用版の名前解決のタイミングを確認し、接続が完了してから収集を開始します。

## 用途別のC++ API一覧
{: #nds-api }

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

[公開版のコールバック処理](#pv-callback)は発行スレッドで同期実行されます。プロセス統合前と同じ周期を維持できるか、利用版でも次の項目を確認します。

| 確認項目 | 確認方法 |
|---|---|
| 実行スレッド | 発行直前と各コールバックで `std::this_thread::get_id()` を記録 |
| 収集周期への影響 | 発行前後の所要時間と読み取り間隔を測り、統合前と比較 |
| 欠落・順序 | 試験データに連番を付け、収集・演算・出力の各段で照合 |
| 非同期処理の必要性 | 時間のかかる処理は専用スレッドへ移し、キュー容量と満杯時の方針を決定 |
| 配列の寿命 | コールバック終了後も使う配列はコピーするか、所有権を管理したバッファに保存 |
| 停止・再開 | 読み取り待ち中にも停止できるか、再開時に古い制御値が残らないか確認 |

## NDS-DANとNDS-SDNプラグイン
{: #nds-plugins }

**演算結果の出力先がDANとSDNだけなら、両プラグインに送信を任せ、専用のOutputNodeを省けます。** ここでは、上の4ノード構成から装置への直接出力を外し、演算結果を保存用とリアルタイム配信用の2系統へ渡す構成を考えます。

プラグイン自体が、特定の機能を実装したNDSデバイスドライバーです。開発者は利用するドライバーをシステムに組み込み、どのPVをどこへ送るかをXMLで指定します。運転中はプラグインが下位APIを呼び出すので、演算側は結果をPVに発行するだけで済みます。

### プロセス統合で何が変わるか

| 処理 | 統合前の例 | 統合後の例 |
|---|---|---|
| 計測 | 第1プロセスがAD変換データを取得 | AcquisitionNodeが収集スレッドで取得し、RawDataを発行 |
| 受け渡し | 第1プロセスから第2プロセスへ送信 | CalculationNodeのInputDataがRawDataを購読 |
| 演算 | 第2プロセスが受信データを処理 | CalculationNodeが演算し、Resultを発行 |
| アーカイブ | 第2プロセスがDAN APIを呼ぶ | NDS-DANがResultを受け取り、DAN APIを使って保存系に送信 |
| リアルタイム配信 | 第2プロセスがSDN APIを呼ぶ | NDS-SDNがResultをTopicに格納し、SDN-core APIを使って配信 |
| 全体管理 | プロセスごとの起動・停止 | SystemNodeが各処理の準備状態と開始・停止の順序を管理 |

この例では、管理・収集・演算の3つをアプリケーション側で用意し、送信には2つの既存プラグインを使います。**同じResultを両方のプラグインで購読できるので、送信先が2つあるという理由だけでReplicationを追加する必要はありません。** 生波形も保存したい場合は、収集側のRawDataをDANの保存対象に追加する構成も考えられます。

旧OutputNodeに単位変換、データの整形、出力可否の判定などが含まれていた場合は、その処理をどこで引き継ぐか決めます。独自の装置I/Oが残るなら、前半のOutputNodeとプラグインを併用できます。

### 2つのプラグインとXMLの役割

[IAEA技術会議の発表資料の8ページ][plugins-slide]と[技術論文の図3・NDS Plugins節][plugins-paper]に、接続の仕組みがまとまっています。

| 項目 | NDS-DAN | NDS-SDN |
|---|---|---|
| ネットワーク | Data Archiving Network | Synchronous Databus Network |
| 主な用途 | 計測値や演算結果のアーカイブ | 他システムへの低遅延データ配信 |
| 入力 | 保存するスカラーや配列のNDS PV | Topicの各フィールドに対応するNDS PV |
| XMLで関連付ける先 | DAN Streamer | SDN Topicのフィールド |
| 下位API | DAN API | SDN-core API |
| 送信動作 | 設定したデータを保存系に送信 | 特定のPVの更新時、または指定した周期で発行 |

**NDS-DAN** では、保存するデータの供給元となるPVとDAN Streamerとの対応を設定します。例えば、RawDataは波形として、Resultは演算結果として保存する場合、それぞれの型、要素数、計測時刻を旧システムと照合します。書き込みの単位、バッファの扱い、停止時に未送信データを送り切る方法は配布版で確認します。

**NDS-SDN** では、発表資料に2種類のXMLが登場します。一方でTopicの識別情報とデータ構造を定義し、もう一方で各フィールドとNDS PVを関連付けます。Topicにはスカラー、配列、それらを組み合わせた構造体を含められます。既存の受信側をそのまま使う場合、元のTopic定義を流用できるか最初に確認します。

例えば、演算周期が1 msでSDNの送信周期が10 msなら、1回の配信の間に約10回の演算結果が発生します。全結果を保存する要件と最新値を周期配信する要件は別々に確認します。複数のPVを一つのTopicに束ねる場合は、どのPVの更新を送信の契機にするか、異なる計測周期の値が混ざらないかも確認します。

### XMLを置くだけで動くのか

**XMLは接続や送信条件を指定する設定です。** 任意のディレクトリに置くだけでプラグインが自動検出され、起動するという仕様は公開資料では確認できません。次のように導入・起動時の作業と運転中の動作を分けて考えます。

| 段階 | 確認すること |
|---|---|
| 導入 | 使用中のCODAC配布版に対象プラグインと依存ライブラリが入っているか |
| ロード・生成 | 既存の起動スクリプトや管理コードのどこでドライバーをロードし、インスタンスを作るか |
| 設定 | XMLのパスをどこで指定するか。発行元PVの内部名、型、配列長が一致しているか |
| 初期化・開始 | PVの名前解決と購読が成立し、StreamerとPublisherが準備できたことをどう判定するか |
| 運転 | 演算側がPVを更新し、各プラグインが設定に従って送信する |
| 通常停止 | 収集を停止し、残った演算や送信の完了を確認してからリソースを解放する |

EPICS IOCを使う構成では、[技術論文の3ページ][driver-paper]に、起動スクリプト `st.cmd` でドライバーをインスタンス化し、データベースを読み込む例があります。既存の起動設定がこの役割を持つなら、管理ノードで同じインスタンスを二重に生成しないようにします。プラグイン固有のロードコマンド、XML指定引数、StateMachineとの連携方法は利用版の例に合わせます。

### 演算側のC++と設定の対応例

```cpp
void CalculationNode::onFrame(
    const timespec& ts, const std::vector<double>& frame)
{
    const double value = calculate(frame);
    m_result.setValue(ts, value);
}
```

ここでの `m_result` は、前半の例でResultとして登録した `nds::PVVariableIn<double>` です。発行元の時刻を引き継ぎ、DAN用とSDN用に同じ値を2回発行する必要はありません。

下表はXMLを作成する前の対応表です。名称は説明用で、実際のXML要素名や設定ファイルの書式は配布版のサンプルで確認します。

| 供給元PVの例 | 送り先の例 | 設定の意図 |
|---|---|---|
| `System-Calculation-Result` | DANの演算結果用Streamer | 演算結果を保存する |
| `System-Calculation-Result` | SDNのTopic内のValueフィールド | 同じ演算結果を他システムへ配信する |
| `System-Acquisition-RawData` | DANの波形用Streamer | 必要な場合のみ生波形も保存する |

XMLに指定する名前は、実際に登録されたPV名と照合します。プラグインがXMLに基づいて購読を設定する構成では、同じ接続をアプリケーション側の `subscribeTo()` で重複登録しないようにします。

### 旧システムからの移行チェック

- **既存コード**　DANとSDNの初期化・送信・終了処理を探し、送信直前の変換、時刻付与、エラー処理も洗い出します。Makefileのリンク対象と起動設定も確認します。
- **データの互換性**　同じ試験データを与え、DANの保存件数・時刻・波形と、SDN受信側でのTopic名・フィールド順・型・値・周期を旧実装と比較します。
- **処理時間**　発行前後の時間と収集周期を計測します。片方の送信が遅れたときに、もう片方や収集スレッドが待たされるかを確認します。
- **停止と異常**　送信先の片方だけが利用できない場合の扱い、未送信データの処置、再開時の重複や欠落をテスト環境で確認します。PV更新の成功だけでは、アーカイブへの保存や相手の受信完了は判断できません。

### APIリファレンスと設定例の探し方

| 探したい内容 | 資料・検索箇所 |
|---|---|
| XMLの役割と配信条件 | [IAEA発表資料 8ページ][plugins-slide] の `NDS-SDN`、`NDS-DAN` |
| 管理ノードとプラグインの関係 | [同資料 9ページ][system-slide] の `NDS-system`、[論文 4ページ][plugins-paper] の図3 |
| 初期の公開版とITER版の違い | [同資料 11ページ][git-slide] と[論文 5ページ][git-paper] の `PROJECT CONTRIBUTORS`、参考文献 [20] |
| プラグインの実装や設定例 | 論文が案内する[ITER GitのCCSプロジェクト](https://git.iter.org/projects/CCS)（アカウントが必要）。[CODAC公式ページ](https://www.iter.org/machine/supporting-systems/codac/codac-core-system)に登録案内があります。 |

Cosylabの公開APIはNDS CoreのPVや購読の調査に使えます。今回確認した公開資料では、NDS-DAN・NDS-SDN固有のC++ API一覧、XMLスキーマ、実際に起動できる設定一式までは見つかりませんでした。論文にはドライバーパッケージにDoxygen文書やテスト、IOC例を含めたとの記載があります。手元の配布版にも含まれるか確認してみます。

RPMベースのLinux環境では、次のコマンドでインストール済みパッケージと収録ファイルを調べられます。2つ目のコマンドはパッケージ名を置き換えて実行します。

```bash
rpm -qa | grep -Ei 'nds|dan|sdn'
rpm -ql '対象のパッケージ名' | grep -Ei 'index\.html|doxygen|example|st\.cmd|\.xml|\.xsd|\.pdf'
```

パッケージ名から見つからない場合は、インストール先の候補を絞って検索します。

```bash
find /opt /usr/share/doc -iname '*nds*' 2>/dev/null
```

既存のIOC例があれば、まず `st.cmd` でロード対象と設定ファイルの指定箇所をたどり、次にXMLと、同梱されていればスキーマ（`.xsd`）を確認すると、利用版で必要な設定を追えます。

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

[plugins-slide]: https://conferences.iaea.org/event/244/contributions/19751/attachments/10600/15384/Implementation%20of%20the%20Nominal%20Device%20Support%20in%20ITER.pdf#page=8
[system-slide]: https://conferences.iaea.org/event/244/contributions/19751/attachments/10600/15384/Implementation%20of%20the%20Nominal%20Device%20Support%20in%20ITER.pdf#page=9
[git-slide]: https://conferences.iaea.org/event/244/contributions/19751/attachments/10600/15384/Implementation%20of%20the%20Nominal%20Device%20Support%20in%20ITER.pdf#page=11
[plugins-paper]: https://inspirehep.net/files/cfc0db38f54556f082ca18e676707172#page=4
[driver-paper]: https://inspirehep.net/files/cfc0db38f54556f082ca18e676707172#page=3
[git-paper]: https://inspirehep.net/files/cfc0db38f54556f082ca18e676707172#page=5
