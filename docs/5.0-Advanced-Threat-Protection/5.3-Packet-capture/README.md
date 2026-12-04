---
layout: default
title: 5.3-Packet-capture
nav_order: 3
parent: 5.0-Advanced-Threat-Protection
---

# 5.3 Perform packet capture and analysis using Wireshark, tcpdump, SPAN, ERSPAN, and RSPAN

ネットワーク トラブルシューティング、セキュリティ セッション追跡、およびマルウェア・異常トラフィック解析において、パケット キャプチャとプロトコル アナライザ（Wireshark / tcpdump）による詳細分析は、CCIE Security ラボ試験および実務で最も重要視される実践スキルの一つです。

---

## 📘 概要

Cisco ネットワーク インフラストラクチャおよびセキュリティ サービス（Catalyst スイッチ、ASA、FTD、FMC）におけるパケット キャプチャ技術は、物理ポート、VLAN、CPU 送受信、およびカプセル化トンネルを流れる生の L2-L7 フレームをリアルタイムで複製・収集・解析するための仕組みです。

### 機能概要

* **SPAN (Switched Port Analyzer / Local SPAN)**: 同一スイッチ内の単一/複数ポート（または VLAN）の送受信トラフィックを、ネットワーク アナライザや IDS/IPS が接続された宛先ポートへ鏡像複製（ミラーリング）する機能。
* **RSPAN (Remote SPAN)**: 専用の RSPAN VLAN（MAC アドレス学習が無効化された Trunk VLAN）を経由し、レイヤ 2 ネットワークで離れた異なるスイッチ間においてトラフィックを遠隔ミラーリングする機能。
* **ERSPAN (Encapsulated Remote SPAN)**: ミラーリング トラフィックを GRE（Generic Routing Encapsulation、IP プロトコル番号 47）ヘッダーでカプセル化し、レイヤ 3 内部/外部 IP ネットワークを超えて遠隔地のキャプチャ サーバーや分析ポテンシャルノードへ伝送する高度なミラーリング機能。
* **Embedded Packet Capture (EPC / ASA Capture / FTD Capture)**: Cisco IOS-XE、ASA、FTD/Lina 内蔵のソフトウェア パケット キャプチャ機能。外部ミラーリング構成なしで、CPU 宛て・通過パケットをメモリ バッファに保持し、PCAP ファイルとしてエクスポート可能。
* **Wireshark & tcpdump Analysis**: 収集された raw パケット（PCAP/PCAPNG）に対し、プロトコル デコード、表示フィルタ（Display Filter）、キャプチャ フィルタ（BPF: Berkeley Packet Filter）、および 暗号化セッションのデコード（IKEv2/TLS）を適用して根本原因を診断する手法。

### 利用目的

1. **障害時およびセキュリティ インシデントの根本原因分析**: 802.1X 認証失敗、RADIUS / TACACS+ レスポンス遅延、TCP 3 Way Handshake 破綻、SSL/TLS ハンドシェイク エラー、IPsec SA 確立拒否などのパケット レベルでの完全特定。
2. **サイバー攻撃およびマルウェア C2 通信の検知**: 不審な DNS クエリ、C2（Command and Control）チャネルの平文/暗号通信、ペネトレーション テスト時の生データ検証。
3. **セキュリティ ポリシーの効力検証**: FMC / ASA の Access Control Policy や dACL (Dynamic ACL) によってブロック・許可されているパケットのヘッダーおよびペイロード検証。

### どのような場面で利用するか

* **CCIE ラボ試験におけるトラブルシューティング**: 認証・認可ポリシーが意図通り動作しない場合や、VPN トンネル内でパケットがドロップする理由をログだけで特定できない場合。
* **リモート拠点の遠隔パケット解析**: 現地にアナライザを設置せず、ERSPAN によりデータセンターの Central Wireshark サーバーへ通信を集約・監視する場合。
* **インライン機器（FTD/ASA）内でのドロップ確認**: ASA の `asp-drop` や FTD の Lina/Snort 内部パケット ドロップ理由をピンポイントで確認する場合。

---

## 🔑 要点

パケット キャプチャおよびミラーリング技術の主要特性を以下表形式で整理します。

| 項目 | Local SPAN | RSPAN | ERSPAN | CLI / Embedded Capture (EPC/ASA/FTD) |
| --- | --- | --- | --- | --- |
| **特徴** | 同一スイッチ内のローカル ミラーリング。 | L2 ドメイン（RSPAN VLAN）を渡る遠隔ミラーリング。 | GRE カプセル化による L3 網越え遠隔ミラーリング。 | 機器内部バッファ（RAM）へのパケットキャプチャ。 |
| **用途** | ローカルパケット解析、IDS/IPS インライン/プロミスキャス入力。 | 同一 L2 ネットワーク内の集約アナライザ接続。 | L3 ルーテッド ネットワーク超しの集中分析ポータル伝送。 | 現場での即座なトラブルシューティング、PCAP 抽出。 |
| **メリット** | 設定が非常にシンプル、帯域制限以外でオーバーヘッドなし。 | 中継スイッチに設定追加するだけで複数スイッチを追跡可能。 | 物理/論理構成の制約を受けず、IP 到達性があればどこへでも送信可能。 | 外部ミラーポートの確保や物理配線変更が不要。 |
| **デメリット** | 物理ポートが同一スイッチ内に限定される。 | RSPAN VLAN の誤構成によるループや全 Trunk へのフロー増加リスク。 | GRE ヘッダー付加による MTU 溢れ（フラグメンテーション）や CPU 負荷。 | リングバッファ超過によるパケットドロップ、メモリ消費。 |
| **対応機種** | Catalyst, Nexus, ASA, FTD | Catalyst, Nexus (L2 スイッチ) | Catalyst 9000 (Type II/III), ASR, CSR1000v | IOS-XE (EPC), ASA (`capture`), FTD (`capture`/`capture-traffic`) |
| **制限事項** | 宛先ポート (Destination Port) は通常の L2/L3 トラフィック転送不可（設定で permit 可）。 | RSPAN VLAN では MAC 学習無効。VLAN トランキング必須。 | GRE カプセル化による 50 ＋ α バイトのオーバーヘッド。 | 大容量トラフィックの長時間キャプチャには不向き。 |
| **設計上の注意点** | Rx/Tx 双方向指定時の帯域オーバーフロー（1Gbps 送受信合計 2Gbps を 1Gbps 宛先ポートへ出力時）。 | RSPAN VLAN は Pruning / VTP で適切に制御すること。 | ERSPAN ID (Flow ID) と IP ヘッダー Tos/TTL の調整。 | キャプチャ フィルタ (ACL) を必ず適用し、バッファ枯渇を防止。 |

