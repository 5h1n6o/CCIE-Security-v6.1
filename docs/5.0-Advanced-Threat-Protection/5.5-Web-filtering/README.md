---
layout: default
title: 5.5-Web-filtering
nav_order: 5
parent: 5.0-Advanced-Threat-Protection
---

# 5.5 Web filtering, user identification, and Application Visibility and Control (AVC) on Cisco FTD and Cisco WSA

Cisco Firepower Threat Defense (FTD) および Cisco Web Security Appliance (WSA / Secure Web Appliance) における Web フィルタリング、ユーザー識別 (User Identification / PassiveID / ActiveID)、およびアプリケーションの可視化と制御 (Application Visibility and Control: AVC) は、企業ネットワークの境界および内部プロキシ層において Web トラフィックおよびアプリケーションプロトコルに対する高精度な制御・脅威防御を実現する包括的なコンテンツ セキュリティ ソリューションです。

---

## 📘 概要

Cisco FTD と Cisco WSA は、いずれも L4〜L7 レイヤーでのトラフィック識別・アクセスポリシー適用機能を備えていますが、そのアーキテクチャ・導入構成（インライン NGIPS/NGFW vs Web プロキシ）によって得意とする制御レイヤーやユースケースが異なります。CCIE Security ラボ試験においては、これら両製品の Web Filtering、User ID、AVC 機能の設定、相互連携、およびトラブルシューティングが極めて重要な評価対象となります。

### 機能概要

* **Web Filtering (URL/カテゴリ/レピュテーション フィルタリング)**:
  * **FTD**: Cisco Talos が提供する URL カテゴリ（80 以上のカテゴリ）および URL レピュテーション（High Risk, Medium Risk, Low Risk 等）に基づき、HTTP/HTTPS トラフィックに対する Block/Allow/Interactive Block 制御を実施します。また、カスタム URL オブジェクトやブロックリストの定義が可能です。
  * **WSA**: WBRS (Web Reputation Filters / Web Reputation Score: -10.0 〜 +10.0) および Cisco AVC/URL カテゴリエンジンを搭載し、透過プロキシ (WCCPv2/PBR) または明示的プロキシ (Explicit Proxy) としてトラフィックを受信し、URL カテゴリ、ファイルタイプ、WBRS スコア、およびマルウェア スキャンに基づき高度なフィルタリングを行います。
* **User Identification (ユーザー識別 / アイデンティティ マッピング)**:
  * **Passive Identity (パッシブ識別)**: ユーザーにログイン画面を表示させることなく、Active Directory (AD) のログオンイベント (Event ID 4624)、Cisco ISE (pxGrid / PassiveID API)、または ISE AD Agent / WMI から IP アドレスと AD ユーザー/グループ/SGT のバインディング情報を取得・動的同期します。
  * **Active Identity (アクティブ識別 / キャプティブポータル)**: パッシブ識別で識別できなかった未認証ユーザーやゲストに対し、FTD Captive Portal (WebAuth) や WSA 認証プロンプト (Kerberos, NTLM, Basic) を提示して明示的にログインを行わせます。
* **Application Visibility and Control (AVC / アプリケーション制御)**:
  * **FTD**: Snort エンジン（Snort 2 または Snort 3）に含まれる OpenAppID および Cisco ディクショナリ（数千種類のアプリケーション）により、ポート番号に依存せずパケットのディープインスペクション (DPI) からアプリケーションおよびサブアプリケーション（例: Facebook 全体 vs Facebook Chat / File Upload）を識別し、アクセスコントロールポリシー (ACP) で透過的に制御します。
  * **WSA**: DBN (Dynamic Bandwidth Notification) や AVC エンジンにより、Web アプリケーション（Saas、ソーシャルメディア、動画ストリーミング等）の動作（例: YouTube 動画視聴 vs アップロード）を個別に制御し、ユーザー/グループ毎に帯域制限 (Bandwidth Limiting) や動作ブロックを適用します。

### 利用目的

1. **Web トラフィック経由の脅威防御**: フィッシング、マルウェア配布サイト、C2 (Command and Control) サーバー宛ての HTTP/HTTPS 通信を URL カテゴリおよび WBRS レピュテーションに基づいて即座に遮断します。
2. **シャドー IT / アプリケーション誤用の防止**: 業務外の Web アプリケーションや P2P、ファイル共有サービスの利用をポート遮断ではなくアプリケーション層で制御します。
3. **アイデンティティに基づく詳細なアクセスポリシーの強制**: 単なる IP アドレスベースの ACL ではなく、「Active Directory の Sales グループに属するユーザーのみ SNS 閲覧を許可」といったユーザー単位・グループ単位のポリシーをインラインおよびプロキシで透過的に適用します。

### どのような場面で利用するか

* **社内 LAN / WAN 境界 (FTD)**: L3/L4 FW ルールと統合し、すべての出入りトラフィックに対してインラインで AVC、URL フィルタリング、および PassiveID に基づく アクセスコントロール を一括適用する場合。
* **Web セキュリティプロキシ層 (WSA)**: クライアントの Web ブラウジングに対して明示的プロキシまたは WCCPv2 による透過プロキシ構成をとり、HTTPS 復号 (SSL Decryption)、WBRS レピュテーション、詳細な AVC 帯域制御、および上流プロキシ連携を行う場合。

---

## 🔑 要点

FTD と WSA における Web Filtering、User ID、および AVC の主要項目を表形式で整理します。

| 項目 | Cisco FTD (Firepower Threat Defense) | Cisco WSA (Web Security Appliance) |
| --- | --- | --- |
| **主機能アーキテクチャ** | インライン NGFW / NGIPS (Snort エンジン) | アプリケーション層 Web プロキシ (AsyncOS / L4TM) |
| **トラフィック補獲方式** | インライン (Routed, Transparent, Inline Pair), SPAN | 明示的プロキシ (Explicit Proxy), 透過プロキシ (WCCPv2 / Layer 4 Traffic Monitor) |
| **Web フィルタリング** | Cisco Talos URL Categories & Reputation | WBRS (-10.0 〜 +10.0), Dynamic URL Categorization, Custom Categories |
| **ユーザー識別方式** | PassiveID (ISE pxGrid, AD Agent, WMI, Syslog) / ActiveID (Captive Portal) | Transparent (ISE pxGrid, CDA) / Active (Kerberos, NTLM, LDAP, SaaS SAML) |
| **AVC (アプリ制御)** | Snort OpenAppID / Cisco App Dictionary (DPI ベース) | Web AVC Engine (HTTP/HTTPS ヘッダー・ペイロード解析ベース) |
| **HTTPS 処理** | SSL / TLS Inspection Policy (Decrypt-Known Key / Resign) | Native HTTPS Proxy (Decrypt and Inspect, Passthrough) |
| **制限事項** | プロキシ特有の機能（HTTP ヘッダー変更、詳細なキャッシュ、上流プロキシチェーン）は非サポート | Web プロキシ以外の非 HTTP/HTTPS トラフィック制御（L4TM を除く）には非対応 |
| **設計上の注意点** | Snort 処理のメモリ/CPU 負荷、SSL 復号によるスループット低下への考慮 | WCCPv2 リダイレクト ループの防止、証明書信頼 (Root CA) のクライアント配布 |

