---
layout: default
title: 4.16-MFA
nav_order: 16
parent: 4.0-Identity-Management
---

# 4.16 Integration of Cisco ISE with multifactor authentication

Cisco Identity Services Engine (ISE) と多要素認証 (MFA / Multi-Factor Authentication) の統合は、ネットワーク アクセス（802.1X、CWA、リモートアクセス VPN）および管理アクセス（TACACS+、ISE GUI/CLI Admin Access）において、単一のパスワード認証を超える高度なアイデンティティ検証とゼロトラスト セキュリティを実現するための不可欠な技術です。

---

## 📘 概要

Cisco ISE は、Duo Security、RSA SecurID、Azure AD (Entra ID)、Okta などの各種 MFA プロバイダーと柔軟に連携する集中型 AAA / アイデンティティ ノードとして機能します。

### 機能概要

* **Duo Authentication Proxy 連携**: ISE から RADIUS または TACACS+ 経由で Duo Auth Proxy へ要求をプロキシし、プライマリ認証（Active Directory / LDAP / RADIUS）とセカンダリ認証（Duo Push、Passcode、電話発信）を二段階で実行します。
* **SAML 2.0 Federation (IdP 連携)**: ISE の CWA (Central Web Authentication)、My Devices Portal、Sponsor Portal、BYOD Portal、および ISE 管理 GUI ログインにおいて、ISE を SAML SP (Service Provider) とし、Azure AD / Entra ID、Duo SSO、Okta などの外部 IdP と HTTPS/SAML 2.0 経由で連携して MFA を適用します。
* **RSA SecurID (SDI / RADIUS) 連携**: RSA Authentication Manager と Native SDI (SecurID API) プロトコルまたは RADIUS 経由で連携し、ハードウェア/ソフトウェア トークンによるワンタイム パスワード (OTP) 認証を実施します。
* **External RADIUS Token 連携**: 汎用 RADIUS Token サーバー (SafeNet、Vasco、RSA、Duo RADIUS) を ISE の Identity Source として登録し、Challenge-Response 方式で 2FA を処理します。

### 利用目的

1. **アイデンティティ盗用リスクの排除**: 単一の静的パスワード漏洩による不正侵入を防御し、プッシュ通知承認や OTP による二重検証を強要します。
2. **コンプライアンス準拠**: PCI-DSS、NIST SP 800-63、ISO 27001、GDPR などの規制フレームワークで要求されるネットワーク機器・リモートアクセスに対する MFA 導入要件を満たします。
3. **リモートアクセスおよび管理者アクセスの保護**: VPN (ASA / FTD AnyConnect) やスイッチ/ルータの CLI/GUI 管理者アクセス (TACACS+) に対して MFA を動的に要求します。

### どのような場面で利用するか

* **リモートアクセス VPN ユーザーの厳格な認証**: AnyConnect 接続時に、ISE を介して Active Directory 認証と Duo Push を組み合わせた 2FA を実施する場合。
* **ネットワーク管理者の Command / Login 認可保護**: ネットワーク機器への SSH / Console ログイン時、TACACS+ 認証プロセスの中で Duo MFA や RSA SecurID 認証を同時にクリアさせる場合。
* **ゲスト / BYOD ポータルでの SAML SSO MFA**: 社内 CWA ゲスト ポータルや BYOD オンボーディング時に Azure AD / Duo SSO を呼び出し、多要素認証をパスしたユーザーのみにアクセスを許可する場合。

---

## 🔑 要点

Cisco ISE と MFA 統合における主要構成要素と設計上の考慮事項を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | RADIUS Proxy、SAML 2.0、SDI (SecurID API) の 3 つの主要アーキテクチャにより、ネットワーク層から Web ポータル層まで包括的な MFA を提供。 |
| **用途** | VPN 認証 (802.1X/RADIUS)、WebAuth/CWA 認証、TACACS+ 管理者認証、ISE Web GUI/CLI 管理者認証の MFA 化。 |
| **メリット** | 既存の AD / LDAP 構成を変更せずに MFA を追加可能。SAML 統合によりブラウザベースのモダン MFA (WebAuthn/FIDO2) をサポート。 |
| **デメリット** | RADIUS 経由の Duo Auth Proxy 構成ではタイムアウト設計がシビア。SAML 認証は非 Web 通信（純粋な 802.1X supplicant）には直接適用不可。 |
| **対応 MFA プロバイダー** | Cisco Duo Security, RSA SecurID (Authentication Manager), Microsoft Azure AD / Entra ID, Okta, Ping Identity, SafeNet KeySecure/SAS など。 |
| **制限事項** | RADIUS チャレンジ応答における EAP タイプ（PEAP-GTC や EAP-TTLS が必要、MSCHAPv2 では対話型 Challenge が不可）の制約。 |
| **設計上の注意点** | RADIUS タイムアウト時間（デフォルト 5 秒から 30〜60 秒へ拡張）、Duo Auth Proxy 冗長化（Load Balancer または Identity Source Sequence によるフォールバック）。 |

---

## 🏗 動作原理

ISE と MFA プロバイダーの連携動作原理を、RADIUS プロキシ方式と SAML 2.0 方式の通信フローで解説します。

### 1. Duo Authentication Proxy (RADIUS 経由) 通信フロー

