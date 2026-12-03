---
layout: default
title: 4.14-Identity-mapping
nav_order: 14
parent: 4.0-Identity-Management
---

# 4.0 Identity Management, Information Exchange, and Access Control
# 4.14 Identity Mapping on Cisco ASA, Cisco ISE, Cisco WSA, and Cisco FTD

Cisco ネットワーク セキュリティ アーキテクチャにおいて、アイデンティティ マッピング（Identity Mapping）は、IP アドレスという過渡的な識別子を「ユーザー名（User Name）」「所属グループ（Active Directory Group）」「セキュリティ グループ タグ（SGT: Security Group Tag）」といった永続的かつ文脈的（Contextual）な識別子に動的に紐付ける基盤技術です。Cisco Identity Services Engine (ISE) を中心とし、Cisco ASA (Adaptive Security Appliance)、Cisco FTD (Firepower Threat Defense) / FMC (Firepower Management Center)、および Cisco WSA (Web Security Appliance) が連携することで、暗黙的な IP ベースの制御から明示的なアイデンティティ ベースのアクセス制御（Identity-Aware Security）への昇格を実現します。

---

## 📘 概要

アイデンティティ マッピング機能は、ネットワーク上の端末・ユーザーの認証情報（802.1X, MAB, WebAuth などのアクティブ認証、または Active Directory ドメイン ログオン ログ、Syslog、WMI スヌーピングなどのパッシブ認証）を収集し、IP-to-User および IP-to-SGT のバインディング テーブルを生成・共有するメカニズムです。

### 機能概要

* **マルチ ソース アイデンティティ収集 (Multi-Source Identity Ingestion)**: Cisco ISE は、802.1X/MAB などの RADIUS 認証イベントに加え、PassiveID 機能を通じて Windows Active Directory Domain Controller (DC) のセキュリティ 監査ログ (Event ID 4624/4768)、Kerberos チケット要求、WMI (Windows Management Instrumentation) ポーリング、Syslog、SPAN 経由の DHCP/Kerberos スヌーピングからユーザーのログイン/ログアウト イベントをリアルタイムに収集します。
* **プラットフォーム間コンテキスト共有 (pxGrid & SXP)**: 収集された IP-to-User / IP-to-SGT マッピング情報は、Cisco pxGrid (Platform Exchange Grid: IETF XMPP/WebSocket ベース) および SXP (Security Group Tag Exchange Protocol) を通じて、ネットワークおよびセキュリティ セグメント上の各デバイス (ASA, FTD/FMC, WSA) へ即座に配信されます。
* **統合アイデンティティ ポリシー適用 (Unified Identity-Aware Enforcement)**:
  * **Cisco ASA**: Context Directory Agent (CDA) または ISE pxGrid/ADI 経由で IP-to-User マッピングを受信し、Identity Firewall (IBFW) 機能によって `user-group` または `user` を記述した Access Control List (ACL) を処理します。
  * **Cisco FTD / FMC**: FMC 上で Configured された Realm (AD/LDAP) および ISE pxGrid / PassiveID コネクタを介してユーザー/SGT マッピングを受信し、Access Control Policy (ACP) 内の Identity 条件や SGT 条件に基づいてアプリケーション/URL 制御を実施します。
  * **Cisco WSA**: ISE pxGrid または CDA 経由で IP-to-User/SGT マッピングを受信し、Transparent User Identification により明示的なプロキシ認証ダイアログ（Basic/NTLM/Kerberos）を要求することなく、ユーザー/グループ/SGT ごとの Web アクセス ポリシー（Decryption, URL Filtering, AVC）を適用します。

### 利用目的

1. **IP アドレス依存からの脱却と運用負荷の削減**: DHCP 環境において IP アドレスが動的に変動した場合でも、アクセス制御ポリシーの書き換えを一切不要とし、アイデンティティ属性に基づいた整合性のあるアクセス制御を無期限に維持します。
2. **サイレント・透過的セキュリティ制御 (Transparent Security)**: 従業員に対して追加のログイン プロンプトや Web 認証画面（Captive Portal）を表示させることなく、Windows PC へのドメイン ログオン動作だけで自動的に各種ファイアウォールや Web プロキシの認可ポリシーを適用します。
3. **マイクロセグメンテーションとゼロトラストの実現**: IP アドレス単位ではなく、ユーザーの役割やデバイスの脅威レベルに応じた Security Group Tag (SGT) をセキュリティ デバイス間で共有し、ゾーンフリーなアクセス制御を推進します。

### どのような場面で利用するか

* **エンタープライズ LAN / WLAN 環境における境界・内部アクセス制御**: 社内 PC からインターネットおよびデータセンターへのアクセスにおいて、AD グループ（例: `Domain Admins`, `Finance-Dept`, `Contractors`）に応じた通信許可・遮断を行う場合。
* **リモートアクセス VPN と社内ファイアウォールの連動**: AnyConnect VPN 接続ユーザーのアイデンティティ（ユーザー名・SGT）を FTD や WSA へ動的に伝播させ、VPN ゲートウェイを通過した後の社内 Web アクセスや内部サーバーアクセスをグループごとに制御する場合。
* **Web セキュリティ プロキシ (WSA) での認証プロンプト排除**: 社内ブラウジング時にプロキシ認証ポップアップ（HTTP 401/407）を出さずに、送信元 IP からログイン ユーザーを特定してカテゴリ制限や SSL 復号を行う場合。

---

## 🔑 要点

Cisco ASA, ISE, WSA, FTD における アイデンティティ マッピングの主要項目と設計要件を一覧表に整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | 802.1X などの Active 認証と AD ログ解析等の Passive 認証を統合し、pxGrid / SXP / CDA で ASA/FTD/WSA に IP-User-SGT マッピングをリアルタイム配信する構造。 |
| **用途** | Identity-Aware Firewall (ASA IBFW, FTD Identity Policy)、Web プロキシ透過認証 (WSA Context Profile)、Dynamic SGT エンフォースメント。 |
| **メリット** | ユーザーへのログオン再プロンプトなし（No Captive Portal）、IP 変動時のコンフィグ変更不要、AD ユーザー/グループおよび SGT に基づく統一ポリシープッシュ。 |
| **デメリット** | PassiveID/WMI ポーリングのタイムラグやログ抜けによる誤マッピングリスク。マルチユーザー端末（Terminal Server/Citrix）での IP 共有問題。 |
| **対応機種・コンポーネント** | Cisco ISE (3.x/2.x), Cisco ASA (9.x+), Cisco FTD/FMC (6.x/7.x+), Cisco WSA (AsyncOS 11.x+), Cisco CDA (Context Directory Agent: レガシー)。 |
| **制限事項** | 1 IP に対し 1 ユーザーマッピングが原則。NAT 境界を挟む場合のマッピング喪失。AD ドメインコントローラ側のセキュリティイベント監査ログ出力（Audit Success）が必須。 |
| **設計上の注意点** | pxGrid CA 証明書の相互信頼（TLS 1.2/1.3）、PassiveID WMI アカウントのドメイン権限（Event Log Readers）、AD ドメインコントローラの時刻同期 (NTP)。 |

---

## 🏗 動作原理

Cisco アイデンティティ マッピング アーキテクチャは、**Identity Ingestion (収集)**、**Context Translation & Distribution (変換・共有)**、**Policy Enforcement (ポリシー適用)** の 3 つの階層で動作します。

### 通信アーキテクチャの概要

```text
+---------------------------------------------------------------------------------------------------+
|                                  Active Directory Domain Controller                               |
|                               (Generates Event ID 4624 / 4768 Logons)                            |
+-------------------------------------------------+-------------------------------------------------+
                                                  |
                                    WMI / WinRM / Syslog Ingestion
                                                  |
                                                  v
+-------------------------------------------------+-------------------------------------------------+
|                                 Cisco Identity Services Engine                                    |
|                   (PassiveID Engine + pxGrid Publisher + SXP Speaker)                            |
+--------------------+----------------------------+---------------------------+---------------------+
                     |                            |                           |
        pxGrid (XMPP/WebSocket)       pxGrid (XMPP/WebSocket)     pxGrid (XMPP/WebSocket) / SXP
                     |                            |                           |
                     v                            v                           v
+--------------------+-------+    +---------------+-------+   +---------------+---------------------+
|        Cisco ASA           |    |    Cisco FTD / FMC    |   |         Cisco WSA                   |
| (Identity Firewall / IBFW) |    |  (Identity Policy &   |   | (Transparent Identification         |
|  IP-to-User Mapping        |    |   SGT Access Control) |   |  & Decryption/URL Policy)           |
+----------------------------+    +-----------------------+   +-------------------------------------+
```

