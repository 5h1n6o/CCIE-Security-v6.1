---
layout: default
title: 4.17-DUO
nav_order: 17
parent: 4.0-Identity-Management
---

# 4.17 Access control and single sign-on using Cisco DUO security technology

Cisco Duo Security は、クラウド主導型の多要素認証 (MFA: Multi-Factor Authentication)、Single Sign-On (SSO)、アダプティブ アクセス ポリシー、およびデバイスのポスチャ/ヘルスの可視化を組み合わせた、シスコのゼロトラスト（Zero Trust Network Access: ZTNA）アクセス制御ソリューションの中心を担うテクノロジーです。

---

## 📘 概要

Cisco Duo Security は、ユーザーのアイデンティティの完全性とアクセスを試みる端末（デバイス）のセキュリティ状態を包括的に検証し、ネットワーク、VPN、クラウドアプリケーション、オンプレミス Web アプリケーション、およびインフラ（SSH/RDP）へのアクセス制御と SSO を提供します。

### 機能概要

* **Duo Multi-Factor Authentication (MFA)**: プッシュ通知（Duo Push）、One-Time Password (OTP)、FIDO2/WebAuthn（Biometrics/Security Keys）、電話発信・SMS など多様な 2FA メソッドを提供。
* **Duo Single Sign-On (SSO)**: SAML 2.0 / OpenID Connect (OIDC) 標準に準拠したクラウドネイティブ SSO サービス。Active Directory、Azure AD (Entra ID)、Okta などの各種 Active Directory / IdP をプライマリ アイデンティティ ソースとして統合。
* **Duo Network Gateway (DNG)**: SSH やオンプレミス Web アプリケーション（HTTP/HTTPS）に対し、クライアントレスまたは最小限のプロキシ構成で MFA 認証付きのセキュア リモートアクセスを提供。
* **Duo Authentication Proxy**: RADIUS、LDAP、TACACS+ トラフィックを中継し、Cisco ASA/FTD VPN、Cisco ISE、Catalyst スイッチ、WLC 等のオンプレミス ネットワーク機器へ 2FA を透過的に統合するオンプレミス用プロキシ サービス。
* **Device Health / Trusted Endpoints**: 端末の OS バージョン、ブラウザ、パスコード有効化、ディスク暗号化、セキュリティソフトの稼働状態を検証し、未準拠端末のアクセスをブロック。

### 利用目的

1. **ゼロトラスト アクセス制御の実現**: 「誰が（User）」「どの端末から（Device）」「どこへ（Application）」アクセスしているかをリアルタイムにコンテクスト評価し、最小権限アクセスを適用。
2. **パスワード依存リスクの低減と利便性向上**: SAML 2.0 ベースの SSO により、ユーザーのサインオン回数を削減しつつ、コンテクストに応じた柔軟な MFA を発動。
3. **オンプレミスインフラとクラウドの統合管理**: VPN (ASA/FTD AnyConnect)、AAA (ISE)、管理アクセス (TACACS+) から、SaaS アプリ（Office 365, Salesforce）まで同一のポリシー エンジンで一元保護。

### どのような場面で利用するか

* **リモートアクセス VPN ユーザーの Duo MFA 強制**: Cisco ASA または Cisco FTD (Secure Firewall) の AnyConnect (Cisco Secure Client) VPN 接続時に Duo Push を強制する場合。
* **Cisco ISE ポータル / ネットワークアクセスの 2FA 化**: CWA ゲストポータル、BYOD オンボーディング、MyDevices ポータルや、ISE Admin GUI / CLI ログイン時に Duo SSO / MFA を適用する場合。
* **クラウドおよびオンプレミス Web アプリへの SAML SSO 導入**: ユーザーに一度の Duo MFA 認証でクラウドアプリおよび社内 Web アプリへのアクセスを許可する場合。

---

## 🔑 要点

Cisco Duo Security のコア機能および設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | クラウド主導のアダプティブ アクセス制御ポリシー。Duo Auth Proxy（RADIUS/LDAP/TACACS+）および Duo SSO（SAML 2.0/OIDC）による柔軟な統合。 |
| **用途** | VPN 認証（ASA/FTD）、802.1X/CWA 認証（ISE）、インフラ管理アクセス（TACACS+）、クラウド/Web アプリ SSO、ZTNA/DNG。 |
| **メリット** | Duo Push によるエンドユーザーの圧倒的な利便性。エージェントレス/ポータブルなデバイス ヘルス チェック。数分で導入可能なクラウド サービス。 |
| **デメリット** | インターネット接続（Duo Cloud API への HTTPS 通信）が不可欠。オフライン環境ではレスポンス ポータルまたはオフライン OTP（Duo Mobile）へ限定。 |
| **対応統合プロトコル** | RADIUS, LDAP/LDAPS, TACACS+, SAML 2.0, OpenID Connect, OIDC/OAuth2, REST API (Auth API / Admin API / Accounts API)。 |
| **制限事項** | RADIUS チャレンジ応答において、クライアント/プロトコル側の制限（MS-CHAPv2 では対話型 Challenge が不可、PAP/EAP-GTC 等が必要）が存在。 |
| **設計上の注意点** | RADIUS タイムアウト時間（通常 5 秒から 30〜60 秒へ変更）、Duo Auth Proxy の HA/冗長化（複数プロキシ + LB / ISE Identity Source Sequence）。 |

