---
layout: default
title: 4.15-pxGrid
nav_order: 15
parent: 4.0-Identity-Management
---

# 4.15 pxGrid integration between security devices Cisco WSA, Cisco ISE, and Cisco FMC

Cisco Platform Exchange Grid (pxGrid) は、Cisco Identity Services Engine (ISE) をパブリッシュ/サブスクライブ (Pub/Sub) 型の中心ハブとし、Cisco Firepower Management Center (FMC)、Cisco Web Security Appliance (WSA)、Cisco Stealthwatch (Secure Network Analytics) などの多様なセキュリティプラットフォーム間において、リアルタイムなコンテクスト情報（IPアドレス、MACアドレス、ユーザーID、SGT、端末タイプ、脅威イベントなど）を同期・共有するためのオープンかつスケーラブルなクロスプラットフォーム制御フレームワークです。

---

## 📘 概要

pxGrid（Platform Exchange Grid）は、セキュリティエコシステム全体でコンテクスト（文脈）と脅威インテリジェンスを共有し、自動化された脅威対応（Rapid Threat Response）を実現するための通信プロトコル規格です。

### 機能概要

* **コンテクスト共有 (Context Sharing)**: ISE がネットワークアクセス制御（802.1X, MAB, CWA, Profiling）から得た 認証ユーザー情報、IP アドレス、MAC アドレス、SGT (Security Group Tag)、端末タイプ、ネットワーク位置情報 を、pxGrid トンネルを経由して FMC や WSA へリアルタイムに配信（Publish）します。
* **双方向アクション (Rapid Threat Response / Adaptive Network Control - ANC)**: FMC などのセキュリティ検知デバイスから ISE に対し、pxGrid 経由で脅威端末のクアランティン（Quarantine）、シャットダウン、または SGT 変更アクションをリクエスト（Mitigation Call）し、ネットワークレベルでの自動孤立を実施します。
* **セキュアなトランスポート層 (TLS 1.2/1.3 & Certificate Authentication)**: すべての pxGrid コミュニケーションは mutual TLS (mTLS) により暗号化され、X.509 デジタル証明書を用いた双方の厳密な認証と認可に基づき動作します。

### 利用目的

1. **アイデンティティ統合セキュリティポリシーの適用**: WSA や FMC が単独では取得できない ログインユーザー名 や 認証 SGT 情報 を ISE からリアルタイム取得し、IP アドレスではなく「ユーザー名」や「SGT」に基づくアクセスポリシーや URL フィルタリングを自動適用します。
2. **脅威検知から自動防御への高速化**: FMC がマルウェア検出や侵入検知（IPS）イベントを捕捉した際、管理者の手動介入なしに ISE ANC (Adaptive Network Control) サービスを呼び出し、該当エンドポイントのネットワークアクセス権限を即座に引き下げます。
3. **ネットワーク負荷および設定管理コストの削減**: 各セキュリティ機器が個別に Active Directory や RADIUS をポーリング/ルックアップすることなく、ISE からの単一 pxGrid フィードを受信することで、システム全体の処理負荷と設定の複雑性を大幅に低減します。

### どのような場面で利用するか

* **WSA Web プロキシ連携**: 社内ユーザーの Web トラフィックに対し、ISE の RADIUS / Active Directory ログイン情報と SGT を連携させて、透過的（Transparent）なユーザー認証およびグループ別プロキシポリシーを適用する場面。
* **FMC / FTD 次世代ファイアウォール連携**: FTD の Access Control Policy (ACP) において、ユーザーグループ（AD Group）や SGT（Security Group Tag）を送信元条件として利用したアクセス制御および脅威ログのユーザー紐付けを行う場面。
* **脅威連動型自動隔離 (ANC Quarantine)**: FMC が端末の C2 (Command & Control) 通信や高リスク マルウェア挙動を検知した際、pxGrid を介して ISE に Quarantine 命令を発行し、スイッチポートの Bounce や VLAN 変更、dACL/SGT 変更による閉塞を実施する場面。

---

## 🔑 要点

Cisco ISE, WSA, FMC 間における pxGrid 統合の主要要点とアーキテクチャ特性を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **アーキテクチャ** | クライアント / サーバー（Pub/Sub）モデル。ISE が pxGrid Controller (Hub) として機能し、WSA や FMC が pxGrid Client として接続。 |
| **通信プロトコル** | pxGrid 1.0 (XMPP ベース) / pxGrid 2.0 (WebSockets + REST API / STOMP over TLS)。pxGrid 2.0 が現在の業界標準。 |
| **トランスポート / 通信ポート** | TCP 8910 (pxGrid 2.0 WebSockets/REST), TCP 5222 (pxGrid 1.0 XMPP), TCP 8909 (証明書取得・登録)。 |
| **認証方式** | mutual TLS (mTLS) 認証。全ノード（ISE, WSA, FMC）間で相互信頼された CA 証明書（または ISE pxGrid 内部 CA 証明書）の組み込みが必須。 |
| **主要共有データ (Topics)** | Session Topic (IP/MAC/User/SGT マッピング), Identity Topic, Endpoint Profile Topic, ANC Topic (Quarantine/Unquarantine)。 |
| **対応機種 / バージョン** | Cisco ISE 2.x/3.x, Cisco FMC 6.x/7.x, Cisco WSA 9.x/11.x/14.x 以降。 |
| **主なメリット** | IP アドレス変更時もシームレスにアイデンティティ追跡が可能。異なるセキュリティ製品間での動的コンテクスト自動共有。 |
| **制限事項 / 注意点** | pxGrid 接続断発生時のキャッシュ保持時間（Cache Lifetime）。証明書の SAN / EKU / 有効期限切に起因するセッション切断。 |

---

## 🏗 動作原理

pxGrid の基本アーキテクチャは、Publisher（情報発行者）、Subscriber（情報購読者）、および Controller / Broker（仲介者である ISE pxGrid Node）から構成されます。

### コンテクスト配信と脅威応答のトポロジー概要

```text
                                +----------------------------------+
                                |  Active Directory Domain Controller |
                                +----------------+-----------------+
                                                 | (Kerberos / LDAP / Syslog)
                                                 v
+------------------+           +-----------------+-----------------+           +------------------+
|  Mobile Client / | --802.1X->| Cisco ISE (PAN / MnT / PSN Node) | --pxGrid->| Cisco WSA (Web   |
|  Endpoint PC     |           | [pxGrid Controller / Publisher]   | (TCP 8910)| Security Engine) |
+------------------+           +-----------------+-----------------+           +------------------+
                                                 |
                                           pxGrid| (Session Topic & ANC Mitigation)
                                           TCP   v
                               +-----------------+-----------------+
                               | Cisco FMC (Firepower Management)  |
                               | [pxGrid Subscriber / ANC Client]  |
                               +-----------------+-----------------+
                                                 | (FMC Policy Enforcement)
                                                 v
                               +-----------------+-----------------+
                               | Cisco FTD (Threat Defense)        |
                               +-----------------------------------+
```