```text
+----------+          +---------------+          +---------------+          +------------------+          +---------------+          +---------------+
| Endpoint |          | NAD (ASA/FTD) |          | Cisco ISE     |          | Duo Auth Proxy   |          | Active Direct.|          | Duo Cloud     |
+----+-----+          +-------+-------+          +-------+-------+          +--------+---------+          +-------+-------+          +-------+-------+
     |                        |                          |                           |                          |                          |
     | -- 1. VPN/RADIUS Auth ->|                          |                           |                          |                          |
     |    (User + Pass)       | -- 2. RADIUS Access-Req->|                           |                          |                          |
     |                        |    (User + Pass)         | -- 3. RADIUS Access-Req ->|                          |                          |
     |                        |                          |    (User + Pass)          | -- 4. LDAP/AD Auth ----->|                          |
     |                        |                          |                           |<-- 5. AD Auth Success ---|                          |
     |                        |                          |                           | --- 6. HTTPS/API Duo Push ------------------------->|
     |                        |                          |                           |                                                     | -- 7. Push to Phone
     |<==============================================================================|=====================================================|    (Approve)
     |                        |                          |                           |<--- 8. Duo Push Approved ---------------------------|
     |                        |                          |<-- 9. RADIUS Access-Accept|                          |                          |
     |                        |<-- 10. RADIUS Access-Acc-|                           |                          |                          |
     |<-- 11. VPN Connected --|                          |                           |                          |                          |
```

### 2. SAML 2.0 Web Portal (CWA / My Devices) 通信フロー

```text
+----------+          +---------------+          +---------------+          +--------------------+
| Endpoint |          | NAD (Switch)  |          | Cisco ISE     |          | SAML IdP (Azure AD)|
+----+-----+          +-------+-------+          +-------+-------+          +---------+----------+
     |                        |                          |                            |
     | --- 1. HTTP Request -->|                          |                            |
     |                        | --- 2. HTTP Redirect --->|                            |
     |<-----------------------+    (to ISE CWA Portal)   |                            |
     | --- 3. HTTPS Get Portal ------------------------->|                            |
     |<--- 4. SAML AuthnRequest (Redirect to IdP) -------|                            |
     | --- 5. HTTPS Get (AuthnRequest) ---------------------------------------------->|
     |<=== 6. Primary Auth + MFA (Password + Authenticator App/FIDO2) ===============>|
     |<--- 7. SAML Response (Signed Assertion) --------------------------------------|
     | --- 8. HTTPS Post SAML Response ----------------->|                            |
     |                                                   | --- 9. Validate Assertion  |
     |                                                   | --- 10. Issue CoA to NAD ->|
     |<--- 11. Access Granted Page ----------------------|                            |
```

---

## ⚙ 動作シーケンス

認証リクエストがどのように処理されるか、詳細なパケット処理シーケンスを順番に説明します。

1. **アクセス要求の発生**: エンドポイント（AnyConnect VPN、Web ブラウザ、SSH クライアント）が NAD（ASA、FTD、Catalyst Switch）に対してアクセス要求を開始します。
2. **ISE への RADIUS/TACACS+ 送信**: NAD はクレデンシャル（ユーザー名、パスワード）を格納した RADIUS Access-Request または TACACS+ Authentication Request を ISE に送信します。
3. **ISE Authentication Policy の評価**: ISE は着信リクエストを受信し、ポリシー セットの Authentication Policy にて Identity Source（Duo Auth Proxy、RSA SecurID、Identity Source Sequence）を選択します。
4. **MFA サーバーへのプロキシ / 照会**:
   * **Duo RADIUS/TACACS+ の場合**: ISE はクレデンシャルをそのまま Duo Auth Proxy サーバー（RADIUS/TACACS+ リスナ）へ送信します。Duo Auth Proxy が内部で Active Directory 認証を成功させた後、Duo Cloud へ API 呼出を行いユーザーのスマートフォンへ Duo Push を発信します。
   * **RSA SecurID (SDI) の場合**: ISE は Native SDI クライアントとして RSA Authentication Manager へ SecurID パコード（Passcode + PIN）を送信し検証します。
   * **SAML 2.0 の場合**: ISE はユーザーのブラウザを SAML IdP のログイン URL に 302 リダイレクトし、ブラウザ上で 1st ファクター（パスワード）および 2nd ファクター（Azure Authenticator プッシュ通知等）をクリアさせます。
5. **MFA 応答の受信**: ISE は Duo/RSA/SAML から成功レスポンス（RADIUS Access-Accept、SDI Success、または検証済み SAML Assertion）を受信します。
6. **Authorization Policy 評価とレスポンス返却**: ISE は認可ポリシーを評価し、VLAN、dACL、SGT、または AnyConnect 属性を含む RADIUS Access-Accept（または TACACS+ Pass）を NAD へ返却します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において MFA 統合が要求された場合の重点対策ポイントを整理します。

### 1. Blueprintで重要なポイント

* **Duo Auth Proxy 経由の 2FA リダイレクト設定**: ISE が Primary RADIUS/TACACS+ サーバーとして振る舞いつつ、バックエンドで Duo Auth Proxy を参照するプロキシ構成、または ISE が Duo Auth Proxy を External RADIUS Server として参照する構成。
* **SAML 2.0 IdP 統合（CWA / Portal 認証）**: ISE の Administrative Access や Guest/BYOD Portal において Azure AD または Duo SSO を IdP として登録し、SAML 属性マッピング（Groups, Email, SAML NameID）を行う設定。
* **RSA SecurID Native SDI 連携**: ISE に `sdconf.rec` (RSA 構成ファイル) をインポートし、Node Secret の自動生成・リセット手順を把握すること。
* **タイマーおよび再送設定の最適化**: MFA（プッシュ承認）の人間による手動操作時間を考慮し、NAD、ISE、Duo Auth Proxy の RADIUS タイムアウト値を適切に設計すること（デフォルト 5 秒ではプッシュ承認前にタイムアウトエラーとなる）。

### 2. ラボ試験で設定させられそうな内容

* **ASA/FTD VPN + ISE + Duo Auth Proxy**: AnyConnect ユーザーのプライマリ AD 認証および Duo Push による 2FA の一括適用。
* **TACACS+ 管理アクセスの MFA 化**: スイッチ/ルータへの CLI ログイン時に Duo Auth Proxy (TACACS+ リスナ) を参照させ、SSH ログイン時にスマホへ Duo Push を飛ばす構成。
* **ISE CWA ゲストポータル + SAML MFA**: CWA リダイレクト後に Azure AD / Duo SSO ログイン画面を表示させ、MFA 成功後に RADIUS CoA を発効してフルアクセスへ昇格させる構成。

