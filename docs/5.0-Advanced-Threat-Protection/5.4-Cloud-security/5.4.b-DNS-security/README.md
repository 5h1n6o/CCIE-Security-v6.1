---
layout: default
title: 5.4.b-DNS-security
nav_order: 2
parent: 5.4-Cloud-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.4.b DNS security policies in Cisco Umbrella

Cisco Umbrella は、インターネット上のファーストライン防御層として機能するクラウド提供型セキュア ゲートウェイ (SIG / SWG / DNS Security) です。DNS セキュリティ ポリシー (DNS Security Policy) は、ドメイン名解決 (DNS Query) のフェーズで危険な通信や不適切なコンテンツへの接続を要求の発生時点で即座に識別・制御・遮断する、ゼロトラスト ネットワーク アクセス (ZTNA) アーキテクチャの核となる機能です。

---

## 📘 概要

Cisco Umbrella の DNS セキュリティ ポリシーは、すべてのクライアントおよびネットワーク機器からの DNS リクエストを Umbrella Resolver (208.67.222.222 / 208.67.220.220) で捕捉し、リアルタイムの脅威インテリジェンス (Cisco Talos) に基づいて通信の可否を決定するポリシー制御メカニズムです。

### 機能概要

* **マルチレイヤ脅威防御 (Security Settings)**: マルウェア配給サイト、Command & Control (C2) コールバック、フィッシング、新しく認識されたドメイン (Newly Seen Domains)、動的ドメイン生成アルゴリズム (Dynamic DGA)、暗号通貨マイニング (Cryptomining) などの脅威カテゴリを DNS 層でブロック。
* **コンテンツ カテゴリ フィルタリング (Content Categories)**: 成人向けコンテンツ、ギャンブル、ソーシャル ネットワーキング、高リスク Web サイトなど 80 以上のカテゴリに基づき、アクセスポリシーを定義。
* **アプリケーション制御 (Application Control)**: クラウド ストレージ (Dropbox, Box)、P2P、SNS、Web メールなどのアプリケーション識別に基づき、個別アプリまたはカテゴリ単位で「ブロック」「許可」を適用。
* **インテリジェント プロキシ (Intelligent Proxy) & SSL 復号**: Gray（グレーゾーン）ドメインに対する通信のみを Selective Proxy サーバに透過リダイレクトし、URL 単位の精査および Cisco AMP / Threat Grid によるファイル サンドボックス解析を実施。
* **カスタム アロワー / ブロック リスト (Destination Lists)**: 特定のドメイン名や FQDN を明示的に許可 (Global Allow / Custom Allow) または拒否 (Global Block / Custom Block) するルール定義。
* **テナント コントロール (Tenant Controls)**: Office 365 / Google Workspace において、個人用アカウントや外部テナントへのアクセスを制限し、許可された企業テナント ID のみにアクセスを限定。

### 利用目的

1. **初期脅威の早期遮断 (First Line of Defense)**: IP パケットが確立される前段階（DNS 解決時点）でマルウェアや C2 通信をブロックし、内部ネットワークの汚染とデータ流出を防御。
2. **オフネットワーク端末の保護**: AnyConnect / Cisco Secure Client Roaming Security Module や Umbrella Chromebook Client 等を利用し、社外持ち出し端末（テレワーク環境）でも社内と同等のセキュリティ ポリシーを強制。
3. **コンプライアンス維持**: 企業ポリシーに反する Web コンテンツや高リスク アプリケーションへのアクセス制限。

### どのような場面で利用するか

* **全拠点の一元セキュリティ強化**: HQ、支社 (BO)、SOHO、モバイルワーカーなど、接続元ロケーションに依存せず一律のセキュリティ境界をクラウド上で提供する場合。
* **暗号化通信 (HTTPS) の非侵襲的制御**: 完全な SSL/TLS 復号を行わずに、DNS 問い合わせの FQDN 情報のみで高速かつ安全に通信を制御したい場合。
* **マルチテナント SaaS アクセス制御**: 企業指定の Office 365 テナント以外のアクセスを防止し、シャドー IT やデータ持ち出しリスクを低減する場合。

---

## 🔑 要点

Cisco Umbrella DNS セキュリティ ポリシーの構成要素と設計上の要点を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | IP 通信確立前の DNS レゾルバ層で動作。Cisco Talos インテリジェンスと動的機械学習によるリアルタイムドメイン分類。 |
| **用途** | 脅威ブロック (C2/Malware/Phishing)、コンテンツフィルタ、Web アプリ制御、Intelligent Proxy ファイル検査、Tenant Control。 |
| **メリット** | ネットワーク遅延がほぼゼロ。クライアント端末や既存エッジ機器の構成変更が最小限。証明書インポートなしでも基本防御が可能。 |
| **デメリット** | IP 直打ち通信 (Direct IP Connection) には DNS ポリシーのみでは非対応 (Umbrella IP Enforcement または SIG/Tunnel が必要)。 |
| **対応コンポーネント** | Umbrella Dashboard, Virtual Appliance (VA), AnyConnect/Secure Client Roaming Module, ISR/Cat8k IOS-XE Connector, Meraki MR/MX。 |
| **制限事項** | DNS over HTTPS (DoH) / DNS over TLS (DoT) がサードパーティ サーバーに直接向かう通信は、Firewall で TCP/UDP 53/853 を強制捕捉する必要あり。 |
| **設計上の注意点** | ポリシー評価は「First-Match (最上位一致)」および「Identity 優先度」に依存。Destination List の明示指定は Category / Security 設定より優先。 |

---

## 🏗 動作原理

Cisco Umbrella DNS セキュリティ ポリシーの処理アーキテクチャとデータフローを解説します。

```text
+-------------------+             +-----------------------+             +-----------------------+
|  Client Endpoint  |             | Umbrella VA / Agent   |             | Umbrella Cloud        |
|  (User/Device)    |             | (EDNS0 Identifier)    |             | DNS Resolvers         |
+---------+---------+             +-----------+-----------+             +-----------+-----------+
          |                                   |                                     |
          | --- 1. DNS Query (example.com) -->|                                     |
          |                                   | --- 2. Attach EDNS0 Tags ---------->|
          |                                   |    (Internal IP, AD User, Site ID)  |
          |                                   |                                     | --- 3. Match Identity
          |                                   |                                     | --- 4. Evaluate Policy
          |                                   |                                     |     (Destination List -> Security -> Content)
          |                                   |                                     |
          |                                   |<-- 5a. Allowed: Return Real IP -----|
          |                                   |<-- 5b. Blocked: Return Block IP ----| (146.112.61.107)
          |<-- 6. DNS Response ---------------|<-- 5c. Gray Domain: Proxy IP -------| (Intelligent Proxy)
```