### 1. アイデンティティ収集方式 (Active vs. Passive)

アイデンティティ情報の取得には大きく分けて 2 つのアプローチが存在します。

* **Active Authentication (アクティブ認証)**:
  * クライアントが EAP (802.1X)、RADIUS (MAB)、HTTP (CWA/WebAuth)、または Cut-Through Proxy 経由で明示的に認証要求を発行。
  * ISE や ASA/FTD 自身が認証処理を行い、IP-to-User マッピングテーブルを直接生成。
  * **精度**: 極めて高い。確実なアイデンティティ保証。
* **Passive Authentication (パッシブ認証 / PassiveID)**:
  * クライアントはセキュリティ デバイスに対して認証動作を行わず、Windows PC へのログイン時に Active Directory DC へ認証を実施。
  * ISE PassiveID が DC からログイン イベント（IP アドレス、ユーザー名、ログイン時刻）を受信し、AD グループ情報をルックアップしてマッピングを補完。
  * **収集プロバイダ**:
    * **WMI (Windows Management Instrumentation)**: ISE が DC に DCOM/WMI で接続し、セキュリティ ログを直接アクティブ ポーリング。
    * **Active Directory Agent**: DC 上に常駐するエージェントがログを検知し、UDP/TLS で ISE へ即時送信。
    * **SPAN / Network Tap**: DC 宛ての Kerberos / DHCP パケットをネットワーク スヌーピング。
    * **Syslog**: DC または SIEM (Splunk/QRadar) から送出されるセキュリティ イベント ログを Parsing。

### 2. コンテクスト共有プロトコル (pxGrid vs. SXP vs. CDA)

* **pxGrid (Platform Exchange Grid)**:
  * Cisco 独自の制御・コンテクスト共有プラットフォーム。IETF XMPP および WebSocket/REST-PUB-SUB を採用。
  * ISE が Publisher となり、IP-to-User, IP-to-SGT, Endpoint Profile などのリッチな属性情報を FMC, WSA, ASA, Third-party (pxGrid Client) へ一斉配信。
* **SXP (Security Group Tag Exchange Protocol)**:
  * IP-to-SGT バインディング情報を TCP ポート 64999 経由で伝播する専用プロトコル。
  * ネットワーク機器（スイッチ、ルータ、ASA、FTD）間で SGT 情報をリレー配信。
* **CDA (Context Directory Agent)**:
  * AD ログを収集し、ASA や WSA に UDP ポート 8546 経由で IP-to-User マッピングを送信していたレガシー専用サーバー。現在は ISE PassiveID に統合・集約されている。

---

## ⚙ 動作シーケンス

パケット処理およびアイデンティティ イベントの処理シーケンスを時系列で解説します。

```text
Client (Windows PC)       AD Controller (DC)        Cisco ISE (PassiveID)         Cisco FMC / FTD              Cisco WSA
   |                            |                            |                            |                            |
   | --- 1. Domain Logon ------>|                            |                            |                            |
   |     (Kerberos Auth)        |                            |                            |                            |
   |                            | --- 2. Audit Log Event --->|                            |                            |
   |                            |     (ID 4624: IP+User)     |                            |                            |
   |                            |                            | --- 3. AD Group Lookup --->|                            |
   |                            |                            |<--- 4. MemberOf Groups ----|                            |
   |                            |                            |                            |                            |
   |                            |                            | --- 5. pxGrid Publish ---->|                            |
   |                            |                            |     (IP-User-Group-SGT)    |                            |
   |                            |                            |                            | --- 6. Update Identity --->|
   |                            |                            |                            |     Table (IP->User/SGT)   |
   |                            |                            |                            |                            |
   |                            |                            | -------------------------- 7. pxGrid Publish ---------->|
   |                            |                            |                            |     (IP-User-Group-SGT)    |
   |                            |                            |                            |                            |
   | --- 8. HTTP/HTTPS Traffic ------------------------------------------------------------>|                            |
   |                            |                            |                            | --- 9. Match Identity ---->|
   |                            |                            |                            |     Policy & Access Rule   |
   |                            |                            |                            |     (Allow Finance Group)  |
   |<-- 10. Forwarded Data ---------------------------------------------------------------+                            |
   |                            |                            |                            |                            |
   | --- 11. Web Browsing -------------------------------------------------------------------------------------------->|
   |                            |                            |                            |                            | --- 12. Match Profile -->|
   |                            |                            |                            |                            |     (IP->User Lookup)    |
   |                            |                            |                            |                            |     (Apply URL/Decryp)   |
   |<-- 13. Allowed Web Response --------------------------------------------------------------------------------------|
```

### 段階的シーケンス詳細

1. **ドメイン ログオン発生**: クライアント PC (`192.168.10.50`) が Active Directory DC に対し Kerberos 認証を実施してドメイン ログオンします。
2. **イベント ログの生成と収集**: DC の Windows セキュリティ イベント ログに `Event ID 4624` (An account was successfully logged on) が記録されます。ISE PassiveID は WMI または AD Agent 経由でこのイベントを受信し、`192.168.10.50` = `corp\user01` のペアを検出します。
3. **グループおよび SGT 解決**: ISE は Active Directory へ LDAP 照会を行い、`user01` の所属グループ（例: `CN=Finance-Dept,OU=Groups,DC=corp,DC=local`）を取得し、事前定義された Authorization Policy に基づいて SGT (例: `SGT 10: Finance`) を割り当てます。
4. **pxGrid ブロードキャスト**: ISE (pxGrid Publisher) は、生成された IP-User-Group-SGT マッピング トピックを pxGrid セッション経由で登録済みの Subscribe クライアント (FMC, WSA, ASA) へプッシュ送信します。
5. **各プラットフォームでのローカル マッピングテーブル更新**:
   * **FMC**: FMC ディレクトリ サービス データベースおよび登録された FTD センサ上の Memory テーブル (Identity Table) を更新。
   * **WSA**: Context Directory / User Tracking テーブルに IP `192.168.10.50` = `user01` (`SGT 10`) を登録。
   * **ASA**: Identity Firewall (IBFW) メモリ テーブルに IP `192.168.10.50` = `corp\user01` を書き込み。
6. **データ プレーンでのポリシー適用**: クライアントからの通信が発生した際、FTD や WSA、ASA は送信元 IP `192.168.10.50` を検索し、プロンプトなしで即座にアイデンティティ ベースのアクセス制御ルールを適用します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における Identity Mapping は、単一の製品設定に留まらず、**ISE + AD + ASA / FTD / WSA 間のマルチプラットフォーム連携**として出題されます。設定の正確性とトラブルシューティング能力の両方が問われます。

### Blueprintで重要なポイント

1. **ISE PassiveID WMI / AD Agent / Syslog の構成能力**: AD ドメイン コントローラと ISE 間の接続パラメータ（DCOM/WMI 接続、サービス アカウントの権限設定、NTP 同期）の完全な理解。
2. **pxGrid 相互証明書検証 (Client/Server Certificate Trust)**: ISE と FMC/WSA/ASA 間での pxGrid クライアント登録、CSR 発行、ISE Internal CA または 外部 CA による証明書署名、および pxGrid 接続ステータスの承認 (`Approved`) 手順。
3. **FMC Realm と ISE pxGrid の二重構成**: FMC で AD Realm (LDAP/AD) を作成し、Identity Policy にて PassiveID / ISE pxGrid をトリガーとして紐付ける一連の GUI ワークフロー。
4. **WSA Identification Profile と Policy 定義**: ISE pxGrid から受信した SGT および AD Group 情報に基づいた WSA アクセス ポリシー・SSL 復号ポリシーの適用ルール。
5. **ASA Identity Firewall (IBFW) コンフィグレーション**: `aaa-server` 定義、`user-identity` 設定、および Access List 内での `object-group user` の正しい記述方法。