### 3. よくある設定ミス

* **RADIUS / TACACS+ タイムアウト値の変更忘れ**: NAD 側 (`radius-server timeout 30` や `tacacs-server timeout 30`) および ISE 側 (`External RADIUS Server Timeout: 30`) の値を変更しないと、ユーザーがスマホで Approve ボタンを押す前に NAD が Server Dead と判断して認証失敗する。
* **Duo Auth Proxy の 1st Auth / 2nd Auth ループ**: Duo Auth Proxy の `[radius_server_auto]` 設定で、プライマリ認証先を ISE に向け、ISE がさらに Duo Auth Proxy に要求を送ることで無限ループが発生する構成エラー。
* **SAML 証明書ミスマッチと NTP 不一致**: ISE と SAML IdP (Azure AD / Duo) の時刻がズレている場合、SAML Assertion の Invalid Time Range エラーで認証が拒否される。
* **RSA SecurID Node Secret 不整合**: ISE と RSA Authentication Manager 間で Node Secret の不一致が発生し、認証拒否（"Node Secret Mismatch"）となる問題。

---

## 🛠 設定方法

具体例として、1) Duo Authentication Proxy 設定、2) ISE 側 External RADIUS / SAML 設定、3) ASA/FTD/スイッチ CLI 設定を掲載します。

### 1. Duo Authentication Proxy コンフィグ (`authproxy.cfg`)

Duo Auth Proxy サーバー (Linux/Windows) の構成ファイル例です。

```text
[main]
debug=true

; --- 1st Factor: Active Directory 接続設定 ---
[ad_client]
host=192.168.1.10
service_account_username=corp\ise_duo_svc
service_account_password=Password123!
search_dn=DC=corp,DC=local

; --- Duo Cloud 連携設定 (Duo Admin Panel から取得) ---
[duo_provider1]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com

; --- RADIUS Server (ISE からの要求を受信するリスナ) ---
[radius_server_auto]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com
radius_ip_1=10.1.1.100
radius_secret_1=cisco123
client=ad_client
port=1812
failmode=safe
```

### 2. Cisco ISE 側の GUI 設定手順

#### A. External RADIUS Server (Duo Auth Proxy) の登録
1. `Administration > Identity Management > External Identity Sources > RADIUS Token` を開く。
2. `Add` をクリックし、Name: `Duo_Auth_Proxy_Token` を指定。
3. `General` タブ:
   * Host IP: `192.168.1.50` (Duo Auth Proxy IP)
   * Shared Secret: `cisco123`
   * Authentication Port: `1812`
   * Server Timeout: `30` 秒 (プッシュ通知承認待ちのため必須)
   * Retry Count: `1`
4. `Authentication` タブ:
   * Password Authentication Protocol: `PAP` または `MSCHAPv2` (Duo の設定に合致させる)

#### B. SAML 2.0 External IdP (Azure AD / Duo SSO) の登録
1. `Administration > Identity Management > External Identity Sources > SAML IdPs` を開く。
2. `Add` をクリックし、Name: `AzureAD_MFA_IdP` を指定。
3. `Import` をクリックし、Azure AD / Duo SSO からダウンロードした `IdP Metadata XML` をインポート。
4. `Export` をクリックし、ISE の `SP Metadata XML` をダウンロードして Azure AD 側に登録。
5. `Groups` タブにて SAML Attribute 名 (例: `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`) と ISE 内部グループをマッピング。

### 3. Cisco ASA / FTD Remote Access VPN 認証設定

```bash
! --- Cisco ASA CLI コンフィグ ---

! 1. AAA サーバーグループの作成 (ISE 経由 Duo MFA)
aaa-server ISE_MFA_GROUP protocol radius
aaa-server ISE_MFA_GROUP (inside) host 10.1.1.100
 key cisco123
 authentication-port 1812
 acct-port 1813
! RADIUS タイムアウト値を 30 秒に自動再送を抑制
timeout 30

! 2. AnyConnect 向け Tunnel Group への適用
tunnel-group AnyConnect_MFA_TG type remote-access
tunnel-group AnyConnect_MFA_TG general-attributes
 authentication-server-group ISE_MFA_GROUP
 default-group-policy AnyConnect_MFA_GP
```

```bash
! --- Cisco Catalyst スイッチ CLI コンフィグ (TACACS+ 管理アクセス Duo MFA) ---

! 1. TACACS+ サーバーの定義 (タイムアウト 30 秒)
tacacs server ISE_TACACS_MFA
 address ipv4 10.1.1.100
 key cisco123
 timeout 30

aaa group server tacacs+ ISE_TACACS_GROUP
 server name ISE_TACACS_MFA

! 2. AAA Authentication & Authorization 適用
aaa authentication login default group ISE_TACACS_GROUP local
aaa authorization exec default group ISE_TACACS_GROUP local
```


## 🔍 検証コマンド

ISE およびネットワーク機器、Duo Auth Proxy における検証・デバッグコマンドを表形式で整理します。

| 目的 | コマンド / 確認場所 |
| --- | --- |
| **ISE 認証ログ確認** | ISE GUI: `Operations > RADIUS > Live Logs` (Failure Code, Auth Method, Identity Source 確定) |
| **Duo Auth Proxy リアルタイム ログ** | Duo Server: `tail -f /opt/duoauthproxy/log/authproxy.log` |
| **ASA RADIUS デバッグ** | ASA CLI: `<code>debug radius flag</code>`, `<code>show aaa-server ISE_MFA_GROUP</code>` |
| **FTD RADIUS デバッグ** | FTD CLI: `<code>system support firewall-engine-debug</code>`, `<code>show aaa-server</code>` |
| **IOS-XE RADIUS デバッグ** | Switch CLI: `<code>debug radius authentication</code>`, `<code>show aaa servers</code>` |
| **IOS-XE TACACS+ デバッグ** | Switch CLI: `<code>debug tacacs authentication</code>`, `<code>debug tacacs authorization</code>` |
| **RSA SecurID ステータス確認** | ISE GUI: `Administration > Identity Management > External Identity Sources > RSA SecurID > Test Connection` |
| **SAML IdP トラッキング** | ISE GUI: `Operations > Live Logs` (SAML Response & Assertion XML ログ) |