1. **クライアントリクエスト**: クライアントがドメイン名 (`example.com`) の DNS 解決要求を発行。
2. **アイデンティティタグ付与 (EDNS0)**: 内部の Virtual Appliance (VA) や AnyConnect Roaming Client が、DNS クエリの OPT リソースレコード (EDNS0 拡張) に内部 IP アドレス、AD ユーザー GUID、サイト ID 等を埋め込んで Umbrella Resolver (208.67.222.222) へ転送。
3. **Identity Match (識別子マッチング)**: Umbrella クラウドが EDNS0 タグから送信元 Identity (Roaming Client > VA/User > Network/Site) を特定。
4. **Policy Evaluation (ポリシー評価)**: 適用される最上位の DNS セキュリティ ポリシーに基づき、Destination List (Allow/Block) -> Security Settings -> Content Categories -> Application Control の順で判定。
5. **応答アクションの決定**:
   * **許可 (Allow)**: 実際の外部 DNS A/AAAA レコードを返却。
   * **ブロック (Block)**: Umbrella Block Page サーバーの IP アドレス (`146.112.61.107` 等) を返却。
   * **グレーゾーン (Intelligent Proxy)**: Umbrella Selective Proxy の IP アドレスを返却し、HTTP/HTTPS 通信を Proxy へ誘導して詳細検査を実施。

---

## ⚙ 動作シーケンス

Umbrella DNS セキュリティ ポリシー内における判定アルゴリズムとシーケンスを詳細に説明します。

```text
[ Incoming DNS Query ]
          |
          v
+-------------------------------------------------------------+
| 1. Identity Identification (第一致する最上位アイデンティティ特定) |
+-------------------------------------------------------------+
          |
          v
+-------------------------------------------------------------+
| 2. Policy Selection (該当 Identity に紐づく最上位 Policy マッチ)  |
+-------------------------------------------------------------+
          |
          v
+-------------------------------------------------------------+
| 3. Destination List Evaluation                              |
|    - Global Allow / Custom Allow List Hit? ---> [ ALLOW ]   |
|    - Global Block / Custom Block List Hit? ---> [ BLOCK ]   |
+-------------------------------------------------------------+
          | (No Match)
          v
+-------------------------------------------------------------+
| 4. Security Settings Evaluation                             |
|    - Malware / C2 / Phishing / NSD / DGA / Crypto Hit?      |
|      ---> [ BLOCK ]                                         |
+-------------------------------------------------------------+
          | (No Match)
          v
+-------------------------------------------------------------+
| 5. Content Categories & Application Control Evaluation      |
|    - Blocked Category / Application Hit? ---> [ BLOCK ]     |
+-------------------------------------------------------------+
          | (No Match)
          v
+-------------------------------------------------------------+
| 6. Intelligent Proxy & SSL Decryption Check                 |
|    - Is Domain flagged as "Gray Domain"?                    |
|      YES ---> [ Return Intelligent Proxy IP ]               |
|      NO  ---> [ ALLOW - Return Real IP ]                    |
+-------------------------------------------------------------+
```

### シーケンス詳細説明

1. **Identity 選択順序**:
   * **1 位**: AD User / AD Group (VA 経由) または Roaming Client (AnyConnect)
   * **2 位**: Network Device / Site (IP アドレス単位)
   * **3 位**: Default Policy (全アイデンティティ対象のフォールバック)
2. **Destination List (カスタム リスト) 優先の原則**:
   * カスタム **Allow List** に登録されたドメインは、Security Settings や Content Categories で「拒否」に指定されていても**強制的に許可**されます。
   * カスタム **Block List** に登録されたドメインは、他すべての設定に優先して**強制的にブロック**されます。
3. **Security Settings 判定**:
   * **Malware / Outbreak / Phishing / C2 Callbacks**: 無条件でブロックを推奨。
   * **Newly Seen Domains (NSD)**: 新規登録から一定時間（数時間〜数日）以内のドメインをブロックし、ゼロデイ攻撃を防止。
   * **Dynamic DGA**: マルウェアが自動生成する C2 ドメインパターンを即座にブロック。
4. **Intelligent Proxy (選択的プロキシ) の動作**:
   * すべての Web トラフィックをプロキシ化するのではなく、Talos が「リスク不明」「グレー」と分類したドメインのみ、DNS 応答を Umbrella Proxy IP に書き換えます。
   * クライアントが HTTP/HTTPS アクセスを試みると、Umbrella Proxy が中間者 (MITM) として SSL 復号を行い、URL パス単位のフィルタリング、Cisco AMP ファイルハッシュ検査、および Threat Grid サンドボックス解析を実施します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Securityラボ試験において、Cisco Umbrella DNS セキュリティ ポリシーの構築・トラブルシューティングで重要となるポイントを整理します。

### Blueprintで重要なポイント

* **Policy Precedence (ポリシーの優先度)**: 上位に配置されたポリシーが先に評価され、最初に一致した Identity のポリシーが適用される。
* **Identity Types と優先関係**:
  * Roaming Computers / Mobile Devices (AnyConnect / Secure Client)
  * AD Users / AD Groups (Virtual Appliance + AD Connector 連携)
  * Network Devices (ISR/Cat8k Connector, Meraki)
  * Networks (グローバル IP アドレス単位)
* **Destination List の評価ロジック**: Custom Allow List は Security / Content のブロック設定をオーバーライドする。逆に Custom Block List は他のあらゆる許可設定に優先する。
* **Intelligent Proxy と SSL Certificate**:
  * Intelligent Proxy を有効化して HTTPS グレーゾーンサイトのブロック画面表示やファイル検査を行うには、エンドポイントの信頼されたルート証明書ストアに `Cisco Umbrella Root CA` を配布する必要がある。
  * 証明書がない場合、ユーザーのブラウザに `NET::ERR_CERT_AUTHORITY_INVALID` エラーが発生する。
* **Bypass & Exclusions (内部ドメイン除外)**:
  * 社内ローカルドメイン (`.corp.local` 等) や内部リソースへの DNS 問い合わせが Umbrella クラウドに送信されないよう、VA の `Local Domains` または AnyConnect の `Internal Domains` リストに登録する必要がある。


### ラボ試験で設定させられそうな内容

