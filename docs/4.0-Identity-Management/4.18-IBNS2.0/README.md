---
layout: default
title: 4.18-IBNS2.0
nav_order: 18
parent: 4.0-Identity-Management
---

# 4.18 Cisco IBNS 2.0 (C3PL) for authentication, access control, and user policy enforcement

Cisco Identity-Based Networking Services 2.0 (IBNS 2.0) は、Cisco Common Classification Policy Language (C3PL) 構文を採用した次世代のネットワーク アクセス制御およびポリシー適用フレームワークです。Cisco Catalyst スイッチ（IOS-XE）上で動作し、IEEE 802.1X、MAC Authentication Bypass (MAB)、Web Authentication (WebAuth/CWA) の各認証メソドロジーを統一的な `class-map`、`policy-map`、`service-template` ロジックで柔軟に統合・制御します。

---

## 📘 概要

IBNS 2.0 は、従来の IBNS 1.0 (レガシー 802.1X CLI 構文) における硬直化した認証制御ロジックを刷新し、モジュール化された C3PL 構文（Class-Map / Policy-Map / Event / Action）に移行したアーキテクチャです。

### 機能概要

* **C3PL (Cisco Common Classification Policy Language) 構文**: 認証イベント (`event authentication-failure`、`event session-started` 等)、条件分類 (`class-map type authc`)、およびアクション適用 (`policy-map type control subscriber`) を明確に分離して定義します。
* **Order (評価順序) と Priority (優先度) の完全制御**: 802.1X、MAB、WebAuth の起動シーケンス（Order）と、最終的に適用される動的ポリシーの適用順位（Priority）を柔軟にカスタマイズ可能です。
* **Service Template (サービス テンプレート)**: 認証成功時や特定のアイデンティティ条件（ISE からの動的属性返却など）に基づいて適用する VLAN、dACL、SGT (Security Group Tag)、Inactivity Timer、Reauth Interval などのパラメータをローカルまたは RADIUS 経由でカプセル化して一括適用します。
* **Multi-Host / Multi-Domain / Multi-Auth / Single-Host モードサポート**: ポート上の端末接続形態に応じた個別のセッション トラッキングを可能にします。

### 利用目的

1. **アクセス制御ロジックの柔軟なカスタマイズ**: 企業セキュリティ要件に応じて「802.1X 失敗時に即座に MAB へ移行」「認証サーバー不応答（AAA Down）時に Critical VLAN を適用しつつ静的 IP 端末を救済」などの高度な認証遷移ルールをプログラマブルに定義します。
2. **構成管理の標準化**: スイッチ ポート固有の設定依存を排除し、グローバルに定義した C3PL Control Policy Map を各インターフェースに 1 行の `service-policy type control subscriber` コマンドで一括適用します。
3. **Cisco ISE との緊密な動的認可連携**: Cisco ISE から返却される RADIUS 属性（VLAN-ID、Filter-Id / dACL、Cisco-AVPair: `subscriber:tag`）を Service Template 機構を介して即座にデータ プレーンへ反映します。

### どのような場面で利用するか

* **エンタープライズ LAN のキャンパス アクセス層**: Catalyst 9000 シリーズ スイッチにおいて、802.1X サプリカントを実装した PC と MAB 認証のみに対応する IP 電話 / プリンタが混在する有線ポートの統合認証。
* **高信頼性・ミッションクリティカル環境**: ISE 障害時にネットワークを全遮断するのではなく、IBNS 2.0 の Event-Driven アクションにより自律的に Restrict VLAN または Critical Active VLAN へフォールバックさせる耐障害設計。
* **Cisco TrustSec / Software-Defined Access (SD-Access) 導入環境**: ポート認証と同時に動的な SGT 付与や Dynamic VLAN 割り当てを C3PL レベルで確実かつ再現性高く処理する場合。

---

## 🔑 要点

IBNS 2.0 (C3PL) の主要特性および設計上の要点を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | C3PL (Class-Map, Policy-Map, Event, Action) によるプログラマブルなアクセス制御ポリシー。802.1X / MAB / WebAuth の完全統合。 |
| **用途** | 有線 LAN スイッチポートにおける 802.1X / MAB / WebAuth 認証、動的アクセス制限 (dACL / Dynamic VLAN / SGT) の適用、障害時フォールバック制御。 |
| **メリット** | 認証メタデータの追跡と柔軟なイベント制御。IBNS 1.0 に比べ評価順序 (Order) と優先度 (Priority) の完全分離が可能。CLI 設定のモジュール化と統一管理。 |
| **デメリット** | 設定記述量が増加し、レガシー 802.1X CLI との互換性理解が必要。障害時のデバッグにおいて C3PL 状態遷移図の高度な知識が要求される。 |
| **対応機種** | Cisco Catalyst 9000 シリーズ (Cat9200/9300/9400/9500/9600)、Catalyst 3650/3850、Catalyst 4500E/3850 (IOS-XE) など。 |
| **制限事項** | 同一インターフェース上でレガシー CLI (`authentication order`) と C3PL コマンドの併用は不可。コンバート コマンドによる移行が必要。 |
| **設計上の注意点** | `order dot1x mab` と `priority dot1x mab` の設定差異。`event server-dead` / `event server-alive` 時の CoA およびセッション回復動作の最適化。 |

---

## 🏗 動作原理

IBNS 2.0 C3PL は、「イベント (Event)」、「クラス (Class-Map)」、「アクション (Action)」、「サービス テンプレート (Service-Template)」の 4 段階の論理ブロックで動作します。

### C3PL アーキテクチャの基本構造