1. **pxGrid Controller (ISE)**: セッション情報の収集・管理およびトピックへの配信制御、クライアント認証・承認（Approval）を担当します。
2. **pxGrid Publisher (ISE)**: RADIUS 認証や Profiling、PassiveID によって獲得した IP-to-User-to-SGT 情報を `Session Directory Topic` にバブリッシュします。
3. **pxGrid Subscriber (WSA / FMC)**: `Session Directory Topic` をサブスクライブし、リアルタイムに自身の内部キャッシュテーブル（IP-to-User/SGT マッピング）を更新します。
4. **pxGrid Mitigation Client (FMC / WSA)**: 侵入検知等のイベント発生時、`ANC (Adaptive Network Control) Topic` に対して API リクエスト（例: Apply Quarantine）を発行します。

---

## ⚙ 動作シーケンス

Cisco ISE, FMC, WSA 間における pxGrid セッションの確立から、コンテクスト共有および ANC クアランティン発動までの詳細パケット処理シーケンスを解説します。

```text
+----------+             +----------+             +----------+             +----------+
| Endpoint |             |   ISE    |             |   FMC    |             |   WSA    |
+----+-----+             +----+-----+             +----+-----+             +----+-----+
     |                        |                        |                        |
     | --- 1. 802.1X Auth --->|                        |                        |
     |                        | --- 2. mTLS Handshake (TCP 8910) ------------------>|
     |                        |     (pxGrid Client Auth & Session Init)         |
     |                        |<--- 3. Subscribe "Session Directory" -------------|
     |                        |                                                 |
     |                        | --- 4. mTLS Handshake (TCP 8910) ---->|          |
     |                        |<--- 5. Subscribe "Session Directory" -|          |
     |                        |     & ANC Mitigation Topic              |          |
     |                        |                                         |          |
     |                        | --- 6. Publish Session Update --------->|          |
     |                        |     (IP: 10.1.1.50 = User: Alice, SGT: 10)      |
     |                        |                                                    |
     |                        | --- 7. Publish Session Update -------------------->|
     |                        |     (IP: 10.1.1.50 = User: Alice, SGT: 10)      |
     |                        |                                                    |
     |                        |                                         |          |
     | <===================== 8. Malicious Traffic / C2 Comm ========>|          |
     |                        |                                         | (FTD Event)
     |                        |<--- 9. ANC Request: Quarantine ---------|          |
     |                        |     (IP: 10.1.1.50, Action: QUARANTINE)|          |
     |                        |                                         |          |
     | <-- 10. RADIUS CoA ----|                                         |          |
     |     (ReAuth/Bounce)    |                                         |          |
     |                        | --- 11. Publish Session Update -------->|          |
     |                        |     (IP: 10.1.1.50 = SGT: 255/Quarantine)       |
     |                        |                                                    |
     |                        | --- 12. Publish Session Update ------------------->|
     |                        |     (IP: 10.1.1.50 = SGT: 255/Quarantine)      |
```

### シーケンス詳細手順

1. **端末認証と ISE セッション作成**: エンドポイントが 802.1X 認証または MAB 認証に成功すると、ISE PSN 上に IP アドレス (`10.1.1.50`)、ユーザー名 (`Alice`)、SGT (`10: Employees`) を含む認証セッションが作成されます。
2. **pxGrid mTLS セッションの確立**: FMC および WSA は起動時（または接続設定時）に ISE pxGrid Controller (TCP 8910) に対し mTLS ハンドシェイクを開始します。両者が相互の Root CA 証明書を信頼し、認証が成功すると WebSocket トンネルが維持されます。
3. **トピック購読 (Subscription)**: FMC および WSA は `Session Directory` トピックを購読申請します。初回接続時に、ISE は現在アクティブな全セッション情報のバルク同期（Bulk Session Download）をクライアントへ配信します。
4. **リアルタイムコンテクスト配信**: 端末の認証・接続状態の変化（例: 新規ログイン、IP アドレス変更、ログアウト）が発生するたび、ISE は delta 更新メッセージを WebSocket 経由で FMC と WSA に即座にプッシュ配信します。
5. **FMC/WSA ポリシーの適用**: WSA は受取ったユーザー名/SGT 情報に基づき Web アクセスポリシーを適用します。FMC は受取った IP-to-User/SGT マッピングを基に Access Control Policy (ACP) をリアルタイム評価し、トラフィックを制御・ログ記録します。
6. **脅威発生と ANC 隔離**: 端末がマルウェア通信を発生させ、FMC (FTD) がこれを高度な脅威イベントとして検知した場合、FMC は pxGrid `ANC Topic` を経由して ISE に `Apply Quarantine` リクエストを送信します。
7. **RADIUS CoA によるネットワーク遮断**: ISE は ANC リクエストを受信すると、該当端末のネットワークアクセススイッチ/WLC に対し RADIUS CoA (Change of Authorization) を送信し、ポートBounce、閉塞 VLAN 変更、または Quarantine SGT (SGT 255) への動的変更を適用して端末を完全に隔離します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、pxGrid 統合は「単なる設定確認」ではなく、複数機器（ISE, WSA, FMC）にまたがる統合コンフィグレーション・相互認証・トラブルシューティング問題として高頻度で出題されます。

### Blueprintで重要なポイント

* **証明書チェーンの完全性 (Certificate Trust Chain)**: ISE pxGrid Node、FMC、WSA の3者間における Mutual TLS 認証の正常性。証明書の CN/SAN（FQDN）、EKU (Client/Server Authentication)、およびルート/中間 CA の Trust 設定。
* **pxGrid Client の手動承認 (Client Approval)**: ISE 上で pxGrid クライアントからの接続リクエストを手動で Approve（承認）する手順の理解（Auto-Approve オプションが無効な場合）。
* **FMC / WSA への SGT / アイデンティティ マッピングの反映**: ISE から受信した SGT や AD ユーザー名が FMC / WSA のアクセスポリシーオブジェクトとして正しく参照・選択可能かどうかの確認。
* **Adaptive Network Control (ANC) ポリシー構成**: FMC から ISE ANC を呼び出すための ISE 側 ANC Policy / Exception 設定、および FMC 側 Remediations (Mitigation) 設定。

### ラボ試験で設定させられそうな内容

1. **ISE 内部 CA (Internal CA) を用いた FMC / WSA pxGrid 証明書の発行と導入**:
   * ISE の Certificate Signing Request (CSR) 機能または内部 CA サービスを用いて pxGrid 用 Client/Server 証明書を発行し、FMC および WSA にインポートする構成。
2. **pxGrid Node の有効化と persona 設定**:
   * ISE 管理画面から `pxGrid` Persona を有効化し、サービスプロセスが正常起動することを確認する設定。