---

## 🏗 動作原理

Cisco Duo Security の動作原理を、オンプレミス RADIUS プロキシ構成（VPN / ISE 連携）と SAML 2.0 SSO 構成の通信フローで解説します。

### 1. Duo Authentication Proxy (RADIUS 経由) 通信フロー

```text
+----------+          +---------------+          +---------------+          +------------------+          +---------------+          +---------------+
| Endpoint |          | NAD (ASA/FTD) |          | Cisco ISE     |          | Duo Auth Proxy   |          | Active Direct.|          | Duo Cloud     |
+----+-----+          +-------+-------+          +-------+-------+          +--------+---------+          +-------+-------+          +-------+-------+
     |                        |                          |                           |                          |                          |
     | -- 1. VPN Auth Req --->|                          |                           |                          |                          |
     |    (User + Password)   | -- 2. RADIUS Access-Req->|                           |                          |                          |
     |                        |    (User + Password)     | -- 3. RADIUS Access-Req ->|                          |                          |
     |                        |                          |    (User + Password)      | -- 4. Primary Auth ----->|                          |
     |                        |                          |                           |    (LDAP/AD 389/636)     |                          |
     |                        |                          |                           |<-- 5. AD Auth Success ---|                          |
     |                        |                          |                           | --- 6. HTTPS/API Duo Push ------------------------->|
     |                        |                          |                           |     (Port 443 Outbound)                            | -- 7. Duo Push
     |<==============================================================================|=====================================================|    to Phone
     |                        |                          |                           |<--- 8. Duo Push Approved ---------------------------|
     |                        |                          |<-- 9. RADIUS Access-Accept|                          |                          |
     |                        |<-- 10. RADIUS Access-Acc-|                           |                          |                          |
     |<-- 11. VPN Granted ----|                          |                           |                          |                          |
```

### 2. Duo SSO (SAML 2.0) 通信フロー

```text
+----------+          +---------------+          +---------------+          +-------------------+
| Endpoint |          | Cisco ISE /   |          | Duo SSO       |          | Active Directory /|
| (Browser)|          | Service Prov. |          | (Cloud)       |          | Azure AD (Entra)  |
+----+-----+          +-------+-------+          +-------+-------+          +---------+---------+
     |                        |                          |                            |
     | --- 1. Access App ---->|                          |                            |
     |                        | --- 2. SAML Request ---->|                            |
     |<-----------------------+    (Redirect to Duo SSO) |                            |
     | --- 3. HTTPS Get -------------------------------->|                            |
     |                        |                          | --- 4. Primary Auth Query ->|
     |                        |                          |<--- 5. Primary Auth OK ----|
     |<======================= 6. Duo MFA Push (Prompt) =============================|
     | --- 7. Approve Push ----------------------------->|                            |
     |<--- 8. SAML Response (Signed Assertion) ----------|                            |
     | --- 9. POST SAML Response ----------------------->|                            |
     |<--- 10. Access Granted ---------------------------|                            |
```

---

## ⚙ 動作シーケンス

詳細なパケット処理とデータフローの時系列シーケンスを解説します。

1. **アクセス要求と一次認証**: ユーザーが VPN 接続または SSO 対応 Web サイトへのアクセスを開始し、ユーザー名とパスワードを入力します。
2. **要求の中継**: 認証機器（ASA/FTD または ISE）はクレデンシャルを RADIUS パケットとしてオンプレミスの Duo Authentication Proxy へ転送します（SAML の場合は Duo SSO ポータルへリダイレクト）。
3. **プライマリ認証（一次検証）**: Duo Authentication Proxy は設定された `[ad_client]` または `[ldap_client]` モジュールを使用し、Active Directory Domain Controller (DC) に LDAP/LDAPS 通信を行って一次パスワードを検証します。
4. **セカンダリ認証（MFA 呼び出し）**: プライマリ認証が成功すると、Duo Authentication Proxy は Outbound 443 (HTTPS) を使用して Duo Cloud REST API (`api-xxxx.duosecurity.com`) に暗号化リクエストを送信します。
5. **Duo Push の発行と承認**: Duo Cloud はユーザーのモバイル端末（Duo Mobile アプリ）へプッシュ通知を発行します。ユーザーが端末で「Approve」をタップすると、承認結果が Duo Cloud 経由で Duo Authentication Proxy に返却されます。
6. **アクセス許可と動的制御**: Duo Authentication Proxy は ISE/NAD に対して RADIUS Access-Accept を返却します。ISE/NAD は必要に応じて VLAN、dACL、SGT などの認可パラメータを適用してセッションを確立します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Securityラボ試験において、Cisco Duo Security の統合は、ISE、ASA、FTD (FMC)、WSA、Catalyst スイッチとの組み合わせで出題される極めて重要な実技トピックです。

### Blueprintで重要なポイント