```text
[ Network Event (session-started, authentication-failure, etc.) ]
                                |
                                v
[ Control Policy Map (type control subscriber) ]
                                |
        +-----------------------+-----------------------+
        | Match Class Map 1     | Match Class Map 2     | Match Class-Default
        v                       v                       v
[ Action 1: Authenticate ] [ Action 2: Activate Temp ] [ Action 3: Authorize ]
        |                       |                       |
        v                       v                       v
(Execute Method: 802.1X)  (Apply Policy/VLAN)     (Grant Network Access)
```

### 1. 構成要素の役割

1. **Class Map (type control subscriber)**: どのような認証メソッド（`dot1x`、`mab`、`webauth`）やセッション状態（`authenticated`、`unauthenticated`、`result-type`）を評価条件とするかを分類します。
2. **Control Policy Map (type control subscriber)**: トリガーとなる「イベント (`event session-started`、`event authentication-failure`、`event server-dead` 等)」ごとに、どの Class Map にマッチさせ、どのようなアクション（`authenticate`、`activate`、`authorize`、`terminate`）を実行するかを規定します。
3. **Service Template**: 認証成功時や特定の属性マッチ時に適用する具体的なネットワーク ポリシー（`vlan`、`access-group` (dACL)、`security-group-tag`、`inactivity-timer`）をパッケージ化したオブジェクトです。
4. **Subscriber Session**: インターフェース上で MAC アドレスごとに生成される個別のアイデンティティ セッションであり、MAC テーブルおよび 802.1X/MAB ステートマシンと同期して管理されます。

### 2. Order (評価順序) と Priority (優先度) の分離原理

* **Order (実行順序)**: 認証プロセスが開始された際に、どのメソッドを順番に起動するかを決定します。
  * 例: `Order dot1x mab` の場合、最初に 802.1X (EAPoL Request-Identity) を送信し、タイムアウトまたは非対応端末と判断された後に MAB (MAC アドレスベース認証) を開始します。
* **Priority (優先度)**: 複数の認証メソッドが同時に、あるいは連続して成功した場合に、どのメソッドのアクション（VLAN や dACL）を最終的な認可結果として優先適用するかを制御します。
  * 例: IP 電話と PC が同一ポートに接続される Multi-Domain 環境において、802.1X 認可結果を VOICE VLAN より優先度高く設定する、または MAB で仮接続した後に 802.1X 成功でアクセスレベルを上書き昇格（Promote）させる制御を行います。

---

## ⚙ 動作シーケンス

IBNS 2.0 (C3PL) における標準的な 802.1X -> MAB フォールバックおよび成功時のパケット処理シーケンスを時系列で解説します。

```text
[ Client (Supplicant / MAB) ]        [ Catalyst Switch (IBNS 2.0) ]           [ Cisco ISE (AAA Server) ]
             |                                    |                                       |
             | <--- 1. Link Up / EAPoL Start ---- |                                       |
             |                                    | --- 2. C3PL Event: session-started -> |
             |                                    |    (Match Class: DOT1X_NO_RESP)       |
             | <--- 3. EAP-Request/Identity ----- |                                       |
             |      (Retries: Max 3)              |                                       |
             |                                    |                                       |
  (No EAP Response / Timeout)                     |                                       |
             |                                    | --- 4. C3PL Event: auth-failure ----> |
             |                                    |    (Reason: No Response / Timeout)    |
             |                                    | --- 5. Action: Authenticate (MAB) --> |
             | --- 6. Packet Traffic (DHCP/ARP) ->|                                       |
             |      (Extract Source MAC)          | --- 7. RADIUS Access-Request -------->|
             |                                    |      (User-Name = Calling-Station-ID) |
             |                                    |                                       |
             |                                    |<--- 8. RADIUS Access-Accept ----------|
             |                                    |      (Service-Template / dACL / SGT)  |
             |                                    |                                       |
             |                                    | --- 9. C3PL Event: auth-success ----> |
             |                                    | --- 10. Apply Service-Template ------>|
             |<===================================|======================================>|
             |          11. Network Access Granted (Data Plane Active)                    |
```

### 1. 段階的処理シーケンス詳細

1. **セッション開始 (`event session-started`)**: インターフェースの Link Up または新規 MAC アドレスの検出により、C3PL ステートマシンが起動し、`session-started` イベントがトリガーされます。`policy-map` 内の最初のアクションとして 802.1X 認証 (`authenticate using dot1x`) が実行されます。
2. **802.1X 認証試行**: スイッチは `EAP-Request/Identity` をクライアントへ送信します。最大再試行回数 (`max-reauth-req`) を超えても応答がない場合、`event authentication-failure`（理由: `no-response`）がトリガーされます。
3. **MAB への移行**: C3PL ポリシーマップの評価により、`authentication-failure` かつ `no-response` の Class Map にマッチし、次なるアクション `authenticate using mab` が実行されます。
4. **MAB 認証処理**: スイッチは端末から送信される最初の L2 パケット（DHCP Discover、ARP Request、CDP 等）からソース MAC アドレスを抽出し、RADIUS `Access-Request` (User-Name = MAC アドレス) を Cisco ISE に送信します。
5. **認可ポリシーの適用 (`event authentication-success`)**: ISE から `Access-Accept`（dACL、VLAN、SGT、または Cisco-AVPair `subscriber:service-name`）が返却されると、`event authentication-success` がトリガーされ、即座に該当セッションへ認可（Authorization）が適用されます。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において IBNS 2.0 (C3PL) は、802.1X / MAB / WebAuth や AAA 高可用性、ISE 認可連携の要として出題されます。

