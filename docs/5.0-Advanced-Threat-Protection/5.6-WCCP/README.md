---
layout: default
title: 5.6-WCCP
nav_order: 6
parent: 5.0-Advanced-Threat-Protection
---

# 5.6 WCCP redirection on Cisco devices

Web Cache Communication Protocol Version 2 (WCCPv2) は、Cisco ルータ、スイッチ (IOS / IOS-XE)、およびセキュリティ アプライアンス (ASA / FTD) と Web キャッシュ/プロキシ アプライアンス (Cisco WSA 等) の間でトラフィックを透過的に透明リダイレクト（Transparent Redirection）し、分散ロードバランシングと耐障害性を実現する Cisco 独自のコンテンツ エンジン リダイレクト プロトコルです。

---

## 📘 概要

WCCPv2 は、クライアントのブラウザ設定（明示的プロキシ設定）を変更することなく、ネットワーク機器（インラインまたはワンアーム配置）を通過する Web トラフィック（HTTP/HTTPS 等）を検知し、Cisco Web Security Appliance (WSA) などのセキュリティ プロキシへ透過的に転送・リダイレクトする技術です。

### 機能概要

* **動的サービス グループ制御**: ルータ（WCCP ルータ）と 1 台以上のキャッシュ エンジン（WSA 等）の間で UDP ポート 2200 を用いたキープアライブ（`Here_I_Am` / `I_See_You`）を交わし、アクティブな WSA のクラスタリングおよびハッシュ/マスクベースの負荷分散を行います。
* **柔軟なカプセル化と転送手法**: リダイレクト時のパケット転送方式として GRE Encapsulated Redirect（Layer 3 経由）および L2 Redirect（MAC アドレス書き換えによる Layer 2 隣接転送）をサポートします。
* **各種サービスのサポート**: Well-known サービスグループ（Service ID 0: HTTP TCP 80）およびダイナミック サービスグループ（Service ID 1〜99: HTTPS TCP 443 等カスタムポート）をサポートします。
* **ルーティング ループ防止機能**: WSA から送出される代替トラフィック（またはバイパス通信）がルータ上で再度 WCCP リダイレクトされるのを防ぐループ制御ロジックを実装しています。

### 利用目的

1. **ブラウザ設定の自動化回避 (Transparent Mode)**: 大規模企業ネットワークにおいて、数千台のクライアント端末に PAC ファイルや PAC/WPAD ポリシーを展開することなく、ネットワーク境界で強制的に WSA へ Web トラフィックを誘導・監視します。
2. **高可用性とスケールアウト**: 複数台の WSA を WCCP サービスグループに参加させることで、トラフィックのハッシュ分散（Hash-based）またはマスク分散（Mask-based）を実現し、一部の WSA 障害発生時には自動的に残りの WSA へトラフィックを再割り当てします。
3. **セキュリティ ポリシーの強制**: バイパスを防ぎ、暗号化 Web 通信を含むすべての外向き Web トラフィックを WSA の URL カテゴリ フィルタリング、マルウェア スキャン、および AVC (Application Visibility and Control) の対象とします。

### どのような場面で利用するか

* **キャンパス ネットワークの出口ルータ / スイッチ**: IOS-XE スイッチ (Catalyst 9300/9500) や ASR/ISR ルータにおいて、ユーザー VLAN から外向きインターネット宛て HTTP/HTTPS トラフィックを WSA にインラインリダイレクトする場合。
* **データセンター境界 ASA / FTD**: ASA または FTD (FlexConfig) の内部/DMZ インターフェースにおいて、境界ファイアウォールを通過する Web トラフィックをワンアーム（One-Arm）配置の WSA に転送する場合。

---

## 🔑 要点

WCCPv2 の機能特性、対応機種、制限事項、設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | UDP 2200 によるキープアライブ制御、GRE 封入または L2 MAC 再書き換えによる透明転送、ハッシュ/マスクによる負荷分散。 |
| **用途** | 明示的プロキシ設定（Explicit Proxy）を行わない端末に対する、WSA への自動・強制 Web トラフィック透明リダイレクト。 |
| **メリット** | クライアント設定変更不要、WSA の動的追加/削除（スケールアウト）、WSA 障害時の自動フェイルオーバー (Fail-Open/Fail-Closed)。 |
| **デメリット** | GRE 転送時のオーバーヘッド/MTU 考慮が必要。L2 リダイレクトはルータと WSA が同一 L2 ブロードキャスト ドメイン内に存在する必要がある。 |
| **対応機種** | Cisco IOS / IOS-XE ルータ・スイッチ (Catalyst 3850/9300/9500, ISR4000, ASR1000)、Cisco ASA、Cisco FTD (FlexConfig 経由)、Cisco WSA。 |
| **制限事項** | ASA では GRE リダイレクトのみサポート (L2 リダイレクト不可)。1 つのインターフェース・同一方向には 1 つの WCCP サービスグループのみ適用可能。 |
| **設計上の注意点** | ループ防止対策（WSA の送出トラフィックを除外する ACL または WCCP ループ検知）、MD5 認証によるセキュリティ強化、CEF (Cisco Express Forwarding) の必須化。 |

---

## 🏗 動作原理

WCCPv2 はコントロールプレーン（制御シグナリング）とデータプレーン（パケット転送）の二層で動作します。

### 1. コントロールプレーン動作 (UDP 2200)