---

## 🏗 動作原理

FTD および WSA におけるパケット処理パスとコンポーネント連携動作原理を解説します。

### 1. FTD パケット処理パス (Snort & AVC / URL / Identity)

```text
[ Incoming Packet ]
       │
       ▼
┌───────────────┐
│  L2/L3/L4 FW  │ ── (IP, Port, TCP Handshake)
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Identity Policy│ ── (PassiveID lookup via ISE / Active Captive Portal)
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ SSL Inspection│ ── (TLS Decryption if matching SSL Policy Rule)
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Snort Engine  │
│ (AVC / URL)   │ ── (AppID / URL Category / Reputation / File / AMP)
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Access Control│ ── (Allow / Block / Interactive Block Decision)
└───────┬───────┘
        │
        ▼
[ Forwarding / Drop ]
```

1. **L2〜L4 接続確立**: FTD の Lina (ASA コア) エンジンが L2〜L4 のセッション処理および基本 ACL 評価を行います。
2. **Identity Policy 評価**: 送信元 IP アドレスに基づき、PassiveID テーブル（ISE pxGrid から受信した IP-to-User マッピング）を参照します。一致しない場合、必要に応じて Captive Portal (WebAuth 8853/tcp) へリダイレクトします。
3. **SSL/TLS Decryption**: トラフィックが HTTPS の場合、SSL Policy に従って復号処理を実施し、プレーンテキストの HTTP ペイロードを抽出します。
4. **Snort Engine (AVC & URL)**: プレーンテキストストリームに対して DPI を実行し、OpenAppID によるアプリケーションの識別、および HTTP Host/SNI/URL パスに基づく Talos URL カテゴリ/レピュテーション判定を行います。
5. **Access Control Policy (ACP) 判定**: 識別された AppID、URL Category/Reputation、User/Group、SGT 情報を組み合わせ、最終的な Allow / Block 判定を下します。

### 2. WSA パケット処理パス (WCCPv2 / Explicit Proxy & AsyncOS Engine)

```text
[ Client Traffic ] ─── (Explicit Proxy to Port 8080 or WCCP Redirect)
       │
       ▼
┌──────────────────┐
│ L4 Traffic Monitor│ ── (Malicious IP/Port Pre-filter)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Web Proxy Engine │ ── (TCP Handshake with Client / SSL Decryption)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Identification   │ ── (Transparent: ISE pxGrid / Active: NTLM/Kerberos)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ WBRS & AVC Engine│ ── (Reputation Check -10 to +10, App & URL Category)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Access Policy    │ ── (Block / Allow / Bandwidth Limit / Anti-Malware)
└────────┬─────────┘
         │
         ▼
[ Forward to Origin Web Server ]
```

1. **トラフィック受託**: 明示的プロキシ (Port 8080) または WCCPv2 透過リダイレクトにより、クライアントの HTTP/HTTPS リクエストを WSA が受信します。
2. **Identification Profile 評価**: 透明モード (ISE pxGrid / CDA) またはアクティブモード (Kerberos/NTLM 認証プロンプト) により、クライアントのユーザー名および AD グループを取得します。
3. **WBRS (Web Reputation) 評価**: 送信先 FQDN/IP の WBRS スコア（例: -10.0〜-6.0 は即座にブロック、+6.0〜+10.0 は許可）を照会します。
4. **AVC & URL Category 評価**: アプリケーション（例: Office365、YouTube、Facebook）および URL カテゴリ（例: Social Networking）を判定します。
5. **Access Policy 適用**: 判定結果に基づき、Web ページの閲覧ブロック、特定アプリ機能の制限（例: Facebook ポスト禁止）、または帯域制御を適用し、問題がなければオリジン Web サーバーへリクエストを代行送信します。

---

## ⚙ 動作シーケンス

パケット処理および認証・制御シーケンスをステップバイステップで説明します。

### 1. FTD PassiveID + AVC + URL Filtering シーケンス

1. **ユーザーの AD ログイン**: ユーザーが社内 PC で AD ドメインにログインします。
2. **ISE PassiveID 同期**: AD DC の Event ID 4624 が ISE に通知され、ISE は pxGrid 経由で FTD (FMC) に `IP: 10.1.1.50 -> User: corp\user01, Group: Sales` のマッピングをリアルタイムプッシュします。
3. **HTTP/HTTPS リクエスト発生**: ユーザーが `https://www.facebook.com` にアクセスします。
4. **FTD SSL Decryption**: FTD の SSL Policy がヒットし、FTD がサーバー証明書を自署 CA で再署名 (Resign) して SSL セッションを中間復号します。
5. **Snort AppID & URL 判定**: 復号された HTTP ヘッダーより、Host: `www.facebook.com` および AppID: `Facebook` を抽出します。
6. **ACP ルール照会**: ACP ルール「Sales-Group-Block-Social-Media」が評価されます。
   * Source User: `corp\user01` (Sales) -> マッチ
   * Application: `Facebook` -> マッチ
   * Action: `Block with HTTP Response Page`
7. **応答返却**: FTD はクライアントにカスタムブロック画面 (HTTP 403 Custom Response) を返却し、接続を遮断します。

### 2. WSA WCCPv2 透過リダイレクト + Active Auth + AVC シーケンス

1. **Client GET リクエスト**: クライアント (`10.1.1.60`) が Web サーバー宛に HTTP GET リクエストを送信します。
2. **Switch/Router WCCPv2 リダイレクト**: 途中の Cisco Switch/ASA が WCCPv2 (`service-group 90/91`) により、トラフィックを WSA の GRE トンネル/L2 リダイレクトで転送します。
3. **WSA Identification 処理**: WSA の Identification Profile がヒットします。IP マッピングが存在しない場合、WSA はクライアントに 401 Unauthorized (NTLM/Kerberos Challenge) を返却します。
4. **認証成功**: クライアントが AD 認証情報を透過的に返却し、ユーザー `corp\user02` と決定されます。
5. **AVC & Access Policy 処理**: Access Policy 「Contractor-Policy」が評価され、WBRS スコア (+8.0: 正常) および URL Category (Streaming Media) が確認されます。
6. **帯域制御適用**: アクセスは許可されますが、AVC バンド幅制御ルールにより通信速度が 1Mbps に制限されてオリジン サーバーへ転送されます。