---

## 🚨 トラブルシュート

ISE と MFA 連携時に発生しやすい障害症状と対処方法を表形式で整理します。

| 症状 | 原因 | 確認コマンド / 箇所 | 対処方法 |
| --- | --- | --- | --- |
| **ユーザーが Duo Push 承認前に Timeout エラーとなる** | NAD / ISE 側の RADIUS タイムアウト値がデフォルト（5秒）のまま。 | NAD: `<code>show aaa-server</code>`<br>ISE: Duo Token Server 設定 | NAD の `timeout` を `30` 秒に、ISE の Server Timeout を `30` 秒に変更する。 |
| **Duo Push 通知がスマホに届かない** | Duo Auth Proxy から Duo Cloud (api-*.duosecurity.com:443) への Outbound 通信が遮断。 | `authproxy.log`: `[ERROR] Connection failed to api-*.duosecurity.com` | ファイアウォールで Duo Auth Proxy から Outbound TCP 443 を許可する。 |
| **Duo 1st Auth (AD) で "Invalid Credentials" エラー** | `authproxy.cfg` の `[ad_client]` アカウント パスワード誤り、またはユーザー AD パスワード誤り。 | `authproxy.log`: `[AD] Authentication failed for user` | `authproxy.cfg` の bind アカウント情報および AD 認証情報を修正する。 |
| **SAML 認証で "Invalid SAML Assertion" エラー** | ISE と SAML IdP (Azure AD) 間で NTP 時刻同期がズレている、または SAML 証明書期限切れ。 | ISE: `<code>show clock</code>`<br>ISE SAML Live Logs | NTP サーバーを設定し時刻同期を確立する。新証明書を Re-import する。 |
| **RSA SecurID で "Node Secret Mismatch" エラー** | ISE と RSA Authentication Manager 間で保持されている Node Secret キーが不一致。 | ISE SecurID Settings / RSA Admin Console | ISE 側で Node Secret をクリアし、RSA 側で Agent オブジェクトの Node Secret を Clear して再生成する。 |
| **TACACS+ SSH ログイン時に Duo Push が発動しない** | Duo Auth Proxy に `[tacacs_plus_server]` セクションが設定されていない。 | `authproxy.cfg` 内容 | `authproxy.cfg` に `[tacacs_plus_server]` および `[tacacs_plus_client]` を正しく記述する。 |

---

## ⚠ 制限事項

* **非 Web 802.1X における SAML 2.0 非対応**: 従来の 802.1X (EAP-TLS、PEAP) は EAP パケット交換であるため、ブラウザ リダイレクトを前提とする SAML 2.0 認証を直接適用できません。SAML MFA は CWA/Portal 認証または VPN 認証で適用します。
* **EAP-MSCHAPv2 における Challenge-Response 制限**: 802.1X パススルー認証で EAP-MSCHAPv2 を使用する場合、対話型 Challenge-Response 画面を出せないため、Duo Push や SMS などの自動プッシュ型 MFA のみが使用可能（Passcode 手入力不可）となります。
* **Duo Auth Proxy タイムアウトの上限**: AnyConnect やスイッチサプリカントのクライアント側タイムアウト制限（通常 60 秒以内）を超えるタイムアウト設定は接続エラーを引き起こします。

---

## 🔄 他技術との関連

* **Remote Access VPN (ASA / FTD)**: AnyConnect VPN 接続時のプライマリ認証 + Duo MFA プロキシとして ISE を配置。
* **Central Web Authentication (CWA)**: スイッチ/WLC の CWA リダイレクト先ポータルにおいて SAML 2.0 Duo/Azure AD MFA を呼び出し。
* **TACACS+ Device Administration**: 管理者の SSH/Console ログイン時に Duo Auth Proxy 経由で Push MFA を発動しコマンド認可と連携。
* **TrustSec (SGT)**: MFA クリア後に ISE 認可ポリシーで特定の SGT (例: `SGT 10: Secure_Employees`) を動的付与。

---

## 🧩 比較表

MFA 統合における主要アーキテクチャの比較表です。

| 比較項目 | Duo Auth Proxy (RADIUS/TACACS+) | SAML 2.0 Federation (Azure AD / Duo SSO) | RSA SecurID Native (SDI) |
| --- | --- | --- | --- |
| **適用領域** | 802.1X、VPN (RADIUS)、TACACS+ CLI | CWA Portal、My Devices Portal、VPN (SAML) | 802.1X (GTC)、VPN、ISE Admin GUI/CLI |
| **主要プロトコル** | RADIUS / TACACS+ (UDP 1812/TCP 49) | HTTPS / SAML 2.0 (TCP 443) | Native SDI (UDP 5500) / RADIUS |
| **認証要因** | Duo Push, Phone Call, Passcode | Push, OTP, FIDO2/WebAuthn, Passwordless | Hard/Soft Token OTP (6-8桁) |
| **ユーザー体験** | 自動 Push または Passcode 付記 | ブラウザベースのリッチ MFA 画面 | トークン コード手入力 |
| **構成の複雑さ** | 中（Proxy サーバーの保守が必要） | 低〜中（メタデータ交換のみ） | 中（`sdconf.rec` および Agent 管理） |

---

## 💡 ベストプラクティス

1. **タイムアウトカスケードの設計**:
   * NAD RADIUS Timeout: `30 seconds` (Retries: 1)
   * ISE External RADIUS Timeout: `30 seconds` (Retries: 1)
   * Duo Auth Proxy Client Timeout: `30 seconds`