* **Here_I_Am メッセージ**: キャッシュエンジン (WSA) から WCCP ルータ群（ユニキャストまたはマルチキャスト `224.0.1.187`）に対して 10 秒周期で送信されるキープアライブ通知。WSA の状態、サポート機能、優先度、割り当てハッシュが含まれます。
* **I_See_You メッセージ**: WCCP ルータが `Here_I_Am` を受信した際に、応答として WSA へ返送する確認メッセージ。ルータが認識しているクラスター内の全 WSA のリスト（ビュー）が含まれます。
* **Designated Cache Engine (DCE) の決定**: クラスターに参加している WSA の中で、最も低い IP アドレスを持つ WSA が DCE として選出されます。DCE は全 WSA に対するトラフィック割り当てテーブル（1024 バケットの Hash または Mask）を計算し、WCCP ルータに通知します。

### 2. データプレーン動作 (リダイレクトとフォワーディング)

* **Redirect Method (リダイレクト方式)**:
  * **GRE Encapsulation**: ルータはリダイレクト対象のパケットに GRE ヘッダー (IP Protocol 47, GRE Protocol 0x883E) を付与し、WSA の IP アドレス宛にカプセル化して L3 経由で転送します。
  * **L2 Redirect**: ルータはパケットの IP ヘッダーを変更せず、宛先 MAC アドレスのみを WSA の MAC アドレスに書き換えて L2 隣接スイッチ経由で転送します（スイッチング チップによるハードウェア処理が可能で非常に高速）。
* **Return Method (リターン方式)**:
  * WSA が対象トラフィックを処理せずルータに送り返す（パススルー）際、またはルータへ返送する際の方式。GRE Return または L2 Direct Return を使用します。

```text
+-------------------+
|  Client Endpoint  |
|  (192.168.10.50)  |
+---------+---------+
          |  1. HTTP GET Request (Dst: 203.0.113.100:80)
          v
+---------+-------------------------------------------------+
| Cisco IOS-XE Router / ASA (WCCP Router)                   |
|  - Interface: Gi0/1 (ip wccp web-cache redirect in)       |
+---------+-------------------------------------------------+
          |
          |  2. WCCP Redirection
          |     [L2 Redirect] MAC Dst -> WSA MAC
          |     [GRE Redirect] Outer IP: Router -> WSA, GRE Encap
          v
+---------+-------------------------------------------------+
| Cisco WSA (Web Security Appliance)                        |
|  - Inspects traffic, enforces URL Policy / AV / Content   |
+---------+-------------------------------------------------+
          |
          |  3. Fetch Content (If Allowed)
          v
+---------+-------------------------------------------------+
| Origin Web Server (203.0.113.100)                         |
+-----------------------------------------------------------+
```

---

## ⚙ 動作シーケンス

パケット処理と WCCP サービスグループ構築の時系列シーケンスを詳細に解説します。

### Phase 1: WCCP サービスグループの確立シーケンス

1. **WCCP 有効化**: ルータ上で `ip wccp web-cache` または `ip wccp <service-id>` を設定し、WSA 上で WCCPv2 サービス（例: Service ID 0）を有効化します。
2. **`Here_I_Am` 送信**: WSA は設定されたルータ IP アドレス宛に UDP 2200 パケット (`Here_I_Am`) を送信します。
3. **`I_See_You` 応答**: ルータは `Here_I_Am` を受信すると、認証 (MD5) や Group-List ACL を検証し、問題なければ `I_See_You` パケットを返答します。
4. **DCE 選出と割り当て指定**: クラスター内で最小 IP の WSA が DCE となり、1024 バケットの割り当てマップ（Hash/Mask Assignment Map）を作成してルータに送信します。
5. **アクティブ リダイレクトの準備完了**: ルータは CEF テーブルおよび HW TCAM に WCCP リダイレクト エントリをプログラムします。

### Phase 2: トラフィック リダイレクトと応答シーケンス

1. **クライアントリクエスト**: クライアント (`192.168.10.50`) が Web サーバー (`203.0.113.100:80`) 宛てに TCP SYN / HTTP GET パケットを送信します。
2. **ルータでのトラフィック捕捉**: パケットが WCCP リダイレクトが設定されたインバウンド インターフェースに入ると、ルータは WCCP リダイレクト ACL（`redirect-list`）を評価します。
3. **WSA へのリダイレクト**:
   * **GRE モード**: ルータは Outer IP Header (Src: Router IP, Dst: WSA IP) と WCCP GRE Header を付加し、WSA へカプセル化転送します。
   * **L2 モード**: ルータはパケットの L2 パケット宛先 MAC アドレスを WSA の MAC アドレスに書き換えて出力インターフェースから送出します。
4. **WSA でのトラフィック受信と透過プロキシ処理**:
   * WSA は GRE ヘッダーを外す（または L2 受信した）パケットの Dest IP が自装置でなくても、カーネルの IP TProxy / WCCP レシーバー機能により内部の Web プロキシ プロセスへ引き渡します。
   * WSA はクライアントになりすまして宛先 Web サーバーと TCP ハンドシェイクを確立し、コンテンツを検査・取得します。