### 1. Blueprint で重要なポイント

* **レガシー 802.1X CLI から C3PL へのコンバート**: ラボ問題でレガシー構文（`authentication port-control auto` や `dot1x pae authenticator` 等）が事前設定されている場合、コンバートコマンド `authentication display config-mode` または `access-session template monitor` / `conversion` を正しく理解し、C3PL 構文に安全に手動または自動移行できるかが問われます。
* **Order と Priority の厳格な設定**: 「802.1X を優先して試行し、応答がなければ MAB にフォールバックするが、後から 802.1X レスポンスが到着した場合は MAB セッションを 802.1X で昇格上書きせよ」という要件に対応する C3PL 設定。
* **AAA Unreachable (Critical Auth / Inaccessible Authentication Server) 制御**: RADIUS サーバー（ISE）との通信が全絶（Server Dead）した場合に、特定の Critical VLAN を割り当てつつ、直前まで認証されていたセッションを維持（`action authorize` / `critical-voice`）し、サーバー復旧時 (`event server-alive`) に自動で再認証 (`reauthenticate`) させる C3PL イベント アクションの構築。

### 2. ラボ試験で設定させられそうな内容

1. **基本 C3PL テンプレート構成**: `class-map type control subscriber`、`policy-map type control subscriber`、`service-template` の作成とポートへの適用。
2. **Host Mode の設定**: Multi-Auth (`host-mode multi-auth`) や Multi-Domain (`host-mode multi-domain`) における C3PL ポリシーの適用。
3. **WebAuth (CWA) 連携**: 802.1X / MAB 失敗時に CWA リダイレクト ポータル用の Service Template や URL-Redirect ACL を自動起動させるアクション。
4. **Inactivity Timer および Reauthentication 間隔の個別上書き**: ISE からの返却属性または C3PL Local Service Template による動的タイマー変更。

### 3. よくある設定ミス

* **`access-session host-mode` の指定漏れ**: C3PL ポリシーマップ内で `host-mode` を定義していない、あるいはポートレベルでの設定を忘れ、デフォルトの Single-Host モードにより複数端末接続時にポートが Error-Disabled に落ちる。
* **`event server-dead` アクションでの無限ループ / 再認証障害**: `server-dead` 検出時に即座に `reauthenticate` を発動させてしまい、サーバーがダウンしている間に CPU 高負荷や不要な RADIUS リクエストを連起させる誤設定（`action authorize` または `activate service-template` を正しく使用すべき）。
* **`access-session control-direction in` の漏れ**: Wake-on-LAN や静的端末の制御で Incoming トラフィック処理が不完全になる。

### 4. 試験で狙われやすい制限事項

* **C3PL と Legacy 802.1X コマンドの混在禁止**: 単一インターフェース上で `authentication order` などのレガシー コマンドと `service-policy type control subscriber` を混在させると、コンパイル エラーや予期せぬ C3PL ポリシー無効化が発生します。
* **Global vs Interface Policy**: グローバルで定義した `policy-map type control subscriber` をインターフェースにバインドする際、`access-session` モードが正しく設定されていないと動作しません。

### 5. コンフィグ読解・show コマンド・debug ログ分析

* **`show access-session interface <int> details`**: セッション状態（`Authc Success`、`Authz Success`）、適用された Domain（`DATA` / `VOICE`）、Method (`dot1x` / `mab`)、割り当てられた VLAN/dACL/SGT を一元確認する最重要コマンド。
* **`show authentication display config-mode`**: スイッチが現在 Legacy モードか C3PL (IBNS 2.0) モードかを確認。
* **`debug access-session sm` / `debug epm all`**: セッション ステート マシン (SM) および Evaluator Policy Manager (EPM) の C3PL イベントトリガーと Class マッチング動作をリアルタイム追跡。

---

## 🛠 設定方法

Cisco Catalyst スイッチ (IOS-XE) における IBNS 2.0 (C3PL) の標準的な設定例と、各コンポーネントの詳細な CLI 設定手順を掲載します。

### 1. グローバル C3PL オブジェクトの定義

```bash
! --- 1. RADIUS サーバーおよび AAA 構成 ---
aaa new-model
aaa authentication dot1x default group radius
aaa authorization network default group radius
aaa accounting identity default start-stop group radius

radius server ISE_1
 address ipv4 10.1.1.100 auth-port 1812 acct-port 1813
 key cisco123

radius server ISE_2
 address ipv4 10.1.1.101 auth-port 1812 acct-port 1813
 key cisco123

aaa group server radius ISE_GROUP
 server name ISE_1
 server name ISE_2
 ip radius source-interface Loopback0

! --- 2. AAA Dead-Server 検知パラメータ ---
radius-server deadtime 15
radius-server dead-criteria time 5 tries 3

! --- 3. IBNS 2.0 (C3PL) Class-Map (type control subscriber) の定義 ---
class-map type control subscriber match-all DOT1X_FAILED
 match method dot1x
 match result-type method dot1x agent-provided-failed

class-map type control subscriber match-all DOT1X_NO_RESP
 match method dot1x
 match result-type method dot1x agent-not-provided

class-map type control subscriber match-all MAB_FAILED
 match method mab
 match result-type method mab author-failed

class-map type control subscriber match-all AAA_DEAD
 match result-type method aaa-timeout

! --- 4. Service Template (ローカル定義フォールバック用) ---
service-template CRITICAL_ACCESS_TEMPLATE
 vlan 999
 description "Fallback template when AAA servers are dead"

service-template RESTRICTED_GUEST_TEMPLATE
 vlan 100
 access-group RESTRICT_ACL

! --- 5. C3PL Control Policy Map の定義 ---
policy-map type control subscriber PM_IBNS20_DEFAULT
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class DOT1X_NO_RESP
   10 authenticate using mab priority 20
  20 class DOT1X_FAILED
   10 authenticate using mab priority 20
  30 class MAB_FAILED
   10 activate service-template RESTRICTED_GUEST_TEMPLATE
   20 authorize
  40 class AAA_DEAD
   10 activate service-template CRITICAL_ACCESS_TEMPLATE
   20 authorize
 event agent-found match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event server-dead match-all
  10 class class-default
   10 activate service-template CRITICAL_ACCESS_TEMPLATE
   20 authorize
 event server-alive match-all
  10 class class-default
   10 reauthenticate
```