* **Duo Authentication Proxy のパラメータ設計**: `authproxy.cfg` における `[radius_client]`, `[ad_client]`, `[radius_server_auto]`, `[radius_server_challenge]` の正しいセクション記述とプロトコルマッピング。
* **RADIUS タイムアウトの最適化**: デフォルトの 5 秒タイムアウトでは Duo Push 承認前に NAD/ISE がタイムアウト（Fail）するため、NAD および ISE 側で RADIUS タイムアウトを `30` 秒〜`60` 秒に増長設定する必須ルール。
* **SAML 2.0 Web Auth / CWA 連携**: ISE CWA ゲスト/BYOD ポータル、My Devices ポータル、または ISE Admin ログインにおいて、Duo SSO を SAML IdP として登録し、Entity ID、Assertion Consumer Service (ACS) URL、Signing Certificate を正しく対話バインドするスキル。
* **Duo Network Gateway (DNG) と SSH/Web プロキシ**: オンプレミス Web サーバーおよび SSH 機器に対する Clientless ZTNA リダイレクト構成。

### ラボ試験で設定させられそうな内容

1. **ASA/FTD AnyConnect VPN + Duo MFA (Duo Auth Proxy 経由)**: ASA または FTD (FMC) の AnyConnect 接続に対し、Duo Auth Proxy を介した AD 一次認証 + Duo Push 認証を構築する。
2. **Cisco ISE + Duo Auth Proxy (Identity Source Sequence 連携)**: ISE の Identity Source として Duo Auth Proxy (RADIUS Server) を登録し、802.1X/MAB/CWA 認可ポリシー内でセカンダリ認証として統合する。
3. **ISE CWA / Sponsor Portal + Duo SSO (SAML 2.0)**: ISE の CWA ポータルにおいて SAML 2.0 外部 IdP として Duo SSO を追加し、ブラウザベースの 2FA を強制する。
4. **TACACS+ 管理アクセスの MFA 保護**: スイッチ/ルータの CLI ログイン時に Duo Auth Proxy (TACACS+ パススルー) を経由させて 2FA を適用する。

### よくある設定ミス

* **RADIUS タイムアウト未変更**: ASA/FTD/ISE 側の RADIUS Server タイムアウトが 5 秒のままで、ユーザーが Duo Push をタップする前に `Authentication Timeout` で失敗する。
* **Duo Auth Proxy の `ikey`, `skey`, `api_host` 誤記述**: Duo Admin Panel から取得した Integration Key、Secret Key、API Hostname の打ち間違い。
* **暗号化プロトコルの不一致**: RADIUS の Shared Secret 誤り、または LDAP/LDAPS (ポート 389/636) 通信での CA 証明書インポート漏れ。
* **SAML 属性マッピングのミスマッチ**: Duo SSO から返却される SAML 属性 (`NameID`, `Email`, `Groups`) と ISE SAML Attribute Mapping 設定の相違。

### showコマンドから状態を判断する問題・debugログ

* RADIUS 通信トラブル時: `show aaa-servers`, `debug radius` (ASA/IOS-XE)
* Duo Auth Proxy ログ: `/opt/duoauthproxy/usr/local/duoauthproxy/log/autoproxy.log` (Linux) / `C:\Program Files\Duo Security Authentication Proxy\log\autoproxy.log` (Windows)

---

## 🛠 設定方法

Cisco Duo Authentication Proxy、Cisco ASA VPN 連携、Cisco ISE SAML SSO 連携の具体例を記載します。

### 1. Duo Authentication Proxy 構成 (`authproxy.cfg`)

Duo Authentication Proxy の設定ファイル (`authproxy.cfg`) 例です。Primary 認証先として Active Directory (`192.168.1.10`) を参照し、RADIUS リスナー (Port 1812) として動作します。

```ini
; ==============================================================================
; Duo Authentication Proxy Configuration (authproxy.cfg)
; ==============================================================================

[main]
debug=true

; --- Active Directory Primary Authentication Client ---
[ad_client]
host=192.168.1.10
host_2=192.168.1.11
service_account_username=corp\duoservice
service_account_password=Password123!
search_dn=DC=corp,DC=local

; --- RADIUS Server Auto Mode (Primary Auth + Automatic Duo Push) ---
[radius_server_auto]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com
radius_ip_1=10.1.1.100
radius_secret_1=cisco123
client=ad_client
port=1812
failmode=safe
exempt_primary_bind=false
exempt_ou_1=OU=ServiceAccounts,DC=corp,DC=local
```

### 2. Cisco ASA RADIUS Server & VPN 構成 (CLI)

```bash
! --- ASA RADIUS サーバーグループおよび Duo 向けタイムアウト調整 ---
aaa-server DUO_PROXY protocol radius
aaa-server DUO_PROXY (inside) host 10.1.1.200
 key cisco123
 authentication-port 1812
 accounting-port 1813
 timeout 60
 retry-interval 1

! --- AnyConnect Tunnel Group への適用 ---
tunnel-group AnyConnect_TG type remote-access
tunnel-group AnyConnect_TG general-attributes
 authentication-server-group DUO_PROXY
 default-group-policy AnyConnect_GP
```