5. **クライアントへの応答**: WSA は送信元 IP アドレスを元の Web サーバー (`203.0.113.100`) に偽装（Spoofing）して、直接（またはルータ経由で）クライアントへ HTTP Response パケットを返却します。クライアントから見ると、宛先 Web サーバーから直接応答が返ってきたように見えます。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security ラボ試験において WCCPv2 は、Cisco WSA、IOS-XE スイッチ/ルータ、および ASA/FTD を組み合わせた高度な統合問題として頻出します。

### Blueprint で重要なポイント

* **サービスグループ番号の使い分け**:
  * **Well-known Service 0 (web-cache)**: TCP 80 (HTTP) 専用。
  * **Dynamic Service IDs (1〜99)**: HTTPS (TCP 443) や非標準ポート用のカスタム サービスグループ。WSA とルータ側で同一の Dynamic Service ID（例: `70` や `90`）を合わせる必要があります。
* **リダイレクト方式とフォワーディング方式の組み合わせ**:
  * ASA は GRE リダイレクトのみサポート（L2 リダイレクト不可）。
  * IOS/IOS-XE は L2 リダイレクトと GRE リダイレクトの両方をサポート。
* **ACL による精細なトラフィック制御**:
  * `redirect-list`: どのクライアント/宛先 IP のトラフィックを WCCP リダイレクトの対象にするか。
  * `group-list`: どの WSA IP アドレスからの `Here_I_Am` シグナリングを許可するか。
* **認証メカニズム (MD5 Password)**: WCCP 制御パケットのハッシュ認証（WSA 側とルータ側で暗号パスワードを完全一致させる）。

### ラボ試験で設定させられそうな内容

1. **IOS-XE / ASA から WSA への HTTPS (TCP 443) 透過リダイレクト**: Dynamic Service ID (例: 70) を定義し、WSA 側の Dynamic Service 設定と合致させる。
2. **特定の送信元 IP / 内部サブネットのみをリダイレクトから除外する要件**: WCCP `redirect-list` ACL を使用して `deny`（通常ルーティング）および `permit`（リダイレクト）を記述する。
3. **WCCP 認証 (MD5 Password) の有効化**: プレーンテキスト パスワードを定義し、不正な WSA の参加を防ぐ。
4. **WSA 障害時の挙動設定**: クラスター内の WSA がすべてダウンした場合にトラフィックを無検査で通すか (Fail-Open)、遮断するか (Fail-Closed) の制御。

### よくある設定ミス

* **WSA 自身の送信トラフィックがループする**: WSA からインターネット宛ての外部通信、または WSA からクライアントへの直接応答トラフィックがルータで再リダイレクトされ、ルータ・WSA 間でループが発生する。
  * **対策**: IOS-XE では `ip wccp redirect in` を適用するインターフェースの選定を適正化するか、`redirect-list` で WSA の IP アドレスからのトラフィックを `deny` に設定する。
* **Dynamic Service ID の非一致**: WSA 上で Dynamic Service ID を `70` に設定しているのに、ルータ側で `ip wccp 80` などを設定し、`Here_I_Am` が拒否される。
* **ASA で L2 リダイレクトを設定しようとする**: ASA は L2 リダイレクトをサポートしておらず、GRE のみ対応。

---

## 🛠 設定方法

IOS-XE、ASA、および WSA における具体的なコンフィグ設定例を掲載します。

### 1. Cisco IOS-XE ルータ / スイッチの設定

```bash
! --- IOS-XE WCCPv2 基本および拡張設定 ---

! 1. リダイレクト対象の制御 ACL (WSA 自身の IP と特定サーバーを除外)
ip access-list extended WCCP_REDIRECT_ACL
 deny   ip host 192.168.100.100 any            ! WSA 自身の IP を除外 (ループ防止)
 deny   tcp any host 10.1.1.50 eq 80            ! 例外 Web サーバーを除外
 permit tcp 192.168.10.0 0.0.0.255 any eq 80    ! HTTP (Service 0 用)
 permit tcp 192.168.10.0 0.0.0.255 any eq 443   ! HTTPS (Service 70 用)

! 2. 許可する WSA を指定する Group List ACL
ip access-list extended WCCP_WSA_GROUP_ACL
 permit ip host 192.168.100.100 any

! 3. Well-known Service 0 (web-cache) の定義
ip wccp web-cache redirect-list WCCP_REDIRECT_ACL group-list WCCP_WSA_GROUP_ACL password cisco123

! 4. Dynamic Service 70 (HTTPS 用) の定義
ip wccp 70 redirect-list WCCP_REDIRECT_ACL group-list WCCP_WSA_GROUP_ACL password cisco123

! 5. クライアント側インバウンド インターフェースへの適用
interface GigabitEthernet0/0/1
 description Inside Client Interface
 ip address 192.168.10.1 255.255.255.0
 ip wccp web-cache redirect in
 ip wccp 70 redirect in
```

### 2. Cisco ASA の設定

```bash
! --- ASA WCCPv2 CLI 設定 ---

! 1. リダイレクト対象 ACL の定義
access-list WCCP_TRAFFIC extended deny ip host 192.168.100.100 any
access-list WCCP_TRAFFIC extended permit tcp 192.168.10.0 255.255.255.0 any eq www
access-list WCCP_TRAFFIC extended permit tcp 192.168.10.0 255.255.255.0 any eq https

! 2. WCCP サービスグループの設定 (GRE リダイレクトのみサポート)
wccp web-cache redirect-list WCCP_TRAFFIC group-list WCCP_WSA_GROUP_ACL password cisco123
wccp 70 redirect-list WCCP_TRAFFIC group-list WCCP_WSA_GROUP_ACL password cisco123

! 3. インターフェースへの WCCP 適用
wccp interface inside web-cache redirect in
wccp interface inside 70 redirect in
```