---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における FTD および WSA の Web Filtering、User ID、AVC に関する最重要チェックポイントを整理します。

### Blueprintで重要なポイント

* **FTD Identity Policy と FMC AD/ISE Realm 連携**:
  * Active Directory (LDAP/LDAPS) を FMC の Realm として登録し、ユーザー/グループのダウンロードを成功させること。
  * ISE pxGrid 経由の PassiveID 受信、または ISE AD Agent / WMI ポーリングによる IP-to-User マッピングの確立。
* **FTD Captive Portal (Active Authentication)**:
  * パッシブ識別失敗時のアクティブ認証フォールバック設定。Captive Portal ポート (`8853/tcp`)、HTTP Response Page、および FTD インターフェースでの Captive Portal 有効化。
* **FTD URL Filtering & Custom URL Objects**:
  * FMC URL Category/Reputation ルールの定義。Talos URL データベースのライセンス (URL Filtering) 有効化。
  * ワイルドカード (`*.badsite.com`) や URL パスを含む Custom URL オブジェクトの作成と ACP 適用。
* **WSA WCCPv2 透過リダイレクト構成**:
  * スイッチ / ASA 側での WCCPv2 (`ip wccp web-cache`, `ip wccp 90 redirect in`) コンフィグと WSA 側の WCCP Service Group 整合。
  * リダイレクト ループを防ぐための Dynamic Router IP および Inbound/Outbound インターフェース設計。
* **WSA Identification Profiles & Access Policies**:
  * Transparent Identification (ISE pxGrid / SGT) と Active Authentication (Kerberos / NTLM / LDAP Basic) の構成。
  * Access Policy での Group/SGT 条件指定、AVC アプリケーション制御（例: YouTube の閲覧許可・アップロード遮断）、および WBRS スコア閾値調整。

### ラボ試験で狙われやすい設定ミス・制限事項

1. **FMC Realm の Group Download 漏れ**: Realm 設定で LDAP 接続が成功していても、`User Download` タブで該当 OU/Group にチェックを入れて `Download Now` を実行していないと、ACP ルールで AD グループ条件を選択できません。
2. **Captive Portal の ポート開放 / リダイレクト ACL 漏れ**: FTD で Active Authentication を構成する際、内部クライアントから FTD の Captive Portal IP 宛て `8853/tcp` 通信が プレフィルタ ACL や Access Control ACL でブロックされていると、認証画面が表示されずタイムアウトします。
3. **WSA WCCPv2 の Service Group ID 不一致**: スイッチ側で `ip wccp 90` (Web-Cache) や `ip wccp 91` (HTTPS) を指定しているのに対し、WSA 側でサービス ID を一致させていない場合、WCCP アソシエーションが確立しません (`NOT-DEFINED` や `USABLE` にならない)。
4. **SSL 復号非有効化による URL パス / AVC の誤検知**: HTTPS 通信に対して SSL Decryption (FTD SSL Policy / WSA Decryption Policy) を有効にしていない場合、Snort および WSA は SNI / Server Certificate (CN) しか参照できないため、URL パス制御 (`example.com/malware`) や高度な AVC ディープインスペクションが機能しません。

---

## 🛠 設定方法

FTD (FMC) および WSA (AsyncOS) における代表的な設定手順とコンフィグ例を掲載します。

### 1. FTD (FMC) 設定例 (PassiveID + Captive Portal + AVC + URL Filtering)

```bash
! --- FTD CLI / FMC オブジェクトおよびポリシー構造 ---

! 1. FMC AD Realm 登録 (FMC WebUI: Integration > Realms)
! Realm Name: Corp_AD
! Domain: corp.local
! Primary Directory Server: 10.1.1.10, Port: 389
! Bind DN: CN=Administrator,CN=Users,DC=corp,DC=local
! User / Group Download: OU=Company,DC=corp,DC=local

! 2. Identity Policy ルール構成 (FMC WebUI: Policies > Identity)
! Rule 1: PassiveID_Rule
!   - Action: Passive Authentication
!   - Realm: Corp_AD
! Rule 2: ActiveID_Rule
!   - Action: Active Authentication
!   - Realm: Corp_AD
!   - Auth Type: HTTP Response Page (Captive Portal Port 8853)

! 3. Access Control Policy (ACP) ルール例 (FMC WebUI: Policies > Access Control)
! Rule 1: Block_Social_Media_Sales
!   - Source Zone: Inside_Zone
!   - Source Networks: Any
!   - Source Users: Corp_AD\Sales
!   - Applications: Facebook, Twitter, Instagram
!   - URL Category: Social Networking (Reputation: Any)
!   - Action: Block with reset

! Rule 2: Allow_Dept_Web
!   - Source Zone: Inside_Zone
!   - Source Users: Corp_AD\Domain Users
!   - URL Category: Any
!   - Action: Allow (File Policy: Malware Cloud Lookup & AMP)
```

### 2. WSA (AsyncOS) 設定例 (WCCPv2 + ISE pxGrid + Access Policy)

```bash
! --- Cisco Catalyst スイッチ側 WCCPv2 コンフィグ ---
ip wccp 90 router-id 10.1.1.1
ip wccp 90 group-listen
ip wccp 91 router-id 10.1.1.1
ip wccp 91 group-listen

interface GigabitEthernet1/0/1
 description === Client Facing Interface ===
 ip address 10.1.1.1 255.255.255.0
 ip wccp 90 redirect in
 ip wccp 91 redirect in

! --- WSA AsyncOS CLI / WebUI コンフィグ確認 ---

! 1. WCCPv2 サービスグループ構成 (WSA WebUI: Network > WCCP Services)
! Service Group 90: Dynamic, Protocol TCP, Port 80, Redirect Inbound
! Service Group 91: Dynamic, Protocol TCP, Port 443, Redirect Inbound

! 2. Identification Profile 構成 (WSA WebUI: Web Security Manager > Identification Profiles)
! Name: ISE_pxGrid_ID
! Identification Method: Transparently identify users with Cisco ISE / CDA
! Transparent Identification Source: Cisco ISE (pxGrid)

! 3. Access Policy 構成 (WSA WebUI: Web Security Manager > Access Policies)
! Name: Sales_Web_Policy
! Identification Profile: ISE_pxGrid_ID
! User / Groups: Corp_AD\Sales
! Protocols: HTTP, HTTPS
! URL Filtering: Block "Gambling", "Adult", "P2P"
! AVC (Application Control):
!   - Application: YouTube -> Allow Viewing, Block Upload/Comments
! WBRS (Web Reputation Score): Block <= -6.0, Allow >= -5.9
```