2. **Duo Auth Proxy の冗長化**: 2 台以上の Duo Auth Proxy サーバーをデプロイし、ISE の `Identity Source Sequence` または `RADIUS Token Server Group` にて Load Balance / Failover 構成にします。
3. **Emergency Local Bypass (緊急ローカルフォールバック)**: Duo Cloud や WAN 障害発生時に管理者・ユーザーがロックアウトされないよう、ISE 内で AD 直接認証または Local Identity Store への自動フォールバック条件 (`If Auth-Proxy Unreachable -> Continue`) を構成します。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な 10 個の演習シナリオを掲載します。各問題には背景、要件、省略のない設定例、および検証方法を含めています。

---

### サンプル 1: ASA AnyConnect VPN + ISE + Duo Auth Proxy (Duo Push MFA) 構成

#### 問題
Cisco ASA において AnyConnect 接続要求を受信した際、ISE を経由して Duo Authentication Proxy へ照会し、AD 認証および Duo Push 承認を強制するリモートアクセス VPN 構成を構築しなさい。

#### 要件
* ASA は RADIUS サーバーとして ISE (`10.1.1.100`) を参照すること。
* ISE は Duo Auth Proxy (`192.168.1.50`) を External RADIUS Token サーバーとして参照すること。
* RADIUS タイムアウトは 30 秒に設定し、プッシュ通知承認待ちでタイムアウトしないようにすること。

#### 設定例

```text
# --- Duo Auth Proxy 構成 (authproxy.cfg) ---

[ad_client]
host=192.168.1.10
service_account_username=corp\ise_svc
service_account_password=Password123!
search_dn=DC=corp,DC=local

[duo_provider1]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com

[radius_server_auto]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com
radius_ip_1=10.1.1.100
radius_secret_1=cisco123
client=ad_client
port=1812
failmode=safe
```

```bash
! --- Cisco ASA CLI コンフィグ ---

aaa-server ISE_DUO_GROUP protocol radius
aaa-server ISE_DUO_GROUP (inside) host 10.1.1.100
 key cisco123
 authentication-port 1812
 acct-port 1813
timeout 30

ip local pool VPN_POOL 10.20.10.1-10.20.10.100 mask 255.255.255.0

group-policy AnyConnect_MFA_GP internal
group-policy AnyConnect_MFA_GP attributes
 dns-server value 192.168.1.10
 vpn-tunnel-protocol ssl-client

tunnel-group AnyConnect_MFA_TG type remote-access
tunnel-group AnyConnect_MFA_TG general-attributes
 address-pool VPN_POOL
 authentication-server-group ISE_DUO_GROUP
 default-group-policy AnyConnect_MFA_GP
```

#### 検証方法
1. クライアント端末から AnyConnect で `AnyConnect_MFA_TG` に接続。
2. AD ユーザー名とパスワードを入力。
3. スマホに Duo Push 通知が届くので `Approve` をタップ。
4. ASA にて `show vpn-sessiondb detail anyconnect` を実行し、セッションが確立していることを確認。

---

### サンプル 2: FTD Remote Access VPN + ISE + Duo Auth Proxy (Secondary MFA) 構成

#### 問題
Cisco FTD において、AnyConnect VPN ユーザーの Primary 認証を AD (ISE 経由)、Secondary 認証を Duo Auth Proxy (Duo Push) とする Dual Authentication 構成を構築しなさい。

#### 要件
* Primary RADIUS: ISE (`10.1.1.100`)
* Secondary RADIUS: Duo Auth Proxy (`192.168.1.50`)
* 両 RADIUS サーバーのタイムアウトを 30 秒に設定すること。

#### 設定例 (FMC GUI & FTD CLI)

1. **FMC RADIUS Server Groups 設定**:
   * Group 1 (Primary): Name `ISE_Primary_AAA`, Server `10.1.1.100`, Key `cisco123`, Timeout `30`
   * Group 2 (Secondary): Name `Duo_Secondary_AAA`, Server `192.168.1.50`, Key `cisco123`, Timeout `30`
2. **RA VPN Remote Access Wizard 設定**:
   * Connection Profile: `FTD_DualAuth_VPN`
   * Authentication Type: `Primary and Secondary`
   * Primary Authentication Server: `ISE_Primary_AAA`
   * Secondary Authentication Server: `Duo_Secondary_AAA`

#### 検証方法
1. AnyConnect で FTD VPN に接続。
2. 認証画面で Username、Primary Password (AD)、Secondary Password (空欄または `push`) を入力。
3. スマホで Duo Push を承認後、VPN トンネルが確立することを確認。

---

### サンプル 3: Cisco Switch 802.1X / CWA + ISE + SAML 2.0 Duo SSO MFA 構成

#### 問題
スイッチ配下の未認証端末に対し CWA リダイレクトを実施し、ISE の Web Auth ポータル上で Duo SSO (SAML 2.0) による多要素認証を適用する構成を構築しなさい。

#### 要件
* スイッチに CWA リダイレクト ACL (`CWA_REDIRECT_ACL`) を適用すること。
* ISE CWA Portal の Identity Source として SAML IdP (`Duo_SSO_IdP`) を指定すること。

#### 設定例

```bash
! --- Cisco Switch CLI コンフィグ ---

ip access-list extended CWA_REDIRECT_ACL
 deny udp any any eq domain
 deny ip any host 10.1.1.100
 permit tcp any any eq www
 permit tcp any any eq 443

interface GigabitEthernet1/0/10
 switchport mode access
 switchport access vlan 100
 authentication port-control auto
 mab
 dot1x pae authenticator
 ip access-group CWA_REDIRECT_ACL in
```

* **ISE CWA Portal 設定**:
  1. `Work Centers > Guest > Portal & Components > Guest Portals > Central Web Auth Portal`
  2. `Authentication Settings > Identity Source` にて `Duo_SSO_IdP` (SAML) を選択。
  3. `Bypass Guest Portal` を有効にし、SAML ログイン成功後直ちに Access Granted ページへ遷移させる。