### 3. Cisco ISE SAML 2.0 Identity Provider (Duo SSO) 構成 (GUI 手順)

1. **Duo Admin Panel 設定**:
   * `Applications > Add Application` -> `Cisco ISE` または `Generic SAML Service Provider` を選択。
   * Entity ID: `https://ise.corp.local:8443/portal/SSO`
   * Assertion Consumer Service (ACS) URL: `https://ise.corp.local:8443/portal/SSOResponse`
   * SAML Response 署名証明書および SAML Metadata XML ファイルをダウンロード。
2. **Cisco ISE 設定**:
   * `Administration > Identity Management > External Identity Sources > SAML IdPs` -> `Add`。
   * IdP Name: `Duo_SSO_IdP`
   * `Import` をクリックし、Duo から取得した SAML Metadata XML をインポート。
   * `Groups` タブにて SAML 属性 `http://schemas.xmlsoap.org/claims/Group` を ISE 内部グループにマッピング。
   * `Portals > CWA Portal` を開き、Authentication Method を `SAML IdP (Duo_SSO_IdP)` に変更。


## 🔍 検証コマンド

Cisco Duo 連携の動作確認およびステータス検証に使用する主要コマンドを表形式で整理します。

| 目的 | コマンド |
| --- | --- |
| **ASA RADIUS サーバー状態確認** | `<code>show aaa-server DUO_PROXY</code>` |
| **ASA リアルタイム RADIUS デバッグ** | `<code>debug radius flag protocol</code>` |
| **IOS-XE RADIUS デバッグ** | `<code>debug radius authentication</code>`, `<code>debug radius verbose</code>` |
| **IOS-XE TACACS+ デバッグ** | `<code>debug tacacs authentication</code>`, `<code>debug tacacs events</code>` |
| **Duo Auth Proxy サービス状態 (Linux)** | `<code>/opt/duoauthproxy/bin/authproxyctl status</code>` |
| **Duo Auth Proxy リアルタイム ログ追跡** | `<code>tail -f /opt/duoauthproxy/usr/local/duoauthproxy/log/autoproxy.log</code>` |
| **Duo Connectivity 診断ツール** | `<code>/opt/duoauthproxy/bin/authproxyctl support</code>` |
| **ISE Live Logs / Details** | ISE GUI: `<code>Operations > RADIUS > Live Logs</code>` |


## 🚨 トラブルシュート

Duo 統合時に発生しやすいトラブル症状、原因、確認コマンド、および対処方法をまとめます。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **VPN 接続時に Authentication Timeout で切断される** | NAD / ISE 側の RADIUS タイムアウトが短すぎる（5 秒等）。 | `<code>show aaa-server</code>`, `autoproxy.log` | ASA/FTD/ISE 側の RADIUS timeout を `30`〜`60` 秒に変更する。 |
| **Duo Auth Proxy 起動エラー (`authproxyctl start` 失敗)** | `authproxy.cfg` の構文エラー、ポート重複、または Shared Secret 未定義。 | `<code>authproxyctl status</code>`, `autoproxy.log` | `authproxy.cfg` のインデント・キー名を確認・修正する。 |


| **一次認証失敗エラー** | Active Directory 接続不可、または LDAP 通信不通。 | `autoproxy.log`, `<code>tcpdump -i any port 389</code>` | `authproxy.cfg` 内のドメイン設定および AD 接続を確認する。 |
| **Duo Push 通知がスマホに届かない** | 端末の通知オフ、または Auth Proxy から Duo Cloud (443) への Outbound 通信遮断。 | `<code>authproxyctl support</code>`, プロキシ ネットワーク設定 | Auth Proxy サーバーから Duo Cloud への 443 通信を許可する。 |
| **SAML CWA ログイン後に Invalid SAML Response** | ISE と Duo SSO 間での時刻ズレ（NTP）、または証明書の不一致。 | ISE ログ, `show ntp` | 全ノードの NTP 同期を実施し、Duo SSO 署名 CA 証明書を ISE にインポートする。 |


## ⚠ 制限事項

* **インターネット依存性**: Duo Cloud への HTTPS Outbound 通信（TCP 443）が途絶した場合、Push 認証や SAML SSO は利用不可（`failmode=safe` の場合は一次認証のみで許可、`failmode=secure` の場合はアクセス遮断）。
* **CHAP/MS-CHAPv2 RADIUS チャレンジの制約**: Duo Authentication Proxy は RADIUS チャレンジ・レスポンスにおいて、PAP または EAP-GTC プロトコルを要求します。MS-CHAPv2 では対話型 Challenge パケットがサポートされないため、`[radius_server_auto]` による自動 Push モードを使用するか、EAP-TTLS/PAP 構成を選択する必要があります。
* **SAML 認証の非 Web アプリ制約**: 従来型の非 Web プロトコル（純粋な 802.1X CLI サプリカントやネイティブ SSH 通信）では SAML 2.0 リダイレクト画面を表示できないため、Duo Auth Proxy (RADIUS/TACACS+) 経由の 2FA を使用する必要があります。

---

## 🔄 他技術との関連