---

## 🔍 検証コマンド

FTD/FMC および WSA における動作確認・検証用コマンド一覧です。

| 目的 | FTD (Lina / Expert Shell) / FMC コマンド | WSA (AsyncOS CLI) コマンド |
| --- | --- | --- |
| **ユーザー識別テーブルの確認** | `show identity-user all`<br>`show user-identity table` | `useridentitystatus`<br>`showtech user_identity` |
| **WCCPv2 トラフィック捕捉確認** | `show wccp` (スイッチ/ASA 側) | `wccpstatus`<br>`tail wccp_logs` |
| **AVC / URL マッチングデバッグ** | `system support firewall-engine-debug` | `tail accesslogs`<br>`tail avc_logs` |
| **Captive Portal セッション確認** | `show system support platform auth-portal` | `testauthconfig` |
| **接続・ログリアルタイム監視** | `tail -f /var/log/sf/identity/sfid.log` | `tail accesslogs` |

---

## 🚨 トラブルシュート

発生しやすいトラブル症状、原因、確認コマンド、および対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **FTD で AD ユーザーが識別されず ACP がマッチしない** | FMC Realm の同期未完了、または ISE pxGrid セッションの途絶 | FTD: <code>show identity-user all</code><br>FMC: Realm Status 確認 | FMC で Realm `Download Now` を手動実行し、ISE pxGrid 接続ステータスが `Connected` であることを確認。 |
| **FTD Captive Portal 認証画面が表示されない** | 8853/tcp ポートが プレフィルタ ACL で Drop されているか、リダイレクト URL 未定義 | FTD: <code>system support firewall-engine-debug</code> | 内部クライアントから FTD Captive Portal IP 宛ての `8853/tcp` 通信を許可する ACP/Prefilter ルールを構成。 |
| **WSA で WCCP リダイレクトが動作しない** | スイッチと WSA 間で Service Group ID 不一致、または WCCP Router ID 誤り | Switch: <code>show ip wccp 90 detail</code><br>WSA: <code>wccpstatus</code> | スイッチと WSA で Service ID (90/91) および Flags (Inbound/Outbound) を完全に一致させる。 |
| **WSA で HTTPS サイトの URL パス指定ルールが効かない** | HTTPS Decryption Policy が Passthrough (バイパス) になっている | WSA: <code>tail accesslogs</code> | Decryption Policy で該当カテゴリに対して `Decrypt` アクションを有効化し、信頼された CA 証明書を配布。 |

---

## ⚠ 制限事項

* **FTD URL フィルタリングのライセンス依存**: FMC/FTD で URL カテゴリおよびレピュテーション制御を行うには、サブスクリプション ライセンス `URL Filtering` が必須です。ライセンスが適用されていない場合、カスタム URL オブジェクト以外のカテゴリ検索は失敗します。
* **WSA WCCPv2 のバイパス制限**: Layer 4 Traffic Monitor (L4TM) はプロキシをバイパスする非 HTTP 通信を直接リセットできますが、高スループット環境ではスイッチの CPU 負荷を高める可能性があります。


---

## 🔄 他技術との関連

FTD および WSA の Web Filtering / User ID / AVC は、周辺ネットワーク技術およびセキュリティ アーキテクチャと密接に連携します。

* **Cisco ISE (Identity Services Engine)**:
  * pxGrid 経由で FTD および WSA にリアルタイムの Session Directory (IP-to-User, IP-to-SGT, Machine Name) を同期します。これにより、インライン機器で認証プロンプトを出すことなく高度なアイデンティティ制御が可能になります。
* **Cisco TrustSec (SGT: Security Group Tag)**:
  * ISE から pxGrid / SXP 経由で取得した SGT 情報を利用し、FTD ACP および WSA Access Policy で SGT ベースの Web フィルタリングおよび AVC アクセス制御を強制します。
* **SSL / TLS Decryption (Encrypted Traffic Inspection)**:
  * Web トラフィックの過半数が HTTPS 化された現代において、SSL 復号なしには FTD/WSA の URL パス検査や AVC ディープインスペクションは成立しません。SSL Policy / Decryption Policy との完全な連携が前提となります。
* **WCCPv2 (Web Cache Communication Protocol)**:
  * ネットワークスイッチや Cisco ASA から WSA への透過的な Web トラフィック リダイレクトを実現する標準プロトコルです。

---

## 🧩 比較表

FTD と WSA における Web Filtering、User ID、および AVC の実装比較表です。

| 比較項目 | Cisco FTD (Firepower Threat Defense) | Cisco WSA (Web Security Appliance) |
| --- | --- | --- |
| **主要配置レイヤー** | ネットワークインライン (NGFW/NGIPS) | プロキシ層 (Explicit / WCCPv2 Transparent) |
| **URL データベース** | Cisco Talos URL Categories & Reputation | WBRS (-10.0〜+10.0) + Cisco AVC/URL Categories |
| **HTTP ヘッダー改変 (Header Insertion)** | 非対応 (透過パススルー) | 対応 (SaaS Tenant Control 用 X-Authenticated-User 等) |
| **アイデンティティ取得** | ISE pxGrid (PassiveID), AD Agent, Captive Portal | ISE pxGrid, CDA, Kerberos, NTLM, LDAP, SAML |
| **AVC アプリ制御深度** | DPI ベース (Snort OpenAppID) | Web Protocol/Payload 解析ベース |
| **マルウェアスキャン** | AMP for Networks (SHA-256 / Threat Grid) | WSA AMP Engine + Advanced Malware Protection |
| **ファイル タイプ制御** | ACP File Policy (Block / Detect / AMP) | WSA Outbound/Inbound Content Filtering |

---

## 💡 ベストプラクティス

1. **PassiveID と Active Captive Portal のハイブリッド運用**:
   * 通常のドメイン端末に対しては ISE pxGrid 経由の PassiveID を第一優先で適用し、パッシブ識別漏れが発生した場合のみ Captive Portal (FTD) または NTLM/Kerberos 401 Challenge (WSA) へフォールバックさせる階層型 Identity Policy を設計します。
2. **証明書インフラ (PKI) の完全修復**:
   * FTD SSL Policy および WSA Decryption Policy で使用する Resign CA 証明書を、事前に Active Directory GPO を通じて全社クライアント PC の「信頼されたルート証明機関」ストアへ配布し、ブラウザの SSL 警告画面を回避します。