1. **特定 AD グループ専用の厳格な DNS セキュリティ ポリシー作成**:
   * 要件: `Finance_Group` に対してセキュリティ脅威ブロックに加え、非ビジネス カテゴリおよび `Cloud Storage` アプリをブロックするポリシーを作成し、Default Policy の上位に配置する。
2. **Intelligent Proxy と SSL 復号によるグレーゾーン検査の設定**:
   * 要件: DNS Policy で Intelligent Proxy を有効化し、`Enable Selective SSL Decryption` をチェック。テスト端末でグレーゾーン ドメインアクセス時に Umbrella CA で署名されたブロック画面/プロキシ検査が機能することを確認。
3. **カスタム Block / Allow Destination List の作成とポリシーバインド**:
   * 要件: `Global_Block_Domains` リストを作成し、対象ドメインを追加。特定のポリシーに紐づけてアクセス拒否を検証。


### よくある設定ミス

* **DNS Forwarding のループまたは未到達**: 内部 DNS サーバーのフォワーダー設定で Umbrella VA を指定せず、外部 root サーバーを直接参照させてしまい、Identity（内部 IP/AD ユーザー）が失われる。
* **Umbrella Root CA 未インポートによる HTTPS ブロック画面エラー**: Intelligent Proxy や HTTPS ブロック画面の表示時に、ブラウザが証明書エラーを出してアクセス不能になる。
* **Internal Domains の登録漏れ**: 社内 Active Directory ドメイン名 (`company.local`) を Umbrella クラウドへ問い合わせてしまい、内部リソースの名前解決が失敗する。
* **新規登録ネットワーク (Networks) の IP アドレス不一致**: 自拠点のグローバル IP アドレスが Dynamic IP の場合に IP 変更追従が行われず、Default Policy や Network Identity にヒットしなくなる。


### 検証・CLI コマンドのポイント

* **端末側 DNS 設定・Diagnostic 確認**:
  ```bash
  # Windows / Linux での Umbrella レゾルバ接続および IP 確認
  nslookup myip.opendns.com
  ```
  出力結果例:
  ```text
  Server:  umbrella-va1.corp.local
  Address: 10.1.1.15

  Non-authoritative answer:
  Name:    myip.opendns.com
  Address: 203.0.113.10
  ```
* **Virtual Appliance (VA) CLI での確認**:
  ```bash
  # Umbrella VA Console コマンド
  dns-diagnose
  ```


---

## 🛠 設定方法

Cisco Umbrella Dashboard およびエンドポイント / ネットワーク機器での DNS セキュリティ ポリシー設定例です。

### 1. Umbrella Dashboard での DNS Policy 作成手順 (GUI)

1. **Destination Lists の作成**:
   * `Policies > Policy Components > Destination Lists` へ移動。
   * `Add` をクリック -> 名称: `Corporate_Block_List`, Type: `Blocked`。
   * ドメイン追加: `example-blocked.com` -> `Save`。
2. **Security Settings の定義**:
   * `Policies > Policy Components > Security Settings` へ移動。
   * `Add` をクリック -> 名称: `Strict_Security_Profile`。
   * チェック項目:
     * `Security Threats` (有効)
     * `Command and Control` (有効)
     * `Phishing` (有効)
     * `Newly Seen Domains` (有効)
     * `Dynamic DGA` (有効)
     * `Unwanted Applications` (有効)
     * `DNS Tunneling` (有効)
   * `Save` をクリック。
3. **Content Categories の定義**:
   * `Policies > Policy Components > Content Categories` へ移動。
   * `Add` をクリック -> 名称: `Restricted_Content_Profile`。
   * カテゴリ選択: `Software Downloads`, `Social Networking`, `P2P/File sharing` をブロック指定 -> `Save`。
4. **DNS Policy の作成と Identity 紐付け**:
   * `Policies > Management > DNS Policies` へ移動。
   * `Add` をクリック。
   * **Step 1 (What should this policy do?)**:
     * `Enforce Security Settings` (Select: `Strict_Security_Profile`)
     * `Block Content Categories` (Select: `Restricted_Content_Profile`)
     * `Control Applications` (Select: `Block Cloud Storage`)
     * `Apply Destination Lists` (Select: `Corporate_Block_List`)
     * `Inspect Files` (Select: `Enable Intelligent Proxy`, `Enable Selective SSL Decryption`)
   * **Step 2 (Who should this policy apply to?)**:
     * Identity 選択: `AD Groups > Finance_Dept` または `Roaming Computers > Sales_Laptops`。
   * **Step 3 (Set Block Page Appearance)**:
     * `Use Custom Appearance` -> ブロック画面のロゴ、メッセージ、管理者連絡先メールを設定。
   * **Step 4 (Policy Name & Summary)**:
     * Name: `Finance_Strict_DNS_Policy` -> `Save`。

### 2. AnyConnect / Secure Client Roaming Security Module の設定例 (Profile XML)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<UmbrellaRoamingConfiguration DomainBypass="corp.local, internal.net" CustomAppBypass="1">
  <OrgID>123456</OrgID>
  <Fingerprint>1234567890abcdef1234567890abcdef</Fingerprint>
  <UserId>user01@corp.local</UserId>
  <InternalDNS>
    <Target IP="10.1.1.10" />
    <Target IP="10.1.1.11" />
  </InternalDNS>
</UmbrellaRoamingConfiguration>
```

### 3. Cisco IOS-XE (ISR/Cat8k) Umbrella Connector 設定例 (CLI)

```bash
! --- Cisco IOS-XE Umbrella DNS Connector CLI 設定 ---

! 1. Umbrella 組織トークンおよび設定プロファイルの定義
parameter-map type umbrella global
 token 12345678901234567890123456789012
 local-domain corp.local internal.net
 dnscache-ttl-ignore

! 2. DNS クエリ補獲用の Parameter Map 定義
parameter-map type umbrella PM_UMBRELLA
 match-local-dns
 ssl-drop-corrupted
 resolver primary 208.67.222.222
 resolver secondary 208.67.220.220

! 3. インターフェースへの Umbrella Connector 適用
interface GigabitEthernet0/0/1
 description LAN_Inside_Interface
 zone-member security INSIDE
 ip umbrella in PM_UMBRELLA