3. **FMC の Identity Source として ISE pxGrid をインテグレーション**:
   * FMC GUI (`Integration > Identity Sources > 3rd Party Integrations > ISE`) にて pxGrid Server IP/FQDN、CA 証明書、クライアント証明書を設定し、接続ステータスを `Connected` にする設定。
4. **WSA の Identity Service (pxGrid) 統合**:
   * WSA GUI (`System Administration > Identity Services Engine`) にて pxGrid 接続を有効化し、Transparent User Identification プロファイルを作成してアクセスポリシーを定義する設定。
5. **FMC Correlation Policy / Remediation による自動クアランティン**:
   * 特定の Security Event (例: Intrusion Event High Criticality) 発生時に、ISE ANC サービスを呼び出して対象端末の MAC/IP を Quarantine 状態に推移させる Correlation Rule と Remediation の連携設定。

### よくある設定ミス

* **証明書の EKU (Extended Key Usage) 不足**: pxGrid 用証明書に `Client Authentication` (1.3.6.1.5.5.7.3.2) および `Server Authentication` (1.3.6.1.5.5.7.3.1) の両方の EKU が付与されていないため、mTLS ハンドシェイクが `SSL Handshake Failure` で失敗する。
* **pxGrid Client が ISE 上で Pending 状態のまま放置**: FMC や WSA で設定を完了しても、ISE の `Administration > pxGrid Services > Clients` 画面で承認 (Approve) していないため、トピックの購読が開始されない。
* **FQDN の名前解決失敗**: pxGrid 証明書の Subject (CN/SAN) に記載された FQDN が ISE, FMC, WSA 間で相互に DNS 解決できないため、TLS 接続が拒否される。
* **ISE 側 ANC サービスの未有効化**: FMC から ANC クアランティンを発行しても、ISE の `Work Centers > Adaptive Network Control` で ANC サービス自体が有効化（Enable）されていないため、API エラーが返却される。

---

## 🛠 設定方法

Cisco ISE, FMC, WSA 間で pxGrid 統合を構成するための標準的な CLI および GUI 設定ステップです。

### 1. Cisco ISE 側での pxGrid & ANC サービス構成

#### Step 1.1: pxGrid Persona の有効化
1. ISE Admin GUI にログインし、`Administration > Deployment` へ移動。
2. pxGrid コントローラとして動作させるノードを選択し、`pxGrid` チェックボックスをオンにして `Save`。

#### Step 1.2: ANC (Adaptive Network Control) サービスの有効化とポリシー作成
1. `Work Centers > Adaptive Network Control > Settings` へ移動。
2. `Enable Adaptive Network Control Service` を有効化して `Save`。
3. `Work Centers > Adaptive Network Control > Policies` へ移動し `Add` をクリック。
   * Policy Name: `ANC_Quarantine`
   * Action: `Quarantine` (または `Shutdown` / `Port Bounce`)
   * `Save` をクリック。

#### Step 1.3: pxGrid 自動承認オプションの確認
1. `Administration > pxGrid Services > Settings` へ移動。
2. `Automatically approve new certificate-based accounts` の設定を確認（ラボ試験要件に応じてチェック、または手動承認を実施）。

---

### 2. Cisco FMC 側での ISE pxGrid インテグレーション構成

#### Step 2.1: ISE pxGrid サーバーのインポート
1. FMC Admin GUI にて `Integration > Identity Sources > Identity Services Engine` へ移動。
2. `+ Add` をクリックし、パラメータを入力:
   * **Name**: `ISE_pxGrid_Primary`
   * **Primary Node IP / FQDN**: `ise01.corp.local`
   * **pxGrid Server CA Certificate**: ISE pxGrid ルート CA 証明書を選択。
   * **MNT Server CA Certificate**: ISE MnT ルート CA 証明書を選択。
   * **FMC Identity Client Certificate**: FMC 用に発行された pxGrid クライアント証明書と秘密鍵をインポート。
3. `Save` をクリック後、接続テスト (`Test`) を実行し、`Connected` を確認。

#### Step 2.2: FMC Correlation Policy & ISE ANC Remediation の構成
1. `Policies > Correlation > Remediations > Modules` へ移動。
2. `Cisco ISE Mitigation` モジュールを追加し、ISE 接続情報を構成。
3. `Policies > Correlation > Remediations > Actions` へ移動し、Action 名 `ISE_Apply_Quarantine` を作成（Remediation Type: `Cisco ISE Mitigation`, Action: `Quarantine`）。
4. `Policies > Correlation > Rule Management` で条件ルール（例: IPS High Event 検出）を作成。
5. `Policies > Correlation > Policy Management` にてポリシーを作成し、ルールと Remediation Action を紐付けて有効化。

---

### 3. Cisco WSA 側での ISE pxGrid インテグレーション構成

#### Step 3.1: ISE pxGrid サービスの有効化
1. WSA GUI にて `System Administration > Identity Services Engine` へ移動。
2. `Edit Settings` をクリックし、`Enable ISE Service` チェックボックスをオン。
3. パラメータの入力:
   * **ISE Hostname / IP**: `ise01.corp.local`
   * **pxGrid Client Name**: `WSA_pxGrid_Client`
   * **Client Certificate**: WSA 用 pxGrid クライアント証明書をアップロード。
   * **ISE Root CA Certificate**: ISE ルート CA 証明書をアップロード。
4. `Submit and Commit Changes` をクリック。

#### Step 3.2: WSA Transparent Identification Profile の作成
1. WSA GUI `Web Security Manager > Identification Profiles` へ移動。
2. `Add Profile` をクリック。
   * **Profile Name**: `ISE_pxGrid_ID_Profile`
   * **Identification Method**: `Transparently identify users with Cisco ISE / CDA`
   * **ISE/CDA Transparence Settings**: pxGrid 経由で取得したユーザー/SGT 情報を識別子として選択。
3. `Submit and Commit Changes` を完了。

---

## 🔍 検証コマンド

各デバイスにおける pxGrid 接続状態およびセッション情報の確認用コマンド一覧です。

| 目的 | コマンド / 確認場所 | 期待される出力 / 確認ポイント |
| --- | --- | --- |
| **ISE pxGrid ステータス** | `show application status ise` (ISE CLI) | `pxGrid Server` が `running` ステータスであること。 |
| **ISE pxGrid クライアント一覧** | `Administration > pxGrid Services > Clients` (ISE GUI) | FMC / WSA クライアントが `Approved` かつ `Online` 状態であること。 |
| **ISE ANC 割り当て状態** | `Work Centers > Adaptive Network Control > Endpoint Policy Access` | 対象端末（MAC/IP）に `ANC_Quarantine` ポリシーが適用されていること。 |
| **FMC ISE 接続ステータス** | `Integration > Identity Sources` (FMC GUI) | Status 表示が `Green (Connected)` となっていること。 |
| **FMC ユーザーキャッシュ確認** | `show identity-user all` (FTD CLI) | ISE から転送された IP-to-User / SGT マッピングがテーブルに保持されていること。 |
| **FMC pxGrid ログ確認** | `tail -f /var/log/sf/identity/sfid.log` (FMC Shell) | `pxGrid connection established` および `Session Download completed` ログ。 |
| **WSA pxGrid ステータス** | `useridentitystatus` (WSA CLI) | ISE pxGrid 接続が `Connected` であり、アクティブユーザー数がカウントされていること。 |
| **WSA pxGrid ログ表示** | `tail pxgrid_logs` (WSA CLI) | Session Topic からの IP-to-User 受信および SGT 同期ログ。 |