### ラボ試験で設定させられそうな内容

* **シナリオ 1**: 「PC ユーザーに対し Web 認証画面を出さずに AD ログイン情報のみで FTD 上のインターネット アクセス ポリシーを適用せよ。ただし 802.1X は使用不可とする。」 (ISE PassiveID WMI + FMC Realm + FTD Identity Policy)。
* **シナリオ 2**: 「WSA において、ISE から通知された Security Group Tag (SGT 10: Finance) を持つ端末の通信のみ SSL Decryption ポリシーの対象外に設定せよ。」 (ISE pxGrid + WSA Custom Identification Profile + Decryption Policy Bypass)。
* **シナリオ 3**: 「ASA Identity Firewall を構成し、`Domain Admins` グループに所属するユーザーからのデータセンター VLAN へのアクセスを許可せよ。」 (ASA CDA/ISE integration + IBFW ACL)。

### よくある設定ミス

* **pxGrid 登録の承認漏れ (`Pending` 状態の放置)**: FMC や WSA から pxGrid 接続試行後、ISE の `Administration > pxGrid Services` 画面でクライアントの承認（Approve）ボタンを押さずに「接続できない」と誤認するケース（Automatic Approval がオフの場合）。
* **AD サービス アカウントの権限不足**: PassiveID WMI ポーリング用のアカウントが `Event Log Readers` グループまたは `Builtin\Administrators` に属しておらず、ログ取得がサイレント拒否される。
* **FMC Realm の Group Search Base 誤り**: LDAP ベース DN が深すぎたり誤っているため、ユーザーが正しく AD グループ属性に紐付けられず、Identity Policy が Defaults にドロップする。
* **ASA/FTD の IP-to-User マッピング タイムアウトの未設定**: ログアウト処理が正しく行われず、旧ユーザーのマッピングが残存してセキュリティ ホールとなる。

### show コマンド・debug ログの読み取りポイント

* **ISE CLI**: `show application status ise` (pxGrid サービスが `running` であるか確認)。
* **ASA CLI**: `show user-identity table user <username>` / `show user-identity ad-agent` (マッピング テーブルの同期状態を確認)。
* **FTD / FMC CLI**: `system support firewall-engine-debug` または FTD 側の `show identity-user all` (FTD データ プレーンにマッピング情報がロードされているか確認)。
* **WSA CLI**: `tail proxlogs` または `useridentitystatus` (プロキシがマッピング テーブルを正常にルックアップできているか)。

---

## 🛠 設定方法

Cisco ISE, ASA, FTD/FMC, WSA 各コンポーネントでの設定例を解説します。

### 1. Cisco ISE PassiveID & pxGrid 設定

#### (1) PassiveID WMI Provider 設定 (ISE GUI)

1. `Work Centers > PassiveID > Providers > Active Directory` へ移動。
2. AD Domain Controller (例: `DC01.corp.local`, IP: `192.168.1.10`) を追加。
3. 接続アカウントとして Domain User (例: `corp\ise_passiveid`) とパスワードを入力。
4. 接続タイプとして `WMI` を選択し、`Test Connection` を実行して成功を確認。

#### (2) pxGrid サービスの有効化と証明書発行

1. `Administration > System > Deployment` にて PSN ノードを選択し、`pxGrid` サービス チェックボックスをオンにして保存。
2. `Administration > pxGrid Services > Client Management > Certificates` にて、FMC および WSA 用の pxGrid クライアント証明書を発行（PKCS12 または ISE Internal CA 署名）。
3. `Administration > pxGrid Services > General` にて `Automatically approve new pxGrid-based accounts` を有効化（試験時は承認処理を自動化することを推奨）。

---

### 2. Cisco ASA Identity Firewall (IBFW) 設定例 (CLI)

```bash
! --- 1. ISE / CDA サーバーの定義 ---
aaa-server ISE_TACACS protocol tacacs+
aaa-server ISE_TACACS (inside) host 10.1.1.100
 key cisco123

user-identity ad-agent configuration
  ad-agent host 10.1.1.100 key cisco123
  user-group-search-base DC=corp,DC=local
  user-domain corp.local
  poll-interval 10

! --- 2. Identity オブジェクト グループの定義 ---
object-group user Finance-Users
 user-group corp\Finance-Dept
 user-group corp\Finance-Managers

object-group user Admin-Users
 user corp\admin_user1
 user-group corp\Domain-Admins

! --- 3. Identity-Aware Access List の作成 ---
access-list INSIDE_IN extended permit ip object-group user Admin-Users any
access-list INSIDE_IN extended permit ip object-group user Finance-Users host 10.2.2.50
access-list INSIDE_IN extended deny ip any any

! --- 4. インターフェースへの適用 ---
access-group INSIDE_IN in interface inside
```

---

### 3. Cisco FTD / FMC Identity Policy 設定例

#### (1) AD Realm の作成 (FMC GUI)

1. `Integration > Realms` へ移動し `Add Realm` をクリック。
2. Type: `Active Directory`, Name: `Corp_AD`, Domain: `corp.local`。
3. Directory Server パラメータ（IP: `192.168.1.10`, Port: `389/636`, Bind DN: `CN=Administrator,CN=Users,DC=corp,DC=local`）を入力。
4. `Test` を実行後、`User Download` タブで同期する OU (例: `OU=Users,DC=corp,DC=local`) を選択し `Download Now` を実施。

#### (2) ISE pxGrid Client の登録 (FMC GUI)

1. `Integration > Identity Sources` へ移動し `Identity Services Engine` タブを開く。
2. ISE Host Name/IP (`10.1.1.100`), Primary pxGrid Server を登録。
3. ISE 証明書 (CA Certificate) および FMC の pxGrid Client 証明書/キーをアップロード。
4. `Test` を実行し、緑色の `Connected` ステータスを確認。

#### (3) Identity Policy および ACP ルール作成

1. `Policies > Identity` にて新規 Identity Policy (例: `Corp_Identity_Policy`) を作成。
2. Rule 1: Action `Passive Authentication`, Realm `Corp_AD`, Protocol `PassiveID` を指定。
3. `Policies > Access Control` にて対象の ACP を開き、Identity Policy を関連付け。
4. ACP ルールを作成: `Users` タブにて `Corp_AD` 内の `Finance-Dept` グループを選択し、Action `Allow` に設定して Deploy。

---

### 4. Cisco WSA Transparent User Identification 設定例 (CLI / WebUI)

#### (1) ISE pxGrid 連携設定 (WSA WebUI)

1. `System Administration > Identity Services Engine` へ移動。
2. `Enable ISE Service` をチェック。
3. ISE pxGrid Node IP (`10.1.1.100`), Client Name (`WSA_pxGrid_Client`) を入力。
4. WSA 用の pxGrid 証明書をアタッチし、`Submit and Commit Changes` を実行。

#### (2) Identification Profiles の作成

1. `Web Security Manager > Identification Profiles` へ移動し `Add Identification Profile` をクリック。
2. Profile Name: `Passive_ID_Profile`。
3. Identification Method: `Transparently identify users with Cisco ISE / CDA` を選択。
4. Default User / Subnet レンジを指定して保存。

#### (3) Access / Decryption Policies での利用

1. `Web Security Manager > Access Policies` にてポリシーを選択。
2. `Identification Profiles` タブで `Passive_ID_Profile` を指定。
3. `Users and Groups` タブで ISE から共有された AD Group または SGT (`SGT 10: Finance`) を選択しアクセス条件を定義。


## 🔍 検証コマンド

各セキュリティ プラットフォームにおける アイデンティティ マッピングの動作確認コマンドを表形式で一覧化します。