3. **WCCPv2 バイパスリストとリダイレクト ACL の明確化**:
   * 音声/ビデオ会議 (Webex, Teams, Zoom) や 銀行決済等の SSL 復号不可コンテンツ、および WSA 自身のアドレスを WCCP リダイレクト ACL からあらかじめ除外 (Exempt) し、ループやセッション切断を防止します。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: FTD FMC Identity Policy (PassiveID via ISE pxGrid) + AVC アクセス制御

#### 問題
社内 802.1X / AD 認証端末からの通信に対し、ISE pxGrid 経由で取得した PassiveID 情報を利用して、`Engineering` グループに所属するユーザーのみ P2P ファイル共有アプリケーション（BitTorrent, eMule）の通信を遮断し、その他の通信を許可する FTD アクセスコントロール ポリシーを FMC 上で構成しなさい。

#### 要件
* FMC に Active Directory Realm `Corp_AD` を定義し、ISE pxGrid と同期させること。
* Identity Policy `PassiveID_Policy` を作成し、`Passive Authentication` ルールを追加すること。
* ACP ルール `Block_P2P_Engineering` を作成し、Source Users に `Corp_AD\Engineering` グループ、Applications に `BitTorrent`, `eMule` を指定して `Block with reset` アクションを適用すること。

#### 設定例

```bash
! --- FMC GUI / FTD 統合構成手順 ---

! 1. FMC Realm 設定 (Integration > Realms > Add Realm)
! Name: Corp_AD, Type: Active Directory, Domain: corp.local
! Primary Directory Server: 10.1.1.10, Port: 389
! Bind DN: CN=Administrator,CN=Users,DC=corp,DC=local
! User Download: OU=Engineering,DC=corp,DC=local を選択して "Download Now" 実行。

! 2. ISE pxGrid 統合 (Integration > Identity Sources > Identity Services Engine)
! Primary Host: 10.1.1.100 (ISE PAN/pxGrid)
! pxGrid Certificate, Client Certificate を登録し、Status: Connected を確認。

! 3. Identity Policy 構成 (Policies > Identity > Add Identity Policy)
! Policy Name: PassiveID_Policy
! Rule 1: Name "PassiveID_Rule"
!   - Action: Passive Authentication
!   - Realm: Corp_AD
!   - Active Authentication Fallback: None

! 4. Access Control Policy への紐付けおよびルール作成 (Policies > Access Control > Corp_ACP)
! Identity Policy: PassiveID_Policy を指定
! ACP Rule 1: Name "Block_P2P_Engineering"
!   - Source Zone: Inside_Zone
!   - Destination Zone: Outside_Zone
!   - Source Users: Corp_AD\Engineering
!   - Applications: BitTorrent, eMule (Category: Peer-to-Peer)
!   - Action: Block with reset
!   - Logging: Log at Beginning and End of Connection

! 5. ポリシーの FTD デバイスへの Deploy 実行。
```

#### 検証方法
1. Engineering グループの AD 端末 (`10.1.1.50`) よりログイン後、FTD CLI にて `show identity-user all` を実行し、`10.1.1.50 -> corp\eng_user01` がマッピングされていることを確認。
2. 同端末から BitTorrent クライアントを起動して接続試行。通信がリセットされ、FMC Connection Events に `Block_P2P_Engineering` ルールによる Block ログが記録されることを検証。

---

### サンプル 2: FTD FMC URL Category & Reputation 遮断と Custom URL オブジェクト

#### 問題
全社端末からの Web ブラウジングにおいて、Cisco Talos カテゴリ `High Risk` および `Gambling` に分類される Web サイトへのアクセスをブロックし、さらに特定業務外ドメイン `*.blocked-shopping.local` を Custom URL オブジェクトとして登録して即座に遮断するポリシーを構築しなさい。

#### 要件
* Custom URL Object `Custom_Block_URLs` を作成し、`*.blocked-shopping.local` を登録すること。
* ACP ルール `Block_HighRisk_Gambling` を作成し、URL Category: `Gambling`, URL Reputation: `High Risk` を指定して `Block with reset` を適用すること。
* ACP ルール `Block_Custom_URLs` を作成し、URL: `Custom_Block_URLs` を指定して `Block with reset` を適用すること。

#### 設定例

```bash
! --- FMC GUI 設定手順 ---

! 1. Custom URL オブジェクトの作成 (Objects > Object Management > URL > Add URL)
! Name: Custom_Block_URLs
! URL: *.blocked-shopping.local

! 2. ACP ルール 1: URL カテゴリ & レピュテーション遮断 (Policies > Access Control > Corp_ACP)
! Rule Name: Block_HighRisk_Gambling
!   - Source Zone: Inside_Zone
!   - Destination Zone: Outside_Zone
!   - URLs > Category: Gambling (Reputation: Any)
!   - URLs > Category: Any (Reputation: High Risk)
!   - Action: Block with reset

! 3. ACP ルール 2: カスタム URL 遮断
! Rule Name: Block_Custom_URLs
!   - Source Zone: Inside_Zone
!   - Destination Zone: Outside_Zone
!   - URLs > Individual Objects: Custom_Block_URLs
!   - Action: Block with reset

! 4. Deploy ポリシーを FTD へ適用。
```

#### 検証方法
1. 社内 PC より `http://www.example-gambling.local` および `http://test.blocked-shopping.local` へアクセス。
2. FTD CLI にて `system support firewall-engine-debug` を実行し、URL マッチングにより接続がリセットされることを確認。

---

### サンプル 3: FTD FMC Captive Portal アクティブ認証 (Kerberos/NTLM フォールバック)

#### 問題
ISE PassiveID で特定できなかった未認識のクライアントが Web アクセスを発生させた際、FTD の Captive Portal ポート `8853/tcp` へ自動リダイレクトし、Active Directory ユーザー認証（Captive Portal ログイン画面）を強制するアクティブ認証ポリシーを構成しなさい。

#### 要件
* Captive Portal 認証ページ ポートとして `8853` を使用すること。
* Identity Policy `Hybrid_Identity_Policy` を作成し、PassiveID 失敗時に `Active Authentication` (HTTP Response Page) へフォールバックさせること。

#### 設定例

```bash
! --- FTD CLI & FMC GUI コンフィグ ---

! 1. FTD インターフェース上での Captive Portal 有効化 (FMC Device Management > Devices > Edit FTD > Access Policies > Identity Policy)
! Active Authentication Entry Page: HTTP Response Page
! Port: 8853

! 2. Identity Policy 構成 (Policies > Identity > Hybrid_Identity_Policy)
! Rule 1: Passive_Rule
!   - Action: Passive Authentication
!   - Realm: Corp_AD
!   - Active Authentication Fallback: Active Authentication (HTTP Response Page)

! 3. Access Control Policy への適用
! Identity Policy に Hybrid_Identity_Policy を設定。
! Prefilter Policy または ACP で 内部 -> FTD Captive Portal IP:8853 への通信が許可されていることを確認。
```