```


---

## 🔍 検証コマンド

Cisco Umbrella DNS セキュリティ ポリシーの動作および適用状況を検証するためのコマンド一覧です。

| 目的 | コマンド |
| --- | --- |
| 端末からの Umbrella 接続確認 | <code>nslookup myip.opendns.com</code> |
| 外部リゾルバへの到達性確認 | <code>dig @208.67.222.222 example.com</code> |
| IOS-XE Umbrella Connector ステータス | <code>show parameter-map type umbrella global</code> |
| IOS-XE インターフェース適用状態 | <code>show ip umbrella interface</code> |
| IOS-XE 統計・ヒットカウント | <code>show platform condition feature umbrella data</code> |
| VA ネットワーク・Diagnostic 設定確認 | <code>dns-diagnose</code> (VA Console) |
| ASA/FTD DNS インスペクション確認 | <code>show service-policy inspect dns</code> |
| AnyConnect Roaming モジュール確認 | <code>acutil umbrella status</code> |

---

## 🚨 トラブルシュート

発生しやすい症状、原因、確認コマンド、および対処方法をまとめています。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| 特定 AD ユーザーのポリシールールが反映されず Default Policy が適用される | EDNS0 タグに AD User GUID が含まれていない / AD Connector の同期遅延 | <code>nslookup myip.opendns.com</code> / VA ログ参照 | AD Connector のサービス再起動および Umbrella へのドメイン再同期を実施。 |
| 社内 Active Directory ドメイン (`.corp.local`) の名前解決が失敗する | Umbrella VA / Roaming Client の Internal Domains 除外設定漏れ | <code>nslookup dc01.corp.local</code> | VA の Local Domains 設定または Profile XML の InternalDNS に社内ドメインを追加。 |
| HTTPS Web サイトブロック時にブラウザで「証明書エラー」が発生する | 端末に Umbrella Root Certificate がインポートされていない | ブラウザの証明書パス確認 | グループポリシー (GPO) や MDM を使用して端末の信頼されたルート証明書ストアに Umbrella Root CA を配布。 |
| 拠点全体からの DNS リクエストが特定 Network Policy にヒットしない | 拠点のパブリック IP アドレスが事前登録された IP と一致していない | <code>nslookup myip.opendns.com</code> | Umbrella Dashboard の Networks で自拠点のパブリック IP アドレスを更新。 |
| Intelligent Proxy によるファイル検査が機能しない | DNS Policy で Intelligent Proxy / Selective SSL Decryption が無効化されている | Dashboard Policy 設定確認 | 対象 DNS Policy の 「Inspect Files」項目で Intelligent Proxy および SSL Decryption を有効化。 |
| 外部 DNS 問い合わせで DoH/DoT が使用され Umbrella をバイパスされる | クライアントがブラウザの Secure DNS 機能で外部 DoH サーバーを直参照 | 端末ブラウザ設定 / Firewall ログ | Firewall/FTD で外部 TCP/UDP 853 および DoH IP 宛てのポート 443 通信を拒否し、53 を強制。 |
| AnyConnect Roaming Security モジュールが「Protected」にならない | OrgID / Fingerprint の Profile XML 記述ミスまたはネットワークブロック | <code>acutil umbrella status</code> | Profile XML 内の OrgID と Fingerprint を再確認し、AnyConnect Umbrella サービスを再起動。 |
| IOS-XE Router 経由の DNS リクエストが Umbrella でブロックされない | インターフェースへの `ip umbrella in` 設定漏れ | <code>show ip umbrella interface</code> | 対象 LAN インターフェースに `ip umbrella in <parameter-map-name>` を適用。 |
| カスタム Allow List に登録したドメインがブロックされる | カスタム Block List や上位の First-Match ポリシーで拒否されている | Dashboard Activity Search | Policy の適用順序 (Precedence) と Destination List の重複登録を検証。 |
| 特定の SaaS (Office 365) で個人アカウントログインが拒否される | DNS Policy で Tenant Control が有効化され企業 Tenant ID のみが許可されている | Dashboard Tenant Control 設定 | 許可する Tenant ID リストに新規対象のアカウント/ドメインを追加。 |

---

## ⚠ 制限事項

* **非 Web 通信の IP 直打ちに対する限界**: DNS セキュリティ ポリシーは DNS 解決をトリガーとするため、マルウェアがドメイン名を使わず直に IP アドレスへ接続する場合は検知不能（Umbrella IP Enforcement または SIG IPsec Tunnel が必要）。
* **DoH / DoT に対する強制捕捉要件**: クライアントが DoH (DNS over HTTPS) を使用して 1.1.1.1 や 8.8.8.8 へ直接接続する場合、エッジの Firewall で DoH 通信を明示的にブロックしない限り Umbrella DNS をバイパス可能。
* **Selective SSL Decryption の証明書要件**: 証明書未インポート環境では、Intelligent Proxy 通信や HTTPS ブロック画面の表示においてユーザーに証明書エラーが表示される。

---

## 🔄 他技術との関連

* **Cisco Secure Client / AnyConnect**: Roaming Security モジュールを介してオフネットワーク端末に DNS セキュリティ ポリシーを自動適用。
* **Cisco ISE (Identity Services Engine)**: ISE の Security Group Tag (SGT) や Endpoint Custom Attributes を Umbrella に共有し、SGT 単位で DNS セキュリティ ポリシーを動的適用。
* **Cisco Secure Firewall (FTD / FMC)**: FTD の DNS Snoop 機能や DNS Security Intelligence と Umbrella を併用し、多層防御を形成。
* **Cisco SD-WAN (Viptela)**: SD-WAN エッジルータから Umbrella SIG へ 自動 IPsec Tunnel を確立し、DNS セキュリティと SWG/FWaaS ポリシーを一体運用。

---

## 🧩 比較表

### DNS Policy vs Web Policy (SWG / SIG)

| 評価項目 | DNS Policy (Umbrella DNS) | Web Policy (Umbrella SWG / SIG) |
| --- | --- | --- |
| **制御レイヤ** | Layer 7 (DNS リゾルバ層) | Layer 7 (HTTP/HTTPS Proxy レイヤ) |
| **レイテンシ** | ほぼゼロ (DNS 応答のみ) | わずかな増加 (全 Web トラフィック検査) |
| **検査レベル** | ドメイン / FQDN 単位 | 完全な URL パス、HTTP ヘッダー、レスポンス ボディ |
| **SSL 復号** | 不要 (Intelligent Proxy 時のみ選択的復号) | 必要 (全 HTTPS トラフィックのインスペクション) |
| **導入の容易さ** | 非常に容易 (DNS 転送先変更のみ) | 中〜高 (PAC ファイル、IPsec Tunnel、WCCP) |

---

## 💡 ベストプラクティス

1. **二重化 Virtual Appliance (VA) と ローカル DNS フォワーディングの徹底**: 内部クライアントのプライマリ/セカンダリ DNS に二台の VA を指定し、VA から社内 Active Directory DNS へローカルドメインをフォワードする構成を推奨。
2. **Umbrella Root CA の事前一括配布**: GPO または MDM (Intune / Jamf) を使用し、全端末の信頼されたルート証明書ストアに `Cisco Umbrella Root CA` を配布しておくこと。
3. **Internal Domains リストの定期更新**: 内部 Active Directory ドメインやプライベート IP 逆引きゾーン (`10.in-addr.arpa`) を Internal Domains に抜け漏れなく登録し、内部名前解決の遅延や失敗を防止。
4. **First-Match 原則に基づいたポリシー階層化**: Default Policy には最低限のセキュリティルール（全社共通）を定義し、上位に特定部署（役員、開発者、ゲスト）向けのカスタム ポリシーを個別に定義。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: 全社基本 DNS セキュリティ ポリシーと例外 Allow List の構成

#### 問題
全社ネットワークにおいて、悪意のあるドメインへのアクセスを DNS レベルで全自動ブロックする基本ポリシーを作成しなさい。ただし、業務上必要な特定の外部テストサイトへのアクセスのみ例外的に許可しなさい。

#### 要件
* Security Settings で Malware、C2 Callbacks、Phishing、Newly Seen Domains を有効化すること。
* Custom Destination List `Allowed_Partners` を作成し、`example-partner.com` を登録すること。
* ポリシー名 `Global_Base_DNS_Policy` を作成し、全 Network Identity に適用すること。

#### 設定例 (Umbrella Dashboard 設定手順)

1. **Destination List 作成**:
   * `Policies > Policy Components > Destination Lists > Add`
   * List Name: `Allowed_Partners`, Type: `Allowed`
   * ドメイン追加: `example-partner.com` -> `Save`
2. **Security Profile 作成**:
   * `Policies > Policy Components > Security Settings > Add`
   * Profile Name: `Global_Security_Profile`
   * チェック項目: `Malicious Sites`, `Command and Control Callbacks`, `Phishing Support`, `Newly Seen Domains` -> `Save`
3. **DNS Policy 作成と紐付け**:
   * `Policies > Management > DNS Policies > Add`
   * Step 1: `Enforce Security Settings` -> `Global_Security_Profile` 選択、`Apply Destination Lists` -> `Allowed_Partners` を Allow リストとして選択。
   * Step 2: `All Networks` を Identity として選択。
   * Step 3: `Default Block Page` 選択。
   * Step 4: Policy Name: `Global_Base_DNS_Policy` -> `Save`。

#### 検証方法
1. クライアント端末より `nslookup example-partner.com` を実行し、実際の外部 IP アドレスが返却されることを確認。
2. テスト用悪意ドメインに対して `nslookup` を実行し、Umbrella Block IP (`146.112.61.107`) が返却されることを確認。

---

### サンプル 2: アイデンティティ別階層ポリシーの優先度設定 (AD Group 連携)

#### 問題
開発部門 (`Dev_Group`) と一般社員 (`General_Group`) に対し、異なるコンテンツ制限レベルを持つ 2 つの DNS セキュリティ ポリシーを作成し、適切な優先度で適用しなさい。

#### 要件
* `Dev_Group` 向けポリシー `Dev_DNS_Policy`: 開発用ソースコード共有サイトを許可し、P2P のみブロック。
* `General_Group` 向けポリシー `General_DNS_Policy`: P2P、Social Networking、Gaming をブロック。
* `Dev_DNS_Policy` を `General_DNS_Policy` より上位の優先度 (Priority) に配置すること。

#### 設定例 (Umbrella Dashboard 設定手順)

1. **Content Category プロファイル作成**:
   * Profile 1: `Dev_Content_Profile` -> Block Categories: `P2P/File sharing`
   * Profile 2: `General_Content_Profile` -> Block Categories: `P2P/File sharing`, `Social Networking`, `Games`
2. **Policy 1 (Dev) 作成**:
   * `DNS Policies > Add`
   * Identity: `AD Groups > Dev_Group`
   * Content Categories: `Dev_Content_Profile`
   * Name: `Dev_DNS_Policy` -> `Save`
3. **Policy 2 (General) 作成**:
   * `DNS Policies > Add`
   * Identity: `AD Groups > General_Group`
   * Content Categories: `General_Content_Profile`
   * Name: `General_DNS_Policy` -> `Save`
4. **Policy Precedence 調整**:
   * `Policies > Management > DNS Policies` のドラッグ＆ドロップ画面にて、`Dev_DNS_Policy` が `General_DNS_Policy` の直上に位置していることを確認。

#### 検証方法
1. `Dev_Group` ユーザーで端末ログイン後、`nslookup github.com` および `nslookup facebook.com` を実行。双方とも正常な IP が返却されることを確認。
2. `General_Group` ユーザーで端末ログイン後、`nslookup facebook.com` を実行し、Block IP が返却されることを確認。

---

### サンプル 3: Intelligent Proxy と Selective SSL Decryption によるファイル サンドボックス検査

#### 問題
リスクがグレー（未確定）と評価されたドメインへのアクセス時、HTTP/HTTPS トラフィックをプロキシ経由で自動検査し、未知の悪意あるファイルをブロックする構成を作成しなさい。

#### 要件
* DNS セキュリティ ポリシーで Intelligent Proxy および Selective SSL Decryption を有効化すること。
* エンドポイント端末に Umbrella Root CA をインポートし、証明書警告なしで検査が完了すること。

#### 設定例 (Umbrella Dashboard & GPO 設定手順)

1. **Dashboard 設定**:
   * `Policies > Management > DNS Policies > Edit (Default Policy)`
   * `Advanced Settings`:
     * `Enable Intelligent Proxy`: チェック
     * `Enable Selective SSL Decryption`: チェック
     * `File Inspection (AMP)`: チェック
   * `Save`
2. **Root CA ダウンロードと GPO 配布**:
   * `Policies > Policy Components > Certificates` より `Cisco Umbrella Root CA (.crt)` をダウンロード。
   * Active Directory GPO (`Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > Trusted Root Certification Authorities`) にインポートしてドメイン端末に配布。

#### 検証方法
1. テスト端末からグレーゾーン ドメインへ HTTP/HTTPS アクセスを試行。
2. ブラウザの証明書詳細を開き、発行者 (Issuer) が `Cisco Umbrella Root CA` に書き換わっていることを確認。

---

### サンプル 4: アプリケーション制御による Web ストレージ ブロック構成

#### 問題
社内端末からの無許可クラウド ストレージ (Dropbox, Google Drive) へのアクセスを DNS/App レベルで拒否し、シャドー IT を防止するポリシーを作成しなさい。

#### 要件
* Application Control 設定で `Cloud Storage` カテゴリの Dropbox および Google Drive をブロック指定すること。
* ポリシー `Block_Cloud_Storage_Policy` を作成し、`Sales_Dept` に適用すること。

#### 設定例 (Umbrella Dashboard 設定手順)

1. `Policies > Policy Components > Application Control > Add`
2. Control Name: `Block_Unapproved_Storage`
3. アプリ検索・選択: `Dropbox` (Block), `Google Drive` (Block) -> `Save`
4. `DNS Policies > Add`:
   * Identity: `AD Groups > Sales_Dept`
   * Control Applications: `Block_Unapproved_Storage` 選択
   * Policy Name: `Block_Cloud_Storage_Policy` -> `Save`

#### 検証方法
1. `Sales_Dept` ユーザー PC から `nslookup dropbox.com` を実行。
2. Umbrella Block IP (`146.112.61.107`) が返却され、ブラウザでブロック画面が表示されることを確認。

---

### サンプル 5: Office 365 テナント コントロール (Tenant Control) の構成

#### 問題
従業員が個人の Office 365 アカウントや他社の Office 365 テナントへログインすることを禁止し、自社の企業テナント ID (`corp-tenant-id-12345`) のみにアクセスを制限しなさい。

#### 要件
* Umbrella Tenant Control 機能で Microsoft 365 向けの制限ヘッダー挿入を設定すること。
* 許可テナント ID: `corp-tenant-id-12345`。

#### 設定例 (Umbrella Dashboard 設定手順)

1. `Policies > Policy Components > Tenant Control > Add`
2. Name: `O365_Corporate_Only`
3. Vendor: `Microsoft 365`
4. Directory ID / Tenant ID: `corp-tenant-id-12345`
5. Restrict Access to Tenants: `Enabled` -> `Save`
6. `DNS Policies` 内の該当ポリシーで Tenant Control 設定項目に `O365_Corporate_Only` をバインド。

#### 検証方法
1. クライアント端末から `https://login.microsoftonline.com` へアクセス。
2. 個人アカウント (`user@outlook.com`) でログインを試行。
3. Microsoft 側のログイン画面で「このアカウントは管理者のポリシーにより制限されています」というエラーが表示されることを検証。