* **Cisco ISE (Identity Services Engine)**: ISE を RADIUS プロキシまたは SAML SP として動作させ、Duo と組み合わせることで、認可ポリシー（dACL, SGT, Dynamic VLAN）と Duo MFA を完全連動させます。
* **Cisco ASA / FTD (Secure Firewall)**: Remote Access VPN (AnyConnect / Secure Client) の認証ソリューションとして Duo MFA / Duo SSO を組み込みます。
* **Cisco TrustSec (SGT)**: Duo MFA 成功後に ISE が返却する SGT に基づき、ネットワークのマイクロセグメンテーションを実行します。

---

## 🧩 比較表

Duo 統合アーキテクチャの比較表です。

| 項目 | Duo Authentication Proxy (RADIUS/LDAP) | Duo SSO (SAML 2.0 / OIDC) | Duo Network Gateway (DNG) |
| --- | --- | --- | --- |
| **主対象** | Remote Access VPN, ISE 802.1X, TACACS+ | Web アプリ、SAML ポータル (ISE CWA) | オンプレミス Web, SSH (ZTNA) |
| **インフラ配置** | オンプレミス VM/Server にプロキシ設置 | 完全クラウド（Duo Cloud SSO） | オンプレミス/DMZ プロキシ Gateway |
| **一次認証** | AD / LDAP パススルー | Duo Central / Azure AD / AD | Duo SSO / SAML IdP |
| **二次認証 (MFA)** | Automatic Duo Push / Passcode | Duo Push, WebAuthn, Touch ID | Duo Push, WebAuthn, Touch ID |
| **利点** | 既存 RADIUS/TACACS+ インフラへ無修正で導入可能 | モダンブラウザ機能 (FIDO2/Passkeys) 対応 | クライアントレス ZTNA アクセス |

---

## 💡 ベストプラクティス

1. **Duo Authentication Proxy の HA 構成**: 単一障害点を排除するため、最低 2 台の Duo Auth Proxy をデプロイし、ISE / ASA 側の RADIUS サーバーグループでプライマリ/セカンダリ構成またはロードバランサー配下に配置します。
2. **RADIUS Timeout は 60 秒に統一**: ユーザーがスマートフォンを探して Duo Push を承認するまでの時間を考慮し、NAD および ISE の RADIUS タイムアウトを `60` 秒に設定します。
3. **Failmode の慎重な選択**: 認証プロキシ障害時にアクセスを許可する `failmode=safe` と、拒否する `failmode=secure` をセキュリティ要件に応じて選択します。高セキュリティ環境では `failmode=secure` + HA 構成が推奨されます。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: Cisco ASA AnyConnect VPN + Duo Authentication Proxy (RADIUS Auto Push)

#### 問題
社内リモートアクセス VPN ユーザーに対し、Active Directory 認証の成功後に自動的に Duo Mobile アプリへの Push 通知を発行する 2FA 認証環境を構築しなさい。

#### 要件
* Duo Authentication Proxy (`10.1.1.200`) をオンプレミスに配置し、AD (`192.168.1.10`) へのプライマリ認証を実施すること。
* ASA (`10.1.1.1`) 側の RADIUS タイムアウト時間を 60 秒に拡張し、Duo Push の承認を待機できるようにすること。
* ASA の Tunnel Group `AnyConnect-Duo-TG` に対し、Duo RADIUS サーバーグループをバインドすること。

#### 設定例

```bash
! --- 1. Duo Authentication Proxy Configuration (authproxy.cfg) ---
! [main]
! debug=true
! [ad_client]
! host=192.168.1.10
! service_account_username=corp\\duoservice
! service_account_password=Password123!
! search_dn=DC=corp,DC=local
!
! [radius_server_auto]
! ikey=DIXXXXXXXXXXXXXXXXXX
! skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
! api_host=api-xxxxxxxx.duosecurity.com
! radius_ip_1=10.1.1.1
! radius_secret_1=cisco123
! client=ad_client
! port=1812
! failmode=safe

! --- 2. Cisco ASA CLI Configuration ---
aaa-server DUO_RADIUS_GROUP protocol radius
aaa-server DUO_RADIUS_GROUP (inside) host 10.1.1.200
 key cisco123
 authentication-port 1812
 accounting-port 1813
 timeout 60
 retry-interval 1

tunnel-group AnyConnect-Duo-TG type remote-access
tunnel-group AnyConnect-Duo-TG general-attributes
 authentication-server-group DUO_RADIUS_GROUP
 default-group-policy AnyConnect-Duo-GP
```

#### 検証方法
1. AnyConnect クライアントから `AnyConnect-Duo-TG` グループを選択し、AD クレデンシャルを入力。
2. スマホの Duo Mobile アプリにプッシュ通知が届き、「Approve」をタップ。
3. ASA CLI で `show vpn-sessiondb detail anyconnect` を実行し、セッションが確立されていることを確認。

---

### サンプル 2: Cisco ISE + Duo Auth Proxy (Identity Source Sequence 連携)

#### 問題
Cisco ISE の 802.1X 認証および CWA ポータル認証において、Duo Auth Proxy を外部 RADIUS サーバーとして登録し、一次認証（AD）と MFA（Duo）を一元的に処理する Identity Source Sequence を構成しなさい。