### 2. スイッチ インターフェースへの適用設定

```bash
! --- 6. アクセスインターフェースへの C3PL ポリシーバインド ---
interface GigabitEthernet1/0/10
 description IBNS 2.0 C3PL Enabled Port
 switchport mode access
 switchport access vlan 10
 
 ! C3PL ポート機能設定
 access-session host-mode multi-auth
 access-session port-control auto
 access-session control-direction in
 
 ! 802.1X PAE および MAB の有効化
 dot1x pae authenticator
 mab
 
 ! C3PL 制御ポリシーの適用
 service-policy type control subscriber PM_IBNS20_DEFAULT
 
 ! スパニングツリーおよびセキュリティ補助設定
 spanning-tree portfast
 spanning-tree bpduguard enable
```


## 🔍 検証コマンド

IBNS 2.0 (C3PL) の動作状態およびセッション情報を確認するための主要コマンド一覧です。

| 目的 | コマンド |
| --- | --- |
| **全体セッション確認** | `show access-session` |
| **詳細セッション情報** | `show access-session interface <interface> details` |
| **C3PL ポリシー定義確認** | `show policy-map type control subscriber` |
| **C3PL クラスマップ確認** | `show class-map type control subscriber` |
| **Service Template 確認** | `show service-template` |
| **認証コンフィグモード確認** | `show authentication display config-mode` |
| **802.1X ポート統計確認** | `show dot1x interface <interface> statistics` |
| **MAB セッション確認** | `show mab interface <interface> details` |
| **RADIUS サーバー状態** | `show aaa servers` |
| **セッション デバッグ** | `debug access-session sm` |
| **EPM 制御デバッグ** | `debug epm all` |
| **C3PL イベント デバッグ** | `debug subscriber policy` |
| **RADIUS 通信デバッグ** | `debug radius` / `debug aaa authentication` |

---

## 🚨 トラブルシュート

IBNS 2.0 (C3PL) 運用時に遭遇しやすい典型的な症状、原因、確認コマンド、および対処方法を表形式でまとめます。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **802.1X 失敗後に MAB へ移行しない** | C3PL Policy Map 内の `event authentication-failure` 条件に `DOT1X_NO_RESP` または `DOT1X_FAILED` が未定義、あるいは `mab` 実行アクションが抜けている。 | `show policy-map type control subscriber` | `event authentication-failure` クラスに `authenticate using mab` アクションを追加。 |
| **複数端末接続時に 2 台目がブロックされる** | インターフェースの `access-session host-mode` がデフォルトの `single-host` のままになっている。 | `show access-session interface <int> details` | インターフェースに `access-session host-mode multi-auth` または `multi-domain` を設定。 |
| **ISE 障害時に全通信が遮断される** | `event server-dead` アクションが設定されていない、または割り当てる Critical Service Template が未定義。 | `show aaa servers` / `show access-session` | `event server-dead` に `activate service-template <CRITICAL_TEMPLATE>` および `authorize` を追加。 |
| **ISE からの dACL / VLAN が反映されない** | スイッチ側に `aaa authorization network default group radius` が設定されていない、または RADIUS CoA (UDP 1700) がブロックされている。 | `show access-session interface <int> details` / `debug radius` | AAA 認可設定を確認し、ISE からスイッチ宛ての RADIUS CoA パケット疎通（UDP 1700）を許可。 |
| **レガシー CLI 設定と競合して C3PL が動作しない** | インターフェースに `authentication order` や `authentication priority` などの Legacy IBNS 1.0 CLI が残存している。 | `show authentication display config-mode` | レガシー コマンドを削除し、完全に C3PL `service-policy type control subscriber` に統一。 |
| **IP 電話が Voice VLAN に配置されない** | `host-mode multi-domain` 未設定、または CDP/LLDP による Voice VLAN 識別結果を C3PL が捕捉できていない。 | `show access-session interface <int> details` | `access-session host-mode multi-domain` を設定し、CDP/LLDP ログを確認。 |

---

## ⚠ 制限事項

1. **Legacy IBNS 1.0 CLI との非互換性**: IBNS 2.0 (C3PL) モードが有効なスイッチにおいて、単一インターフェース上で旧来の `authentication order` や `dot1x port-control` を混合使用することはサポートされません。
2. **Platform Specific Multi-Auth Limit**: スイッチ型番および IOS-XE リリースにより、単一アクセスポート上でサポートされる最大同時セッション数（例: 最大 32 または 64 セッション）にハードウェア TCAM 制限が存在します。
3. **Inaccessible Authentication Server 時の制限**: Local Service Template による Critical VLAN 割当時、動的な SGT や dACL はローカル定義されたアクセスリスト/SGT のみに制限されます。

---

## 🔄 他技術との関連

IBNS 2.0 (C3PL) と他セキュリティ/ネットワーク技術の相互作用を整理します。