---

## 🏗 動作原理

各キャプチャ技術のアーキテクチャおよびパケット複製・転送フローを解説します。

### 1. Local SPAN / RSPAN / ERSPAN の通信フロー比較

```text
[Local SPAN]
+-------------------------------------------------+
| Catalyst Switch                                 |
|  [Source Port Gi1/0/1] ---> (Egress/Ingress)    |
|       |                                         |
|       +--- (Replicated Frame) ---> [Gi1/0/24]   |
|                                       |         |
+---------------------------------------|---------+
                                        v
                                 [Wireshark PC]

[RSPAN]
+---------------------+     RSPAN VLAN 999     +---------------------+
| Switch-A (Source)   |------------------------| Switch-B (Dest)     |
| [Gi1/0/1] -> Mirror | (Trunk Link / No MAC)  | Mirror -> [Gi1/0/24]|
+---------------------+                        +----------|----------+
                                                          v
                                                   [Wireshark PC]

[ERSPAN]
+---------------------+                        +---------------------+
| Switch-A (Source)   |                        | ERSPAN Destination  |
| [Gi1/0/1] -> Mirror |                        | (Router/Linux/PC)   |
|  + GRE Encapsulation|                        |  + GRE Decapsulation|
+----------+----------+                        +----------+----------+
           |                                              ^
           +===[ L3 Routed Network (IP/GRE Header) ]======+
```

### 2. ERSPAN ヘッダー構造 (Type II / RFC2784)

ERSPAN では、元の L2 枠組み（イーサネット フレーム）全体が GRE ヘッダーおよび IP ヘッダーでカプセル化されます。

* **Outer IP Header**: Source IP (ERSPAN Source Device), Destination IP (Capture Server / Dest Switch), Protocol Number = 47 (GRE).
* **GRE Header**: Protocol Type = `0x88BE` (ERSPAN Type II), Sequence Number.
* **ERSPAN Header**: Session ID (ERSPAN ID / Flow ID: 1-1023), Timestamp, VLAN ID, COS, Encap Status.
* **Original Frame**: Original L2 Packet (MAC, IP, TCP/UDP, Payload).

---

## ⚙ 動作シーケンス

パケットがミラーリングおよびキャプチャ処理される内部シーケンスをステップバイステップで説明します。

### 1. スイッチ SPAN / ERSPAN のパケット複製シーケンス

1. **パケット着信/送信**: 送信元ポート（Source Port）または VLAN インターフェースでパケットが受信（Rx）または送信（Tx）されます。
2. **ASIC によるミラーリング（Copy）**: スイッチ ASIC (UADP 等) が正常なスイッチング処理を行うと同時に、パケットのコピーを ASIC 内部の SPAN 制御ブロックへ渡します。
3. **カプセル化（ERSPAN の場合）**:
   * ERSPAN の場合、設定された ERSPAN ID、Source/Destination IP ヘッダーを付与して GRE パケットをビルドします。
   * DSCP / TOS 値の付与や IP フラグメンテーション処理が行われます。
4. **宛先ポートへの出力（Destination Port）**:
   * Local SPAN / RSPAN の場合、物理ポートまたは RSPAN VLAN へそのまま出力されます。
   * ERSPAN の場合、標準の L3 ルーティングテーブルに従って Outer IP 宛先へ転送されます。

### 2. ASA / FTD 内部パケット キャプチャ シーケンス (`capture` コマンド)

1. **イングレス パケット受信**: 物理インターフェースでパケットを受信します。
2. **キャプチャ フィルタ (ACL) マッチング**: 設定された `access-list` に照らし合わせ、該当するパケットであるか判定します。
3. **リングバッファ格納**: マッチしたパケットのヘッダーおよびペイロード（`trace` オプション指定時は内部処理フェーズ情報も含む）を DRAM 内のパケット バッファへ保持します。
4. **CLI / Web (HTTP) エクスポート**: 管理者が CLI から `show capture` を実行するか、HTTPS 経由で `https://<ASA_IP>/admin/capture/<cap_name>/pcap` を開いて PCAP ファイルをダウンロードします。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security ラボ試験では、問題文で「トラブルシューティングのためにパケットキャプチャを設定せよ」と明示されるケースと、自身の回答の妥当性を検証するためにパケットキャプチャをツールとして自発的に活用するケースの双方が存在します。