### 3. Cisco WSA (Web Security Appliance) GUI / CLI 設定

* **WebUI**: `Network > WCCP v2 Routers`
  1. `Edit Services` を開き、`Service Profiles` にて `Service ID 0 (Web-cache)` および `Dynamic Service ID 70` を有効化。
  2. `Router List`: ルータ/ASA の IP アドレス (`192.168.10.1`) を登録。
  3. `Authentication`: `Enable Password Matching` にチェックを入れ、パスワード (`cisco123`) を入力。
  4. `Redirection Method`: `L2 Redirect` または `GRE` を選択。
  5. `Return Method`: `GRE` または `L2 Direct Return` を選択。



## 🔍 検証コマンド

WCCPv2 のステータス、サービスグループ、パケット統計を確認するための主要コマンドを表形式で整理します。

| 目的 | コマンド (IOS-XE / ASA / WSA) |
| --- | --- |
| WCCP 全体要約ステータス確認 | <code>show ip wccp</code> (IOS-XE) / <code>show wccp</code> (ASA) |
| 特定サービスのクライアント・ルータ詳細確認 | <code>show ip wccp web-cache detail</code> / <code>show ip wccp 70 detail</code> |
| WSA キャッシュエンジンの認識状態確認 | <code>show ip wccp service-id clients</code> |
| インターフェース単位の適用確認 | <code>show ip wccp interface detail</code> |
| ASA での WCCP 統計確認 | <code>show wccp status</code> / <code>show wccp custom</code> |
| WSA CLI での WCCP ステータス確認 | <code>wccpconfig</code> -> <code>status</code> |
| リアルタイム シグナリング デバッグ | <code>debug ip wccp events</code> / <code>debug ip wccp packets</code> |

### debug ログの読み取り例

```text
! 正常な Here_I_Am 受信と I_See_You 応答のログ出力例
*Dec  5 10:15:20.123: WCCP-EVNT: wccp_is_here_i_am: Received valid Here_I_Am from 192.168.100.100 for service 0
*Dec  5 10:15:20.124: WCCP-PKT: Send I_See_You packet to 192.168.100.100 for service 0
*Dec  5 10:15:20.125: WCCP-EVNT: Service 0: Assignment map updated by DCE 192.168.100.100
```

---

## 🚨 トラブルシュート

発生しやすい障害症状、原因、確認コマンド、および対処方法を一覧表で整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| ルータが WSA を認識しない (`No Clients`) | UDP ポート 2200 が ACL または途中の FW でブロックされている | <code>show ip wccp web-cache detail</code> | UDP 2200 通信を双方向で許可する。 |
| `Here_I_Am` パケットが拒否される | WCCP パスワード (MD5) または Group-List ACL の不一致 | <code>debug ip wccp events</code> | ルータと WSA で MD5 パスワードを完全に一致させる。 |
| トラフィックがリダイレクトされない | インターフェースに `ip wccp redirect in` が未適用、または CEF が無効 | <code>show ip wccp interface</code> / <code>show ip cef</code> | 該当インバウンド インターフェースへ適用し、`ip cef` を有効化。 |
| リダイレクト後に通信がループ・ハングする | WSA 自身の送信トラフィックが再リダイレクトされている | <code>show ip wccp web-cache</code> | `redirect-list` ACL にて WSA IP からの通信を `deny` に設定。 |
| ASA で L2 リダイレクトが失敗する | ASA は L2 リダイレクトをサポートしていない (GRE のみ) | <code>show wccp status</code> | WSA 側の Redirection Method を GRE Encapsulation に変更。 |

---

## ⚠ 制限事項

* **L2 リダイレクトの構成制限**: L2 リダイレクトを使用する場合、WCCP ルータと WSA の対応インターフェースが同一の Layer 2 アジャセンシー（同一 VLAN / サブネット）に存在する必要があります。
* **プラットフォーム制限 (ASA)**: ASA では GRE リダイレクトのみがサポートされ、L2 リダイレクトは使用できません。
* **CEF 依存性**: Cisco IOS / IOS-XE において WCCP リダイレクトを正常に動作させるには、グローバルで CEF (`ip cef`) が有効化されている必要があります。

---

## 🔄 他技術との関連

* **Routing (CEF / PBR)**: WCCP はパケットのリダイレクト決定に CEF テーブルを参照します。PBR (Policy-Based Routing) と比べ、WCCP はキープアライブによる自動動的障害検知と負荷分散を提供できる点で優れています。
* **Access Control (ACL)**: リダイレクト対象トラフィックのフィルタリング (`redirect-list`) および WSA アクセス制御 (`group-list`) に拡張 ACL を使用します。
* **Cisco WSA (Web Security Appliance)**: WSA のメイン透過プロキシ集約技術として WCCPv2 が標準的に利用されます。

---

## 🧩 比較表

WCCP リダイレクト方式および競合技術との差異を整理します。