* **Cisco ISE (Identity Services Engine)**: IBNS 2.0 のバックエンド RADIUS 認証・認可サーバーとして動作。C3PL は ISE から返却される `cisco-av-pair`、`Filter-Id`、`Tunnel-Private-Group-ID` を解釈してデータ プレーンに適用。
* **Cisco TrustSec (SGT / SXP)**: C3PL セッション成功時、ISE から動的に割り当てられた Security Group Tag (SGT) をバインドし、インライン SGT 挿入または SXP ピア通知を実行。
* **Dynamic Access Control Lists (dACL)**: C3PL 認可アクションにより、ISE から受信したアクセスリスト定義をスイッチの TCAM へ動的コンパイルしてフィルタリングを実施。
* **DHCP Snooping & IP Device Tracking (IPDT / SISF)**: IBNS 2.0 の IP-to-MAC セッション トラッキングの基礎データを提供。`access-session` が IP アドレスを正確に保持するために必須。
* **Voice VLAN (CDP / LLDP)**: Multi-Domain モードにおいて、IP 電話の CDP/LLDP メッセージをトリガーに Voice セッションをデータ セッションと分離して分類・認可。

---

## 🧩 比較表

### 1. IBNS 1.0 (Legacy CLI) vs IBNS 2.0 (C3PL)

| 項目 | IBNS 1.0 (Legacy CLI) | IBNS 2.0 (C3PL) |
| --- | --- | --- |
| **設定構文** | 個別の `authentication ...` / `dot1x ...` CLI | モジュール化された C3PL (`class-map`, `policy-map`) |
| **Order と Priority** | `authentication order` で固定順序 | `priority` キーワードでメソッド毎に柔軟に個別定義 |
| **イベント駆動アクション** | 組み込みの固定ロジック | `event session-started` / `auth-failure` / `server-dead` 等で自由にカスタマイズ |
| **ポリシー適用単位** | ポート単位の静的属性主体 | `service-template` による動的・カプセル化適用 |
| **メンテナンス性** | ポートごとの CLI 長大化 | グローバル Policy Map を 1 行でインポート可能 |

### 2. Access Session Host Modes の比較

| Host Mode | 最大セッション数 | データ VLAN | ボイス VLAN | 用途 |
| --- | --- | --- | --- | --- |
| **Single-Host** | 1 MAC | 許可 (1 端末) | 不可 | 単一 PC 専用ポート |
| **Multi-Domain** | 2 MAC (Data 1 + Voice 1) | 許可 (1 端末) | 許可 (1 IP 電話) | IP 電話の背後に PC を接続する標準デスク環境 |
| **Multi-Auth** | 複数 MAC (個別認証) | 許可 (複数端末) | 許可 (1 IP 電話) | ハブやハブ配下の複数端末、AP 接続ポート |
| **Multi-Host** | 複数 MAC (1 台成功で全許可) | 許可 (全端末) | 不可 | 非セキュリティ ハブ環境 (推奨されない) |

---

## 💡 ベストプラクティス

1. **グローバル C3PL ポリシーマップの標準化**: スイッチ全台で共通の `PM_IBNS20_DEFAULT` を作成し、プロビジョニング テンプレートとして一元管理する。
2. **Order `dot1x mab` + Priority 設定**: 802.1X を先頭に配置しつつ、MAB 成功後に遅れて応答した 802.1X サプリカントをスムーズにアクセス昇格（Promote）できるよう `priority` アクションを明示する。
3. **AAA Dead-Server 用 Fallback Template の必須化**: 万が一 ISE へのネットワークが全断した場合に備え、ローカル定義の `service-template` による Critical Access ポリシーを必ず設定しておく。
4. **IP Device Tracking (SISF) の有効化**: 認証成功セッションの IP アドレス追跡および ISE への Accounting 通知を確実にするため、グローバルで `ip device tracking` または `device-tracking` を有効化する。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: 標準的な IBNS 2.0 C3PL 802.1X / MAB フォールバック構成

#### 問題
Catalyst スイッチの `GigabitEthernet1/0/1` ポートにおいて、C3PL 構文を用いて 802.1X 認証を優先起動し、サプリカント不応答時に自動的に MAB 認証へフォールバックする環境を構築しなさい。

#### 要件
* C3PL Class-Map `DOT1X_NO_RESP` および `DOT1X_FAILED` を定義すること。
* Policy-Map 名 `PM_IBNS20_LAB1` を使用すること。
* 802.1X を Priority 10、MAB を Priority 20 で試行すること。

#### 設定例

```bash
! --- 1. Class-Map 定義 ---
class-map type control subscriber match-all DOT1X_NO_RESP
 match method dot1x
 match result-type method dot1x agent-not-provided

class-map type control subscriber match-all DOT1X_FAILED
 match method dot1x
 match result-type method dot1x agent-provided-failed

! --- 2. Policy-Map 定義 ---
policy-map type control subscriber PM_IBNS20_LAB1
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class DOT1X_NO_RESP
   10 authenticate using mab priority 20
  20 class DOT1X_FAILED
   10 authenticate using mab priority 20

! --- 3. インターフェース適用 ---
interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 10
 access-session host-mode single-host
 access-session port-control auto
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_LAB1
 spanning-tree portfast
```

#### 検証方法
1. 非 802.1X 端末をポートに接続。
2. スイッチで `show access-session interface GigabitEthernet1/0/1 details` を実行。
3. `Method: mab`、`Status: Authc Success` と表示され、EAPoL タイムアウト後に MAB に推移していることを確認。

---

### サンプル 2: IP 電話および PC が混在する Multi-Domain 環境の C3PL 構成