| 目的 | コマンド (ASA / FTD / FMC / WSA / ISE) |
| --- | --- |
| **ISE pxGrid ステータス確認** | `show application status ise` (ISE CLI), ISE GUI: `Administration > pxGrid Services` |
| **ISE PassiveID 動作確認** | `show logging application passiveid.log` (ISE CLI), ISE GUI: `Work Centers > PassiveID > Live Logging` |
| **ASA AD-Agent / CDA 接続確認** | <code>show user-identity ad-agent</code> (ASA CLI) |
| **ASA IP-to-User マッピング確認** | <code>show user-identity table user <username></code> または <code>show user-identity table all</code> (ASA CLI) |
| **ASA アイデンティティ ログ確認** | <code>show logging | inc user-identity</code> (ASA CLI) |
| **FTD 内部アイデンティティ テーブル確認** | <code>show identity-user all</code> または <code>system support firewall-engine-debug</code> (FTD CLI) |
| **FMC pxGrid 接続デバッグ** | `tail -f /var/log/sf/identity/sfid.log` (FMC Expert Mode Shell) |
| **WSA アイデンティティ ステータス確認** | <code>useridentitystatus</code> (WSA CLI) |
| **WSA pxGrid デバッグ ログ確認** | <code>tail pxgrid_logs</code> (WSA CLI) |
| **ASA デバッグの実行** | <code>debug user-identity ad-agent</code> / <code>debug user-identity event</code> (ASA CLI) |

---

## 🚨 トラブルシュート

アイデンティティ マッピング構築時に遭遇しやすいトラブル症状、原因、確認コマンド、および対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **AD ログインしたのに FTD / WSA 上で IP-to-User マッピングが作成されない** | ISE PassiveID が DC から `Event ID 4624` ログをパースできていない、または WMI 認証エラー。 | ISE GUI: `PassiveID Live Logging`, `<code>show logging application passiveid.log</code>` | ISE サービス アカウントが DC の `Event Log Readers` に所属しているか確認。DC 側で `Audit Logon Events (Success)` が有効か確認。 |
| **FMC で ISE pxGrid ステータスが `Disconnected` または `Error` になる** | ISE と FMC 間の pxGrid CA 証明書相互信頼が欠如、または ISE 側で Client が `Pending` のまま。 | ISE GUI: `Administration > pxGrid Services`, FMC GUI: `Integration > Identity Sources` | ISE 側で FMC の pxGrid Client アカウントを `Approve` に変更。FMC に ISE の Root/Intermediate CA 証明書を正しく登録。 |
| **ASA の Identity Firewall でユーザー グループが解決されない** | ASA の LDAP Search Base または User Domain 設定の誤り。 | <code>show user-identity errors</code>, <code>show running-config user-identity</code> | `user-domain` および `user-group-search-base` の DN 記述 (`DC=corp,DC=local`) を正しく修復。 |
| **ユーザーがログアウトしても FTD / ASA に旧ユーザー マッピングが残存する** | AD 側の `Event ID 4634` (Logoff) 処理のタイムラグ、または ISE 側の Inactive Timeout 未設定。 | <code>show user-identity table all</code> (ASA), ISE PassiveID Settings | ISE PassiveID の `User Inactivity Timeout` (例: 8時間) を設定し、一定時間通信のないマッピングを自動消去するよう構成。 |
| **マルチユーザー端末 (Citrix / Terminal Server) で特定ユーザーの通信が他ユーザーとして判定される** | 同一 IP アドレス上で複数ユーザーが同時ログインする環境で、IP-to-User の 1対1 マッピングが破綻。 | <code>show identity-user all</code> (FTD), <code>useridentitystatus</code> (WSA) | Terminal Server / Citrix 環境では PassiveID (IP マッピング) を使用せず、WSA 側の Explicit Proxy 認証や ISE TSA (Terminal Server Agent) を導入する。 |
| **WSA で pxGrid 経由の SGT 情報が表示されない・判定されない** | ISE の Authentication/Authorization Policy で SGT 割り当てが定義されていない、または WebSocket 通信エラー。 | WSA CLI: <code>tail pxgrid_logs</code>, ISE Live Logs | ISE 側でユーザー/端末認証時に正しく SGT が割り当たっているか Live Logs で確認。WSA 側の SGT マッピング構成を更新。 |

---

## ⚠ 制限事項

アイデンティティ マッピング設計時に留意すべき制限事項です。

1. **IP アドレスの 1 対 1 対応の原則**:
   * PassiveID および CDA/pxGrid による Identity Mapping は、原則として「1 IP アドレス ＝ 1 ユーザー」を前提とします。NAT 変換が行われた後の IP アドレスに対してマッピングを適用することはできません（NAT 前の固有 IP でマッピング・制御を行う必要があります）。
2. **バージョン依存・プロトコル要件**:
   * レガシーな Cisco CDA (Context Directory Agent) は現在 EOL/EOS であり、最新の ISE 3.x および FMC 7.x 以降の環境では **ISE PassiveID + pxGrid** 構成が必須となります。
   * pxGrid v2 (WebSocket/REST-PUB-SUB) は TLS 1.2 以上を前提とし、古い ASA (9.12 未満) や FMC (6.6 未満) では相互運用性に制限があります。
3. **ライセンス依存**:
   * **Cisco ISE**: PassiveID 機能および pxGrid パブリッシュ機能を利用するには、ISE **Advantage** (旧 Plus) ライセンスまたは **Premier** ライセンスが必要です（Base / Essentials ライセンスのみでは不可）。
   * **Cisco FTD**: FMC 上で Identity Policy および SGT 制御を行う場合、FTD 側に **Threat** または **Base** ライセンスの適切な適用が必要です。

---

## 🔄 他技術との関連

アイデンティティ マッピングは、ネットワーク セキュリティの他コンポーネントと密接に連動します。

* **Cisco TrustSec (SGT / SXP)**: アイデンティティ マッピングによって特定されたユーザー/デバイスに対し、ISE が SGT (Security Group Tag) を付与。SXP または pxGrid 経由で FTD や ASA に送られ、SGT ベースの Access Control Rule（例: `SGT_Finance` -> `SGT_PCI_Zone`）が実行されます。
* **Access Control Policy (ACP) & Security Intelligence**: FTD/FMC において、従来の IP アドレス オブジェクトに代わり、Identity (Users / User Groups) および SGT を Access Control Rule の送信元条件として直接組み込みます。
* **SSL/TLS Decryption Policy (FTD / WSA)**: WSA や FTD において、特定のアイデンティティ（例: `Executive-Board` や `SGT_HR`）の通信に対してのみ SSL 復号（Inbound/Outbound Inspection）を免除または強制適用する制御を行います。
* **VPN (Remote Access VPN / AnyConnect)**: AnyConnect ユーザーが ASA/FTD VPN ゲートウェイに接続した際、そのセッションから抽出された Identity コンテクストが pxGrid 経由で WSA へ即座にパブリッシュされ、社内 Web アクセス時の透過的認証を可能にします。

---

## 🧩 比較表

アイデンティティ収集および配信技術の比較を整理します。

### 1. PassiveID (パッシブ認証) vs Active Auth (アクティブ認証)

| 比較項目 | PassiveID (パッシブ認証) | Active Authentication (アクティブ認証) |
| --- | --- | --- |
| **ユーザー体験** | 完全透過 (No Captive Portal / No Prompt) | ポップアップ表示またはサプリカント設定が必要 |
| **認証強度** | 中 (AD ログ依存。IP スプーフィングのリスクあり) | 高 (802.1X/EAP-TLS, CWA 多要素認証) |
| **主要用途** | 社内 Windows ドメイン参加 PC の透過的アクセス制御 | 未知端末、BYOD、非ドメイン端末、ゲスト接続 |
| **オーバーヘッド** | 端末側オーバーヘッドなし。DC/ISE 間のログ収集 | 端末側サプリカントおよび認証サーバー処理 |

### 2. ISE pxGrid 連携 vs レガシー CDA 連携