---

### サンプル 6: カスタム ブロック ページと Bypass Code (管理者解除コード) の設定

#### 問題
セキュリティ ポリシーにより Web アクセスがブロックされた際、企業ロゴと管理者連絡先を表示し、管理者が緊急時に 1 時間制限を解除できる Bypass Code 機能を設定しなさい。

#### 要件
* Block Page Appearance 名 `Corp_Custom_Block_Page` を作成すること。
* カスタム メッセージおよびロゴ画像を登録すること。
* Bypass Code `AdminBypass2026` を生成し、有効期間を `1 時間` に設定すること。

#### 設定例 (Umbrella Dashboard 設定手順)

1. **Block Page Appearance 設定**:
   * `Policies > Policy Components > Block Page Appearances > Add`
   * Appearance Name: `Corp_Custom_Block_Page`
   * Message: `Security Policy Violation. Contact Security Team at admin@corp.com.`
   * Upload Logo: 社内ロゴ画像 (`.png`) を指定。
2. **Bypass Code の生成**:
   * `Bypass Users / Codes` タブへ移動 -> `Create Bypass Code`
   * Code Name: `Emergency_Admin_Access`, Code: `AdminBypass2026`, Expiration: `1 hour` -> `Save`
3. **DNS Policy へ適用**:
   * 対象の DNS Policy の Step 3 (Block Page) で `Corp_Custom_Block_Page` を選択し、`Allow Block Page Bypass` にチェックを入れて作成した Bypass Code を指定。