#### 問題
`GigabitEthernet1/0/2` ポートにおいて、Cisco IP Phone (Voice VLAN 20) と背後の Windows PC (Data VLAN 10) を同時に受け入れる Multi-Domain C3PL ポリシーを構築しなさい。

#### 要件
* `access-session host-mode multi-domain` を設定すること。
* Voice セッションおよび Data セッションの双方で 802.1X / MAB 認証をサポートすること。

#### 設定例

```bash
! --- 1. インターフェース設定 ---
interface GigabitEthernet1/0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 access-session host-mode multi-domain
 access-session port-control auto
 access-session control-direction in
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_LAB1
 spanning-tree portfast
```

#### 検証方法
1. IP Phone および PC を接続。
2. `show access-session interface GigabitEthernet1/0/2 details` を実行。
3. `Domain: VOICE` (IP Phone MAC) と `Domain: DATA` (PC MAC) の 2 つの独立したセッションが確立されていることを確認。

---

### サンプル 3: 非管理ハブ配下端末に対応する Multi-Auth モード構成

#### 問題
アクセス制御が及ばないミニハブ経由で複数端末が接続される `GigabitEthernet1/0/3` ポートに対し、各端末の MAC アドレスごとに個別認証を行う Multi-Auth 構成を C3PL で実現しなさい。

#### 要件
* `access-session host-mode multi-auth` を使用すること。
* 認証成功した各端末に個別の dACL を適用できるようにすること。

#### 設定例

```bash
interface GigabitEthernet1/0/3
 switchport mode access
 switchport access vlan 10
 access-session host-mode multi-auth
 access-session port-control auto
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_LAB1
 spanning-tree portfast
```

#### 検証方法
1. ハブ配下に PC1 および PC2 を接続。
2. `show access-session interface GigabitEthernet1/0/3` を実行。
3. 双方の MAC アドレスが個別の Access Session としてリストされることを確認。

---

### サンプル 4: AAA サーバーダウン時の Critical Access (障害フォールバック) 構成

#### 問題
ISE サーバー（AAA）が応答不能（All Dead）となった際、C3PL イベント駆動によりローカル Service Template `CRITICAL_SERVICE` (VLAN 999) を自動適用し、ネットワーク通信を維持する設定をしなさい。

#### 要件
* Class-Map `AAA_DEAD_CLASS` を作成すること。
* Service Template `CRITICAL_SERVICE` に VLAN 999 を設定すること。
* `event server-dead` および `event server-alive` アクションを定義すること。

#### 設定例

```bash
! --- 1. Service Template の定義 ---
service-template CRITICAL_SERVICE
 vlan 999
 description "AAA Dead Fallback VLAN"

! --- 2. Class-Map 定義 ---
class-map type control subscriber match-all AAA_DEAD_CLASS
 match result-type method aaa-timeout

! --- 3. Policy-Map 定義 ---
policy-map type control subscriber PM_IBNS20_HA
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class AAA_DEAD_CLASS
   10 activate service-template CRITICAL_SERVICE
   20 authorize
 event server-dead match-all
  10 class class-default
   10 activate service-template CRITICAL_SERVICE
   20 authorize
 event server-alive match-all
  10 class class-default
   10 reauthenticate

! --- 4. インターフェース適用 ---
interface GigabitEthernet1/0/4
 switchport mode access
 switchport access vlan 10
 access-session host-mode multi-auth
 access-session port-control auto
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_HA
```

#### 検証方法
1. AAA サーバーへの通信をルート遮断（シャットダウン）。
2. 新規端末接続時に `show access-session interface GigabitEthernet1/0/4 details` を実行。
3. `Status: Authz Success`、`Operating System VLAN: 999` と表示されることを確認。

---

### サンプル 5: MAB 認証失敗時の Restrict VLAN 割り当て構成

#### 問題
802.1X および MAB の両方に失敗した未知の未登録端末に対し、制限付きアクセス VLAN 100 (Restricted VLAN) を適用する C3PL ポリシーを作成しなさい。

#### 要件
* Class-Map `MAB_FAILED_CLASS` を作成すること。
* Service Template `RESTRICTED_TEMPLATE` (VLAN 100) を使用すること。

#### 設定例

```bash
service-template RESTRICTED_TEMPLATE
 vlan 100

class-map type control subscriber match-all MAB_FAILED_CLASS
 match method mab
 match result-type method mab author-failed

policy-map type control subscriber PM_IBNS20_RESTRICT
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class DOT1X_NO_RESP
   10 authenticate using mab priority 20
  20 class MAB_FAILED_CLASS
   10 activate service-template RESTRICTED_TEMPLATE
   20 authorize

interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 10
 access-session host-mode single-host
 access-session port-control auto
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_RESTRICT
```

#### 検証方法
1. ISE 側で Reject される未登録 MAC アドレスの端末を接続。
2. `show access-session interface GigabitEthernet1/0/5 details` を実行。
3. `Operating System VLAN: 100` が適用されていることを確認。

---

### サンプル 6: CWA (Central Web Authentication) リダイレクト用 C3PL 構成

#### 問題
MAB 認証成功時、ISE から返却される WebAuth リダイレクト条件に基づき、CWA ポータルへのリダイレクトを起動する C3PL 構成を作成しなさい。

#### 要件
* リダイレクト用 ACL `REDIRECT_WEBAUTH_ACL` をスイッチに作成すること。
* ISE から `url-redirect` および `url-redirect-acl` 属性を受信可能にすること。

#### 設定例