---

## 🚨 トラブルシュート

pxGrid 連携で頻発するトラブル原因、確認コマンド、および対処方法をまとめます。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **FMC / WSA で pxGrid 接続が `Disconnected` / `Failed` になる** | Mutual TLS ハンドシェイク失敗。CA 証明書の未信頼、SAN 名不一致、または EKU の不足。 | `tail -f /var/log/sf/identity/sfid.log` (FMC), `tail pxgrid_logs` (WSA), ISE `pxgrid-server.log` | ISE ルート CA を FMC/WSA に、FMC/WSA の CA を ISE に相互登録。証明書の EKU に Server/Client Auth が含まれているか確認。 |
| **FMC/WSA 側で接続成功するが SGT / ユーザー名が学習されない** | ISE 上で pxGrid クライアントが `Pending` 状態。または Topic 権限 (Session Directory) が未付与。 | ISE GUI `Administration > pxGrid Services > Clients` | ISE GUI 上で対象クライアントのチェックボックスをオンにし `Approve` をクリック。必要に応じて `Session` グループ権限をアタッチ。 |
| **FMC から ANC Quarantine を発行しても ISE で動作しない** | ISE で ANC サービスが未有効化。または FMC Mitigation Module の共通鍵/証明書ミスマッチ。 | ISE `Work Centers > Adaptive Network Control > Settings`, ISE `anc.log` | ISE 上で `Enable Adaptive Network Control Service` をオンにする。FMC 側 Mitigation モジュール設定を再検証。 |
| **IP アドレス解決が遅延・旧ユーザー情報が残留する** | ネットワークでの IP 再割り当て時に WSA/FMC キャッシュの Inactivity Timeout が不適切。 | `show identity-user all` (FTD CLI), WSA `useridentitystatus` | WSA/FMC の Identity Cache Timeout を短縮設定。ISE 側の Session Purge Timer を確認。 |
| **DNS 名前解決エラーで pxGrid 接続が確立できない** | ISE, FMC, WSA 間で証明書 Common Name (CN/SAN) の FQDN が相互に名前解決不可。 | `nslookup <FQDN>` (各デバイス CLI) | 各デバイスの DNS サーバー設定を確認し、正引き/逆引き A レコードを DNS サーバーに登録。 |


## ⚠ 制限事項

pxGrid 統合運用における主要な制限事項およびバージョン/ライセンス上の留意点です。

* **証明書要件の厳格化**: pxGrid 2.0 では mutual TLS が必須です。証明書の `Subject Alternative Name (SAN)` にノードの FQDN および IP アドレスが含まれていない場合、または EKU に `Client Authentication` と `Server Authentication` が両方含まれていない場合、接続が拒否されます。
* **セッション キャッシュ制限**: FMC および WSA 内部の IP-to-User/SGT キャッシュ容量には制限があります（デバイスのハードウェアスペック/プラットフォームモデルに依存）。大規模環境では ISE 側でフィルタリングルールを適用し、必要な SGT または IP サブネットのみをパブリッシュする設計が必要です。
* **ノードの冗長性と Failover の挙動**: pxGrid Controller (ISE) は Active/Standby 冗長構成をサポートしますが、Active ノード障害時の Failover 発生中、FMC / WSA は再接続試行メッセージを出力し、数秒〜数十秒のパブリッシュ遅延が発生する場合があります。
* **ライセンス要件**:
  * **Cisco ISE**: pxGrid 機能および ANC (Adaptive Network Control) 機能の利用には、ISE **Advantage** ライセンス（旧 Apex ライセンス）が必要です。
  * **Cisco FMC**: ISE 統合および SGT/User アクセス制御ルール機能には **Target Record / User License** が適用されます。
  * **Cisco WSA**: Identity Services / pxGrid 連携機能には **WSA Identity Software Feature** ライセンスが有効である必要があります。

---

## 🔄 他技術との関連

pxGrid はネットワーク全体のエコシステムを結ぶ基盤技術であり、多くの安全制御技術と密接に連携します。

* **802.1X / MAB / CWA**: ネットワークアクセス層で発生した端末認証コンテクスト（User, MAC, IP, SGT）の一次発生源であり、pxGrid を介して上位の NGFW / WSA に伝搬されます。
* **Cisco TrustSec (SGT & SXP)**: ISE 上で割り当てられた SGT (Security Group Tag) 情報を pxGrid 経由で FMC や WSA に直接通知し、SXP (Security Group Tag Exchange Protocol) ピアリングを組むことなく、NGFW 上で SGT ベースの Access Control Policy を適用可能にします。
* **Adaptive Network Control (ANC)**: 脅威検知に応答して端末のネットワーク権限を変更するメカニズム。FMC などの第三者機器から pxGrid 経由で `Quarantine` や `Unquarantine` コールを実行します。
* **Cisco Stealthwatch (Secure Network Analytics)**: pxGrid 経由で ISE からセッションデータを受信し、フローデータ (NetFlow/IPFIX) にユーザー名や SGT をマッピングして高度なアノマリ検知（Behavioral Analytics）を実施します。

---

## 🧩 比較表

pxGrid 統合と、従来の統合アプローチ（CDA, RADIUS Accounting スヌーピング, Direct LDAP）の比較です。

| 比較項目 | pxGrid 2.0 (ISE 連携) | Context Directory Agent (CDA) | RADIUS Accounting Snooping | Direct Active Directory LDAP |
| --- | --- | --- | --- | --- |
| **アーキテクチャ** | Pub/Sub型 WebSockets API | AD 監査ログ監視（WMI/WinRM） | RADIUS パケット監視 | オンデマンド LDAP クエリ |
| **提供情報** | User, IP, MAC, SGT, Profile, ANC | IP-to-User マッピングのみ | IP-to-MAC / VLAN マッピング | ユーザーグループ属性のみ |
| **双方向制御 (Mitigation)** | **可能** (ANC Quarantine) | 不可 (一方向通知のみ) | 不可 (一方向通知のみ) | 不可 |
| **リアルタイム性** | **極めて高い** (即時 WebSocket) | 中〜高 (AD イベントログ依存) | 高 (RADIUS パケット依存) | 低 (オンデマンド遅延) |
| **暗号化・セキュリティ** | mTLS 認証・TLS 1.2/1.3 | Cleartext / NetBIOS / WMI | RADIUS Shared Secret | LDAPS / TLS |
| **拡張性 / 柔軟性** | 非常に高い (オープン規格) | 低い (AD 依存・非推奨化) | 中程度 | 低い (負荷増大) |