| 比較項目 | ISE pxGrid 統合 (現代の標準) | Cisco CDA 連携 (レガシー) |
| --- | --- | --- |
| **共有データ** | User, AD Group, SGT, Profiling, Posture, MDM | IP-to-User マッピングのみ |
| **プロトコル** | XMPP / WebSocket (pxGrid v2) | UDP 8546 / RADIUS 類似プロトコル |
| **対応製品** | FMC/FTD, WSA, ASA, Stealthwatch, 3rd Party | ASA, WSA (旧バージョンのみ) |
| **開発・保守** | アクティブに機能拡張 (ISE 3.x 標準) | EOL / 非推奨 |

---

## 💡 ベストプラクティス

1. **PassiveID 収集方式の冗長化設計**:
   * 単一の WMI ポーリングに依存せず、主要な Domain Controller すべてを ISE PassiveID Provider として登録し、DC 障害時でもログ抜けが発生しないように設計します。
2. **NTP 時刻同期の徹底**:
   * Active Directory DC、Cisco ISE、FMC/FTD、ASA、WSA の全デバイス間で NTP サーバーを統一し、ミリ秒単位で時刻を同期させます。時刻のズレは Kerberos 認証エラーやログ解析の不整合を招きます。
3. **証明書インフラの自動化**:
   * pxGrid 接続に使用するクライアント/サーバー証明書は、ISE Internal CA または社内 Enterprise PKI 経由でインポートし、有効期限切れ（Expiration）を事前監視します。
4. **インアクティビティ タイムアウトの最適化**:
   * ISE PassiveID の `User Inactivity Timeout` を環境（例: 8時間〜12時間）に合わせて調整し、退社後の PC の IP アドレスが別の端末に割り当てられた際の誤認可を防止します。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: ASA Identity Firewall (IBFW) と ISE PassiveID の連携構成

#### 問題
社内ネットワークの境界に配置された Cisco ASA において、アクティブ認証画面を表示することなく、Active Directory の `Finance-Dept` グループに所属するユーザーからのデータセンター サーバー (`10.2.2.50`) 宛て通信のみを許可する Identity Firewall (IBFW) を構築しなさい。

#### 要件
* ASA は ISE (`10.1.1.100`) から IP-to-User マッピング情報を受信すること。
* shared secret として `cisco123` を使用すること。
* `Finance-Dept` グループ以外のユーザーからの `10.2.2.50` 宛て通信は明示的に拒否すること。

#### 設定例

```bash
! --- ASA 側 CLI コンフィグ設定 ---

! 1. AAA サーバーグループおよび ISE パッシブエージェントの登録
aaa-server ISE_AGENT_GROUP protocol tacacs+
aaa-server ISE_AGENT_GROUP (inside) host 10.1.1.100
 key cisco123

user-identity ad-agent configuration
  ad-agent host 10.1.1.100 key cisco123
  user-group-search-base DC=corp,DC=local
  user-domain corp.local
  poll-interval 5

! 2. ユーザー オブジェクト グループの定義
object-group user Finance-Users
 user-group corp\Finance-Dept

! 3. Identity-Aware Access List の記述
access-list INSIDE_IN extended permit ip object-group user Finance-Users host 10.2.2.50
access-list INSIDE_IN extended deny ip any host 10.2.2.50
access-list INSIDE_IN extended permit ip any any

! 4. インターフェースへの適用
access-group INSIDE_IN in interface inside
```

#### 検証方法
1. AD ドメイン端末 (`192.168.10.50`, ユーザー `corp\user_fin1`) でログイン実施。
2. ASA にて `show user-identity table user corp\user_fin1` を実行し、`192.168.10.50` に `corp\user_fin1` がマッピングされていることを確認。
3. 同端末から `10.2.2.50` への Ping/HTTP 通信を実行し、`show access-list INSIDE_IN` にてヒット カウントが増加することを確認。

---

### サンプル 2: FMC での Active Directory Realm および ISE pxGrid パッシブ認証構成

#### 問題
Cisco FTD 経由の通信において、ISE から pxGrid 経由で同期されたユーザー情報に基づき、`Engineering` グループのユーザーのみ開発用サブネット (`10.50.0.0/16`) への SSH アクセスを許可するポリシーを FMC 上で構成しなさい。

#### 要件
* FMC に AD Realm `Corp_AD_Realm` を作成し、LDAP ポート 389 で接続テストを完了させること。
* ISE pxGrid クライアントを FMC に登録し、ステータスを `Connected` にすること。
* Identity Policy `Passive_ID_Policy` を作成し、Access Control Policy (ACP) に紐付けること。

#### 設定例 (FMC GUI 設定手順)

1. **Realm 設定**:
   * `Integration > Realms > Add Realm`
   * Name: `Corp_AD_Realm`, Type: `Active Directory`, Domain: `corp.local`
   * Directory Server: IP `192.168.1.10`, Port `389`, Encryption: `None`
   * Bind DN: `CN=Administrator,CN=Users,DC=corp,DC=local`, Password: `Password123!`
   * `Test Connection` 実施後、`User Download` で `OU=Engineering,DC=corp,DC=local` を選択して `Download Now`。
2. **ISE pxGrid Client 設定**:
   * `Integration > Identity Sources > Identity Services Engine`
   * Primary Host: `10.1.1.100`, pxGrid Server CA Certificate と FMC Client Certificate をインポートし `Save` & `Test`。
3. **Identity Policy & ACP ルール設定**:
   * `Policies > Identity > Add Identity Policy` -> Name: `Passive_ID_Policy`
   * Rule 1: Action: `Passive Authentication`, Realm: `Corp_AD_Realm`
   * `Policies > Access Control > Corp_ACP` を開き、`Identity Policy` に `Passive_ID_Policy` を指定。
   * ACP Rule 追加: Name `Allow_Eng_SSH`, Source Networks `Any`, Destination Networks `10.50.0.0/16`, Destination Ports `SSH`, Users `Corp_AD_Realm\Engineering`, Action `Allow`。
   * ポリシーを FTD デバイスへ Deploy。

#### 検証方法
1. エンジニア端末から AD ログイン後、`10.50.1.10:22` へ SSH 接続。
2. FTD CLI にて `system support firewall-engine-debug` または `show identity-user all` を実行し、`192.168.10.60` が `Engineering` グループとしてヒットしていることを確認。

---

### サンプル 3: Cisco WSA Transparent User Identification と ISE pxGrid 連携

#### 問題
Cisco WSA (Web Security Appliance) において、ユーザーに認証ダイアログを出さずに ISE pxGrid から受信した IP-to-User マッピングを利用し、`Sales` グループのユーザーのみ SNS カテゴリへのアクセスを遮断するアクセス ポリシーを構築しなさい。

#### 要件
* WSA で ISE pxGrid サービスを有効化し、Connection Status が `Green (Connected)` であること。
* Identification Profile `ISE_Passive_ID` を作成し、Transparent Identification に設定すること。
* Access Policy `Sales_Block_SNS` にて `Sales` グループに対し `Social Networking` カテゴリを Block に設定すること。

#### 設定例 (WSA CLI / WebUI 設定手順)

```bash
! --- WSA CLI でのユーザー識別確認と設定確認 ---

! 1. ISE pxGrid ステータスの確認
useridentitystatus

! 2. WSA CLI でのログ監視
tail pxgrid_logs
```

* **WSA WebUI 手順**:
  1. `System Administration > Identity Services Engine`:
     * `Enable ISE Service` にチェック。
     * ISE Host IP: `10.1.1.100`, Client Name: `WSA_pxGrid`
     * 証明書インポート後 `Submit and Commit Changes`。
  2. `Web Security Manager > Identification Profiles > Add Profile`:
     * Profile Name: `ISE_Passive_ID`
     * Identification Method: `Transparently identify users with Cisco ISE / CDA`
     * `Submit and Commit Changes`。
  3. `Web Security Manager > Access Policies > Add Policy`:
     * Policy Name: `Sales_Block_SNS`
     * Identification Profile: `ISE_Passive_ID`
     * Users and Groups: `Selected Groups > Corp_AD\Sales`
     * URL Filtering: `Social Networking` を `Block` に変更して Commit。