#### 検証方法
1. 非ドメイン参加 PC (`10.1.1.99`) より HTTP アクセスを試行。
2. 自動的に `https://<FTD_IP>:8853/` の Captive Portal ログイン画面へリダイレクトされ、AD ユーザー名/パスワードを入力して認証完了後、Web 閲覧が可能になることを検証。

---

### サンプル 4: WSA WCCPv2 透過リダイレクト構成 (Catalyst Switch 連携)

#### 問題
Catalyst スイッチ (`10.1.1.1`) と Cisco WSA (`10.1.1.200`) 間で WCCPv2 を構成し、VLAN 10 内部クライアントからの HTTP (`80/tcp`) および HTTPS (`443/tcp`) 通信を透過的に WSA へリダイレクトする環境を構築しなさい。

#### 要件
* スイッチ側で WCCP Service Group `90` (HTTP) および `91` (HTTPS) を定義すること。
* WSA 側で Dynamic WCCP Service 90/91 を有効化し、Inbound Redirect に設定すること。

#### 設定例

```bash
! --- Catalyst スイッチ側 CLI コンフィグ ---
ip wccp 90 router-id 10.1.1.1
ip wccp 90 group-listen
ip wccp 91 router-id 10.1.1.1
ip wccp 91 group-listen

interface VLAN10
 description === Internal Client Subnet ===
 ip address 10.1.1.1 255.255.255.0
 ip wccp 90 redirect in
 ip wccp 91 redirect in

! --- WSA AsyncOS GUI / CLI 構成 ---
! Network > WCCP Services > Add Service
! Service Group ID: 90
!   - Protocol: TCP, Port: 80
!   - Redirect: Inbound
!   - Router IP: 10.1.1.1
! Service Group ID: 91
!   - Protocol: TCP, Port: 443
!   - Redirect: Inbound
!   - Router IP: 10.1.1.1
```

#### 検証方法
1. スイッチ CLI にて `show ip wccp 90 detail` を実行し、WSA (`10.1.1.200`) が `Active` / `Usable` として認識されていることを確認。
2. クライアントから Web ブラウジングを実行し、WSA CLI にて `wccpstatus` および `tail accesslogs` でリダイレクト トラフィックが通過していることを確認。

---

### サンプル 5: WSA Identification Profile (ISE pxGrid / SGT) + AVC アプリ制御

#### 問題
Cisco WSA において、ISE pxGrid から受信した SGT (Security Group Tag `SGT 12: Contractors`) に基づき、該当ユーザーによる YouTube 動画の閲覧は許可するが、動画のアップロードおよびコメント投稿を AVC で遮断する Access Policy を構築しなさい。

#### 要件
* Identification Profile `Contractor_SGT_Profile` を作成し、ISE pxGrid 経由の `SGT 12` にマッチさせること。
* Access Policy `Contractor_AVC_Policy` を作成し、YouTube のサブアプリケーション制御（Upload / Comment: Block）を設定すること。

#### 設定例

```bash
! --- WSA WebUI 構成手順 ---

! 1. Identification Profile 作成 (Web Security Manager > Identification Profiles)
! Name: Contractor_SGT_Profile
! Identification Method: Transparently identify users with Cisco ISE / CDA
! Security Group Tag (SGT): 12 (Contractors)

! 2. Access Policy 作成 (Web Security Manager > Access Policies > Add Policy)
! Policy Name: Contractor_AVC_Policy
! Identification Profile: Contractor_SGT_Profile
! Protocols: HTTP, HTTPS
! AVC (Application Control) Settings:
!   - Application: YouTube
!   - Viewing / Playback: Allow
!   - Uploading / Comments / Sharing: Block

! 3. Commit Changes を実行。
```

#### 検証方法
1. SGT 12 が付与された Contractor 端末より `https://www.youtube.com` にアクセスし、動画再生が成功することを確認。
2. 同画面から動画のアップロードを試行し、WSA によってリクエストがブロックされ、`tail accesslogs` に `BLOCK_AVC` が記録されることを検証。

---

### サンプル 6: WSA Custom URL Category & WBRS (Web Reputation Score) 閾値制御

#### 問題
Cisco WSA において、WBRS スコアが `-10.0 〜 -5.0` の疑わしい Web サイトへのアクセスを自動ブロックし、さらに自社独自のカスタム URL カテゴリ `Blocked_Competitors` に含まれるサイトへのアクセスを拒否するポリシーを構築しなさい。

#### 要件
* Custom URL Category `Blocked_Competitors` に `*.competitor-a.local`, `*.competitor-b.local` を追加すること。
* Access Policy 内の WBRS 閾値を `-5.0` 以下で Block に変更すること。

#### 設定例

```bash
! --- WSA WebUI 構成手順 ---

! 1. Custom URL Category の作成 (Web Security Manager > Custom and External Categories)
! Category Name: Blocked_Competitors
! Sites: *.competitor-a.local, *.competitor-b.local

! 2. Access Policy の編集 (Web Security Manager > Access Policies > Default Group)
! Custom URL Categories: Blocked_Competitors -> Action: Block
! Web Reputation Filters:
!   - Block Sites Scoring: -10.0 to -5.0
!   - Audit Sites Scoring: -4.9 to 5.9
!   - Allow Sites Scoring: 6.0 to 10.0

! 3. Commit Changes を実行。
```

#### 検証方法
1. クライアントから `http://www.competitor-a.local` にアクセスし、WSA カスタム ブロック ページが表示されることを確認。
2. WSA CLI にて `shw_wbrs` または `tail accesslogs` を実行し、WBRS 判定ログを検証。

---

### サンプル 7: WSA 明示的プロキシ (Explicit Proxy) + SSL 復号 (HTTPS Inspection)

#### 問題
WSA (`10.1.1.200:8080`) を明示的プロキシとして動作させ、クライアントからの HTTPS 通信に対して Decryption Policy を適用し、`Finance` カテゴリ以外の暗号化トラフィックを中間復号（Decrypt and Inspect）してマルウェア スキャンを実施する環境を構成しなさい。

#### 要件
* WSA で Explicit Proxy モード (Port 8080) を有効化すること。
* Decryption Policy `Decrypt_All_Except_Finance` を作成し、`Finance and Investment` カテゴリを `Passthrough`（復号バイパス）、その他全カテゴリを `Decrypt` に設定すること。

#### 設定例