#### 要件
* ISE 上で RADIUS Token Server として Duo Auth Proxy (`10.1.1.200`) を登録すること。
* RADIUS タイムアウトを 30 秒、Retries を 1 に設定すること。
* Identity Source Sequence `Duo_MFA_Sequence` を作成し、Duo RADIUS サーバーを指定すること。

#### 設定例

```bash
! --- Cisco ISE GUI 設定手順 ---
! 1. External Identity Sources 登録:
!    Administration > Identity Management > External Identity Sources > RADIUS Token
!    Name: Duo_Auth_Proxy_Server
!    Host IP: 10.1.1.200, Shared Secret: cisco123, Port: 1812
!    Timeout: 30, Retry: 1

! 2. Identity Source Sequence の作成:
!    Administration > Identity Management > Identity Source Sequences
!    Name: Duo_MFA_Sequence
!    Authentication Search List に Duo_Auth_Proxy_Server を追加。

! 3. Policy Sets 認証ルールの更新:
!    Policy > Policy Sets > Default > Authentication Policy
!    Rule: 802.1X_VPN_Users -> Use: Duo_MFA_Sequence
```

#### 検証方法
1. 802.1X または CWA ログインを実行。
2. ISE GUI `Operations > RADIUS > Live Logs` を確認し、Identity Source として `Duo_Auth_Proxy_Server` が使用され、認証が成功（Access-Accept）していることを検証。

---

### サンプル 3: Cisco ISE CWA (Central Web Authentication) + Duo SSO (SAML 2.0) 連携

#### 問題
Cisco ISE の Central Web Authentication (CWA) ポータルにおいて、認証プロバイダーとして SAML 2.0 連携による Duo SSO を構成し、Web ログイン時に Duo MFA を強制させなさい。

#### 要件
* Duo SSO (SAML 2.0) からダウンロードした Metadata XML を ISE にインポートし、IdP `Duo_SSO` として登録すること。
* CWA ゲスト/従業員ポータルの Authentication Method に `Duo_SSO` をバインドすること。
* SAML 属性 `Group` に基づき、認可ポリシーで `PermitAccess` および dACL を動的割り当てすること。

#### 設定例

```bash
! --- Cisco ISE SAML & Portal GUI 設定 ---
! 1. SAML IdP 登録:
!    Administration > Identity Management > External Identity Sources > SAML IdPs
!    Import Metadata: Duo_SSO_Metadata.xml
!    Name: Duo_SSO_Provider

! 2. CWA Portal の適用:
!    Work Centers > Guest > Portal & Components > Guest Portals > Central Web Authentication Portal
!    Portal Settings > Authentication Options > Identity source sequence: Duo_SSO_Provider

! 3. Authorization Policy:
!    Rule: CWA_Duo_Authenticated
!    Condition: Duo_SSO_Provider:Group EQUALS Employees
!    Permissions: PermitAccess
```

#### 検証方法
1. Web ブラウザで外通信を発生させ、ISE CWA ポータルへリダイレクト。
2. Duo SSO ログイン画面に遷移し、パスワード入力および Duo Push 承認を実行。
3. ISE Live Logs で SAML 認証成功および CoA 発行ログを確認。

---

### サンプル 4: Cisco FTD (Secure Firewall / FMC) + Duo Auth Proxy RADIUS 構成

#### 問題
CMC 管理下の Cisco FTD において、RA-VPN 接続時に Duo Auth Proxy 経由で 2FA を実行する RADIUS サーバーオブジェクトを作成し、FlexVPN / AnyConnect 認証に紐付けなさい。

#### 要件
* FMC オブジェクト管理で RADIUS Server Group `Duo_RADIUS_FMC` を作成すること。
* タイムアウト値を 60 秒に設定し、PAP プロトコルを指定すること。

#### 設定例 (FMC GUI 設定手順)

```bash
! 1. FMC オブジェクト作成:
!    Objects > Object Management > RADIUS Server Group > Add RADIUS Server Group
!    Name: Duo_RADIUS_FMC
!    Authentication Protocol: PAP
!    Group Items: Primary IP 10.1.1.200, Key cisco123, Timeout 60, Retry 1

2. RA-VPN 接続設定へのバインド:
!    Devices > VPN > Remote Access > Edit AnyConnect_VPN
!    AAA > Authentication Server: Duo_RADIUS_FMC
!    Policy Deploy を実施。
```

#### 検証方法
1. AnyConnect 接続を開始し、Duo Push 承認後、FTD CLI にて `show vpn-sessiondb detail anyconnect` を確認。

---

### サンプル 5: TACACS+ 管理者アクセス (IOS-XE) + Duo Auth Proxy 2FA 統合

#### 問題
Catalyst スイッチへの SSH 管理者ログイン（TACACS+）に対し、Duo Auth Proxy を介した AD 一次認証と Duo Push 二次認証を要求しなさい。

#### 要件
* `authproxy.cfg` 内で `[tacacs_plus_server_auto]` リスナーを定義すること。
* スイッチ側で TACACS+ タイムアウトを 30 秒に設定すること。