| 項目 | WCCP L2 Redirect | WCCP GRE Redirect | Policy-Based Routing (PBR) |
| --- | --- | --- | --- |
| **L2 隣接関係** | 必須 (同一 VLAN / L2 ネットワーク) | 不要 (L3 ネットワーク経由で転送可能) | 不要 |
| **カプセル化** | なし (宛先 MAC のみ変更) | あり (GRE Protocol 0x883E ヘッダー追加) | なし |
| **処理速度** | 非常に高速 (HW ASICs / TCAM 処理) | SW または HW (オーバーヘッドあり) | CEF / PBR 処理 |
| **ヘッダー増大** | 0 バイト | 24 バイト (Outer IP + GRE) | 0 バイト |
| **ヘルスチェック** | あり (UDP 2200 キープアライブ) | あり (UDP 2200 キープアライブ) | トラック機能 (IP SLA 等が必要) |
| **プラットフォーム** | IOS-XE スイッチ/ルータ | IOS-XE, ASA, FTD | IOS-XE, ASA, FTD |

---

## 💡 ベストプラクティス

1. **L2 リダイレクトの積極利用**: ルータ/スイッチと WSA が同一 L2 ネットワークに存在する場合は、オーバーヘッドがなくハードウェア処理される L2 リダイレクトを優先選択します。
2. **`redirect-list` による明示的なループ防止**: 常に `redirect-list` ACL の先頭に `deny ip host <WSA_IP> any` を記述し、WCCP ループを確実に防止します。
3. **MD5 認証の導入**: WCCP シグナリングには必ず `password` オプションを設定し、第三者による未承認キャッシュエンジンの注入攻撃を防ぎます。



### サンプル 1: IOS-XE ルータにおける Well-known Service 0 (Web-Cache) L2 リダイレクト構成

#### 問題
社内ネットワークの出口ルータ R1 (`GigabitEthernet0/0/1`) を通過する HTTP トラフィック（TCP 80）を、同一 VLAN 内に設置された Cisco WSA (`192.168.10.100`) へ透過的に L2 リダイレクトしなさい。

#### 要件
* WCCP サービスグループとして Well-known Service `web-cache` (Service ID 0) を使用すること。
* リダイレクト方式およびリターン方式には L2 Redirect / L2 Return を指定すること。
* クライアント サブネット `192.168.10.0/24` からの外向き HTTP 通信のみをリダイレクトすること。

#### 設定例

```bash
! --- R1 (Cisco IOS-XE Router) ---

! 1. リダイレクト対象を定義する ACL
ip access-list extended WCCP_HTTP_ACL
 deny   ip host 192.168.10.100 any             ! WSA 自身の通信を除外
 permit tcp 192.168.10.0 0.0.0.255 any eq www   ! 内部クライアントからの HTTP

! 2. 許可する WSA を定義する ACL
ip access-list extended WCCP_GROUP_ACL
 permit ip host 192.168.10.100 any

! 3. WCCP Service 0 (web-cache) のグローバル定義
ip wccp web-cache redirect-list WCCP_HTTP_ACL group-list WCCP_GROUP_ACL

! 4. クライアント側インバウンド インターフェースへの適用
interface GigabitEthernet0/0/1
 description Inside Clients
 ip address 192.168.10.1 255.255.255.0
 ip wccp web-cache redirect in
```

```text
! --- Cisco WSA (CLI: wccpconfig / WebUI) ---
! - Service: Web-cache (0)
! - Router IP: 192.168.10.1
! - Redirection: L2 Redirect
! - Return Method: L2 Direct Return
```

#### 検証方法
1. R1 にて <code>show ip wccp web-cache detail</code> を実行し、`192.168.10.100` が `Active` クライアントとして表示されることを確認。
2. クライアント (`192.168.10.50`) より外部 Web サイトへアクセスを実施。
3. R1 にて <code>show ip wccp web-cache</code> を実行し、`Packets Redirected` のカウントが増加することを確認。


---

### サンプル 2: IOS-XE スイッチにおける Dynamic Service ID 70 (HTTPS) GRE リダイレクト構成

#### 問題
Catalyst 9300 スイッチ SW1 において、外向き HTTPS トラフィック（TCP 443）を別セグメントに配置された Cisco WSA (`10.100.1.50`) へ GRE カプセル化を用いて透過リダイレクトしなさい。

#### 要件
* Dynamic Service ID として `70` を定義し、Port `443` の TCP トラフィックをリダイレクトすること。
* リダイレクト方式として GRE を使用すること。

#### 設定例

```bash
! --- SW1 (Catalyst 9300 / IOS-XE) ---

! 1. リダイレクト ACL
ip access-list extended WCCP_HTTPS_ACL
 deny   ip host 10.100.1.50 any
 permit tcp 10.1.0.0 0.0.255.255 any eq 443

! 2. Dynamic Service ID 70 の設定
ip wccp 70 redirect-list WCCP_HTTPS_ACL

! 3. VLAN インターフェースへの適用
interface Vlan10
 ip address 10.1.10.1 255.255.255.0
 ip wccp 70 redirect in
```

#### 検証方法
1. SW1 にて <code>show ip wccp 70 detail</code> を実行し、Protocol 6 (TCP), Port 443, Redirection Scheme: GRE を確認。
2. クライアントから Web サイトへアクセスし、WSA のアクセス ログ (`tail accesslogs`) にリクエストが記録されることを確認。

---

### サンプル 3: Cisco ASA における WCCPv2 GRE リダイレクト構成