```bash
! --- WSA CLI / WebUI コンフィグ ---

! 1. Explicit Proxy 有効化 (Network > Explicit Proxy)
! Enable Explicit Proxy: Yes, HTTP Port: 8080

! 2. Decryption Policy 構成 (Web Security Manager > Decryption Policies)
! Policy Name: Decrypt_All_Except_Finance
! URL Categories:
!   - Finance and Investment: Passthrough
!   - All Other Categories: Decrypt
! Root CA Certificate: WSA 自署 Root CA をエクスポートし、クライアント PC に GPO 配布。

! 3. Commit Changes を実行。
```

#### 検証方法
1. クライアントのブラウザプロキシに `10.1.1.200:8080` を設定。
2. `https://www.google.com` (Decrypt) にアクセス時、証明書の所有者が WSA Root CA に置き換わっていることを確認。`https://www.bank-example.local` (Passthrough) アクセス時はオリジン証明書のままであることを検証。

---

### サンプル 8: FTD FMC AVC マイクロ アプリケーション制御 (Facebook vs Facebook Upload/Chat)

#### 問題
FTD 経由の Web 通信において、全社員に対して Facebook のタイムライン閲覧は許可するが、Facebook 上での「画像/ファイルアップロード」および「Facebook Chat」機能を Snort AVC マイクロ アプリケーション制御でピンポイントに遮断しなさい。

#### 要件
* ACP ルール `Block_FB_Upload_Chat` を作成し、Applications に `Facebook Upload`, `Facebook Chat` を指定して `Block with reset` を適用すること。
* 閲覧用の基本ルール `Allow_FB_Basic` により `Facebook` アプリケーション通信を許可すること。

#### 設定例

```bash
! --- FMC GUI 設定手順 ---

! 1. ACP ルール 1 (上位ルール): Facebook アップロード/チャット機能の拒否
! Rule Name: Block_FB_Upload_Chat
!   - Source Zone: Inside_Zone
!   - Destination Zone: Outside_Zone
!   - Applications: Facebook Upload, Facebook Chat (Sub-applications of Facebook)
!   - Action: Block with reset

! 2. ACP ルール 2 (下位ルール): Facebook 全般の許可
! Rule Name: Allow_FB_Basic
!   - Source Zone: Inside_Zone
!   - Destination Zone: Outside_Zone
!   - Applications: Facebook
!   - Action: Allow

! 3. Deploy を実行。
```

#### 検証方法
1. クライアントから Facebook にログインし、タイムラインの更新・閲覧が正常に行えることを確認。
2. チャット画面を開く、または画像を投稿試行した際、通信がブロックされ、FMC Connection Events に `Block_FB_Upload_Chat` のヒットが記録されることを検証。

---

### サンプル 9: WSA 認証バイパス (Exemption) と上流プロキシ チェーン (Upstream Proxy)

#### 問題
WSA において、特定の自動更新端末群 (`10.1.1.200/29`) および Microsoft 認証ドメイン (`*.microsoft.com`) に対する通信を NTLM/Kerberos 認証の対象から除外 (Exempt) し、さらにすべての要求を上流データセンター プロキシ (`192.168.100.1:8080`) へ転送する Proxy Chaining を設定しなさい。

#### 要件
* Identification Profile 内で `10.1.1.200/29` および `*.microsoft.com` を Authentication Exemptions に登録すること。
* Routing / External Proxies 設定で Upstream Proxy `192.168.100.1:8080` を定義し、全トラフィックを転送すること。

#### 設定例

```bash
! --- WSA WebUI 構成手順 ---

! 1. Authentication Exemption 設定 (Web Security Manager > Identification Profiles > Default Profile)
! Exemptions:
!   - Source IP Subnets: 10.1.1.200/29
!   - Custom URL Category: Microsoft_Auth_Sites (*.microsoft.com)

! 2. Upstream Proxy 設定 (Network > Routing > External Proxies)
! Add External Proxy:
!   - Proxy Server: 192.168.100.1, Port: 8080
!   - Routing Rule: Forward all traffic to this external proxy.

! 3. Commit Changes 実行。
```

#### 検証方法
1. 対象 IP (`10.1.1.201`) からアクセス試行時、認証プロンプトが出ずに直接接続されることを確認。
2. `tail accesslogs` にて、リクエストが Upstream Proxy `192.168.100.1` 経由で転送されていることを検証。

---

### サンプル 10: FTD & WSA 統合構成 (FTD SGT クラシフィケーション + WSA SGT 対応 Web フィルタリング)

#### 問題
FTD インライン Firewall にて通信端末の IP アドレスに対して SGT タギング (例: `SGT 15: HR_Dept`) を実施し、そのトラフィックを受信した WSA 側で SGT 情報を保持したまま、`HR_Dept` 専用の Web カタログ ポリシー（人事系 Web サイトのみ許可）を動的に適用しなさい。

#### 要件
* FTD で SXP または ISE pxGrid から SGT タグを共有すること。
* WSA で SGT 15 を識別条件とする Access Policy `HR_Web_Policy` を作成し、特定カテゴリのみを許可すること。

#### 設定例

```bash
! --- FTD SXP / FMC GUI 設定 ---
! Integration > SXP > Peer: 10.1.1.100 (ISE), Secret: cisco123

! --- WSA WebUI 設定 ---
! 1. Identification Profile: SGT_HR_Profile -> Match SGT = 15
! 2. Access Policy: HR_Web_Policy
!    - Identification Profile: SGT_HR_Profile
!    - Category Filtering: Allow "Human Resources", Block All Other Categories.
! 3. Commit Changes 実行。
```

#### 検証方法
1. HR ユーザー端末よりアクセスを実行。
2. FTD CLI `show system support platform SXP-bindings` および WSA `tail accesslogs` にて、SGT 15 が正しく認識され `HR_Web_Policy` が適用されていることを確認。


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および記述試験を意識した実践的な想定問題と詳細解説を 5 問掲載します。

---

### 問題 1 (トラブルシューティング: FTD User-Based Policy)

#### 質問
FMC 上で Active Directory の `Finance` グループに所属するユーザーに対して特定の Web アプリケーション利用を許可する ACP ルールを構成しましたが、該当ユーザーからの通信がこのルールにヒットせず、最下位の Catch-all デフォルトルールにヒットしてドロップされてしまいます。どのような原因が考えられますか。原因を 2 つ挙げ、FMC および FTD CLI での確認・対処手順を説明しなさい。