---

## 💡 ベストプラクティス

Cisco が推奨する pxGrid 統合設計および運用のポイントです。

1. **ISE 内部 CA (Internal CA) の活用、または統合エンタープライズ PKI の利用**:
   * pxGrid 証明書の発行には ISE 内部 PKI サービスを利用することで、証明書チェーン管理と EKU 設定の自動化が図れ、トラブルを防止できます。外部 PKI を使用する場合は、SAN (DNS Name & IP) と EKU (`ClientAuth` + `ServerAuth`) を厳格に記述します。
2. **pxGrid Node の専用化 (Dedicated pxGrid Persona)**:
   * 10,000 エンドポイントを超える大中規模環境では、PSN (Policy Service Node) の処理負荷を軽減するため、独立した Dedicated pxGrid ノードを展開することを推奨します。
3. **DNS 逆引き / 正引き A レコードの完全性確保**:
   * ISE, FMC, WSA のすべてのノードについて、DNS サーバー上に完全修飾ドメイン名 (FQDN) の正引き・逆引き A レコードをあらかじめ登録してください。
4. **ISE クライアント自動承認 (Auto-Approve) の運用管理**:
   * 実稼働環境ではセキュリティ向上のため手動承認 (Manual Approval) を基本とし、試験環境や大量自動展開時のみ Auto-Approve を一時的かつ選択的に有効化します。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な pxGrid 設定・連携演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: ISE pxGrid Persona の有効化と pxGrid 用証明書のインポート

#### 問題
Cisco ISE (`10.1.1.100`) において、pxGrid サービス（Persona）を有効化し、外部 PKI から発行された Client/Server 認証用証明書を pxGrid サービスにバインドしなさい。

#### 要件
* ノード `ise01.corp.local` で `pxGrid` Persona を有効化すること。
* pxGrid 用証明書の Friendly Name を `pxGrid_Cert` とし、EKU に `Client Authentication` および `Server Authentication` を含めること。
* `pxGrid` サービス用 Trusted Port での相互認証を準備すること。

#### 設定例 (ISE GUI & CLI 手順)

1. **pxGrid Persona 有効化**:
   * `Administration > Deployment > ise01.corp.local` を開く。
   * `pxGrid` チェックボックスをオンにし `Save` をクリック。
2. **証明書の生成およびバインド**:
   * `Administration > System > Certificates > Certificate Management > Certificate Signing Requests` へ移動。
   * `Generate Certificate Signing Requests (CSR)` を選択。
   * Usage: `pxGrid`, SAN: `DNS:ise01.corp.local, IP:10.1.1.100` を指定し CSR を生成。
   * CA から署名された証明書 (`pxGrid_Cert.pem`) を `Bind Certificate` よりインポート。
   * Friendly Name: `pxGrid_Cert`, Usage: `pxGrid` を選択して `Save`。

```bash
! --- ISE CLI でのサービス正常性確認 ---
show application status ise | inc pxGrid
```

#### 検証方法
1. ISE CLI にて `show application status ise` を実行し、`pxGrid Server` が `running` であることを確認。
2. GUI `Administration > System > Certificates` にて `pxGrid_Cert` の Status が `Enabled` かつ Usage に `pxGrid` が付与されていることを確認。

---

### サンプル 2: FMC 上での ISE pxGrid インテグレーション構成

#### 問題
Cisco FMC (`10.1.1.200`) において、ISE (`10.1.1.100`) を Identity Source として登録し、pxGrid トンネル通信を確立させなさい。

#### 要件
* pxGrid Server IP: `10.1.1.100`, FQDN: `ise01.corp.local`。
* FMC 側の pxGrid Client 名を `FMC_pxGrid_Client` とすること。
* ISE ルート CA 証明書および FMC クライアント証明書をインポートし、テスト接続で成功すること。

#### 設定例 (FMC GUI 手順)

1. `Objects > Object Management > PKI > Trusted CAs` にて ISE ルート CA 証明書をインポート（Name: `ISE_Root_CA`）。
2. `Objects > Object Management > PKI > Internal Certs` にて FMC クライアント証明書と秘密鍵をインポート（Name: `FMC_pxGrid_Cert`）。
3. `Integration > Identity Sources > Identity Services Engine` へ移動し `+ Add` を選択:
   * **Name**: `ISE_Primary`
   * **Primary Node IP/FQDN**: `10.1.1.100`
   * **pxGrid Server CA Certificate**: `ISE_Root_CA`
   * **MNT Server CA Certificate**: `ISE_Root_CA`
   * **FMC Identity Client Certificate**: `FMC_pxGrid_Cert`
4. `Save` をクリックし、`Test` ボタンを押下。

#### 検証方法
1. FMC GUI にて接続ステータスが `Connected (Green)` に変わることを確認。
2. FMC Shell にて `tail -f /var/log/sf/identity/sfid.log` を実行し、`pxGrid Session Connection established successfully` を確認。

---

### サンプル 3: ISE 上での pxGrid クライアント手動承認 (Client Approval)

#### 問題
Cisco ISE において、未承認状態 (Pending) にある FMC pxGrid クライアント (`FMC_pxGrid_Client`) の接続を手動で承認し、`Session Directory` トピックの購読権限を付与しなさい。

#### 要件
* 自動承認機能（Auto-Approve）は無効のままとすること。
* クライアント `FMC_pxGrid_Client` を Approve し、Group `Session` 権限を保持させること。

#### 設定例 (ISE GUI 手順)

1. `Administration > pxGrid Services > Settings` を開き、`Automatically approve new certificate-based accounts` が **オフ** であることを確認。
2. `Administration > pxGrid Services > Client Management > Clients` へ移動。
3. リストから Client Name `FMC_pxGrid_Client` (Status: `Pending`) を探す。
4. 対象クライアントのチェックボックスをオンにし、画面上部の `Group` に `Session` が割り当てられていることを確認の上、`Approve` をクリック。
5. Client Status が `Approved` に推移したことを確認。

#### 検証方法
1. ISE GUI 上で `FMC_pxGrid_Client` の Status が `Approved` かつ `Online` と表示されることを確認。
2. FMC 側の `sfid.log` にて `Subscription to Session Directory succeeded` のログ出力を確認。

---

### サンプル 4: Cisco WSA での ISE pxGrid 統合と Transparent Identity Profile 構築

#### 問題
Cisco WSA (`10.1.1.150`) において、ISE (`10.1.1.100`) から pxGrid 経由で受信した IP-to-User マッピング情報を利用した Transparent Identification Profile を構築しなさい。