### Blueprintで重要なポイント

* **フィルタリング設定の正確性**: キャプチャバッファのオーバーフローを防ぐため、特定の IP、ポート（例: UDP 1812/1813、TCP 49、UDP 500/4500）、プロトコル（EAPOL, GRE, ICMP）に絞り込んだ ACL を正確に定義すること。
* **ERSPAN ID (Flow ID) と Destination IP の整合性**: ERSPAN Source と ERSPAN Destination の双方で Session ID が一致していないと、デカプセル化やトラフィックの認識に失敗する。
* **ASA / FTD での `asp-drop` キャプチャ**: パケットがファイアウォール内部でドロップされる理由（例: `acl-drop`, `ipsec-spoof`, `reverse-path-verify`）を特定するための `capture <name> type asp-drop <reason>` の修得。
* **Wireshark Display Filter vs Capture Filter の区別**: Capture Filter（BPF 形式: `host 10.1.1.1 and port 1812`）と Display Filter（Wireshark 独自: `ip.addr == 10.1.1.1 && radius`）の差異を把握すること。

### ラボ試験で設定させられそうな内容

1. Catalyst 9000 スイッチにおける Local SPAN および RSPAN の設定。
2. Catalyst スイッチから L3 ネットワーク経由で Linux / Wireshark 端末へ ERSPAN (Type II) を送信する設定。
3. ASA CLI で特定 IP 間の IKEv2 / ESP トラフィックおよび 802.1X/RADIUS トラフィックをキャプチャし、PCAP エクスポートする設定。
4. FTD CLI (Lina / Snort) にて `capture` コマンドを設定し、インライン処理パケットを抽出する設定。
5. Wireshark 上で EAPOL, RADIUS, TACACS+, IKEv2 パケットの属性 (AVP / TLV) を解読する操作。

### よくある設定ミス

* **SPAN Destination Port での標準通信断断**: SPAN Destination Port に設定したポートは、デフォルトで通常のスイッチング/ルーティング トラフィックを転送しなくなる（`ingress vlan <id>` オプションを付けないと端末からの逆方向通信が遮断される）。
* **ERSPAN 送信元 IP (Origin IP) の未指定**: ERSPAN プロファイルで `ip address <source_ip>`（Origin IP）を指定し忘れると、GRE パケットがカプセル化されず出力されない。
* **ASA Capture での ACL 双方向（Bi-directional）指定忘れ**: キャプチャ ACL で `permit ip host A host B` のみ指定すると、戻りパケット `host B host A` がキャプチャされない（`access-list` で両方向を定義するか `ip any any` に適切なポート指定を行う）。

---

## 🛠 設定方法

各種デバイスでのパケット キャプチャおよびミラーリングの具体的設定例を掲載します。

### 1. Catalyst Switch Local SPAN 設定

```bash
! --- Catalyst Switch Local SPAN 設定 ---

! 1. 既存の monitor session のクリア (トラブル防止)
no monitor session 1

! 2. 送信元 (Source) ポートの指定 (Rx, Tx, または Both)
monitor session 1 source interface GigabitEthernet1/0/1 both
monitor session 1 source interface GigabitEthernet1/0/2 both

! 3. 宛先 (Destination) ポートの指定
! 通常のアナライザ接続用 (パケット受信のみ)
monitor session 1 destination interface GigabitEthernet1/0/24

! 補足: 宛先ポートからスイッチへの入力トラフィックも許可する場合 (Ingress SPAN)
! monitor session 1 destination interface GigabitEthernet1/0/24 ingress vlan 10
```

### 2. Catalyst Switch RSPAN 設定

```bash
! --- Catalyst Switch RSPAN 設定 ---

! 【全スイッチ共通設定】 RSPAN 専用 VLAN の作成 (MAC アドレス学習無効)
vlan 999
 name RSPAN_VLAN
 rspan

! 【送信元スイッチ (Switch-A)】
no monitor session 1
monitor session 1 source interface GigabitEthernet1/0/1 both
monitor session 1 destination rspan-vlan 999

! 【目的地スイッチ (Switch-B)】
no monitor session 1
monitor session 1 source rspan-vlan 999
monitor session 1 destination interface GigabitEthernet1/0/24
```

### 3. Catalyst Switch ERSPAN (Type II) 設定

```bash
! --- Catalyst Switch ERSPAN Source 設定 (IOS-XE) ---

! 1. ERSPAN Source Session の作成
no monitor session 1
monitor session 1 type erspan-source
 source interface GigabitEthernet1/0/1 both
 destination
  erspan-id 100
  ip address 10.2.2.50      ! ERSPAN Destination (Capture Server / Wireshark IP)
  origin ip address 10.1.1.1 ! ERSPAN Source (Switch Management IP)

! --- ERSPAN Destination 設定 (別スイッチで受ける場合) ---
no monitor session 2
monitor session 2 type erspan-destination
 destination interface GigabitEthernet1/0/24
 source
  erspan-id 100
  ip address 10.2.2.50
```

### 4. Cisco ASA パケット キャプチャ設定 CLI

```bash
! --- Cisco ASA CLI パケット キャプチャ設定 ---

! 1. キャプチャ対象に絞り込む ACL の作成
access-list CAP_ACL extended permit ip host 192.168.10.50 host 10.1.1.100
access-list CAP_ACL extended permit ip host 10.1.1.100 host 192.168.10.50

! 2. パケット キャプチャの開始 (バッファサイズ 10MB, トレース有効)
capture MY_CAP access-list CAP_ACL buffer 10485760 packet-length 1522 trace interface inside

! 3. ASP ドロップ パケット キャプチャ (内部ドロップの解析用)
capture ASP_DROP type asp-drop all buffer 5242880

! 4. キャプチャの停止と削除
no capture MY_CAP
no capture ASP_DROP
```