#### 問題
Cisco ASA5555 (`inside` インターフェース) において、内部ネットワーク (`172.16.0.0/16`) からの HTTP 通信を WSA (`172.16.100.80`) へ WCCPv2 でリダイレクトしなさい。

#### 要件
* ASA は GRE リダイレクトのみサポートするため、GRE モードで構成すること。
* WCCP パスワードとして `SecretPass123` を使用してシグナリングを暗号保護すること。

#### 設定例

```bash
! --- ASA 5555 CLI ---

! 1. サービス対象 ACL
access-list WCCP_ACL extended deny ip host 172.16.100.80 any
access-list WCCP_ACL extended permit tcp 172.16.0.0 255.255.0.0 any eq www

! 2. 許可グループ ACL
access-list WCCP_GROUP extended permit ip host 172.16.100.80 any

! 3. WCCP Service 0 (web-cache) 設定
wccp web-cache redirect-list WCCP_ACL group-list WCCP_GROUP password SecretPass123

! 4. インターフェース適用
wccp interface inside web-cache redirect in
```

#### 検証方法
1. ASA CLI にて <code>show wccp status</code> および <code>show wccp custom</code> を実行し、サービス 0 が Active になっているか確認。
2. クライアントから Web ブラウジングを実施し、ASA にて <code>show wccp web-cache</code> を実行しリダイレクト数が加算されるか確認。


---

### サンプル 4: WCCP MD5 パスワード認証および Group-List ACL 構成

#### 問題
不正なキャッシュエンジンがルータの WCCP サービスグループに参加するのを防ぐため、ルータ R2 上で MD5 パスワード認証と Group-List ACL を厳格に適用しなさい。

#### 要件
* パスワード `WccpSecureKey99` を設定すること。
* 許可されていない IP アドレスからの `Here_I_Am` パケットはログを記録して破棄すること。

#### 設定例

```bash
! --- R2 (Cisco IOS-XE) ---

ip access-list extended ALLOWED_WSA_ACL
 permit ip host 192.168.200.50 any
 deny   ip any any log

ip wccp web-cache group-list ALLOWED_WSA_ACL password WccpSecureKey99
```

#### 検証方法
1. 許可されていない IP から `Here_I_Am` を送信させた際、R2 の syslog に `WCCP-EVNT` 拒否ログが出力されることを確認。
2. 正常な WSA (`192.168.200.50`) に正しいパスワードを設定し、<code>show ip wccp web-cache detail</code> で `Client authenticated` になっていることを確認。

---

### サンプル 5: WCCP redirect-list ACL による WSA 通信・ローカル サーバー除外 (ループ防止)

#### 問題
ルータ R1 において、WSA 自身がインターネットからコンテンツを取得する際の通信、および内部データセンター Web サーバー (`10.5.5.100`) 宛て通信が WCCP リダイレクトされるのを明示的に除外（ループ防止）しなさい。

#### 要件
* WSA IP (`10.1.1.200`) からの送信トラフィックを除外すること。
* 社内 Web サーバー (`10.5.5.100`) 宛て通信を除外すること。

#### 設定例

```bash
! --- R1 (IOS-XE) ---

ip access-list extended WCCP_NO_LOOP_ACL
 deny   ip host 10.1.1.200 any                 ! WSA 自身の外向き通信を除外
 deny   tcp any host 10.5.5.100 eq 80          ! 社内 Web サーバー宛てを除外
 permit tcp 10.1.0.0 0.0.255.255 any eq 80      ! その他のクライアント HTTP 通信

ip wccp web-cache redirect-list WCCP_NO_LOOP_ACL
```

#### 検証方法
1. クライアントから社内 Web サーバー (`10.5.5.100`) へアクセスし、WSA をバイパスして直接応答が返ることを確認。
2. WSA から外部への接続時に、R1 でルータ内ループが発生していないことを <code>debug ip wccp events</code> で確認。


---

### サンプル 6: 複数台の WSA による WCCP ハッシュ分散 (Hash-based Load Balancing) クラスタ構成

#### 問題
2 台の WSA (WSA1: `192.168.10.101`, WSA2: `192.168.10.102`) を同一の WCCP サービスグループ `web-cache` に参加させ、1024 バケットのハッシュ分配により負荷分散させなさい。

#### 要件
* WSA1 の IP が低いため、WSA1 が Designated Cache Engine (DCE) として選出されること。
* ハッシュ方式 (Hash-based) でトラフィックを 50% ずつ均等分散すること。

#### 設定例

```bash
! --- R1 (IOS-XE Router) ---

ip access-list extended WSA_CLUSTER_ACL
 permit ip host 192.168.10.101 any
 permit ip host 192.168.10.102 any

ip wccp web-cache group-list WSA_CLUSTER_ACL

interface GigabitEthernet0/0/1
 ip wccp web-cache redirect in
```

#### 検証方法
1. R1 にて <code>show ip wccp web-cache detail</code> を実行し、`Designated Cache Engine: 192.168.10.101` および 2 台のクライアントが `Active` になっていることを確認。
2. ハッシュ マップ テーブルの Bucket 割当が両 WSA に分配されていることを確認。

---

### サンプル 7: WSA 障害時の Fail-Open トラフィック制御構成

#### 問題
WCCP リダイレクトにおいて、クラスター内のすべての WSA がダウンした場合、ユーザーのインターネット閲覧通信をそのまま直接通過させる (Fail-Open) ポリシーを適用しなさい。