#### 検証方法
1. Sales ユーザー PC (`192.168.10.70`) より `https://www.facebook.com` へアクセス。
2. WSA によってブロック画面（Block Page）が表示されることを確認。
3. WSA CLI にて `tail accesslogs` を実行し、ログに `corp\user_sales1` および `Sales_Block_SNS` ポリシー名が記録されていることを検証。

---

### サンプル 4: ISE PassiveID WMI Provider の設定

#### 問題
Cisco ISE において、Active Directory Domain Controller (`DC01.corp.local`, `192.168.1.10`) から WMI ポーリングを用いてセキュリティ ログ (Event ID 4624) を収集する PassiveID 構成を完了しなさい。

#### 要件
* WMI ドメイン アカウント `corp\ise_passiveid` を使用すること。
* 接続テストを実施し、PassiveID ライブ ログでログオン イベントがリアルタイムに捕捉できることを確認すること。

#### 設定例 (ISE GUI 設定手順)

1. `Work Centers > PassiveID > Providers > Active Directory`:
   * `Add` をクリック。
   * Domain Name: `corp.local`
   * Primary DC Name: `DC01.corp.local`
   * DC IP Address: `192.168.1.10`
   * Domain Username: `corp\ise_passiveid`
   * Domain Password: `Password123!`
   * Connection Type: `WMI`
2. `Save` をクリックし、`Test Connection` を実行して `Success` を確認。
3. `Work Centers > PassiveID > Settings > Inactivity Logoff`:
   * `Enable Inactivity Logoff` を有効にし、`Inactivity Timeout` を `480` 分 (8時間) に設定。

#### 検証方法
1. AD クライアント PC でログオンを実行。
2. ISE GUI `Work Centers > PassiveID > PassiveID Dashboard` および `Live Logging` を開き、対象ユーザーの IP アドレス、ユーザー名、DC 名が正常に表示されることを確認。

---

### サンプル 5: ISE pxGrid ノードのデプロイと FMC pxGrid Client の承認

#### 問題
新規に構築した FMC (`10.1.1.200`) を ISE (`10.1.1.100`) の pxGrid ネットワークに参加させ、双方の通信を確立させなさい。

#### 要件
* 自動承認機能（Auto-Approve）がオフの場合でも、手動で FMC の pxGrid クライアント接続を承認すること。
* FMC 側で pxGrid 接続ステータスが `Connected` となること。

#### 設定例 (ISE GUI & FMC GUI 手順)

1. **ISE GUI (新規クライアントの確認)**:
   * `Administration > pxGrid Services > Client Management > Clients` を開く。
   * FMC からの接続試行後、リストに Client Name `fmclocalhost` (または設定したクライアント名) が `Pending` ステータスで表示される。
   * 対象クライアントのチェックボックスをオンにし、画面上部の `Group` にて `Session` 権限が付与されていることを確認のうえ `Approve` ボタンをクリック。
   * ステータスが `Approved` に変更されたことを確認。
2. **FMC GUI (ステータス確認)**:
   * `Integration > Identity Sources > Identity Services Engine` へ移動。
   * `Test` ボタンを押下し、`Successfully connected to ISE pxGrid node` の表示を確認。

#### 検証方法
1. ISE CLI にて `show application status ise` を実行し、`pxGrid Server` が `running` であることを確認。
2. FMC Expert Mode Shell にて `tail -f /var/log/sf/identity/sfid.log` を実行し、`pxGrid connection established successfully` のログ出力を確認。

---

### サンプル 6: FTD Active Authentication (Captive Portal) と ISE RADIUS 連携

#### 問題
PassiveID で特定できなかった未認識のクライアントが Web ブラウジングを試みた際、FTD の Captive Portal (WebAuth) 画面へリダイレクトし、ISE RADIUS サーバー経由でアクティブ認証を行う環境を構築しなさい。

#### 要件
* Captive Portal ポートとして TCP `8853` を使用すること。
* FTD Identity Policy にて PassiveID が失敗した場合、`Active Authentication` ルールへフォールバックさせること。

#### 設定例 (FMC GUI 設定手順)

1. **RADIUS Server Group の登録**:
   * `Objects > Object Management > RADIUS Server Group > Add RADIUS Server Group`
   * Name: `ISE_RADIUS_Group`, Authentication Protocol: `PAP`
   * Add RADIUS Server: IP `10.1.1.100`, Key `cisco123`.
2. **Captive Portal の有効化**:
   * `Devices > Device Management > Edit FTD > Access Policies > Identity Policy` タブ
   * `Active Authentication Entry Page`: `HTTP Response Page` または `Custom URL`
   * Port: `8853`.
3. **Identity Policy ルールの構成**:
   * Rule 1: `PassiveID_Rule` -> Action `Passive Authentication`, Realm `Corp_AD_Realm`.
   * Rule 2: `ActiveID_Rule` -> Action `Active Authentication`, Realm `Corp_AD_Realm`, Authentication Response Page `Default Captive Portal Page`.
4. ACP の保存および Deploy。

#### 検証方法
1. 非ドメイン端末 (`192.168.10.99`) より HTTP ブラウジングを試行。
2. FTD 接続インライン インターフェースにより `https://<FTD_IP>:8853/` へリダイレクトされ、認証プロンプトが表示されることを確認。
3. AD ユーザー情報を入力してログイン完了後、元の Web ページへ遷移し、FTD の `show identity-user all` に対象ユーザーが追加されることを検証。

---

### サンプル 7: ASA Cut-Through Web Authentication 設定

#### 問題
Cisco ASA にて、HTTPS 通信を開始した未認証ユーザーに対し Cut-Through Web Authentication を強制し、ISE (`10.1.1.100`) RADIUS 認証後にインターフェイス通過を許可するコンフィグを作成しなさい。

#### 要件
* 認証プロキシ用の AAA グループ `ISE_RADIUS` を使用すること。
* 認証成功後、ユーザーに 60 分間の通信権限を与えること。

#### 設定例

```bash
! --- ASA Cut-Through WebAuth CLI コンフィグ ---

! 1. RADIUS サーバーグループの設定
aaa-server ISE_RADIUS protocol radius
aaa-server ISE_RADIUS (inside) host 10.1.1.100
 key cisco123

! 2. 仮想 HTTP サーバーおよび認証リダイレクトの設定
virtual http 192.168.10.254
aaa authentication match WEBAUTH_ACL inside ISE_RADIUS

! 3. WebAuth 対象トラフィックの ACL 定義
access-list WEBAUTH_ACL extended permit tcp any any eq www
access-list WEBAUTH_ACL extended permit tcp any any eq https

! 4. セッション タイムアウトおよび制御パラメータ
timeout uauth 01:00:00 absolute
aaa-server ISE_RADIUS accounting-mode single
```

#### 検証方法
1. クライアント PC からブラウザを開き Web サイトへアクセス。
2. Virtual IP `192.168.10.254` のログイン ポータルが表示されることを確認。
3. ユーザー認証情報を入力後、ASA CLI にて `show uauth` を実行し、認証済みセッションが表示されることを確認。

---

### サンプル 8: WSA SGT (Security Group Tag) に基づく Custom Identification Profile 構成

#### 問題
Cisco WSA において、ISE pxGrid 経由で受信した Security Group Tag (例: `SGT 15: Contractors`) を使用して動的な Identification Profile を作成し、該当端末のトラフィックに対して帯域制限ポリシーを適用しなさい。

#### 要件
* WSA で pxGrid からの SGT コンテクスト受信が有効であること。
* Profile 名 `SGT_Contractor_Profile` を作成し、SGT 15 にマッチさせること。

#### 設定例 (WSA WebUI 手順)

1. `Web Security Manager > Identification Profiles > Add Profile`:
   * Profile Name: `SGT_Contractor_Profile`
   * Identification Method: `Transparently identify users with Cisco ISE / CDA`
   * `Security Group Tag (SGT)` 条件にて `15` または `Contractors` を追加。
   * `Submit` をクリック。