#### 要件
* WSA で ISE pxGrid サービスを有効化し、Client 名を `WSA_pxGrid_Client` とすること。
* Identification Profile `ISE_Identity_Profile` を作成し、プロキシ認証ダイアログを出さずにユーザー識別を行うこと。

#### 設定例 (WSA GUI & CLI 手順)

1. **WSA pxGrid サービス設定 (GUI)**:
   * `System Administration > Identity Services Engine` へ移動し `Edit Settings`。
   * `Enable ISE Service` にチェック。
   * ISE Hostname: `ise01.corp.local`, Client Name: `WSA_pxGrid_Client`。
   * Client Certificate および ISE Root CA Certificate をアップロード。
   * `Submit and Commit Changes` を実行。
2. **Identification Profile 設定 (GUI)**:
   * `Web Security Manager > Identification Profiles > Add Profile`。
   * Profile Name: `ISE_Identity_Profile`
   * Identification Method: `Transparently identify users with Cisco ISE / CDA`
   * `Submit and Commit Changes` を実行。

```bash
! --- WSA CLI でのステータス確認 ---
useridentitystatus
```

#### 検証方法
1. WSA CLI にて `useridentitystatus` を実行し、pxGrid Connection Status が `Connected` であることを確認。
2. クライアント PC から Web トラフィックを発生させ、WSA CLI `tail accesslogs` にて ログオンユーザー名がプロキシログに自動付与されていることを確認。

---

### サンプル 5: FMC Access Control Policy における ISE SGT 条件フィルタリング

#### 問題
Cisco FMC において、ISE から pxGrid 経由で動的同期された Security Group Tag (`SGT 10: Finance`) を持つ端末からの データセンター Server Subnet (`10.2.0.0/24`) 宛て通信のみを許可する Access Control Policy ルールを構成しなさい。

#### 要件
* Access Control Policy 名を `Corp_ACP` とする。
* Rule Name: `Allow_Finance_SGT_to_DC`
* Source SGT: `Finance (SGT 10)`、Destination Subnet: `10.2.0.0/24`、Action: `Allow`。
* 他の SGT から同サブネット宛て通信は拒否すること。

#### 設定例 (FMC GUI 手順)

1. `Policies > Access Control > Corp_ACP` を開き `Add Rule` をクリック。
2. ルール パラメータの設定:
   * Name: `Allow_Finance_SGT_to_DC`
   * Action: `Allow`
   * **Source SGT**: タブ `Security Group Tag` を選択し、リストから `Finance (SGT 10)` を選択。
   * **Destination Networks**: `10.2.0.0/24` オブジェクトを指定。
3. `Add` をクリックし、ルールの順序を上位に配置。
4. ポリシーを保存 (`Save`) し、FTD デバイスへデプロイ (`Deploy`)。

#### 検証方法
1. FTD CLI にて `show identity-user all` および `show system support platform SXP-bindings` (または pxGrid セッションメモリ) を実行し、`192.168.10.50` が `SGT 10` としてマッピングされていることを確認。
2. 該当端末から `10.2.0.10` 宛て通信を発生させ、FMC Event Viewer にて `Allow_Finance_SGT_to_DC` ルールにヒットし許可されていることを検証。

---

### サンプル 6: FMC Correlation Policy と ISE ANC による自動 Quarantine 発動構成

#### 問題
Cisco FMC (FTD) が高リスクな侵入検知イベント (Intrusion Event: Priority High) を検出した際、ISE pxGrid `ANC (Adaptive Network Control)` サービスを自動呼出しし、攻撃元 IP アドレスを Quarantine 状態へ移行させる自動防御ポリシーを構成しなさい。

#### 要件
* ISE 側で ANC Policy `ANC_Quarantine` (Action: Quarantine) が作成済みであること。
* FMC 側に ISE Mitigation Remediation Action `Apply_ISE_Quarantine` を定義すること。
* Rule 名 `High_Intrusion_Event` にマッチした際、即座に Remediation をトリガーすること。

#### 設定例 (FMC GUI 手順)

1. **Remediation Action の作成**:
   * `Policies > Correlation > Remediations > Modules` にて `Cisco ISE Mitigation` を選択しインスタンス設定。
   * `Policies > Correlation > Remediations > Actions` にて `Add` をクリック。
   * Name: `Apply_ISE_Quarantine`, Remediation Type: `Cisco ISE Mitigation`, Action: `Quarantine`。
2. **Correlation Rule の定義**:
   * `Policies > Correlation > Rule Management > Create Rule`。
   * Name: `High_Intrusion_Event`
   * If: `an intrusion event occurs` and `Priority is equal to high`。
3. **Correlation Policy の紐付けと有効化**:
   * `Policies > Correlation > Policy Management > Create Policy`。
   * Name: `Auto_Quarantine_Policy`
   * Add Rule: `High_Intrusion_Event` を追加し、`Responses` に `Apply_ISE_Quarantine` を割り当て。
   * ポリシーのトグルを `Active` (有効) に変更して保存。

#### 検証方法
1. テスト攻撃通信を発生させて FTD で High Priority 侵入検知イベントを発生させる。
2. ISE GUI `Work Centers > Adaptive Network Control > Endpoint Policy Access` を確認し、攻撃元 IP/MAC アドレスに `ANC_Quarantine` ポリシーが割り当たったことを確認。
3. スイッチ/WLC 側で RADIUS CoA が発行され、端末がクアランティン VLAN へ隔離されることを検証。

---

### サンプル 7: WSA における SGT ベースの Web カテゴリ制御と帯域制限

#### 問題
Cisco WSA において、ISE pxGrid から取得した `SGT 15: Contractors` に所属するユーザー端末に対し、ソーシャル ネットワーク カテゴリの閲覧を遮断し、全体のアクセス帯域を 1 Mbps に制限するポリシーを構築しなさい。

#### 要件
* WSA Identification Profile `Contractor_ID_Profile` で `SGT 15` を指定すること。
* Access Policy `Contractor_Access_Policy` にて URL Category `Social Networking` を Block に設定すること。
* Bandwidth Limiting にて Maximum Bandwidth を `1000 kbps` に設定すること。

#### 設定例 (WSA GUI 手順)

1. **Identification Profile 作成**:
   * `Web Security Manager > Identification Profiles > Add Profile`。
   * Name: `Contractor_ID_Profile`
   * Identification Method: `Transparently identify users with Cisco ISE / CDA`
   * Security Group Tag (SGT): `15` を追加して保存。
2. **Access Policy 作成**:
   * `Web Security Manager > Access Policies > Add Policy`。
   * Policy Name: `Contractor_Access_Policy`
   * Identification Profile: `Contractor_ID_Profile` を選択。
   * URL Filtering: `Social Networking` を `Block` に変更。
   * Bandwidth Limiting: `Custom Settings` を有効化し、`1000` kbps を指定。