```bash
! --- 1. Redirect ACL 定義 ---
ip access-list extended REDIRECT_WEBAUTH_ACL
 deny udp any any eq domain
 deny ip any host 10.1.1.100
 permit tcp any any eq www
 permit tcp any any eq 443

! --- 2. C3PL Policy-Map 定義 (標準 C3PL で自動受領) ---
policy-map type control subscriber PM_IBNS20_CWA
 event session-started match-all
  10 class class-default
   10 authenticate using mab priority 10

interface GigabitEthernet1/0/6
 switchport mode access
 switchport access vlan 10
 access-session host-mode single-host
 access-session port-control auto
 mab
 service-policy type control subscriber PM_IBNS20_CWA
```

#### 検証方法
1. CWA 対象端末を接続し、ブラウザで Web 閲覧を試行。
2. `show access-session interface GigabitEthernet1/0/6 details` を実行。
3. `URL Redirect ACL: REDIRECT_WEBAUTH_ACL` および `URL Redirect: https://ise.corp.local:...` が正しくセットされていることを確認。

---

### サンプル 7: Dynamic SGT および dACL 適用環境の構成

#### 問題
ISE から RADIUS レスポンスで返却される Dynamic SGT (Security Group Tag) および dACL (Dynamic ACL) を受領し、データ プレーンへ適用する設定をしなさい。

#### 要件
* `cts manual` / `cts role-based enforcement` が有効であること。
* AAA 認可属性が正しく処理されること。

#### 設定例

```bash
! --- 1. TrustSec グローバル有効化 ---
cts status-propagation dispatch-vlan 10
cts role-based enforcement

interface GigabitEthernet1/0/7
 switchport mode access
 switchport access vlan 10
 access-session host-mode single-host
 access-session port-control auto
 dot1x pae authenticator
 mab
 service-policy type control subscriber PM_IBNS20_LAB1
```

#### 検証方法
1. ISE から `SGT: 10` および `dACL: xAUTH-DEFAULT-dACL-xxxx` が返却されるアカウントで認証。
2. `show access-session interface GigabitEthernet1/0/7 details` を実行。
3. `Security Group Tag: 10` および `ACS ACL: xAUTH-DEFAULT-dACL-xxxx` が表示されることを確認。

---

### サンプル 8: Inactivity Timer の動的制御構成

#### 問題
特定の非アクティブ端末（プリンタ等）に対し、C3PL Local Service Template を使用して 1800 秒の Inactivity Timer を静的に強制適用しなさい。

#### 要件
* Service Template `PRINTER_TEMPLATE` 内で `inactivity-timer 1800` を定義すること。

#### 設定例

```bash
service-template PRINTER_TEMPLATE
 inactivity-timer 1800

class-map type control subscriber match-all MAB_SUCCESS
 match method mab
 match result-type method mab success

policy-map type control subscriber PM_IBNS20_TIMER
 event session-started match-all
  10 class class-default
   10 authenticate using mab priority 10
 event authentication-success match-all
  10 class MAB_SUCCESS
   10 activate service-template PRINTER_TEMPLATE

interface GigabitEthernet1/0/8
 switchport mode access
 switchport access vlan 10
 access-session host-mode single-host
 access-session port-control auto
 mab
 service-policy type control subscriber PM_IBNS20_TIMER
```

#### 検証方法
1. MAB 端末を接続して認証成功。
2. `show access-session interface GigabitEthernet1/0/8 details` を実行。
3. `Inactivity Timeout: 1800s` と表示されることを確認。

---

### サンプル 9: IBNS 1.0 レガシー CLI から IBNS 2.0 C3PL への自動コンバート

#### 問題
スイッチに設定されたレガシー IBNS 1.0 構文（`authentication order dot1x mab` 等）を、IOS-XE のコンバート機能を用いて C3PL 構文へ安全に変換・適用しなさい。

#### 要件
* 変換後の C3PL コンフィグを表示・検証してから適用すること。

#### 設定例

```bash
! --- 1. 変換後の C3PL コンフィグ表示コマンド実行 ---
# show authentication display config-mode

! --- 2. 内部コンバートの実行 ---
# access-session template monitor
# access-session conversion
```

#### 検証方法
1. `show running-config interface GigabitEthernet1/0/9` を実行。
2. 旧来の `authentication order` が消去され、`service-policy type control subscriber` 構文に置換されていることを確認。

---

### サンプル 10: 冗長 ISE 環境における Dead/Alive ステートマシン最適化

#### 問題
プライマリ ISE (`10.1.1.100`) および セカンダリ ISE (`10.1.1.101`) が存在する環境で、両系ダウン時のみ Critical Access へ遷移し、片系復旧時にスムーズに再認証を行う C3PL 設計を完成させなさい。

#### 要件
* 二重障害時のみ `CRITICAL_SERVICE` を適用すること。
* 片系復旧時の `server-alive` イベントで過度な再認証ラッシュが発生しないよう制御すること。

#### 設定例

```bash
aaa group server radius ISE_HA_GROUP
 server name ISE_1
 server name ISE_2
 ip radius source-interface Loopback0

policy-map type control subscriber PM_IBNS20_HA_ADVANCED
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class DOT1X_NO_RESP
   10 authenticate using mab priority 20
  20 class AAA_DEAD_CLASS
   10 activate service-template CRITICAL_SERVICE
   20 authorize
 event server-dead match-all
  10 class class-default
   10 activate service-template CRITICAL_SERVICE
   20 authorize
 event server-alive match-all
  10 class class-default
   10 reauthenticate
```