### 5. Cisco FTD CLI パケット キャプチャ設定

```bash
# --- Cisco FTD Lina CLI パケット キャプチャ (FTD 内部 Lina エンジン) ---
# FTD CLI にログイン後 'system support diagnostic-cli' を実行して Lina CLI へ入る

capture FTD_CAP access-list CAP_ACL interface inside buffer 10485760

# --- FTD Native CLI トラフィック キャプチャ (`capture-traffic`) ---
capture-traffic
# インターフェース、ホスト IP、ポート番号をインタラクティブに指定
```

---

## 🔍 検証コマンド

パケット キャプチャおよび SPAN の動作確認コマンドを以下表形式で整理します。

| 目的 | コマンド |
| --- | --- |
| **SPAN 状態確認** | `<code>show monitor session 1</code>` |
| **ERSPAN 詳細確認** | `<code>show monitor session 1 detail</code>` |
| **ASA キャプチャ一覧** | `<code>show capture</code>` |
| **ASA キャプチャ概要表示** | `<code>show capture MY_CAP</code>` |
| **ASA キャプチャ詳細（HEX/ASCII デコード）** | `<code>show capture MY_CAP dump</code>` |
| **ASA キャプチャ内部トレース評価** | `<code>show capture MY_CAP trace</code>` |
| **ASP ドロップ キャプチャ確認** | `<code>show capture ASP_DROP</code>` |
| **IOS-XE EPC バッファ確認** | `<code>show monitor capture CAP_NAME buffer dump</code>` |
| **キャプチャ エクスポート (ASA)** | `<code>copy /pcap capture:MY_CAP tftp://10.1.1.50/cap.pcap</code>` |


## 🚨 トラブルシュート

パケット キャプチャおよび SPAN/ERSPAN 運用時に発生する主要トラブル、原因、確認コマンド、および対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **SPAN 宛先ポートに接続した Wireshark でパケットが一切受信できない** | 送信元ポートでトラフィックが発生していない、または Destination ポートの設定誤り。 | `<code>show monitor session 1</code>`<br>`<code>show interface Gi1/0/24</code>` | `show monitor` で Status が `Active` であるか確認。送信元ポートで Ping 等を打ってトラフィックを生成。 |
| **RSPAN VLAN でトラフィックが宛先スイッチに届かない** | RSPAN VLAN が Trunk リンクで Forward されていない、または `rspan` コマンド指定漏れ。 | `<code>show vlan id 999</code>`<br>`<code>show interface trunk</code>` | VLAN 設定で `rspan` キーワードが付与されているか確認。Trunk ACL で RSPAN VLAN が Permit されているか検証。 |
| **ERSPAN パケットが Wireshark で認識されない（GRE パケットとしてしか見えない）** | Wireshark が ERSPAN 内部フレームを自動デコードできていない、または ERSPAN ID 不一致。 | `<code>show monitor session 1</code>` | Wireshark の [Analyze] -> [Decode As] にて GRE Protocol を `ERSPAN` として明示的にバインド。 |
| **ERSPAN カプセル化パケットが途中のルータでドロップされる** | GRE ヘッダー追加による MTU 超過（1500 バイト超）、または Origin IP 宛の戻りルーティング不整合。 | `<code>show ip route <origin_ip></code>`<br>`<code>ping <dest_ip> size 1500</code>` | パス上の MTU を拡大するか、キャプチャ バッファサイズ/スナップショット長 (`packet-length`) を制限。 |
| **ASA/FTD の `capture` バッファがすぐに一杯になり古いパケットが消える** | バッファサイズ不足、またはキャプチャ フィルタ (ACL) が未設定で全トラフィックを保持している。 | `<code>show capture MY_CAP</code>` | 厳密な IP/Port に絞り込んだ ACL を適用し、`buffer` サイズを拡大（例: 10MB〜30MB）。 |
| **ASA パケット キャプチャで片方向のトラフィックしか取得できない** | キャプチャ ACL が単一方向（Source -> Dest）のみ定義されている。 | `<code>show access-list CAP_ACL</code>` | ACL に逆方向（Dest -> Source）の `permit` ルールを追加。 |
| **SPAN 宛先ポートに接続した PC からネットワークへ通信ができない** | SPAN Destination Port はデフォルトでパケット送信（Ingress）をブロックする仕様。 | `<code>show monitor session 1</code>` | 宛先ポートからスイッチへのアクセスが必要な場合は `destination interface ... ingress vlan <id>` を設定。 |

---

## ⚠ 制限事項

* **スイッチ ASIC の SPAN セッション数制限**: Catalyst 9000 シリーズ等では、ハードウェア ASIC の制約により、同時有効化できる Local/RSPAN/ERSPAN セッション数が制限（例: 最大 2 本〜4 本）されます。
* **帯域オーバーサブスクリプション**: 1Gbps ポートの Tx (1Gbps) と Rx (1Gbps) を双方ミラーリングして 1Gbps の Destination ポートへ出力した場合、合計 2Gbps のデータが集中し、Destination ポートでパケットドロップが発生します。
* **ERSPAN ヘッダーのオーバーヘッド**: ERSPAN は外側に L3 IP ヘッダー (20 Bytes) ＋ GRE ヘッダー (4 Bytes) ＋ ERSPAN ヘッダー (8 Bytes) ＝ **計 32 Bytes 以上** のカプセル化オーバーヘッドが発生するため、MTU 1500 バイトのネットワークではフラグメンテーションが発生する場合があります。
* **コントロール プラン パケットのキャプチャ制限**: スイッチ CPU が生成するローカル パケット（BPDU、CDP、LLDP、Routing Protocol 等）は、通常のポート SPAN では複製されない場合があり、`platform condition` や EPC (Embedded Packet Capture) を利用する必要があります。