2. `Web Security Manager > Access Policies > Add Policy`:
   * Policy Name: `Limit_Contractor_Bandwidth`
   * Identification Profile: `SGT_Contractor_Profile` を選択。
   * `Bandwidth Limiting` タブにて Maximum Bandwidth を `512 kbps` に設定して Commit。

#### 検証方法
1. ISE で `SGT 15` が付与された Contractor 端末 (`192.168.10.88`) より大容量ファイルをダウンロード。
2. 通信速度が `512 kbps` 付近に制限されることを確認。
3. WSA CLI `tail accesslogs` にて、該当リクエストの Tag に `SGT: 15` が記録されていることを検証。

---

### サンプル 9: FTD Identity Policy と SXP 経由の Dynamic SGT エンフォースメント

#### 問題
Cisco FTD において、ISE から SXP (Security Group Tag Exchange Protocol) 経由で学習した IP-to-SGT バインディング情報を利用し、`SGT 20: Quarantine` が付与された端末からの全通信を遮断するルールを構成しなさい。

#### 要件
* FMC にて SXP ピア (ISE: `10.1.1.100`) を登録し、SXP バインディングを有効化すること。
* FTD ACP 内のルール `Block_Quarantine_SGT` にて `SGT 20` を拒否すること。

#### 設定例 (FMC GUI & SXP 設定手順)

1. **SXP ピア設定**:
   * `Integration > SXP > Add SXP Peer`
   * Peer IP: `10.1.1.100`, Secret: `cisco123`, Mode: `Speaker` (ISE が Speaker, FMC/FTD が Listener)
   * `Status` が `In-Service` であることを確認。
2. **Access Control Policy ルール定義**:
   * `Policies > Access Control > Corp_ACP > Add Rule`
   * Rule Name: `Block_Quarantine_SGT`
   * Source Security Group Tags: `Quarantine (SGT 20)`
   * Action: `Block`
   * ルールを最上位 (Mandatory Block Rule) に配置して Deploy。

#### 検証方法
1. ISE でに対象端末を Quarantine 状態（SGT 20 付与）へ変更。
2. FTD CLI にて `show system support platform SXP-connections` および `show system support platform SXP-bindings` を実行し、SGT 20 が IP アドレスに紐付いていることを確認。
3. 同端末からの通信が FTD で Drop され、FMC Connection Events に Block ログが記録されることを確認。

---

### サンプル 10: クロス プラットフォーム トラブルシューティング（AD ログ発効から FTD/WSA ポリシー適用までの全パス検証）

#### 問題
ユーザーが AD ログインしたにもかかわらず、FTD および WSA 上でアイデンティティ ベースのアクセス制御が適用されないトラブルが発生している。全通信パス（AD -> ISE -> pxGrid -> FTD/WSA）を系統的に検証し、障害ポイントを特定しなさい。

#### 要件
* 各コンポーネントにおける診断コマンドおよび確認手順を順序立てて実行すること。

#### 設定例 / トラブルシューティング手順

##### Step 1: AD DC 側でのログ生成確認
* DC 側イベント ビューアを開き、`Security Log` で `Event ID 4624` が該当 IP アドレス・ユーザー名で出力されているか確認。

##### Step 2: ISE PassiveID 収集確認
* ISE CLI / GUI にて PassiveID ログを検査:
  ```bash
  show logging application passiveid.log | inc 192.168.10.50
  ```
* ログに `Parsed Logon event for 192.168.10.50 user corp\user01` が出力されているか確認。

##### Step 3: ISE pxGrid Publisher ステータス確認
* ISE GUI `Administration > pxGrid Services` にて FMC および WSA クライアントが `Approved` / `Connected` 状態であるか確認。

##### Step 4: FMC / FTD 側での受信確認
* FMC Expert Mode Shell にて:
  ```bash
  tail -f /var/log/sf/identity/sfid.log
  ```
* FTD CLI にて Memory テーブルを確認:
  ```bash
  show identity-user all
  ```
* IP `192.168.10.50` に `corp\user01` およびグループが正常にロードされているか確認。

##### Step 5: WSA 側でのプロキシ テーブル確認
* WSA CLI にて:
  ```bash
  useridentitystatus
  ```
* WSA の User Mapping Cache に該当 IP/ユーザーが保持されているか確認。

#### 検証方法
全ステップの正常ログおよびコマンド出力を比較し、メッセージの途絶しているポイント（例: ISE PassiveID WMI 接続拒否、pxGrid 証明書信頼エラー、FMC Realm グループ非一致など）をピンポイントで修正する。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を意識した想定問題を 6 問掲載します。

---

### 問題 1: [コンフィグ読解] ASA Identity Firewall (IBFW) アクセス リストの解読

#### 質問
以下の Cisco ASA コンフィグレーションが適用された環境において、IP `192.168.10.15` (ユーザー: `corp\user_sales`, 所属グループ: `Sales-Dept`) から サーバー `10.1.1.50` の TCP ポート 80 への通信が発生しました。このパケットの処理結果として正しいものを 1 つ選び、その理由を説明しなさい。

```bash
object-group user Sales-Group
 user-group corp\Sales-Dept

object-group user Admin-Group
 user-group corp\Domain-Admins

access-list INSIDE_IN extended permit tcp object-group user Admin-Group host 10.1.1.50 eq www
access-list INSIDE_IN extended deny ip object-group user Sales-Group host 10.1.1.50
access-list INSIDE_IN extended permit ip any any

access-group INSIDE_IN in interface inside
```

* A) 許可される（`permit ip any any` にヒット）
* B) 拒否される（`deny ip object-group user Sales-Group` にヒット）
* C) パケットがドロップされる（ユーザー マッピングが失敗するため）
* D) WebAuth ポータルへリダイレクトされる

#### 解答・解説
**正解: B**

**解説**:
ASA の Access List は上から順に評価されます。`user_sales` は `Sales-Group` (`corp\Sales-Dept`) に所属しているため、2 行目の `access-list INSIDE_IN extended deny ip object-group user Sales-Group host 10.1.1.50` に合致し、明示的に拒否（Deny）されます。3 行目の `permit ip any any` には達しません。

---

### 問題 2: [トラブルシュート] FMC Identity Policy に PassiveID ユーザーが反映されない問題

#### 質問
エンジニアが Cisco ISE PassiveID と FMC を pxGrid 経由で連携させ、FTD にて Identity Policy (`PassiveID`) を構成しました。しかし、ドメイン PC からアクセスしたトラフィックがすべて `Unknown User` として判定され、デフォルト ルールにドロップします。FMC のエキスパート モードで `sfid.log` を確認したところ、以下のログが出力されていました。

```text
ERROR: pxGrid client connection failed: TLS handshake failure - certificate revoked or untrusted CA.
```

このトラブルの直接の原因と、解決するための最も適切なアクションはどれか。

* A) Active Directory DC 側で WMI ポート (TCP 135) がブロックされているため、DC のファイアウォールを解除する。
* B) ISE と FMC 間の pxGrid 接続において、FMC に ISE の Internal/Root CA 証明書がインポートされていないか、証明書チェーンが不完全であるため、FMC の Identity Sources 設定で ISE Root CA を再インポートする。
* C) FMC の Realm 設定で Base DN の記述が間違っているため、LDAP ツリーを修正する。
* D) ISE の PassiveID サービスで `User Inactivity Timeout` が短すぎるため、タイマーを延長する。

#### 解答・解説
**正解: B**

**解説**:
ログメッセージ `TLS handshake failure - certificate revoked or untrusted CA` は、FMC と ISE 間の pxGrid TLS セッション確立時に、FMC 側で ISE の pxGrid サーバー証明書を発行した CA (Root/Intermediate CA) を信頼できていないことを示しています。FMC の ISE Identity Source 設定にて、ISE の CA 証明書チェーンをインポートし、相互信頼関係を正常化する必要があります。

---

### 問題 3: [Design] 大規模マルチ DC 環境における ISE PassiveID の冗長化・スケール設計

#### 質問
多数の Active Directory Domain Controller (DC) および多数のドメイン端末が存在する企業環境において、ISE 3.x を用いた PassiveID アーキテクチャを設計します。WMI ポーリングのオーバーヘッドと WAN 帯域の負荷を抑え、高信頼な IP-to-User マッピングを維持するための設計として、**最も不適切なアプローチ**はどれか。