3. `Submit and Commit Changes` を実行。

#### 検証方法
1. `SGT 15` の端末から `https://www.facebook.com` へアクセスし、WSA でブロック画面が表示されることを確認。
2. 他の許可サイトアクセス時に、通信速度が 1 Mbps 以下に制限されていることを検証。

---

### サンプル 8: pxGrid Failover 構成 (Active/Standby ISE pxGrid Nodes)

#### 問題
2 台の Cisco ISE ノード (`ise01.corp.local: 10.1.1.100` および `ise02.corp.local: 10.1.1.101`) による pxGrid 高可用性構成（Active/Standby）を構築し、FMC 側で Primary および Secondary pxGrid Node を登録しなさい。

#### 要件
* FMC に Primary Node (`10.1.1.100`) および Secondary Node (`10.1.1.101`) を設定すること。
* Primary 障害時に自動的に Secondary ノードへ failover すること。

#### 設定例 (ISE & FMC GUI 手順)

1. **ISE 側設定**:
   * `ise01` および `ise02` の両方で `pxGrid` Persona を有効化。
2. **FMC GUI 設定**:
   * `Integration > Identity Sources > Identity Services Engine` へ移動。
   * ISE 登録画面を開き:
     * **Primary Node IP/FQDN**: `ise01.corp.local` (`10.1.1.100`)
     * **Secondary Node IP/FQDN**: `ise02.corp.local` (`10.1.1.101`)
     * 両ノードの Server CA Certificate を選択。
   * `Save` をクリック。

#### 検証方法
1. FMC GUI にて Primary Node Status が `Connected` であることを確認。
2. `ise01` の pxGrid サービスを停止 (`application stop ise pxgrid`) し、FMC ログ `sfid.log` にて Failover が検出され Secondary Node (`ise02`) への再接続が成功することを確認。

---

### サンプル 9: FMC から ISE ANC Unquarantine (リストア) アクションの設定と検証

#### 問題
以前 クアランティン（Quarantine）された端末の安全が確認されたため、FMC の Correlation Remediation を使用して、ISE に対し `Unquarantine` (リストア) アクションを発行し、通常のネットワークアクセス権限へ復元しなさい。

#### 要件
* FMC に Remediation Action `Apply_ISE_Unquarantine` (Action: Unquarantine) を作成すること。
* 手動（Manual Execution）または特定イベント解除時に実行できる環境を整えること。

#### 設定例 (FMC GUI 手順)

1. `Policies > Correlation > Remediations > Actions` へ移動。
2. `Add` をクリックしパラメータを設定:
   * Name: `Apply_ISE_Unquarantine`
   * Remediation Type: `Cisco ISE Mitigation`
   * Action: `Unquarantine`
3. `Save` をクリック。
4. `Analysis > Events > Intrusion Events` または `Correlation Events` 画面にて、対象端末のイベント詳細を開き、`Remediation` メニューから `Apply_ISE_Unquarantine` を手動実行。

#### 検証方法
1. ISE GUI `Work Centers > Adaptive Network Control > Endpoint Policy Access` を確認し、対象 IP/MAC の ANC ポリシー割当が解除（Clear）されたことを確認。
2. スイッチ/WLC 側で RADIUS CoA が発行され、端末が通常のデータ VLAN / SGT に復元したことを検証。

---

### サンプル 10: ISE pxGrid / FMC / WSA 間の証明書トラブルシューティングと再バインド

#### 問題
FMC と ISE 間の pxGrid 接続が `SSL Handshake Failure` エラーで切断された。証明書エラーの原因を特定し、両者間で正しい信頼関係を再構築しなさい。

#### 要件
* FMC 側のログから失敗の原因（EKU 不足または Root CA 未信頼）を特定すること。
* 修正した証明書を再発行・インポートし、pxGrid 接続を復旧させること。

#### 設定例 / トラブルシューティング手順

```bash
! --- FMC Shell でのエラーログ抽出 ---
tail -n 50 /var/log/sf/identity/sfid.log | grep -i ssl
```

1. **原因特定**:
   * ログに `SSL alert number 48: unknown CA` または `certificate verify failed` が出力されている場合、FMC 側 `Trusted CAs` に ISE の Root CA（または中間 CA）が登録されていない。
2. **修復手順**:
   * ISE GUI `Administration > System > Certificates > Trusted Certificates` より ISE Root CA をエクスポート。
   * FMC GUI `Objects > Object Management > PKI > Trusted CAs` にて同 Root CA をインポート。
   * FMC pxGrid 設定画面で `Test` ボタンを押下し、`Connected` となることを確認。

#### 検証方法
1. FMC `sfid.log` に `pxGrid mTLS handshake succeeded` のメッセージが出力されることを確認。
2. ISE GUI `Administration > pxGrid Services > Clients` にて FMC の Status が `Online` に復帰することを検証。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を想定した実践的な試験問題と詳細解説です。

---

### 問題 1 (コンフィグ読解・診断)

Cisco ISE 上で `Administration > pxGrid Services > Clients` 画面を確認したところ、新規追加した Cisco WSA クライアントのステータスが `Pending` と表示されており、WSA 側のログには `Session Directory topic subscription failed: Access Denied` が記録されている。この問題の主な原因と対処方法として最も適切なものはどれか。

A. WSA 側の証明書に `Server Authentication` EKU が含まれていないため、mTLS ハンドシェイクが拒否されている。
B. ISE 側で pxGrid クライアントの自動承認機能 (Auto-Approve) が無効化されており、管理者が ISE GUI 上で対象クライアントを `Approve` していない。
C. WSA 側の Identification Profile 設定において、Active Directory LDAP 接続が有効化されていない。
D. ISE の Policy Service Node (PSN) で RADIUS サービスが停止している。

**正解**: B

**解説**:
pxGrid クライアント（WSA や FMC など）が ISE と mTLS ハンドシェイクを成功させた後、ISE 側で `Auto-Approve` オプションがオフになっている場合、クライアントアカウントは一時的に `Pending`（承認待ち）状態となります。この状態ではクライアントは認証されていますが、トピック（`Session Directory` 等）の購読権限が与えられないため Access Denied エラーとなります。管理者が ISE GUI (`Administration > pxGrid Services > Clients`) で対象クライアントを選択し `Approve` をクリックすることで解消します。

---

### 問題 2 (トラブルシューティング・証明書)

FMC と ISE 間の pxGrid 統合を構成中、FMC の `sfid.log` に `SSL alert number 46: certificate unknown / bad certificate` が出力され、pxGrid 接続が確立できない。ISE 側の pxGrid 用証明書は第三者認証機関 (CA) から発行されている。この問題の根本原因として考えられるものを2つ選びなさい。