#### 検証方法
1. ISE_1 のみをダウンさせ、セッションが ISE_2 にフェイルオーバーして正常維持されることを確認。
2. ISE_2 もダウンさせた際、はじめて `CRITICAL_SERVICE` が起動することを検証。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および記述試験を想定した実践問題セットです。

---

### 問題 1 (コンフィグ読解)
以下の C3PL コンフィグにおいて、802.1X 非対応の端末（サプリカントなし）がポートに接続された際、スイッチ内部で発生するイベント遷移と最終的に実行されるアクションを正確に説明しなさい。

```bash
class-map type control subscriber match-all DOT1X_NO_RESP
 match method dot1x
 match result-type method dot1x agent-not-provided

policy-map type control subscriber PM_TEST
 event session-started match-all
  10 class class-default
   10 authenticate using dot1x priority 10
 event authentication-failure match-first
  10 class DOT1X_NO_RESP
   10 authenticate using mab priority 20
```

#### 解答・解説
1. **動作遷移**: 端末接続時、`event session-started` がトリガーされ、`class-default` にマッチして `authenticate using dot1x` (802.1X 認証) が起動し、`EAP-Request/Identity` パケットが送信されます。
2. 端末はサプリカント非対応のため応答せず、最大再試行後に `EAPoL Timeout` が発生します。
3. スイッチ内部で `event authentication-failure` が発生し、Class Map `DOT1X_NO_RESP` (条件: `method dot1x` かつ `agent-not-provided`) にヒットします。
4. アクション 10 として `authenticate using mab` が起動し、端末のソース MAC アドレスを収集して MAB 認証プロセスが開始されます。

---

### 問題 2 (トラブルシューティング)
端末をポートに接続したところ、802.1X 認証に成功して ISE から Dynamic VLAN 20 が返却されました。しかし、端末の通信はデフォルトの VLAN 10 のまま送信され、IP アドレスの取得に失敗しています。C3PL コンフィグおよびスイッチ設定の観点から考えられる原因を 2 つ挙げなさい。

#### 解答・解説
1. **原因 1 (C3PL 認可アクションの欠落)**: `policy-map` 内の認証成功イベント (`event authentication-success`) または適用ルールにおいて、返却された認可を即座に有効化する処理、または属性適用コマンドが正しくトリガーされていない。
2. **原因 2 (IP Device Tracking / Dynamic Access-Group 未有効化)**: スイッチ上で IP Device Tracking (SISF) や 802.1X による動的 VLAN 変更を許可する基本 AAA 設定 (`aaa authorization network default group radius`) が欠落しており、VLAN 切り替えイベントがデータ プレーンに即時反映されていない。

---

### 問題 3 (設計)
IP 電話と PC を同一ポートに接続する環境において、IP 電話の CDP 識別結果（Voice VLAN）と PC の 802.1X/MAB 認証結果が相互に干渉せず、正しく別々の VLAN に配置されるようにするための C3PL 設計条件を説明しなさい。

#### 解答・解説
1. インターフェース上で `access-session host-mode multi-domain` を定義する。これにより、スイッチは単一物理ポート上で Data ドメイン (最大 1 MAC) と Voice ドメイン (最大 1 MAC) を明確に分離してセッション テーブルを維持します。
2. C3PL Policy Map において、CDP/LLDP からの Voice 識別イベントを正しく処理し、Voice VLAN を適用するルールと、PC 側の `dot1x` / `mab` 認可ルールが衝突しないよう Priority を設計します。

---

### 問題 4 (実装)
ISE サーバー（AAA）との通信が切断された際、既存認証済みセッションを維持しつつ、新規接続端末をローカル定義の Guest VLAN 999 に収容する C3PL アクションの記述例を示しなさい。

#### 解答・解説

```bash
service-template GUEST_FALLBACK
 vlan 999

policy-map type control subscriber PM_AAA_HA
 event server-dead match-all
  10 class class-default
   10 activate service-template GUEST_FALLBACK
   20 authorize
```

この設定により、`server-dead` イベント発生時に即座に `GUEST_FALLBACK` テンプレートが有効化され、新規端末が VLAN 999 に収容されます。

---

### 問題 5 (トラブルシューティング)
スイッチのインターフェースに `service-policy type control subscriber PM_IBNS20` を適用しようとしたところ、コマンドが拒否されました。設定上の原因と対処法を説明しなさい。

#### 解答・解説
* **原因**: インターフェース上に Legacy IBNS 1.0 CLI（例: `authentication order dot1x mab` や `authentication priority` など）が残存しているため、C3PL モードとの競合が発生しています。
* **対処法**: 残存している旧形式の `authentication ...` コマンドをインターフェースから削除し、完全に C3PL コマンド体系に移行させてから `service-policy` コマンドを再投入します。


## 🔗 参考リソース

Cisco 公式ドキュメントおよび C3PL / IBNS 2.0 関連資料の一覧です。

* [Cisco IOS-XE Identity-Based Networking Services Configuration Guide](https://www.cisco.com)
* [C3PL Command Reference Guide](https://www.cisco.com)
* [Cisco Validated Design - Campus Network Security Design Guide](https://www.cisco.com)
* [Cisco Live - Deep Dive into IBNS 2.0 and C3PL Deployment](https://www.ciscolive.com)
* [Cisco Technical Notes - Migrating from Legacy 802.1X to IBNS 2.0 C3PL](https://www.cisco.com)

---

## 📝 補足（Notes）

### C3PL 状態遷移モデルのチェックポイント

1. Order vs Priority の再確認: Order は試行する順番、Priority は複数成功時の適用優先度。
2. reauthenticate イベントの制御: サーバー復旧時の event server-alive においてタイマーの分散や慎重なポリシー設計が推奨されます。