#### 設定例

```bash
! --- 1. Duo Auth Proxy (authproxy.cfg) ---
! [tacacs_plus_server_auto]
! ikey=DIXXXXXXXXXXXXXXXXXX
! skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
! api_host=api-xxxxxxxx.duosecurity.com
! tacacs_ip_1=10.1.1.50
! tacacs_secret_1=cisco123
! client=ad_client
! port=49

! --- 2. Cisco IOS-XE CLI Configuration ---
tacacs server DUO_TACACS
 address ipv4 10.1.1.200
 key cisco123
 timeout 30

aaa group server tacacs+ DUO_TACACS_GROUP
 server name DUO_TACACS

aaa authentication login default group DUO_TACACS_GROUP local
```

#### 検証方法
1. スイッチ (`10.1.1.50`) へ SSH 接続。
2. AD パスワード入力後、スマホに Duo Push 通知が届き「Approve」をタップすると CLI プロンプトが表示されることを確認。


### サンプル 6: Duo Authentication Proxy の Active Directory LDAPS (636) 暗号化構成

#### 問題
Duo Auth Proxy と AD DC 間でプレーンテキスト LDAP 通信を排除し、LDAPS (TCP 636) による暗号化チャネル経由で一次認証を実施するよう `authproxy.cfg` を設定しなさい。

#### 要件
* AD DC (`192.168.1.10`) への接続プロトコルを `ldaps` に変更すること。
* AD のルート CA 証明書 (`ca.crt`) を Auth Proxy サーバーに配置し、証明書検証を有効化すること。

#### 設定例

```ini
; --- authproxy.cfg (LDAPS Configuration) ---
[ad_client]
host=192.168.1.10
service_account_username=corp\\duoservice
service_account_password=Password123!
search_dn=DC=corp,DC=local
transport=ldaps
ssl_ca_filepath=/opt/duoauthproxy/conf/ca.crt
ssl_verify_hostname=true
```

#### 検証方法
1. `/opt/duoauthproxy/bin/authproxyctl restart` を実行。
2. `autoproxy.log` で `LDAPS connection established successfully` のログを確認。

---

### サンプル 7: Duo Auth Proxy の HA (High Availability) & 冗長構成

#### 問題
Duo Auth Proxy 障害時の単一障害点を排除するため、2 台の Auth Proxy (`10.1.1.200` および `10.1.1.201`) を使用した ASA RADIUS Failover 構成を構築しなさい。

#### 要件
* ASA 上で Primary (`10.1.1.200`) および Secondary (`10.1.1.201`) を同一 AAA グループに登録すること。
* Retries を 1 回に抑制し、Primary 応答不可時に即座に Secondary にフェイルオーバーすること。

#### 設定例

```bash
! --- Cisco ASA CLI Configuration ---
aaa-server DUO_HA_GROUP protocol radius
aaa-server DUO_HA_GROUP (inside) host 10.1.1.200
 key cisco123
 authentication-port 1812
 timeout 30
 retry-interval 1
aaa-server DUO_HA_GROUP (inside) host 10.1.1.201
 key cisco123
 authentication-port 1812
 timeout 30
 retry-interval 1
```

#### 検証方法
1. Primary Proxy サービスを停止 (`authproxyctl stop`)。
2. VPN 接続をテストし、ASA が Secondary Proxy 経由で Duo Push を正常発行することを確認。

---

### サンプル 8: Cisco WSA (Web Security Appliance) + Duo SSO SAML 認証

#### 問題
Cisco WSA において、明示的プロキシ (Explicit Proxy) 利用時の Web 認証として Duo SSO (SAML 2.0) を統合し、未認証ユーザーに MFA を強制しなさい。

#### 要件
* WSA Authentication Profile で SAML 2.0 を選択し、Duo SSO XML メタデータを登録すること。
* 認証成功後、ユーザー名をログに記録すること。

#### 設定例 (WSA CLI / WebUI 設定)

```bash
! --- WSA WebUI 構成手順 ---
! 1. Web Security Manager > Authentication Profiles > Add Profile
!    Profile Name: Duo_SSO_WSA
!    Authentication Scheme: SAML 2.0
!    Import IdP Metadata: Duo_SSO_WSA_Metadata.xml

! 2. Identification Profile への適用:
!    Web Security Manager > Identification Profiles > Add Profile
!    Name: ID_Duo_MFA
!    Identification Method: Authenticate Users
!    Authentication Profile: Duo_SSO_WSA
```

#### 検証方法
1. クライアント ブラウザから Web アクセスを試行。
2. Duo SSO 画面へリダイレクトされ、2FA 承認後に Web 閲覧が許可されることを確認。

---

### サンプル 9: Duo Auth Proxy Challenge-Response モード (Passcode / OTP 認証)

#### 問題
自動 Push 通知が利用できないユーザー環境のために、RADIUS Challenge-Response ポータル画面を出力し、OTP パスコード入力を要求する Duo Auth Proxy 設定を構成しなさい。

#### 要件
* `authproxy.cfg` にて `[radius_server_challenge]` セクションを使用すること。

#### 設定例