---

## 🔄 他技術との関連

* **Cisco ISE / 802.1X / MAB**: EAPOL フレーム（EtherType `0x888E`）や RADIUS パケット（UDP 1812/1813）のキャプチャにより、EAP-TLS の証明書エラーや Access-Reject の原因を解明します。
* **IPsec / FlexVPN / AnyConnect**: IKEv2 (UDP 500/4500) および ESP (IP Protocol 50) パケットのキャプチャにより、Phase 1/2 トンネル交渉不整合や Dynamic VTI の動作を分析します。
* **Cisco FTD / FMC (Snort)**: Snort 3 / Lina 内部でのパケットドロップや、SSL/TLS Decryption 処理前後の生トラフィック比較。

---

## 🧩 比較表

パケット キャプチャ手法の比較表を掲載します。

| キャプチャ手法 | レイヤ | 転送メディア | 主なユースケース | 必要な構成要件 |
| --- | --- | --- | --- | --- |
| **Local SPAN** | L2 | 同一スイッチ内物理ポート | ローカルアナライザ / IDS 接続 | 同一スイッチ内の空きポート |
| **RSPAN** | L2 | RSPAN VLAN (Trunk) | 同一 L2 網内の集約解析 | RSPAN VLAN 定義、Trunk リンク |
| **ERSPAN** | L3 | GRE / IP ネットワーク | L3 網越しのデータセンター集約解析 | IP 到達性、ERSPAN ID、Origin IP |
| **ASA/FTD Capture** | L2-L7 | 内部 RAM バッファ -> PCAP | ファイアウォール透過/ドロップ解析 | ASA/FTD CLI / FMC GUI |
| **IOS-XE EPC** | L2-L7 | 内部 RAM バッファ -> PCAP | ルータ/スイッチ CPU 制御面解析 | `monitor capture` CLI |

---

## 💡 ベストプラクティス

1. **キャプチャ フィルタ (ACL) の常時適用**: ASA、FTD、IOS-XE EPC でキャプチャを実行する際は、必ず対象の IP / Port を限定する ACL を作成・適用し、メモリ枯渇や CPU 高負荷を防止してください。
2. **ERSPAN MTU 対策**: ERSPAN を運用するネットワークでは、カプセル化による 32 バイト以上のオーバーヘッドを考慮し、パス上の MTU を 1550 バイト以上に拡張するか、`packet-length` (Snaplen) を制限してパケットを切り詰めて保存します。
3. **トラブルシューティング完了後のキャプチャ即時解除**: ラボ試験および実運用において、検証完了後は必ず `no monitor session` や `no capture <name>` を実行してリソースを解放してください。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: Catalyst Switch Local SPAN (特定の 2 ポートの双方向トラフィック ミラーリング)

#### 問題
Catalyst スイッチ (`SW1`) において、ポート `Gi1/0/1` および `Gi1/0/2` を流れる全ての送受信トラフィックを、ネットワーク アナライザが接続された `Gi1/0/24` へミラーリングしなさい。

#### 要件
* 既存の SPAN セッション 1 をクリアした上で作成すること。
* `Gi1/0/1` および `Gi1/0/2` の双方向 (both) トラフィックを対象とすること。
* `Gi1/0/24` からスイッチへの逆方向入力トラフィックは遮断（デフォルト動作）とすること。

#### 設定例

```bash
! --- SW1 Local SPAN コンフィグ設定 ---

! 1. 既存セッションの削除
no monitor session 1

! 2. 送信元ポートの設定
monitor session 1 source interface GigabitEthernet1/0/1 both
monitor session 1 source interface GigabitEthernet1/0/2 both

! 3. 宛先ポートの設定
monitor session 1 destination interface GigabitEthernet1/0/24
```

#### 検証方法
1. `SW1` にて `show monitor session 1` を実行し、Status が `Active` で送信元・宛先ポートが正しく割り当てられているか確認。
2. `Gi1/0/1` に接続された端末から通信を発生させ、`Gi1/0/24` に接続した Wireshark でパケットが届いているか検証。

---

### サンプル 2: 2 台の Catalyst スイッチ間での RSPAN (Remote SPAN) 構成

#### 問題
スイッチ `SW1` のポート `Gi1/0/5` を流れるトラフィックを、隣接する `SW2` のポート `Gi1/0/20` に接続された分析端末へ伝送する RSPAN 構成を作成しなさい。

#### 要件
* RSPAN 専用 VLAN として `VLAN 999` を使用し、名称を `RSPAN_VLAN` とすること。
* SW1 と SW2 間の Trunk リンクで `VLAN 999` が許可されていること。

#### 設定例