#### 検証方法
1. 端末をポート G1/0/10 に接続し MAB リダイレクトを発生させる。
2. ブラウザで HTTP 通信を発生させ、Duo SSO ログイン画面へ遷移することを確認。
3. SAML + Duo Push 成功後、ISE が RADIUS CoA を発行し、スイッチで `show authentication sessions interface g1/0/10` が `Authc Success` に更新されることを確認。

---

### サンプル 4: Cisco WLC CWA Self-Registration + Azure AD SAML MFA 構成

#### 問題
Cisco Catalyst 9800 WLC において、Guest Wi-Fi 接続時に CWA リダイレクトを発動し、Azure AD SAML 2.0 MFA で自己登録・認証を行う環境を構築しなさい。

#### 要件
* CWA Redirect ACL 名: `RED-ACL`
* Azure AD を SAML IdP として ISE にインポート済みであること。

#### 設定例

```bash
! --- Catalyst 9800 WLC CLI コンフィグ ---

ip access-list extended RED-ACL
 10 deny udp any any eq domain
 20 deny ip any host 10.1.1.100
 30 permit tcp any any eq www
 40 permit tcp any any eq 443

wlan Guest-SSID 2 Guest-SSID
 client association limit 0
 security wpa psk set-key ascii 0 Password123!
 security wpa akm psk
 no security wpa wpa2 ciphers aes
 security wpa wpa3 ciphers aes
 mac-filtering ISE_RADIUS_GROUP
 no shutdown
```

* **ISE Policy Set 設定**:
  * Authorization Rule: `If Wired_MAB AND Guest_Portal_SAML_Pass -> PermitAccess`

#### 検証方法
1. スマホを `Guest-SSID` に接続。
2. 自動表示される Captive Portal 画面から `Login with Azure AD` を選択。
3. Azure AD パスワード + Authenticator アプリ承認完了後、Wi-Fi アクセスが許可されることを確認。

---

### サンプル 5: ISE Admin Portal (GUI/CLI) + RSA SecurID Native SDI 認証構成

#### 問題
Cisco ISE の管理 GUI ログインおよび CLI SSH ログインに対し、RSA SecurID (Native SDI) 認証を強制するよう設定しなさい。

#### 要件
* RSA SecurID Agent 構成ファイル `sdconf.rec` を ISE にインポートすること。
* ISE Admin Access Policy で RSA SecurID を指定すること。

#### 設定例

1. **RSA SDI インポート**:
   * `Administration > Identity Management > External Identity Sources > RSA SecurID`
   * `Import` -> `sdconf.rec` を選択してアップロード。
   * Connection Test を実行し `Success` を確認。
2. **Admin Group / Policy マッピング**:
   * `Administration > System > Admin Access > Authentication`
   * Identity Source に `RSA_SecurID_Server` を指定。
   * Policy: `If RSA_SecurID-Group Mappings = Admin_RSA_Group -> SuperAdmin`

#### 検証方法
1. ISE GUI ログイン画面で RSA ユーザー名および RSA Token (PIN + OTP) を入力。
2. 管理者権限（SuperAdmin）で GUI ログインできることを確認。

---

### サンプル 6: ASA / FTD Management Access (TACACS+) + Duo Auth Proxy (TACACS+ MFA) 構成

#### 問題
Cisco ASA および FTD の CLI 管理者ログイン (SSH / Console) に対し、ISE を経由して Duo Auth Proxy 経由の TACACS+ MFA 認証を実施しなさい。

#### 要件
* Duo Auth Proxy に `[tacacs_plus_server]` を設定すること。
* 認証成功後、Privilege Level 15 を付与すること。

#### 設定例

```text
# --- Duo Auth Proxy authproxy.cfg (TACACS+) ---

[tacacs_plus_server]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com
tacacs_ip_1=10.1.1.100
tacacs_secret_1=cisco123
client=ad_client
service=tacacs_plus
```

```bash
! --- Cisco ASA CLI コンフィグ ---

aaa-server ISE_TACACS_MFA protocol tacacs+
aaa-server ISE_TACACS_MFA (inside) host 10.1.1.100
 key cisco123
 timeout 30

aaa authentication ssh console ISE_TACACS_MFA LOCAL
aaa authorization exec console ISE_TACACS_MFA LOCAL
```

#### 検証方法
1. SSH クライアントから ASA IP へ接続。
2. ユーザー名・パスワード入力後、スマホに Duo Push が届くので承認。
3. ASA CLI で `enable` なしで `privilege 15` プロンプト (`ASA#`) が表示されることを確認。

---

### サンプル 7: ISE My Devices Portal + SAML 2.0 MFA (Okta / Duo) 構成

#### 問題
社内ユーザーが自身の BYOD デバイスを登録・削除・管理するための ISE My Devices Portal において、Okta SAML 2.0 MFA による強力な認証を構成しなさい。

#### 要件
* Portal: `My Devices Portal (Default)`
* Identity Source: `Okta_SAML_IdP`

#### 設定例 (ISE GUI)

1. `Work Centers > BYOD > Portal & Components > My Devices Portals` を開く。
2. `Portal Settings > Authentication Methods` タブ:
   * Identity Source: `Okta_SAML_IdP` を選択。
3. `Save` をクリック。

#### 検証方法
1. ブラウザで `https://<ISE_IP>:8443/mydevices/` へアクセス。
2. Okta MFA ログイン画面へリダイレクトされ、2FA 成功後に My Devices ポータル画面が開くことを確認。

---

### サンプル 8: Switch CWA + ISE + RADIUS Token (RSA / SafeNet) 構成

#### 問題
Cisco スイッチでの CWA リダイレクト後、ISE Web Auth 画面にて 外部 RADIUS Token サーバー (RSA/SafeNet) に登録された OTP コードを入力してアクセスの認可を得る構成を構築しなさい。