#### 要件
* WSA 障害検知時、ルータはリダイレクトを停止し通常ルーティングへ自動切替すること。

#### 設定例

```bash
! --- R1 (IOS-XE) ---

! WCCP の標準動作はデフォルトで Fail-Open (アクティブな WSA が不在の場合、リダイレクトがスキップされ通常ルーティングされる)
ip wccp web-cache redirect-list WCCP_ACL
```

#### 検証方法
1. WSA の WCCP サービスを停止する。
2. クライアントから外部 Web サイトへアクセスし、通信が遮断されず直接インターネットへ疎通可能（Fail-Open）であることを確認。


---

### サンプル 8: Cisco FTD (FlexConfig 経由) における WCCPv2 透過リダイレクト構成

#### 問題
FMC で管理された Cisco FTD の `inside` インターフェースにおいて、FlexConfig 機能を用いて WCCPv2 トラフィック リダイレクト（Service 0）を設定しなさい。

#### 要件
* FlexConfig Text Object および FlexConfig Policy を用いてコンフィグを挿入すること。

#### 設定例 (FlexConfig Text Object)

```text
access-list WCCP_FTD_ACL extended deny ip host 10.10.10.100 any
access-list WCCP_FTD_ACL extended permit tcp 10.10.0.0 255.255.0.0 any eq 80

wccp web-cache redirect-list WCCP_FTD_ACL
wccp interface inside web-cache redirect in
```

#### 検証方法
1. FMC より FTD へポリシーを Deploy。
2. FTD CLI エキスパート モード/Lina CLI (`system support diagnostic-cli`) にて <code>show wccp status</code> を実行し、正常適用を確認。

---

### サンプル 9: IOS-XE におけるインバウンド (Inbound) vs アウトバウンド (Outbound) リダイレクト複合構成

#### 問題
IOS-XE ルータ R1 において、内部インターフェースで捕捉できなかったトラフィックを漏れなく WSA へ送るため、WAN 出口インターフェースにおける Outbound リダイレクト (`redirect out`) を構成しなさい。

#### 要件
* WAN インターフェース `Gi0/0/0` の Outbound 方向で WCCP リダイレクトを適用すること。

#### 設定例

```bash
! --- R1 (IOS-XE) ---

ip access-list extended WCCP_OUTBOUND_ACL
 deny   ip host 192.168.100.100 any
 permit tcp any any eq www

ip wccp web-cache redirect-list WCCP_OUTBOUND_ACL

interface GigabitEthernet0/0/0
 description WAN Interface
 ip address 203.0.113.1 255.255.255.252
 ip wccp web-cache redirect out
```

#### 検証方法
1. R1 にて <code>show ip wccp interface GigabitEthernet0/0/0</code> を実行し、`Outbound redirection is enabled` を確認。

---

### サンプル 10: WSA 透過プロキシ環境における L2 Direct Return 検証

#### 問題
WCCP L2 リダイレクト環境において、WSA がクライアントへ応答パケットを返却する際、ルータを経由せずに直接 L2 スイッチ経由で返送する L2 Direct Return を設定しなさい。

#### 要件
* ルータ・WSA・クライアントが同一 L2 ブロードキャスト ドメイン内に存在すること。

#### 設定例

```bash
! --- R1 (IOS-XE Router) ---
ip wccp web-cache

interface GigabitEthernet0/0/1
 ip wccp web-cache redirect in
```

```text
! --- Cisco WSA (wccpconfig) ---
- Redirection Method: L2 Redirect
- Return Method: L2 Direct Return
```

#### 検証方法
1. クライアント端末でキャプチャ（Wireshark）を取得し、レスポンス パケットの送信元 MAC アドレスが WSA の MAC アドレス直接になっていることを確認。


## ❓ 想定試験問題

CCIE Security ラボ試験・筆記試験を意識した想定問題 5 問と詳細な解説を掲載します。

---

### 問題 1 (コンフィグ読解・トラブルシュート)

#### 質問
ルータ R1 で以下の設定を行った後、クライアントからインターネット宛ての HTTP 通信が全く疎通しなくなりました。<code>show ip wccp web-cache detail</code> を実行したところ、WSA (`192.168.10.100`) は正常に `Active` と表示されています。原因として最も可能性の高いものを選びなさい。

```bash
ip access-list extended WCCP_ACL
 permit tcp any any eq www

ip wccp web-cache redirect-list WCCP_ACL

interface GigabitEthernet0/0/1
 ip address 192.168.10.1 255.255.255.0
 ip wccp web-cache redirect in
```

A. `ip cef` がグローバルで無効化されている。  
B. `WCCP_ACL` 内で WSA 自身の IP (`192.168.10.100`) からの外向き通信が `deny` されておらず、ルーティング ループが発生している。  
C. WSA 側で GRE カプセル化が選択されているのに、L2 リダイレクトが強制されている。  
D. `Gi0/0/1` インターフェースで `ip wccp web-cache redirect out` に設定すべきである。  

#### 正解
**B**

#### 解説
`WCCP_ACL` に `deny ip host 192.168.10.100 any` が記述されていないため、WSA 自身がインターネットから目的の Web ページを取得するために送信した HTTP リクエストパケットが、再びルータ R1 の `Gi0/0/1` で捕捉され、WSA 自信へ無限に再リダイレクトされるルーティング ループが発生します。これにより WSA は外部 Web サーバーへ疎通できなくなり、クライアント通信が停止します。