#### 解答・解説
* **考えられる原因 1**: FMC の Realm 設定において、AD ユーザー/グループのダウンロード (`User Download`) が未完了、または同期が失敗しており、FMC が該当ユーザーの SID と AD グループの包含関係を認識できていない。
* **考えられる原因 2**: ISE pxGrid または FTD の PassiveID エージェントと AD の連携が途絶しており、FTD の メモリ内ユーザーマップテーブル (`show identity-user all`) に送信元 IP アドレスとユーザー名のマッピングが存在しない。
* **確認・対処手順**:
  1. FMC で `Integration > Realms` を開き、AD 接続テストおよび `Download Now` を実行して `Finance` グループが正常に同期されているか確認する。
  2. FTD CLI にログインし、`show identity-user all` を実行して、該当端末 IP アドレスに `corp\finance_user` が正しく紐付いているか確認する。
  3. マッピングが存在しない場合、ISE パッシブ ID サービスまたは FTD Identity Policy の PassiveID 構成（WMI / AD Agent 接続設定）を復旧させる。

---

### 問題 2 (トラブルシューティング: WSA WCCPv2 接続不可)

#### 質問
Catalyst スイッチと Cisco WSA 間で WCCPv2 による HTTP/HTTPS 透過リダイレクトを構成しましたが、スイッチ CLI で `show ip wccp 90 detail` を実行したところ、WSA が `NOT-DEFINED` または `UNUSABLE` と表示され、リダイレクトが機能しません。考えられる原因と確認コマンドを挙げなさい。

#### 解答・解説
* **考えられる原因**:
  1. スイッチ側で指定した Service Group ID (`90`/`91`) と WSA 側の WCCP Service 設定で定義した Group ID が一致していない。
  2. スイッチの WCCP 認証 (Password/Hash) 設定と WSA 側の WCCP パスワード設定が不一致である。
  3. WSA からスイッチへの WCCP Hello パケット (UDP 2048) が途中の ACL や FW でブロックされている。
* **確認コマンド**:
  * スイッチ: `show ip wccp 90 detail`, `show ip wccp 90 connection`
  * WSA CLI: `wccpstatus`, `tail wccp_logs`

---

### 問題 3 (Design / 実装: WSA HTTPS Inspection)

#### 質問
WSA において、社内クライアントからの HTTPS 通信に対して特定の URL カテゴリ（Social Networking）をブロックするポリシーを構成しました。しかし、HTTP 通信はブロックされるものの、HTTPS アクセス時にはブロック画面が表示されずにアクセスが通過してしまいます。なぜこの現象が発生するのか理由を述べ、正しくブロックさせるための必要な設定を説明しなさい。

#### 解答・解説
* **理由**: HTTPS トラフィックは TLS で暗号化されているため、WSA が SSL Decryption（復号）を実施していない場合、WSA は Client Hello の SNI (Server Name Indication) または サーバー証明書 (CN) のドメイン名しか参照できません。HTTP リクエストの完全な URL パスや内部ペイロードの確認、およびプロキシからの HTTP 403 カスタムブロック画面のインジェクションを行うには、WSA が SSL セッションを中間復号 (Decrypt and Inspect) する必要があります。
* **必要な設定**:
  1. WSA の `Web Security Manager > Decryption Policies` にて、該当トラフィックまたはカテゴリに対して `Decrypt` アクションを設定する。
  2. WSA の Root CA 証明書を全クライアント PC の「信頼されたルート証明機関」として配置する。

---

### 問題 4 (トラブルシューティング: FTD Captive Portal タイムアウト)

#### 質問
FTD で PassiveID に失敗したユーザーを対象として Captive Portal によるアクティブ認証を有効化しました。未認識の端末が HTTP アクセスを試みた際、ブラウザの URL が `https://<FTD_IP>:8853/` に書き換わりましたが、接続タイムアウトエラーとなりログイン画面が表示されません。確認すべき FTD コンフィグおよびネットワーク設定を 2 つ説明しなさい。

#### 解答・解説
* **チェックポイント 1**: FTD の Access Control Policy (ACP) または プレフィルタポリシーにおいて、内部クライアントサブネットから FTD の Captive Portal IP 宛て `8853/tcp` 通信が許可されているか確認する（ブロックされている場合、TCP 3 Way ハンドシェイクが完了しない）。
* **チェックポイント 2**: FMC の `Devices > Device Management > Edit FTD > Interfaces` にて、クライアントが接続されている内部インターフェース上で `Enable Captive Portal` チェックボックスが有効になっているか、およびリダイレクト IP アドレスが適切にルーティング可能なアドレスに設定されているか確認する。

---

### 問題 5 (検証: WSA AVC マイクロ アプリケーション制御)

#### 質問
Cisco WSA の Access Policy において、YouTube の動画再生は許可し、動画アップロードおよびコメント投稿を AVC で遮断するルールを適用しました。このポリシーが正常に動作しているか検証する際、WSA CLI の `tail accesslogs` で確認すべき代表的なログメッセージとフィールドを説明しなさい。

#### 解答・解説
* **確認すべきログ**: `tail accesslogs`
* **代表的なログフィールドメッセージ**:
  * ログ行内に `BLOCK_AVC_APPLICATION` または `DEFAULT_CASE_12` 等のレスポンスコードが記録される。
  * AVC アプリケーション名として `YouTube`、サブアクション/タグとして `Upload` / `Comment` が特定され、アクションが `BLOCK` または `TCP_DENIED` と表示されていることを確認する。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよびテクニカルノートの一覧です。

### Configuration Guides & Cisco Technical Notes

* Cisco Firepower Management Center Configuration Guide, Version 7.0 - User Identity Policies
* Cisco Firepower Management Center Configuration Guide, Version 7.0 - URL Filtering
* Cisco Web Security Appliance AsyncOS 14.0 User Guide - Controlling Web Traffic with Access Policies
* Cisco Web Security Appliance AsyncOS 14.0 User Guide - WCCP Router Configuration
* Configure Firepower Threat Defense Captive Portal for Active Authentication - Cisco Support TechNotes
* Integrate ISE pxGrid with Cisco Web Security Appliance (WSA) - Cisco Support TechNotes

---

## 📝 補足（Notes）

* **Snort 2 vs Snort 3 での AVC/URL 動作の違い**: Snort 3 では OpenAppID エンジンがマルチスレッド処理に完全最適化されており、URL カテゴリ ルックアップと AppID 検知が同一パスで高速に実行されます。
* **WSA WCCPv2 リダイレクト ループの回避**: WCCP 透過プロキシ構成において、WSA 自身からインターネット宛ての Egress HTTP トラフィックがスイッチのリダイレクト ACL にヒットすると永久ループが発生します。リダイレクト ACL (`ip wccp 90 redirect in`) では、WSA の IP アドレスを `deny ip host <WSA_IP> any` で明示的に除外してください。