A. FMC 側の `Trusted CAs` オブジェクトに、ISE の pxGrid 証明書を署名した CA チェーン（ルート/中間 CA）が追加されていない。
B. ISE 側の `pxGrid` Persona が無効化されている。
C. ISE pxGrid 証明書の EKU (Extended Key Usage) に `Client Authentication` または `Server Authentication` が欠落している。
D. FMC と ISE 間で TACACS+ 共有鍵が一致していない。

**正解**: A, C

**解説**:
Mutual TLS (mTLS) における SSL Alert 46 / Certificate Unknown または Bad Certificate エラーは、提示された証明書自体の検証失敗、または証明書プロファイル（EKU 等）の不整合により発生します。具体的には、(1) 受信側（FMC）が送信側（ISE）の証明書を発行した Root/Intermediate CA を信頼していない（Trusted CAs 未登録）、あるいは (2) 証明書の Extended Key Usage (EKU) に pxGrid 通信に必要な `Client Authentication` と `Server Authentication` の両方の用途が指定されていないことが原因となります。

---

### 問題 3 (Design / アーキテクチャ)

大規模エンタープライズネットワークにおいて、Cisco ISE、Cisco FMC、Cisco WSA を pxGrid 2.0 で統合設計する際のベストプラクティスとして**誤っている**記述はどれか。

A. pxGrid 2.0 は WebSocket および REST API 上で動作し、相互認証のため mutual TLS (mTLS) 通信を使用する。
B. ISE ノードの負荷を分散・最適化するため、大規模環境では Dedicated pxGrid Persona ノードをデプロイすることが推奨される。
C. FMC が ISE ANC (Adaptive Network Control) サービスを利用して脅威端末を Isolation する場合、ISE 側で Advantage ライセンスが必要となる。
D. WSA は pxGrid 経由で ISE からユーザーマッピングを受信できるが、SGT (Security Group Tag) 情報を基にした Web アクセスポリシーの評価はサポートされない。

**正解**: D

**解説**:
記述 D は誤りです。Cisco WSA は pxGrid を介して ISE から IP-to-User マッピング情報だけでなく、SGT (Security Group Tag) 情報もリアルタイムに受信し、Identification Profile および Access Policy にて SGT を条件とした Web フィルタリングや帯域制御を適用することが完全にサポートされています。A, B, C の記述はすべて正しい設計ベストプラクティスです。

---

### 問題 4 (実装・ANC Quarantine)

FMC が Intrusion Event を検知した際に ISE を経由して該当端末を即座にネットワークから遮断（Quarantine）させる自動防御連携を実装する手順として、正しい順序で構成されているものはどれか。

1. FMC で ISE Mitigation Remediation Module / Action (`Quarantine`) を定義する。
2. ISE の `Work Centers > Adaptive Network Control` にて ANC サービスを有効化し、`Quarantine` ポリシーを作成する。
3. FMC の Correlation Policy にて検知ルールと Remediation Action を紐付けて有効化する。
4. ISE 認可ポリシー (Authorization Policy) にて `Session:ANCPolicy EQUALS Quarantine` 時の拒否/隔離プロファイルを作成する。

A. 1 -> 2 -> 3 -> 4
B. 2 -> 4 -> 1 -> 3
C. 4 -> 2 -> 3 -> 1
D. 2 -> 1 -> 4 -> 3

**正解**: B

**解説**:
正しい設定シーケンスは以下の通りです:
1. まず ISE 側で ANC サービスを有効化し、ANC Policy (Quarantine) を定義する (Step 2)。
2. 次に ISE 認可ポリシーにて ANC Policy `Quarantine` が検出された際の動的処理（Quarantine VLAN や SGT 255 割り当て、dACL 適用等）を定義する (Step 4)。
3. FMC 側で ISE 連携モジュールおよび Remediation Action (Quarantine) を作成する (Step 1)。
4. 最後に FMC Correlation Policy で脅威ルールと Remediation Action を紐付けてアクティベートする (Step 3)。

---

### 問題 5 (トラブルシューティング・名前解決)

WSA の pxGrid ログに `Failed to connect to ise01.corp.local: Hostname resolution failed` というエラーメッセージが出力され、接続が確立できない。この障害を解決するために最も優先して実施すべき作業はどれか。

A. WSA の DNS サーバー設定を開き、`ise01.corp.local` の正引き A レコードが正常に解決できるかを確認・登録する。
B. ISE 側で RADIUS サービスポート (1812/1813) を開放する。
C. WSA 上で HTTP プロキシサービスを再起動する。
D. ISE の Active Directory ジョインを再実行する。

**正解**: A

**解説**:
エラーメッセージ `Hostname resolution failed` は、WSA が ISE の FQDN (`ise01.corp.local`) に対する IP アドレスの名前解決（DNS A レコード検索）に失敗していることを明示しています。pxGrid 2.0 では証明書の Common Name (CN/SAN) と完全一致する FQDN を使用して mTLS 接続を確立するため、双方のデバイス（ISE, WSA, FMC）で相互の FQDN が正しく DNS 解決できる必要があります。


## 🔗 参考リソース

Cisco 公式ドキュメントおよびシスコシステムズ提供の公開資料リンク集です。

* [Cisco ISE Administrator Guide - Configure Cisco pxGrid](https://www.cisco.com/)
* [Cisco Secure Firewall Management Center Configuration Guide](https://www.cisco.com/)
* [Cisco Web Security Appliance User Guide](https://www.cisco.com/)
* [Cisco Live On-Demand Library](https://www.ciscolive.com/)
* [Cisco Technical Notes - Troubleshoot pxGrid v2 on ISE](https://www.cisco.com/)
* [Cisco Validated Designs (CVD) - Security Design Zone](https://www.cisco.com/)

---

## 📝 補足（Notes）

### 1. pxGrid 1.0 (XMPP) と pxGrid 2.0 (WebSockets/REST) の決定的な違い
CCIE 試験において、過去資料では XMPP（ポート 5222）についての記述が見られますが、Cisco ISE 2.4 以降および 3.x の標準は **pxGrid 2.0 (WebSockets / REST API, ポート 8910)** です。pxGrid 2.0 ではクライアントが特定言語の固有ライブラリに依存せず、標準的な REST API と STOMP over WebSockets を使用して通信を行うため、ファイアウォール透過性と拡張性が格段に向上しています。

### 2. SGT 情報の伝播メカニズムにおける SXP と pxGrid の使い分け
* **SXP (Security Group Tag Exchange Protocol)**: ネットワークスイッチやルータ、ASA などのインフラ機器間で「IP-to-SGT」マッピングテーブルを TCP 249 Web ピアリングで伝播させるプロトコル。
* **pxGrid**: ISE から FMC や WSA などの上位アプリケーション/管理プラットフォームへ「User, MAC, IP, SGT, Profile」といった多次元のコンテクスト情報を一括配信するフレームワーク。FMC / WSA は SXP ピアリングを組むことなく、pxGrid を受信するだけで SGT オブジェクトを認識可能です。