---

### 問題 2 (実装・制約)

#### 質問
Cisco ASA5555 を使用して Cisco WSA への WCCPv2 トラフィック リダイレクトを構築しようとしています。設計上の制限事項として正しい記述を 1 つ選びなさい。

A. ASA は L2 リダイレクトおよび GRE リダイレクトの両方をサポートする。  
B. ASA では Dynamic Service ID (1〜99) を使用できず、Service 0 (web-cache) のみ利用可能である。  
C. ASA は GRE リダイレクトのみをサポートし、L2 リダイレクトはサポートしない。  
D. ASA では WCCP 認証 (MD5 Password) がサポートされない。  

#### 正解
**C**

#### 解説
Cisco ASA 上での WCCPv2 実装は GRE リダイレクト (GRE Encapsulation) のみをサポートしており、MAC アドレスを書き換える L2 リダイレクトはサポートしていません。したがって、WSA 側の Redirection Method は GRE に設定する必要があります。

---

### 問題 3 (Design)

#### 質問
大規模ネットワークにおいて、2 台の WSA を用いて WCCPv2 によるハッシュ負荷分散 (Hash-based Load Balancing) クラスタを構成します。DCE (Designated Cache Engine) に選出される WSA はどのように決定されますか。

A. WCCP サービスグループ設定で最も高いウェイト (Weight) が設定された WSA  
B. WCCP サービスグループ参加時に最も低い IP アドレスを持つ WSA  
C. ルータとの間で最初に `Here_I_Am` パケットを交わした WSA  
D. CPU 使用率とメモリ空き容量が最も高い WSA  

#### 正解
**B**

#### 解説
WCCPv2 において、サービスグループに参加している WSA（キャッシュエンジン）の中で「最も低い IP アドレス」を持つ WSA が自動的に DCE (Designated Cache Engine) に選出されます。DCE は 1024 バケットのトラフィック分配ハッシュテーブルを計算し、ルータへ通知する役割を担います。

---

### 問題 4 (プロトコル動作)

#### 質問
WCCPv2 のシグナリング プロトコルにおいて、ルータと WSA 間でハートビートおよび状態監視のために交換されるパケットと UDP ポート番号の組み合わせとして正しいものを選びなさい。

A. パケット: `SYN` / `ACK`, ポート: TCP 8080  
B. パケット: `Here_I_Am` / `I_See_You`, ポート: UDP 2200  
C. パケット: `Keepalive` / `Response`, ポート: UDP 1812  
D. パケット: `Hello` / `Dead`, ポート: TCP 2200  

#### 正解
**B**

#### 解説
WCCPv2 のコントロールプレーンでは、WSA からルータへ送信される `Here_I_Am` と、ルータから WSA へ返送される `I_See_You` メッセージが 10 秒周期で交わされます。使用されるトランスポート プロトコルは UDP ポート 2200 です。

---

### 問題 5 (トラブルシューティング)

#### 質問
IOS-XE ルータ上で WCCP デバッグを実行したところ、以下のログが出力されました。対処方法として適切なものを選びなさい。

`WCCP-EVNT: wccp_is_here_i_am: MD5 authentication failed for service 0 from 192.168.10.100`

A. WSA の GRE ヘッダー カプセル化設定を無効化する。  
B. ルータと WSA の間で設定されている WCCP パスワード (MD5) が一致しているか確認し、再設定する。  
C. ルータの `ip wccp web-cache` コマンドを削除する。  
D. UDP ポート 2200 をブロックする ACL を解除する。  

#### 正解
**B**

#### 解説
`MD5 authentication failed` ログは、ルータと WSA 間の WCCP パスワード不一致が原因で発生します。両装置の WCCP 認証設定（`password`）で同じパスワードが設定されているか確認・修正する必要があります。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の一覧です。

* [Cisco Technical Support: WCCP Implementation and Troubleshooting Guide](https://www.cisco.com/c/en/us/support/index.html)
* [Cisco IOS-XE Configuration Guide: WCCPv2 Configuration](https://www.cisco.com/c/en/us/support/index.html)
* [Cisco ASA Series CLI Configuration Guide: WCCP Redirection](https://www.cisco.com/c/en/us/support/index.html)
* [Cisco Web Security Appliance User Guide: Deploying WCCPv2](https://www.cisco.com/c/en/us/support/index.html)
* [Cisco Live Presentation: Advanced Web Security Deployment with WCCP](https://www.ciscolive.com/)

---

## 📝 **補足（Notes）**

* **WCCP L2 Redirect vs GRE Redirect の選択要件**:
  * L2 隣接（同一 L2 スイッチ/VLAN 配下）に WSA が配置されている場合は、処理オーバーヘッドゼロの L2 Redirect を推奨します。
  * WSA が WAN 越し、または異なる L3 サブネットに配置されている場合は GRE Redirect を使用します。
* **CEF (Cisco Express Forwarding) の重要性**:
  * IOS/IOS-XE 環境で CEF が無効化されていると、WCCP リダイレクトがプロセススイッチ処理となり CPU 高負荷を引き起こすか、リダイレクト自体が機能しなくなります。事前に `ip cef` を確認してください。