```bash
! --- 【全スイッチ共通】 RSPAN VLAN 定義 ---
vlan 999
 name RSPAN_VLAN
 rspan

! --- 【SW1 (送信元スイッチ)】 ---
no monitor session 1
monitor session 1 source interface GigabitEthernet1/0/5 both
monitor session 1 destination rspan-vlan 999

! Trunk インターフェースで VLAN 999 が Permit されているか確認
interface GigabitEthernet1/0/48
 switchport mode trunk
 switchport trunk allowed vlan add 999

! --- 【SW2 (目的地スイッチ)】 ---
no monitor session 1
monitor session 1 source rspan-vlan 999
monitor session 1 destination interface GigabitEthernet1/0/20
```

#### 検証方法
1. `SW1` および `SW2` にて `show vlan id 999` を実行し、Type が `RSPAN` となっていることを確認。
2. `SW1` で `show monitor session 1` を実行し、Destination が `RSPAN VLAN 999` となっていることを確認。
3. `SW2` で `show monitor session 1` を実行し、Source が `RSPAN VLAN 999`、Destination が `Gi1/0/20` となっていることを確認。

---

### サンプル 3: Catalyst スイッチから L3 ネットワークを超えた ERSPAN (Type II) 構成

#### 問題
`SW1` (管理 IP: `10.1.1.1`) の `Gi1/0/10` ポートを流れるトラフィックを、L3 網越しに離れたデータセンターのキャプチャ サーバー (`10.2.2.50`) へ ERSPAN (GRE) で送信しなさい。

#### 要件
* ERSPAN Session ID (Flow ID) として `100` を使用すること。
* ERSPAN Origin IP アドレスには `10.1.1.1` を使用すること。

#### 設定例

```bash
! --- SW1 ERSPAN Source コンフィグ ---

no monitor session 10
monitor session 10 type erspan-source
 source interface GigabitEthernet1/0/10 both
 destination
  erspan-id 100
  ip address 10.2.2.50
  origin ip address 10.1.1.1
```

#### 検証方法
1. `SW1` にて `show monitor session 10` を実行し、`Status : Active`, `Destination IP : 10.2.2.50`, `ERSPAN ID : 100` であることを確認。
2. キャプチャ サーバー (`10.2.2.50`) にて Wireshark を起動し、Protocol `GRE` (IP プロトコル 47) および Inner Ethernet フレームが到達していることを確認。

---

### サンプル 4: Cisco ASA での厳密な 802.1X / RADIUS トラフィック キャプチャ設定

#### 問題
Cisco ASA にて、ISE サーバー (`10.1.1.100`) との間の RADIUS 通信 (UDP 1812, 1813) のみを対象とした 10MB のパケット キャプチャ `RADIUS_CAP` を設定しなさい。

#### 要件
* キャプチャ用 ACL `ACL_RADIUS_CAP` を作成し、双方向通信を含めること。
* メモリ バッファ サイズは `10485760` バイト (10MB) とし、トレース機能（`trace`）を有効にすること。

#### 設定例

```bash
! --- ASA RADIUS Capture CLI コンフィグ ---

! 1. 双方向 RADIUS トラフィック用 ACL の定義
access-list ACL_RADIUS_CAP extended permit udp any host 10.1.1.100 eq 1812
access-list ACL_RADIUS_CAP extended permit udp host 10.1.1.100 eq 1812 any
access-list ACL_RADIUS_CAP extended permit udp any host 10.1.1.100 eq 1813
access-list ACL_RADIUS_CAP extended permit udp host 10.1.1.100 eq 1813 any

! 2. パケット キャプチャの開始
capture RADIUS_CAP access-list ACL_RADIUS_CAP buffer 10485760 packet-length 1522 trace interface inside
```

#### 検証方法
1. 802.1X 認証を発生させた後、ASA CLI にて `show capture RADIUS_CAP` を実行し、パケット数がカウントアップしていることを確認。
2. `show capture RADIUS_CAP dump` を実行し、RADIUS パケット（Access-Request, Access-Accept 等）の中身が表示されることを検証。

---

### サンプル 5: Cisco ASA 内部ドロップ パケットのキャプチャ (`asp-drop`)

#### 問題
ASA を通過するパケットが理由不明でドロップされている問題に対し、ASA 内部アクセラレータ (ASP) でドロップされた全パケットを保持するキャプチャ `DROP_CAP` を作成しなさい。

#### 要件
* バッファサイズは `5242880` バイト (5MB) とすること。
* ドロップ理由（Drop Reason）を含むトレース情報を保持すること。

#### 設定例

```bash
! --- ASA ASP Drop Capture CLI コンフィグ ---

capture DROP_CAP type asp-drop all buffer 5242880
```

#### 検証方法
1. ドロップが発生する通信を試行した後、`show capture DROP_CAP` を実行。
2. ドロップされたパケットの右側に表示されるドロップ理由（例: `[acl-drop]`, `[rpf-violation]`, `[no-valid-adjacency]`）を確認して原因を特定。

---

### サンプル 6: Cisco FTD CLI での Lina パケット キャプチャ構成

#### 問題
Cisco FTD の内部 Lina エンジンにおいて、特定のテスト端末 (`192.168.10.50`) の全通信を追跡するパケット キャプチャ `FTD_TRACE` を設定しなさい。

#### 要件
* FTD Diagnostic CLI から設定すること。
* ACL `FTD_CAP_ACL` を使用し、バッファサイズ 10MB でトレースを有効化すること。

#### 設定例

```bash
! --- FTD Lina CLI (system support diagnostic-cli) での設定 ---

! 1. ACL の定義
access-list FTD_CAP_ACL extended permit ip host 192.168.10.50 any
access-list FTD_CAP_ACL extended permit ip any host 192.168.10.50

! 2. キャプチャの開始
capture FTD_TRACE access-list FTD_CAP_ACL buffer 10485760 trace interface inside
```