#### 要件
* ISE に RADIUS Token Server (`SafeNet_Token_Server`) を定義すること。
* チャレンジ・レスポンス方式で OTP 検証を完了すること。

#### 設定例

1. **ISE RADIUS Token 定義**:
   * `Administration > Identity Management > External Identity Sources > RADIUS Token`
   * IP: `192.168.1.80`, Shared Secret: `cisco123`, Timeout: `30`
2. **CWA Portal Identity Source 指定**:
   * CWA Portal 設定にて Identity Source Sequence に `SafeNet_Token_Server` を含める。

#### 検証方法
1. スイッチ配下の PC で HTTP トラフィックを発動し CWA 画面へ遷移。
2. ユーザー名とハードウェア トークンの OTP コードを入力。
3. ISE が RADIUS Token 照会を成功させ、スイッチへ RADIUS CoA が送信されることを確認。

---

### サンプル 9: ISE Sponsor Portal + Active Directory + Duo RADIUS Auth Proxy MFA 構成

#### 問題
ゲスト アカウントを発行するスポンサー ユーザーが ISE Sponsor Portal にアクセスする際、AD パスワードと Duo Push の双方を通過しなければログインできないように設定しなさい。

#### 要件
* Identity Source Sequence 名: `Sponsor_Duo_MFA_Seq`
* 1st Factor: Active Directory, 2nd Factor: Duo RADIUS Proxy Token

#### 設定例

1. `Identity Source Sequence` の作成 (`Sponsor_Duo_MFA_Seq`):
   * Identity Sources: `Active_Directory`, `Duo_Auth_Proxy_Token`
2. `Sponsor Portal` の設定:
   * `Work Centers > Guest > Portal & Components > Sponsor Portals`
   * Identity Source に `Sponsor_Duo_MFA_Seq` を紐付け。

#### 検証方法
1. スポンサー ユーザーが `https://<ISE_IP>:8443/sponsor/` へアクセス。
2. AD 認証後、スマホに Duo Push が届き、承認後にスポンサー ポータルが開くことを確認。

---

### サンプル 10: ASA AnyConnect Dual Auth (Primary: AD via ISE, Secondary: Duo RADIUS) 構成

#### 問題
ASA AnyConnect VPN 接続において、Primary 認証を ISE 経由の AD 認証、Secondary 認証を Duo Auth Proxy の RADIUS 認証とする二重認証（Dual Authentication）を ASA 側で直接定義しなさい。

#### 要件
* Primary AAA Group: `ISE_AD_AAA` (ISE `10.1.1.100`)
* Secondary AAA Group: `Duo_Proxy_AAA` (Duo Auth Proxy `192.168.1.50`)

#### 設定例

```bash
! --- Cisco ASA CLI コンフィグ ---

aaa-server ISE_AD_AAA protocol radius
aaa-server ISE_AD_AAA (inside) host 10.1.1.100
 key cisco123
 timeout 15

aaa-server Duo_Proxy_AAA protocol radius
aaa-server Duo_Proxy_AAA (inside) host 192.168.1.50
 key cisco123
 timeout 30

tunnel-group AnyConnect_DualMFA_TG type remote-access
tunnel-group AnyConnect_DualMFA_TG general-attributes
 authentication-server-group ISE_AD_AAA
 secondary-authentication-server-group Duo_Proxy_AAA
 default-group-policy AnyConnect_MFA_GP
```

#### 検証方法
1. AnyConnect で `AnyConnect_DualMFA_TG` を選択。
2. ユーザー名、Password 1 (AD パスワード)、Password 2 (空欄/`push`) を入力。
3. ASA が両サーバーから Access-Accept を受領後、VPN トンネルが確立することを確認。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験・実技考察を意識した想定問題を 6 問掲載します。

---

### 問題 1 [コンフィグ読解]

以下の Duo Authentication Proxy コンフィグ (`authproxy.cfg`) を確認し、AnyConnect VPN ユーザーがログインを試みた際に Duo Push 通知が発生せず、AD 認証のみで通信が失敗する原因を指摘しなさい。

```text
[ad_client]
host=192.168.1.10
service_account_username=corp\svc_account
service_account_password=<SECRET_PASSWORD>
search_dn=DC=corp,DC=local

[radius_server_iframe]
ikey=<DUO_INTEGRATION_KEY>
skey=<DUO_SECRET_KEY>
api_host=api-xxxxxxxx.duosecurity.com
radius_ip_1=10.1.1.100
radius_secret_1=cisco123
client=ad_client
port=1812
```

#### 解答・解説
* **原因**: セクション名が `[radius_server_iframe]` となっている点。`iframe` 方式は Web アプリケーション用リダイレクトポータル用であり、AnyConnect や 802.1X などの非 Web RADIUS クライアントからの自動 Push 認証には対応していません。
* **対処**: セクション名を `[radius_server_auto]` に変更します。これにより、Duo Auth Proxy は AD 1st Auth 成功後に自動的に Duo Push 通知をトリガーするようになります。

---

### 問題 2 [トラブルシュート]

受講者が ASA AnyConnect VPN + ISE + Duo Auth Proxy 構成の動作検証を行っている。ユーザーが AnyConnect でパスワードを入力すると、スマホに Duo Push 通知が正常に届き `Approve` をタップした。しかし、AnyConnect クライアント上では "Authentication Failed: Timeout" と表示され VPN 接続が拒否される。

ISE Live Logs を確認すると `24205 RADIUS Request Timeout` が記録されている。この障害の根本原因と、修正すべき設定コマンド/項目を答えなさい。

#### 解答・解説
* **根本原因**: ASA (NAD) および ISE 側の RADIUS タイムアウト初期値（5 秒）が短すぎるため、ユーザーがスマホで Duo Push 承認操作を完了する前に ASA/ISE がタイムアウトと判定して処理を打ち切っている。
* **修正方法**:
  1. ASA CLI にて、AAA サーバーグループのタイムアウトを 30 秒以上に拡張:
     `aaa-server ISE_GROUP (inside) host 10.1.1.100` -> `timeout 30`
  2. ISE GUI にて `RADIUS Token Server` 設定の Server Timeout を `30` 秒に変更。