* A) 各 DC に Cisco PassiveID Agent (専用エージェント) をインストールし、WMI のアクティブ ポーリングからエージェント推進のプッシュ通知型に変更する。
* B) 全拠点の DC から中央の ISE PAN (Primary Administration Node) に向けて直接 WMI ポーリングを行い、集約処理させる。
* C) 拠点ごとに Dedicated な ISE PSN (PassiveID サービスを有効化) を配置し、ローカル DC からのログ収集を分散処理させる。
* D) ISE と AD DC 間で NTP 時刻同期を維持し、ログのタイムスタンプ不整合による誤判定を防ぐ。

#### 解答・解説
**正解: B**

**解説**:
多数の DC に対して中央の単一ノード（特に管理ノードである PAN）から WAN 越しに直接 WMI ポーリングを行う設計は、WMI/DCOM トラフィックによる WAN 帯域の圧迫、DC 側の CPU 高負荷、および ISE 側のスレッド枯渇を招くため非常に不適切です。PassiveID サービスを有効化した Dedicated PSN の分散配置（C）や、DC への Agent 導入（A）が推奨設計（Best Practice）となります。

---

### 問題 4: [実装] WSA における SGT と AD Group のハイブリッド条件ルール設定

#### 質問
Cisco WSA において、以下の要件を満たすアクセス ポリシーを構築する際の手順として正しいものを選択しなさい。

> 要件: 「`Finance` AD グループに所属し、かつ ISE より `SGT 10 (Finance_Dept)` が付与された端末からの Web 通信のみ、金融カテゴリ Web サイトへのアクセスを許可する。」

* A) SGT 用と AD グループ用で 2 つの別個の Identification Profile を作成し、Access Policy の AND 条件として結合する。
* B) 単一の Identification Profile にて ISE pxGrid 連携を指定し、Access Policy の `Users and Groups` タブで AD グループ `Finance` を指定し、`Custom Categories` / `SGT` 条件で `SGT 10` を同時のマッチ条件として定義する。
* C) SXP プロトコルを WSA に直接設定し、AD グループ検索を無効化する。
* D) WSA の LDAP 設定で SGT 属性を直接クエリするようにカスタム スキーマを変更する。

#### 解答・解説
**正解: B**

**解説**:
WSA では、単一の Identification Profile（ISE pxGrid 連携）を使用し、Access Policy 内で `Users and Groups` (AD グループ条件) と `SGT` 条件を同一ルール内で組み合わせて定義することで、ハイブリッドな AND マッチ条件を実現できます。

---

### 問題 5: [トラブルシューティング] WSA で pxGrid 経由のユーザー情報が特定不可（Unknown）になる現象

#### 質問
WSA の Identification Profile にて `Transparently identify users with Cisco ISE` を有効にしましたが、クライアントからの HTTP リクエストがすべて `Unidentified` となり、デフォルトの Access Policy に落下します。WSA CLI の `useridentitystatus` では `pxGrid Status: Connected` と表示されています。トラブルシューティングとして次に確認すべき事項として適切なものはどれか。

* A) WSA と ISE 間の NTP 時刻のズレがないか確認する。
* B) クライアントの送信元 IP アドレスが WSA の Identification Profile の `Subnets` 範囲に含まれているか確認する。
* C) ISE の Live Logs で、対象 IP アドレスに対して正しく Authenticated Session / PassiveID Session が保持されているか確認する。
* D) 上記のすべて。

#### 解答・解説
**正解: D**

**解説**:
pxGrid 接続自体が `Connected` であっても、マッピング失敗が起きる原因としては、(1) WSA 側の Subnet 定義から対象 IP が漏れている、(2) ISE 側でそもそも対当 IP のセッション情報が存在しない、(3) 時刻ズレによるセッション失効、のいずれもが該当します。したがって「上記のすべて」が正解です。

---

### 問題 6: [コンフィグ読解] FTD Identity Policy における PassiveID と Captive Portal のフォールバック評価

#### 質問
FMC 上で構成された以下の Identity Policy ルールの評価順序に関する説明のうち、正しいものはどれか。

* Rule 1: Name `Rule_Passive`, Action `Passive Authentication`, Realm `AD_Realm`, Subnet `192.168.10.0/24`
* Rule 2: Name `Rule_Active`, Action `Active Authentication`, Realm `AD_Realm`, Subnet `192.168.10.0/24`

* A) `192.168.10.0/24` からの通信は常に Rule 1 と Rule 2 の両方でダブル認証される。
* B) Rule 1 で PassiveID マッピングが存在する場合（AD ログイン済み）、そのユーザー名で即座に識別完了となる。PassiveID マッピングが存在しない場合、自動的に Rule 2 へフォールバックし、Captive Portal 画面が表示される。
* C) Rule 1 で識別できなかったトラフィックは、即座に FTD によって Drop される。
* D) Rule 2 が下に配置されているため、Active Authentication は永久に実行されない。

#### 解答・解説
**正解: B**

**解説**:
FTD の Identity Policy では、上位に `Passive Authentication` ルール、下位に `Active Authentication` ルールを配置することで、「AD ドメイン端末（PassiveID）は透過アクセス、非ドメイン端末（MAB/未ログイン）は Captive Portal 認証画面へ誘導」という典型的なフォールバック動作を実現します。


## 🔗 参考リソース

Cisco 公式ドキュメントおよびテクニカル ガイドの一覧です。

* [Cisco Identity Services Engine Documentation](https://www.cisco.com/c/en/us/support/security/identity-services-engine/tsd-products-support-series-home.html)
* [Cisco pxGrid Developer Platform](https://developer.cisco.com/site/pxgrid/)
* [Cisco Secure Firewall Management Center Documentation](https://www.cisco.com/c/en/us/support/security/defense-center/tsd-products-support-series-home.html)
* [Cisco ASA Series Firewall Documentation](https://www.cisco.com/c/en/us/support/security/asa-5500-series-next-generation-firewalls/tsd-products-support-series-home.html)
* [Cisco Web Security Appliance Documentation](https://www.cisco.com/c/en/us/support/security/web-security-appliance/tsd-products-support-series-home.html)
* [Cisco Live On-Demand Library](https://www.ciscolive.com/global/on-demand-library.html)

---

## 📝 補足（Notes）

### 1. 概念図解: pxGrid によるマルチ プラットフォーム コンテクストの同期構造

```text
                  +--------------------------------+
                  | Active Directory Controller    |
                  | (User Logon / Event ID 4624)   |
                  +---------------+----------------+
                                  |
                           WMI / AD Agent
                                  v
                  +---------------+----------------+
                  |  Cisco ISE (PassiveID Engine)  |
                  |  - Maps IP -> User -> SGT      |
                  +---------------+----------------+
                                  |
                      pxGrid (XMPP / WebSocket)
         +------------------------+------------------------+
         |                        |                        |
         v                        v                        v
+--------+-------+       +--------+-------+       +--------+-------+
|   Cisco ASA    |       | Cisco FTD/FMC  |       |   Cisco WSA    |
| (IBFW / ACLs)  |       | (ACP Identity) |       | (URL/Decryption|
+----------------+       +----------------+       +----------------+
```

### 2. トラブルシューティング時の注意点

* **Event ID 4624 のログオン タイプの区別**:
  * PassiveID で有効なログオン タイプは主に Logon Type 2 (Interactive: ローカル ログオン) および Logon Type 10 (RemoteInteractive: RDP) または Logon Type 3 (Network logon) です。サービス アカウント等のネットワーク ログオンが誤検知されないよう、ISE 側のフィルタ設定を確認してください。
* **Private MAC アドレス問題**:
  * モバイル OS (iOS 14+, Android 10+) や Windows 11 のランダム MAC アドレス機能が有効な場合、IP-to-MAC-to-User の追跡で不整合が起きる可能性があります。ドメイン参加端末ではランダム MAC を無効化する GPO の適用を推奨します。