```ini
; --- authproxy.cfg (RADIUS Challenge Mode) ---
[radius_server_challenge]
ikey=DIXXXXXXXXXXXXXXXXXX
skey=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
api_host=api-xxxxxxxx.duosecurity.com
radius_ip_1=10.1.1.1
radius_secret_1=cisco123
client=ad_client
port=1812
prompt_format=console
```

#### 検証方法
1. VPN ログイン時に一次パスワードに続けて対話型プロンプト（`Passcode or push1`）が表示され、`123456` 等の OTP 入力で認証成功することを確認。

---

### サンプル 10: Duo Trusted Endpoints / Device Health ポリシーによる未準拠端末ブロック

#### 問題
Duo Admin Panel において、OS バージョンが古く暗号化がオフの端末からの VPN / SSO アクセスを自動的にブロックするポリシーを適用しなさい。

#### 要件
* Duo Global Policy にて `Device Health Pass` 条件を設定すること。
* 未準拠端末に対して警告画面を表示しアクセスを拒否すること。

#### 設定例 (Duo Admin Panel 手順)

```text
1. Duo Admin Panel > Policies > Global Policy > Edit Policy
2. Device Health Application:
   - Require Device Health App to be running.
3. Operating System Systems:
   - Block access if OS is out of support (Windows 10 < 21H2, macOS < 12).
4. Trusted Endpoints:
   - Allow access only from managed devices (Cert-based / Jamf / Intune integrated).
5. Save Policy.
```

#### 検証方法
1. OS パッチ未適用の非準拠 PC から Duo SSO ログインを試行。
2. 「Your device does not meet security requirements」画面が表示されアクセスがブロックされることを確認。

---

## ❓ 想定試験問題

CCIE Security ラボ試験を想定した実践問題です。

### 問題 1 (コンフィグ読解)
以下の ASA コンフィグにおいて、Duo Push 認証時にユーザーが承認しても VPN 接続が失敗する原因を指摘しなさい。

```bash
aaa-server DUO_PROXY protocol radius
aaa-server DUO_PROXY (inside) host 10.1.1.200
 key cisco123
 timeout 5
```

* **解答・解説**: RADIUS タイムアウト時間がデフォルトの `5` 秒に設定されているため。ユーザーが Duo Push を受信してスマホでタップする前に ASA 側で認証タイムアウトが発生します。`timeout 60` 等に拡張する必要があります。

### 問題 2 (トラブルシューティング)
Duo Auth Proxy 起動時、`autoproxy.log` に `Configuration file error: Section [radius_server_auto] missing option 'skey'` と表示された場合の原因と対処法を述べよ。

* **解答・解説**: `authproxy.cfg` の `[radius_server_auto]` セクション内で Secret Key (`skey`) が指定されていないか、キー名のタイポが存在します。Duo Admin Panel より Secret Key を取得し、正しく記載してサービスを再起動します。

### 問題 3 (Design)
802.1X ネイティブ Supplicant 接続において SAML 2.0 ベースの Duo SSO を直接使用できない技術的理由を説明せよ。

* **解答・解説**: 802.1X ネイティブ Supplicant（Windows WLAN 構成等）は EAP レイヤーで動作し、HTTP 302 リダイレクトや JavaScript/HTML レンダリングを処理するブラウザ機能を持たないため。SAML 認証を行うには CWA (Central Web Authentication) ポータルか、RADIUS プロキシ経由の 2FA 構成が必要です。

### 問題 4 (実装)
ASA AnyConnect VPN で Duo Auth Proxy を介した 2FA 認証を行う際、Primary 認証（AD）が成功した後に Duo Cloud への HTTPS (443) 通信がタイムアウトした場合の Auth Proxy の動作を `failmode` パラメータ観点で説明せよ。

* **解答・解説**: `failmode=safe` の場合は、Duo Cloud 不通時に一次認証成功のみで RADIUS Access-Accept を返却して接続を許可します。`failmode=secure` の場合は、Access-Reject を返却してアクセスを安全に遮断します。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび Duo 公式ガイドの一覧です。

* [Cisco Duo Security Documentation](https://duo.com/docs)
* [Cisco ISE with Duo Single Sign-On (SSO) Deployment Guide](https://duo.com/docs/cisco-ise-sso)
* [Duo Authentication Proxy Configuration Reference](https://duo.com/docs/authproxy-reference)
* [Cisco ASA with Duo Authentication Proxy Deployment Guide](https://duo.com/docs/cisco)
* [Cisco Secure Firewall (FTD) Integration with Duo MFA](https://duo.com/docs/cisco-firepower)

---

## 📝 補足（Notes）

* **Duo Auth Proxy ログのトラブルシューティング**: 通信不良時はまず `/opt/duoauthproxy/bin/authproxyctl support` 診断コマンドを実行することで、IP/Port 到達性、DNS 解決、Duo Cloud 接続性が自動検証されます。
* **EAP-GTC の利用**: ASA AnyConnect で Duo Challenge-Response パスコード入力画面を表示させる場合は、Group Policy 内で Client Authentication Protocol を `EAP-GTC` に設定する必要があります。