#### 検証方法
1. FTD CLI にて `show capture FTD_TRACE` を実行し、パケット捕捉を確認。
2. `show capture FTD_TRACE trace` を実行し、Phase 1 (ACCESS-LIST) から Phase 12 (NAT) までの処理フェーズごとの判定結果を検証。

---

### サンプル 7: Catalyst IOS-XE Embedded Packet Capture (EPC) 構成

#### 問題
Catalyst スイッチ (`SW1`) 自身で、管理インターフェース (`Vlan10`) を通過する SSH (TCP 22) パケットを直接メモリにキャプチャし、TFTP サーバーへ PCAP ファイルとして出力しなさい。

#### 要件
* キャプチャ バッファ名: `BUF_SSH`, キャプチャ ポイント名: `POINT_SSH`
* ACL `ACL_EPC` で TCP 22 を指定すること。

#### 設定例

```bash
! --- Catalyst IOS-XE EPC 設定 ---

! 1. ACL の定義
ip access-list extended ACL_EPC
 permit tcp any any eq 22
 permit tcp any eq 22 any

! 2. キャプチャ バッファの定義
monitor capture BUF_SSH buffer size 10 limit packet-len 1522

! 3. キャプチャ ポイントの定義とバインド
monitor capture POINT_SSH interface Vlan10 both

! 4. バッファとポイント、ACL の紐付け
monitor capture POINT_SSH buffer BUF_SSH
monitor capture POINT_SSH access-list ACL_EPC

! 5. キャプチャの開始
monitor capture POINT_SSH start

! 6. キャプチャの停止と TFTP 転送
monitor capture POINT_SSH stop
monitor capture BUF_SSH export tftp://10.1.1.50/ssh_cap.pcap
```

#### 検証方法
1. SSH 通信発生後、`show monitor capture BUF_SSH buffer dump` を実行して CLI 上でヘッダーを確認。
2. `monitor capture POINT_SSH stop` 実行後、TFTP サーバー上で `ssh_cap.pcap` が正常に生成されているか確認。

---

### サンプル 8: Wireshark ディスプレイ フィルタによる 802.1X / RADIUS 認証シーケンスの抽出

#### 問題
キャプチャした大量の PCAP ファイルの中から、特定端末 (MAC: `00:11:22:33:44:55`) の 802.1X (EAPOL) 通信および ISE 間の RADIUS 認証パケットのみを抽出しなさい。

#### 要件
* EAPOL パケットおよび RADIUS パケットを単一の表現式でフィルタすること。

#### 設定例 (Wireshark Display Filter 表現式)

```text
// Wireshark Display Filter 構文
(eapol && eth.addr == 00:11:22:33:44:55) || (radius && radius.Calling_Station_Id == "00-11-22-33-44-55")
```

#### 検証方法
1. Wireshark 上部の Filter バーに上記表現式を入力し [Apply] を押下。
2. パケット リストに EAP-Request/Identity、EAP-Response/Identity、RADIUS Access-Request、EAP-TLS/PEAP 交換、RADIUS Access-Accept のみが時系列で表示されることを確認。

---

### サンプル 9: Wireshark での IPsec IKEv2 / ESP パケット解析とキー復号準備

#### 問題
Site-to-Site IPsec VPN のトラブルシューティングにおいて、Wireshark で IKEv2 ネゴシエーション パケット (UDP 500) および暗号化された ESP パケットを識別・分析しなさい。

#### 要件
* IKEv2 メッセージタイプ (IKE_SA_INIT, IKE_AUTH) を抽出すること。
* 暗号化された ESP パケットに SPI (Security Parameter Index) が正しく割り当てられているか確認すること。

#### 設定例 (Wireshark Display Filter)

```text
// IKEv2 および ESP トラフィックの抽出フィルタ
ikev2 || esp
```

#### 検証方法
1. Wireshark で `ikev2.exchange_type == 34` (IKE_SA_INIT) および `ikev2.exchange_type == 35` (IKE_AUTH) が正常に交換されているか確認。
2. IKE_AUTH パケット内の `Encrypted Payload` にて、暗号化アルゴリズム（AES-GCM 等）と SPI 値を確認。

---

### サンプル 10: Linux キャプチャ サーバーでの ERSPAN (Type II) デカプセル化と Wireshark 受信

#### 問題
Linux キャプチャ サーバー (`10.2.2.50`) において、スイッチから送信されてくる ERSPAN (GRE) トラフィックを受信・デカプセル化し、仮想インターフェース `erspan0` 経由で生のイーサネット フレームとして Wireshark / tcpdump で解析できるように構成しなさい。

#### 要件
* ERSPAN Session ID: `100`, 物理 Interface: `eth0`

#### 設定例 (Linux Bash コマンド)

```bash
# --- Linux (Ubuntu/CentOS) での ERSPAN インターフェース作成 ---

# 1. ERSPAN 仮想インターフェースの追加
ip link add dev erspan0 type erspan seq key 100 local 10.2.2.50 remote 10.1.1.1 erspan_ver 1

# 2. インターフェースの有効化
ip link set erspan0 up

# 3. tcpdump による生パケット キャプチャの実行
tcpdump -i erspan0 -nn -v
```

#### 検証方法
1. `ip a show erspan0` にて `erspan0` インターフェースが `UP` 状態であることを確認。
2. `tcpdump -i erspan0` を実行し、GRE ヘッダーが剥がされた内部の生の IP/TCP/UDP パケットが直接表示されることを検証。