#### 検証方法
1. ブロック対象サイトへアクセスし、カスタムロゴとメッセージが表示されたブロック画面を確認。
2. 画面下の `Enter Bypass Code` に `AdminBypass2026` を入力。
3. 制限が解除され、1 時間対象サイトへアクセス可能となることを確認。

---

### サンプル 7: AnyConnect Roaming Security Module プロファイル構成と社内ドメイン バイパス

#### 問題
テレワーク環境のモバイル PC に対し、AnyConnect Roaming Security Module 経由で Umbrella DNS ポリシーを適用しなさい。ただし、社内 AD ドメイン (`.corp.local`) の名前解決は社内 DNS サーバーへ直近送信させなさい。

#### 要件
* OrgID `12345` および Fingerprint を格納した Profile XML (`OrgInfo.xml`) を構成すること。
* 社内 DNS サーバー `10.1.1.10` / `10.1.1.11` を Internal DNS として登録すること。
* ドメイン `.corp.local` を Bypass 指定すること。

#### 設定例 (OrgInfo.xml コンフィグ例)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<UmbrellaRoamingConfiguration DomainBypass="corp.local, internal.corp" CustomAppBypass="1">
  <OrgID>12345</OrgID>
  <Fingerprint>1234567890abcdef1234567890abcdef12345678</Fingerprint>
  <InternalDNS>
    <Target IP="10.1.1.10" />
    <Target IP="10.1.1.11" />
  </InternalDNS>
</UmbrellaRoamingConfiguration>
```

#### 検証方法
1. モバイル PC にて AnyConnect UI を開き、Umbrella Roaming Security モジュールが `Protected` 状態であることを確認。
2. コマンドプロンプトで `nslookup dc01.corp.local` を実行し、`10.1.1.10` より正常に社内 IP が応答することを確認。

---

### サンプル 8: Cisco IOS-XE (ISR/Cat8k) Umbrella Connector の CLI 構成

#### 問題
支社ルータ (ISR 4331) において、LAN 側インターフェースから発生する DNS トラフィックを透明にキャプチャし、Umbrella Resolver へ転送する Connector 設定を入れなさい。

#### 要件
* Umbrella 組織 Token を設定すること。
* 社内ドメイン `.branch.corp` を Local Domain として除外すること。
* LAN インターフェース `GigabitEthernet0/0/0` に Connector を適用すること。

#### 設定例 (IOS-XE CLI コンフィグ)

```bash
! --- IOS-XE Umbrella Connector CLI 設定 ---

! 1. グローバル Parameter Map の設定
parameter-map type umbrella global
 token 12345678901234567890123456789012
 local-domain branch.corp
 dnscache-ttl-ignore