---

### 問題 3 [Design]

企業の全社セキュリティ方針として、社内 Guest Wi-Fi (CWA リダイレクト) 接続時に Azure AD (Entra ID) SAML 2.0 MFA を必須化することが決定した。

WLC 側リダイレクト ACL (`REDIRECT_ACL`)、ISE 側 SAML 設定、および通信フロー設計において考慮すべきセキュリティおよびネットワーク要件を 3 つ挙げなさい。

#### 解答・解説
1. **Redirect ACL での FQDN/IP バイパス設計**: 未認証状態の端末が Azure AD ログイン画面 (`login.microsoftonline.com`) および 2FA アプリ通信 (Apple APNs / Google FCM) にアクセスできるよう、WLC の Redirect ACL および WLC ACL / DNS ACL で例外許可を定義する必要がある。
2. **SAML 属性マッピングと Role 分離**: Azure AD から返却される SAML Assertion 内の Group Claim (`http://schemas.microsoft.com/ws/2008/06/identity/claims/groups`) を ISE 側で受信し、ISE 認可ポリシーで正しく内部グループ / SGT にマッピングする必要がある。
3. **NTP 時刻同期の厳格化**: SAML 2.0 の Assertion Validation では厳格なタイムスタンプチェックが行われるため、ISE ノードおよび WLC、Azure AD (クラウド) 間で NTP 時刻の同期（誤差数秒以内）が必須である。

---

### 問題 4 [実装]

Cisco Switch への SSH CLI ログイン (TACACS+) において、ISE を介して Duo Auth Proxy を参照する 2FA 認証を導入した。管理者が SSH ログインを試みた際、Duo Push 承認後に Console に `% Authorization failed` と表示されログインが拒否される。

ISE 上で認証（Authentication）は成功している場合、どの設定不足が原因と考えられるか答えなさい。

#### 解答・解説
* **原因**: TACACS+ Authorization（認可）ポリシーの設定不足、または Duo Auth Proxy / ISE 間で TACACS+ Privilege Level (Privilege 15) や Shell Command の Attribute が正常に変換・返却されていない。
* **対策**: ISE の TACACS+ Authorization Policy にて、認証成功後の Shell Profile に `Privilege 15` が割り当てられているか確認し、かつ Switch CLI に `aaa authorization exec default group ISE_TACACS local` が設定されていることを確認する。

---

### 問題 5 [トラブルシュート]

ISE と RSA Authentication Manager (SecurID) を Native SDI プロトコルで連携させている環境において、RSA サーバーの変更後に ISE からの認証がすべて "Node Secret Error" で失敗するようになった。

障害をクリアし、正常な SecurID 認証を再開させるための ISE および RSA 側の手順を述べなさい。

#### 解答・解説
* **手順**:
  1. **RSA Authentication Manager 側**: RSA Security Console を開き、該当する ISE ピア Agent オブジェクトのプロパティから `Clear Node Secret` を実行。
  2. **ISE 側**: ISE GUI (`Administration > Identity Management > External Identity Sources > RSA SecurID`) を開き、`Clear Node Secret` ボタンをクリック。
  3. **再認証の試行**: ユーザー認証を 1 回実行することで、ISE と RSA サーバー間で新しい Node Secret キーが自動発行・同期され、正常状態へ復旧する。

---

### 問題 6 [コンフィグ読解]

以下の ISE Identity Source Sequence (`MFA_Seq`) の設定内容を確認し、Duo Auth Proxy サーバーが停止（Unreachable）した場合の挙動を説明しなさい。

* **Identity Source Sequence**: `MFA_Seq`
  * 1st: `Duo_RADIUS_Token` (External RADIUS Token Server)
  * 2nd: `Internal Users`
* **Advanced Search Option**:
  * `If Auth-Proxy Unreachable -> Treat as Unknown User and Continue`

#### 解答・解説
* **挙動**: Duo Auth Proxy サーバーがネットワーク障害等でダウン (`Unreachable`) した場合、ISE は処理を中断せずフォールバック処理を実行します。Sequence の次順位である `Internal Users` (ISE 内部ローカルユーザーデータベース) へ検索を移行し、ローカルに登録された緊急用管理者アカウント等による認証評価を継続します。


## 🔗 参考リソース

Cisco 公式ドキュメントおよび Cisco Live 資料の参照リソース一覧です。

* Cisco ISE Administration Guide - Managing External Identity Sources: https://www.cisco.com/c/en/us/td/docs/security/ise/3-1/admin_guide/b_ise_admin_3_1.html
* Cisco Duo Authentication Proxy Configuration Guide: https://duo.com/docs/authproxy-reference
* Cisco Technical Notes - Integrate Cisco ISE with Duo Authentication Proxy for Two-Factor Authentication
* Cisco Live BRKSEC-3032 - Advanced Cisco ISE Integration with Duo and SAML IdPs
* Cisco Technical Notes - Configure SAML 2.0 Identity Provider with Cisco ISE
* Cisco ASA Configuration Guide - Configuring AAA and MFA for AnyConnect VPN

---

## 📝 補足（Notes）

### 図解・注意点まとめ

1. **タイムアウト設計の連鎖**:
   `Client Timeout (60s) > NAD RADIUS Timeout (30s) = ISE Server Timeout (30s) = Duo Proxy Timeout (30s)` の関係を厳守すること。
2. **SAML 認証の適用範囲**:
   802.1X ポート認証ではサプリカントが HTML/JS をレンダリングできないため SAML MFA は不可。CWA ポータル、AnyConnect WebAuth、または SAML VPN トンネルグループで適用すること。
3. **Identity Source Sequence のフォールバックロジック**:
   `User Not Found` と `Unreachable` を明確に区別し、障害時に意図しない認証バイパスが発生しないようポリシーを設計すること。