## ❓ 想定試験問題

CCIE Security ラボ試験を想定した理解度チェック問題を 5 問掲載します。

### 問題 1 (コンフィグ読解)
以下の Catalyst スイッチの SPAN コンフィグを読み解き、発生する通信上の問題点と修正方法を説明しなさい。

```bash
monitor session 1 source interface GigabitEthernet1/0/10 both
monitor session 1 destination interface GigabitEthernet1/0/24
```

* **解答・解説**:
  * **問題点**: 宛先ポート `Gi1/0/24` にアナライザ PC を接続した場合、`Gi1/0/24` はデフォルトでパケットの受信（Ingress）を拒否するため、アナライザ PC からスイッチや外部ネットワークへの Ping や HTTP 通信等のアクティブな通信が一切行えなくなる。
  * **修正方法**: アナライザ PC からの双方向通信が必要な場合は、`monitor session 1 destination interface GigabitEthernet1/0/24 ingress vlan <vlan_id>` を追加設定し、Ingress トラフィックの転送を明示的に許可する。

---

### 問題 2 (トラブルシューティング)
Cisco ASA にて `capture MY_CAP access-list CAP_ACL interface inside` を設定したが、`show capture MY_CAP` の結果にパケットが全く記録されない。考えられる原因を 3 つ挙げなさい。

* **解答・解説**:
  1. **ACL のマッチ条件不一致**: `CAP_ACL` で定義した IP アドレス・プロトコル・ポート番号が、実際に通過しているトラフィックと一致していない。
  2. **逆方向トラフィックの定義漏れ**: ACL に送信元から宛先への片方向ルールしか記載されておらず、かつ対象通信がまだ発生していない（または戻りパケットのみ発生している）。
  3. **パケットがインターフェースに入力される前にドロップ**: インターフェースのエラー、または L1/L2 レベルでの破棄により Lina エンジンまで届いていない。

---

### 問題 3 (Design / 仕様)
ERSPAN (Type II) を使用して L3 ネットワーク越しにパケットを遠隔収集する際、物理ネットワーク設計上考慮すべき MTU および帯域上の影響について説明しなさい。

* **解答・解説**:
  * **MTU への影響**: ERSPAN は元の L2 フレームに対して Outer IP (20B) + GRE (4B) + ERSPAN Header (8B) ＝ 計 32 バイト以上のヘッダーを追加して送信する。このため、元のパケットが 1500 バイトの場合、カプセル化後のパケットサイズは 1532 バイトとなり、中間ルータで Path MTU (1500B) を超えてフラグメンテーションが発生するか、DF ビット（Don't Fragment）がセットされている場合にパケットがドロップする。対策として、ネットワーク全体の MTU を Jumbo Frame (9000B 等) に拡大するか、キャプチャ長 (`packet-length`) を制限する。
  * **帯域への影響**: 送信元ポートの Rx + Tx の合計トラフィック量が、ERSPAN 送信経路（アップリンク）の帯域幅を超過した場合、出力キューでドロップが発生し、通常の業務トラフィックへも帯域圧迫の影響を与える可能性がある。

---

### 問題 4 (実装 / コマンド)
Cisco ASA にて、原因不明でドロップされているパケットのドロップ理由（Drop Reason）を解明するためのコマンド手順を記述しなさい。

* **解答・解説**:
  * **手順**:
    1. ASP ドロップ専用のキャプチャを有効化:
       `capture DROP_CAP type asp-drop all buffer 5242880`
    2. 障害対象の通信を再試行。
    3. キャプチャ結果とドロップ理由を確認:
       `show capture DROP_CAP`
    4. 特定のドロップ理由（例: `acl-drop`）が印字されるため、該当コンフィグ（ACL や IPsec SA）を修正。
    5. キャプチャの削除:
       `no capture DROP_CAP`

---

### 問題 5 (Troubleshooting / CLI)
Cisco FTD の内部 Lina エンジンでパケット処理フロー（Phase ごとの判定結果）を可視化・追跡するための `capture` オプションと確認コマンドを答えなさい。

* **解答・解説**:
  * **オプション**: `capture <cap_name> access-list <acl_name> trace interface <if_name>` のように `trace` キーワードを付与してキャプチャを有効化する。
  * **確認コマンド**: `show capture <cap_name> trace` を実行することで、1 個目のパケットに対する Route Lookup、ACL Check、NAT Un-translation、IPsec Decapsulation、Snort Inspection 等の全 12＋α フェーズの通過/拒否結果を順を追って確認できる。

---

## 🔗 参考リソース

Cisco 公式ドキュメントの一覧です。

* Catalyst 9300 Switch Configuration Guide: Configured SPAN and RSPAN
* Catalyst 9300 Switch Configuration Guide: ERSPAN
* Cisco ASA Series Command Reference: capture
* Cisco Technical Notes: Troubleshoot ASA with Packet Captures and ASP Drops

---

## 📝 **補足（Notes）**

* **トラブルシューティング時の注意**: SPAN / ERSPAN を設定する際は、CPU 負荷とインターフェース帯域（特に 10Gbps ポートから 1Gbps 分析ポートへのミラーリングなど）に十分注意してください。
* **Wireshark での分析のコツ**: 大規模 PCAP 解析時は、`ip.addr` や `tcp.port` などの Display Filter だけでなく、`Statistics -> Conversation` や `Follow TCP Stream` を活用することで、セッション全体のシーケンスを迅速に把握できます。