! 2. PM Profile の作成
parameter-map type umbrella PM_BRANCH
 match-local-dns
 resolver primary 208.67.222.222
 resolver secondary 208.67.220.220

! 3. インターフェース適用
interface GigabitEthernet0/0/0
 description LAN_Branch
 ip umbrella in PM_BRANCH
```

#### 検証方法
1. ルータで `show parameter-map type umbrella global` を実行し、Status が `Active` / `Registration Successful` であることを確認。
2. 支社 LAN 内の端末から DNS 問い合わせを実行し、ルータで `show ip umbrella interface` のパケット カウントが増加することを確認。

---

### サンプル 9: Umbrella Virtual Appliance (VA) での社内 AD ドメイン フォワード構成

#### 問題
オンプレミスにデプロイされた 2 台の Umbrella Virtual Appliance (VA1: `10.1.1.15`, VA2: `10.1.1.16`) において、社内 AD ドメイン `corp.local` のクエリを社内 DNS `10.1.1.10` へ転送し、それ以外の外部クエリを Umbrella クラウドへ暗号化転送する設定をしなさい。

#### 要件
* VA Console / Dashboard にて Local Domains リストに `corp.local` を登録すること。
* Internal DNS サーバーとして `10.1.1.10` を登録すること。

#### 設定例 (Umbrella Dashboard / VA Console 設定手順)

1. **Dashboard 設定**:
   * `Deployments > Configuration > Domain Management` へ移動。
   * `Internal Domains` タブで `Add` -> Domain: `corp.local` -> `Save`。
   * `Internal DNS Servers` タブで `Add` -> IP: `10.1.1.10` -> `Save`。
2. **VA Console 検証**:
   * VA 1 (`10.1.1.15`) Console へログイン。
   * コマンド実行: `dns-diagnose`

#### 検証方法
1. クライアントから `nslookup dc01.corp.local 10.1.1.15` を実行し、社内 IP が正しく返却されることを確認。
2. クライアントから `nslookup example.com 10.1.1.15` を実行し、`nslookup myip.opendns.com 10.1.1.15` で VA タグが正常に含まれていることを確認。

---

### サンプル 10: Umbrella API / Activity Search を活用した監査とトラブルシューティング

#### 問題
特定の営業端末 (`192.168.20.45`) で特定の Web アプリケーション接続が失敗する事象が発生している。Umbrella Dashboard の Activity Search を用いて該当トラフィックのブロック原因を特定し、修正しなさい。

#### 要件
* Activity Search で対象 IP `192.168.20.45` および Action `Blocked` のイベントを検索すること。
* ヒットしたポリシー名、ブロック カテゴリ（Security か Content か）を特定し、必要に応じて Destination List の除外ルールを追加すること。

#### 設定例 (Umbrella Dashboard 操作手順)

1. **ログ検索**:
   * `Reporting > Activity Search` へ移動。
   * フィルター条件設定:
     * `Action`: `Blocked`
     * `Identity`: `192.168.20.45` または端末名
   * 検索結果のログ詳細を開き、`Applied Policy` (例: `Sales_Base_Policy`) および `Reason` (例: `Blocked by Content Category: Social Networking`) を確認。
2. **ポリシー修正**:
   * 業務上必要なドメイン (例: `linkedin.com`) であった場合、`Policies > Policy Components > Destination Lists > Global Allow List` にドメインを追加して保存。

#### 検証方法
1. 再度端末より `nslookup linkedin.com` を実行し、正常な A レコード IP が返却されることを確認。
2. Activity Search にて Action が `Allowed` に変更されたログ出力を検証。


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験（SCOR 350-701）を想定した実践問題と解答・解説です。

---

### 問題 1 (Design & Policy Precedence)

企業内に複数の Umbrella DNS セキュリティ ポリシーが配置されています。次の 3 つのポリシーが定義されている場合、`Finance_Group` に所属するユーザーが AnyConnect Roaming Client を搭載したラップトップで外部サイト `example.com` にアクセスした際、どのポリシーが適用されますか？

* **Policy A**: Priority 1 / Identity: `Roaming Computers` / Action: セキュリティ ブロックのみ適用
* **Policy B**: Priority 2 / Identity: `AD Group: Finance_Group` / Action: Content Category ブロック
* **Policy C**: Priority 3 / Identity: `All Networks` / Action: Default Policy

**【選択肢】**
A) Policy A
B) Policy B
C) Policy C
D) Policy A と Policy B の論理積 (AND)

**【正解】**
A

**【解説】**
Cisco Umbrella の DNS セキュリティ ポリシー評価は「First-Match (最初に一致した最上位ポリシー)」原則に従います。Identity の検索と Priority (優先度) 判定において、Priority 1 の `Policy A` (Identity: Roaming Computers) に該当端末が一致するため、直ちに `Policy A` が適用され、以降のポリシー評価はスキップされます。`Finance_Group` 向けポリシーを適用させたい場合は、`Policy B` の優先度を `Policy A` より上位に設定する必要があります。


---

### 問題 2 (Destination List Overrides)

ある DNS セキュリティ ポリシーにおいて、Security Settings でセキュリティ脅威がブロック指定され、Content Categories で `Social Networking` がブロック指定されています。また、Custom Destination Lists として以下が設定されています。

* **Custom Allow List**: `example-social.com`
* **Custom Block List**: `example-partner.com`

この環境において、ユーザーが `example-social.com` および `example-partner.com` へアクセスを試みた際の期待される挙動として正しいものはどれですか？

**【選択肢】**
A) `example-social.com` は Content Category によりブロックされ、`example-partner.com` もブロックされる。
B) `example-social.com` は Custom Allow List により許可され、`example-partner.com` は Custom Block List によりブロックされる。
C) `example-social.com` は許可され、`example-partner.com` は Security Settings で問題がなければ許可される。
D) 両ドメインとも Default Security Settings によりプロキシ検査へ誘導される。

**【正解】**
B

**【解説】**
Umbrella の評価ロジックでは、**Custom Allow List** は Security Settings および Content Categories の拒否設定よりも最優先で適用されるため、`Social Networking` カテゴリに属する `example-social.com` は強制的に**許可**されます。一方、**Custom Block List** は他のすべての許可条件をオーバーライドして最優先で拒否されるため、`example-partner.com` は**ブロック**されます。

---

### 問題 3 (Intelligent Proxy & SSL Certificates)

管理者から「Intelligent Proxy を有効化した後、一部のユーザーが HTTPS Web サイトにアクセスしようとするとブラウザで『信頼できない証明書』の警告が表示される」との報告がありました。この問題の根本原因および正しい対処方法は何ですか？

**【選択肢】**
A) Umbrella VA の IP アドレスが端末の DNS リゾルバに登録されていないため、端末の hosts ファイルを修正する。
B) Intelligent Proxy が HTTPS 検査時に Umbrella Root CA で動的証明書を生成しているが、端末の信頼されたルート証明書ストアに Umbrella Root CA が配布されていない。GPO または MDM で Root CA を配布する。
C) DNS over HTTPS (DoH) が無効化されているため、ブラウザの Secure DNS 機能を有効化する。
D) Umbrella Dashboard で Destination List の Type を `Allowed` から `Blocked` に変更する。

**【正解】**
B

**【解説】**
Intelligent Proxy が有効化され、Selective SSL Decryption が動作すると、Umbrella Proxy サーバーが中間者 (MITM) としてクライアントと目的地の間に割り込み、独自の Root CA (`Cisco Umbrella Root CA`) で署名した証明書をクライアントに提示します。端末にこの Root CA が信頼された証明書としてインポートされていない場合、ブラウザはセキュリティ警告を発行します。対処方法は GPO や MDM を用いた Root CA の事前配布です。


---

### 問題 4 (Internal Domain Resolution & VA)

Umbrella Virtual Appliance (VA) をデプロイした環境において、社内ユーザーが内部 Active Directory サーバー (`dc01.corp.local`) の名前解決を実行したところ、名前解決がタイムアウトしてアクセスに失敗しました。外部ドメイン (`example.com`) の名前解決は正常に機能しています。考えられる設定上の欠陥はどれですか？

**【選択肢】**
A) VA の IP アドレスに対して DNS over TLS (DoT) ポート 853 がブロックされている。
B) Umbrella Dashboard または VA Console の `Internal Domains` (Local Domains) リストに `.corp.local` が登録されていないため、VA が社内クエリを Umbrella クラウドへ転送してしまっている。
C) AnyConnect Roaming Security モジュールがインストールされていない。
D) AD Connector の WMI 認証トークンが期限切れになっている。

**【正解】**
B

**【解説】**
Umbrella VA は、設定された `Internal Domains` (Local Domains) リストに含まれるドメインのクエリのみを社内 Internal DNS サーバーへ転送し、それ以外のクエリを Umbrella クラウドへ転送します。社内ドメイン (`.corp.local`) が Internal Domains リストに未登録の場合、VA はクエリを Umbrella パブリック リゾルバへ送信してしまい、パブリック DNS には存在しない内部ドメインのため名前解決が失敗します。

---

### 問題 5 (Troubleshooting & Verification Commands)

IOS-XE ルータ上で Umbrella Connector を設定し、LAN 側インターフェースに適用しました。Connector が正常に Umbrella クラウドに登録され、アクティブに機能しているか確認するために使用する最も適した CLI コマンドはどれですか？

**【選択肢】**
A) <code>show ip umbrella interface</code>
B) <code>show parameter-map type umbrella global</code>
C) <code>show platform condition feature umbrella data</code>
D) <code>show crypto ikev2 sa</code>

**【正解】**
B

**【解説】**
Cisco IOS-XE ルータにおいて、Umbrella Connector の組織 Token 登録状態やクラウドとの通信ステータス、運用モードを確認する標準コマンドは <code>show parameter-map type umbrella global</code> です。Status が `Active` および `Registration Successful` になっていることで、正常稼働を確認できます。<code>show ip umbrella interface</code> は各インターフェースへの適用状態を確認するコマンドです。


---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料のリンク集です。

* Cisco Umbrella User Guide — DNS Policies (Cisco Docs)
* Cisco Umbrella Documentation — Virtual Appliance Setup Guide (Cisco Docs)
* Cisco Live Presentation — BRKSEC-2031: Deep Dive into Cisco Umbrella Architecture and Integration
* Cisco Configuration Guide — Cisco IOS-XE Umbrella Connector Configuration
* Cisco Technical Notes — Troubleshooting Umbrella Intelligent Proxy and Root Certificates
* Cisco Validated Design (CVD) — Secure Access Service Edge (SASE) Architecture with Cisco Umbrella


---

## 📝 補足（Notes）

### 1. EDNS0 (Extension Mechanisms for DNS) の技術的仕組み
EDNS0 (RFC 6891) は、従来の 512 バイトの UDP DNS パケットサイズ制限を拡張するとともに、Option コードポイントを利用して任意のメタデータを付与できる規格です。Cisco Umbrella では、VA や AnyConnect Agent が OPT RR (Resource Record) の Option Code `26946` (Cisco/OpenDNS 割り当て) を使用して以下の情報を埋め込みます。

* **Client Private IP**: 内部送信元 IPv4/IPv6 アドレス (`192.168.x.x`)
* **Internal User GUID / AD SID**: Active Directory のユーザー識別子
* **Site / Device ID**: 物理拠点またはネットワーク機器識別コード

これにより、Umbrella パブリック リゾルバは単一の NAT 変換後パブリック IP アドレスから送信されたクエリであっても、送信元の内部ユーザーや端末を個別に特定し、粒度の細かい DNS セキュリティ ポリシーを適用することが可能になります。

### 2. DNS over HTTPS (DoH) / DNS over TLS (DoT) 回避の設計アプローチ
モダンなブラウザ（Chrome、Firefox、Edge）や OS（Windows 11、macOS）には、自前で外部 DoH サーバー（パブリック DNS サーバー）へ HTTPS (TCP 443) 経由で暗号化 DNS クエリを送信する機能が組み込まれています。これが有効になると、ローカルの DNS 設定や Umbrella VA がバイパスされてしまいます。

これを防止するための設計プラクティス:
1. **Firewall / FTD での DoT (TCP/UDP 853) および既知 DoH IP への TCP 443 遮断**。
2. **Canary Domain の活用**: Chrome/Firefox は起動時に Canary Domain (`use-application-dns.net`) の DNS 解決を試みます。Umbrella VA または内部 DNS でこのドメインに対し `NXDOMAIN` を返却することで、ブラウザの自動 DoH 移行機能を強制的に無効化させ、標準 DNS (UDP 53) へフォールバックさせます。
3. **グループポリシー (GPO) による DoH 機能の無効化**: 企業管理端末に対して `Configure DNS over HTTPS (DoH) name resolution` ポリシーを `Disabled` に設定。


