---
layout: default
title: 5.4.d-CASB
nav_order: 4
parent: 5.4-Cloud-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.4.d CASB policies in Cisco Umbrella

Cisco Umbrella CASB (Cloud Access Security Broker) ポリシーは、SaaS アプリケーションおよびクラウド サービスの利用に対する可視化、シャドー IT (Shadow IT) の検出、データ漏洩防止 (DLP)、テナントアクセス制限 (Tenant Control)、および不適切なアプリ機能（ファイルのアップロード/ダウンロード/投稿など）の制御を実現する多層的なセキュリティ アーキテクチャです。

---

## 📘 概要

Cisco Umbrella CASB ポリシーは、オンプレミス、リモートワーク、モバイルデバイスを含むすべてのネットワーク上の端末からのクラウドサービス利用状況をリアルタイムに監視・制御します。

### 機能概要

* **App Discovery (シャドー IT 可視化)**: ネットワーク内の端末がアクセスしている数千種類以上のクラウドアプリケーションを自動検出・特定し、事業リスク (Business Risk)、セキュリティリスク (Security Risk)、コンプライアンスリスク (Financial/Compliance Risk) に基づいて 1〜10 のスコアでリスク評定を実施します。
* **Inline CASB (SWG アプリケーション制御)**: Cisco Umbrella Secure Web Gateway (SWG) の HTTPS インスペクション (SSL Decryption) を活用し、特定のクラウドアプリ（例: Box、Dropbox、Google Drive、Slack、LinkedIn）における特定のアクション（閲覧許可・ファイルアップロード拒否・投稿拒否など）をインラインで粒度高く制御します。
* **Tenant Control (テナントアクセス制限)**: 企業指定の企業用アカウント（許可されたマルチテナント ID / ドメイン）のみアクセスを許可し、ユーザーが個人の Google アカウントや Microsoft アカウント、他社の Office 365 テナントへログインする通信を HTTP ヘッダー挿入技術により強制遮断します。
* **Out-of-Band API CASB (Cloudlock / API 連携 CASB)**: Microsoft 365、Google Workspace、Salesforce、Box、Dropbox などの SaaS プラットフォームと API 経由で直接連携し、保存されているファイルの機密情報スキャン (DLP)、外部共有設定の自動解除、およびサードパーティ製 OAuth アプリケーション (Connected Apps) のリスク評価・アクセス権限取り消しを実行します。

### 利用目的

1. **シャドー IT の特定とガバナンス強化**: 未承認のクラウドストレージや AI ツールの利用状況を把握し、高リスクなアプリケーションへのアクセスを即座にブロックします。
2. **情報漏洩 (Data Exfiltration) 防御**: クラウドサービスへのファイルアップロード制御や、パブリック共有設定された社内機密文書の自動修正により、内部不正および誤設定によるデータ漏洩を防止します。
3. **個人アカウント利用の制限 (Tenant Control)**: 業務端末から個人の Gmail や個人用 OneDrive へのアクセスを禁止し、企業用契約テナントのみ通信を許可します。

### どのような場面で利用するか

* **BYOD やリモートワーク端末からのクラウドアクセス制御**: AnyConnect SWG モジュールや IPsec トンネル経由で Umbrella SWG に接続し、SaaS アプリに対する高度なセキュリティ ポリシーを適用する場合。
* **Microsoft 365 / Google Workspace の自社テナント限定化**: 従業員が個人用アカウントにログオンして社内データを転送するリスクを排除するため、HTTP ヘッダー Restrict-Access-To-Tenants や X-Goog-Allowed-Domains を動的挿入する場合。
* **クラウドストレージ上の機密ファイル自動監視**: Out-of-band API 連携により、Google Drive や Box 内に誤ってパブリック公開された機密ファイルをリアルタイム検知・自動非公開化する場合。

---

## 🔑 要点

Cisco Umbrella CASB ポリシーにおける主要項目および設計上の考慮事項を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | Inline CASB (SWG 経由のリアルタイムヘッダー制御/ファイルアップロード遮断) と Out-of-band API CASB (SaaS API 経由の常時ファイル・OAuth アプリ制御) を組み合わせた多層防御アーキテクチャ。 |
| **用途** | シャドー IT 検出、クラウドアプリ機能制限 (Upload/Download/Post Block)、テナント制限 (Tenant Control)、SaaS DLP、OAuth アプリ承認/無効化。 |
| **メリット** | 単一の Umbrella コンソールから DNS、SWG、FW、CASB、DLP、RBI を一括管理可能。エージェントレスおよび AnyConnect SWG モジュールによる柔軟なデプロイ。 |
| **デメリット** | Inline CASB / Tenant Control の動作には SWG HTTPS インスペクション (SSL 復号) と Umbrella ルート証明書の端末配布が必須。 |
| **対応アプリ** | App Discovery: 35,000+ クラウドアプリ。Inline Control: 主要 1,000+ アプリ。Tenant Control: Office 365, Google Workspace, Slack, Box 等。 |
| **制限事項** | SSL 復号不可のトラフィック（ピン留め証明書を使用するアプリ等）では Tenant Control や Inline DLP/Upload Block が適用不可。 |
| **設計上の注意点** | SWG Selective SSL Decryption のバイパスリスト設計。Out-of-band API 接続時の OAuth 管理者権限の付与と API リミット/パケット遅延の考慮。 |

---

## 🏗 動作原理

Cisco Umbrella CASB は、「Inline CASB (SWG 経由)」と「Out-of-Band API CASB (API 経由)」の 2 つの相補的なコンポーネントで動作します。

### 1. Inline CASB & Tenant Control 通信フロー (SWG 経由)

```text
+----------+             +----------------------+             +-----------------------------+             +-----------------------+
| Endpoint |             | Network / AnyConnect |             | Umbrella SWG (Inline CASB)  |             | Cloud Service (SaaS)  |
| (Browser)|             | (IPsec / SWG Agent)  |             | (SSL Decryption + AVC)      |             | (O365 / Google / Box) |
+----+-----+             +----------+-----------+             +--------------+--------------+             +-----------+-----------+
     |                              |                                        |                                        |
     | --- 1. HTTP/HTTPS Request -->|                                        |                                        |
     |     (e.g., login.live.com)   | --- 2. Proxy Forward (Tunnel/PAC) ---->|                                        |
     |                              |                                        | --- 3. SSL Decryption & Cert Check --->|
     |                              |                                        |                                        |
     |                              |                                        | --- 4. Evaluate CASB & Tenant Policy --|
     |                              |                                        |      - Insert HTTP Header:             |
     |                              |                                        |        "Restrict-Access-To-Tenants"   |
     |                              |                                        |      - Check Action:                   |
     |                              |                                        |        (Upload Block / Post Block)     |
     |                              |                                        |                                        |
     |                              |                                        | --- 5. Forward Modified HTTPS Request->|
     |                              |                                        |      (with Tenant Restriction Header)  |
     |                              |                                        |<--- 6. SaaS Response (Denied if Non-Corp)|
     |<-----------------------------+<---------------------------------------|                                        |
     |     (Displays Block Page / Tenant Restricted Page)                    |                                        |
```

### 2. Out-of-Band API CASB 通信フロー (Cloudlock / API 連携)

```text
+-----------------------+                         +-----------------------------------+                         +-------------------------+
| SaaS App (Google Drive|                         | Cisco Umbrella / Cloudlock API    |                         | Security Administrator  |
| / O365 / Box)         |                         | Engine (Out-of-Band CASB)         |                         | (Umbrella Console)      |
+-----------+-----------+                         +-----------------+-----------------+                         +------------+------------+
            |                                                       |                                                      |
            | <=================== 1. OAuth 2.0 API Connection Setup (Admin Authorization) ===============================> |
            |                                                       |                                                      |
            | --- 2. File Upload / Event Trigger (Webhook/Poll) --->|                                                      |
            |     (User uploads confidential_file.pdf)              | --- 3. DLP & Pattern Matching Scan                   |
            |                                                       |      (Detect Sensitive PII / Data)                    |
            |                                                       |                                                      |
            |                                                       | --- 4. Policy Violation Triggered                    |
            |                                                       |      - Change Sharing to Private                     |
            | <--- 5. API Remediation Command (Revoke Public Share) |      - Quarantine File                                |
            |                                                       |      - Notify User / Admin                           |
            |                                                       |                                                      |
            |                                                       | --- 6. Send Alert & Log Update --------------------->|
```

---

## ⚙ 動作シーケンス

Cisco Umbrella CASB における各処理シーケンスを時系列で解説します。

### シャドー IT 発見シーケンス (App Discovery)

1. **ログ情報の収集**: ネットワーク内の DNS クエリ、SWG プロキシログ、または ASA/FTD/WSA からアップロードされたトラフィックログが Umbrella Cloud に送信されます。
2. **アプリケーションのマッピング**: 送信先 FQDN や IP アドレスを基に、35,000 以上の登録済みクラウドアプリケーション データベースと照合します。
3. **リスクスコア評価**: アプリのセキュリティ実装（暗号化通信、TLS バージョン、ISO 27001 認証有無、財務安定性等）から Risk Score (1〜10) を自動算定し、App Discovery ダッシュボードへ反映します。
4. **ポリシー適用**: 管理者は危険と判断したアプリカテゴリまたは個別アプリに対し、「Unapproved (未承認)」フラグを設定し、DNS/SWG ポリシーで一括ブロックします。

### インライン CASB & テナント制御シーケンス (Inline CASB & Tenant Control)

1. **セッション確立**: ユーザーがブラウザで SaaS サービス（例: https://drive.google.com や https://login.microsoftonline.com）へアクセスします。
2. **SWG 捕捉と SSL 復号**: 通信が Umbrella SWG を通過する際、SWG は中間証明書を使用して SSL/TLS トラフィックを復号し、HTTP ヘッダーおよびリクエスト ボディを解析します。
3. **テナント制御ヘッダーの挿入**: 構成された Tenant Control ポリシーに基づき、SWG は HTTP リクエスト ヘッダーへ特定のアトリビュート（例: Google 向け X-Goog-Allowed-Domains: example.com、Microsoft 向け Restrict-Access-To-Tenants: example.com）を動的に挿入して SaaS サーバーへ転送します。
4. **SaaS 側でのアクセス拒否**: SaaS サーバーは挿入されたヘッダーを読み取り、アクセス試行が指定テナント以外（個人アカウント等）である場合、ログイン拒否画面を応答します。
5. **アクティビティ制御 (Upload/Post Block)**: ファイルアップロード（HTTP POST / PUT）が検知された場合、SWG は CASB ポリシーの「Block Upload」ルールにヒットさせ、通信を遮断してブロック ページを返却します。


---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Umbrella CASB および App Discovery、Tenant Control に関連して問われる重要ポイントと設定の落とし穴をまとめます。

### Blueprint で重要なポイント

* **HTTPS Inspection の前提要件**: Inline CASB、Cloud App Control、Tenant Control を機能させるには、Umbrella SWG で **SSL Decryption (HTTPS Inspection)** が有効になっており、かつクライアント端末に Umbrella Root CA 証明書がインストールされている必要があります。
* **Tenant Control ヘッダーの正しい構文**:
  * **Microsoft 365**: `Restrict-Access-To-Tenants` ヘッダーに許可するテナント ドメイン名（例: `mycompany.onmicrosoft.com`）または Directory ID (GUID) を正確に指定すること。
  * **Google Workspace**: `X-Goog-Allowed-Domains` ヘッダーに許可するドメイン名（例: `mycompany.com`）を指定すること。
* **App Discovery ログソースの統合**: オンプレミスの ASA/FTD ログや WSA ログを Umbrella Log Unloader / API 経由でアップロードし、シャドー IT 可視化を有効化する手順。
* **Application Control と Destination List の優先順位**: CASB / Application Control ポリシーと Destination List (Block List) の評価順序と相互作用の理解。

### よくある設定ミス

1. **SSL Decryption の未有効化**: SWG ポリシーを作成しても、対象のトラフィックルールで SSL Decryption がオフになっているため、HTTP ヘッダー挿入やファイルアップロード検知が機能しない。
2. **ルート証明書の未配布**: クライアント端末に Umbrella Root CA が信頼されていないため、HTTPS 接続時にブラウザで TLS 警告画面が発生し、SWG/CASB 通信が拒否される。
3. **Microsoft 365 テナント ID の記述ミス**: `Restrict-Access-To-Tenants` にプライマリ ドメイン名のみを指定し、`*.onmicrosoft.com` ドメインや Directory ID を漏らしたため、合法的なログインまでブロックされる。
4. **Bypass SSL Decryption の競合**: 財務関連アプリや医療関連アプリで SSL Decryption をバイパス (Bypass) に設定した結果、そのアプリに対する CASB 機能（Upload Block 等）が効かなくなる設計ミス。

---

## 🛠 設定方法

Cisco Umbrella コンソールにおける CASB、Tenant Control、および App Discovery の設定手順を解説します。

### 1. SWG HTTPS Inspection (SSL Decryption) の有効化

1. Umbrella Console にログインし、`Policies > Management > Web Policies` へ移動。
2. 対象の Web Policy を選択（または新規作成）。
3. `HTTPS Inspection` セクションにて `Enable HTTPS Inspection` をオンに設定。
4. `Root Certificate` リンクより Umbrella Root CA 証明書 (`UmbrellaRootCA.cer`) をダウンロードし、GPO または MDM を用いて全端末の「信頼された根元認証機関」に配布。

### 2. Application Control Policy (Inline CASB) の作成

1. `Policies > Management > Application Control Policies` へ移動。
2. `Add Policy` をクリック。
3. **Application Category / Specific Apps の選択**:
   * Application: `Box` / `Dropbox` / `Google Drive` 等を選択。
4. **Controls (アクション) の定義**:
   * `Upload`: `Block`
   * `Download`: `Allow`
   * `Sharing`: `Block`
5. `Save` をクリックし、Web Policy ルールに紐付け。

### 3. Tenant Control (テナントアクセス制限) の設定

1. `Policies > Policy Components > Tenant Control` へ移動。
2. `Add Tenant Control Setting` をクリック。
3. **Tenant Setting 名と対象 SaaS の選択**:
   * Setting Name: `Corporate_O365_Only`
   * Vendor: `Microsoft 365`
4. **許可テナントの入力**:
   * Allowed Tenants: `corp-example.onmicrosoft.com`, `corp-example.com`
   * Directory ID: `11111111-2222-3333-4444-555555555555`
5. `Save` をクリック。
6. `Policies > Management > Web Policies` を開き、対象ルールの `Tenant Control` 設定にて上記で作成した `Corporate_O365_Only` を適用。


---

## 🔍 検証コマンド

Umbrella CASB および Tenant Control の動作確認コマンドと確認手順です。

| 目的 | コマンド / 確認場所 | 説明 |
| --- | --- | --- |
| **SWG プロキシ接続確認** | <code>curl -v --proxy swg.umbrella.com:8080 http://example.com</code> | SWG プロキシ経由で正常にトラフィックがルーティングされているか確認。 |
| **Umbrella 証明書検証** | <code>openssl s_client -connect drive.google.com:443 -showcerts</code> | サーバー証明書の概念上の発行元が Cisco Umbrella Root CA に置き換わっているか確認。 |
| **HTTP ヘッダー検証 (Tenant Control)** | ブラウザ Developer Tools (F12) > Network タブ > Request Headers | `Restrict-Access-To-Tenants` や `X-Goog-Allowed-Domains` ヘッダーが送信ヘッダーに含まれているか確認。 |
| **Umbrella Activity Search ログ** | Umbrella Console > <code>Reporting > Activity Search</code> | CASB ブロックログ (`Action: Blocked`, `Reason: Application Control` または `Tenant Control`) を検索。 |
| **App Discovery 監査** | Umbrella Console > <code>Reporting > App Discovery</code> | 検出されたアプリケーション一覧、リスクスコア、データ転送量を確認。 |


---

## 🚨 トラブルシュート

Umbrella CASB 導入時に発生しやすい障害と対処方法を表形式で整理します。

| 症状 | 原因 | 確認コマンド / 監査方法 | 対処方法 |
| --- | --- | --- | --- |
| **Tenant Control が機能せず個人アカウントにアクセスできる** | SWG HTTPS Inspection が無効、または対象 FQDN が SSL Decryption バイパスリストに含まれている。 | ブラウザ F12 開発者ツールでリクエスト ヘッダーを確認。ヘッダーが存在しない。 | Web Policy で対象ドメインの HTTPS Inspection を有効化し、Bypass List から外す。 |
| **ファイルアップロード遮断が効かず送信できてしまう** | Application Control で対象アプリのアクションが正しく Block になっていない、または非標準ポート通信。 | `Reporting > Activity Search` で該当リクエストの `Protocol` と `Action` を確認。 | Application Control Policy で `Upload` アクションを Block に指定し、SWG 経由通信を強制する。 |
| **ユーザーのブラウザで証明書警告画面が表示される** | クライアント端末に Umbrella Root CA 証明書がインストールされていない。 | ブラウザの証明書詳細を表示し、発行元が `Cisco Umbrella Root CA` であることを確認。 | GPO、Active Directory PKI、または MDM を用いて Umbrella ルート証明書を全端末へ一括配布。 |
| **特定の SaaS アプリでログイン処理が異常終了する** | Tenant Control ヘッダーの構文エラー、または関連認証ドメイン（例: SAML IdP）がブロックされている。 | `Activity Search` にてブロックされたドメインログをフィルタリング。 | Tenant Control 設定でドメイン名/Directory ID を再確認し、SAML IdP ドメインをバイパスに指定。 |


---

## ⚠ 制限事項

* **SSL Decryption の必須性**: SWG による Inline CASB、Cloud App Control、および Tenant Control 機能は、HTTPS 通信の復号を前提とします。Certificate Pinning (証明書ピン留め) を使用する専用デスクトップアプリ等で SSL Decryption をバイパスした場合、これらの CASB ポリシーは適用できません。
* **Tenant Control 対応ベンダーの範囲**: Tenant Control は標準ヘッダー制御をサポートする特定ベンダー（Microsoft 365, Google Workspace, Slack, Box 等）に限定されます。独自のカスタムプロトコルを使用する SaaS には適用できません。
* **Out-of-band API CASB の同期タイムラグ**: Cloudlock 等の API 連携型 CASB は、SaaS ベンダーの API リクエスト制限 (Rate Limit) や Webhook 通知の遅延により、ファイルアップロードから検知・自動処置まで数秒〜数分のタイムラグが発生する場合があります。

---

## 🔄 他技術との関連

* **Secure Web Gateway (SWG)**: Inline CASB ポリシーおよび Tenant Control は SWG の HTTP/HTTPS プロキシ エンジン上で動作します。
* **DLP (Data Loss Prevention)**: SWG Inline DLP および Out-of-band API DLP と連携し、ファイルコンテンツ内の重要データをインスペクションします。
* **Remote Browser Isolation (RBI)**: 未承認またはリスクの高い Shadow IT アプリへのアクセス時、完全にブロックする代わりに RBI を起動してセキュアに閲覧させる構成が可能です。
* **Cisco ISE (Identity Services Engine)**: ISE の Identity / SGT 情報を Umbrella に同期し、SGT ごとに異なる Tenant Control や App Control ポリシーを適用します。

---

## 🧩 比較表

| 項目 | Inline CASB (SWG 経由) | Out-of-Band API CASB (Cloudlock / API) |
| --- | --- | --- |
| **監視ポイント** | ネットワークを通過するリアルタイムの HTTP/HTTPS トラフィック。 | SaaS クラウドストレージ/アプリ内に保存されたデータ・設定。 |
| **制御タイミング** | リアルタイム（インライン遮断・ヘッダー挿入・リダイレクト）。 | ニアイヤルタイム〜定期スキャン（API 経由の処置・アクセス権変更）。 |
| **主な機能** | Upload/Download Block, Tenant Control, Shadow IT Block. | パブリック共有ファイルの自動隔離, OAuth アプリ権限取り消し, DLP Scan. |
| **前提要件** | SWG プロキシ経由の通信、SSL Decryption、端末 CA 証明書。 | SaaS 管理者権限による OAuth 2.0 API 連携登録。 |
| **オフネットワーク対応** | SWG Agent (AnyConnect/Umbrella Module) または IPsec が必要。 | 端末の接続場所を問わず、クラウド上で常時監視可能。 |

---

## 💡 ベストプラクティス

1. **段階的な Shadow IT 導入アプローチ**: 導入初期は App Discovery で全アプリを Audit (可視化) モードで監視し、社内で使用されているアプリを把握した上で、High Risk アプリから順次 Unapproved フラグを設定してブロックポリシーを適用します。
2. **Tenant Control 構成時のバイパス設計**: 企業用アカウントのログインに必要な SAML IdP (Okta, Azure AD, Ping) 通信が SWG や Tenant Control の干渉で破損しないよう、IdP ドメインを正しくバイパス/許可リストに登録します。
3. **明確なエンドユーザー向けブロックページの表示**: CASB ポリシーでファイルアップロードや個人アカウント利用をブロックした際、理由と代替手段（例: 「業務用 Box を使用してください」）を明記したカスタム Block Page を表示させる設定にします。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: SWG Selective SSL Decryption & CASB Base Policy

#### 問題
社内ネットワーク端末からの HTTP/HTTPS 通信に対し Umbrella SWG を適用し、金融カテゴリ以外のすべてのトラフィックに対して SSL Decryption を有効化した上で、CASB ベースポリシーを構築しなさい。

#### 要件
* Web Policy `Corp_SWG_Policy` を作成すること。
* `Finance` カテゴリ通信のみ SSL Decryption から除外 (Bypass) すること。
* それ以外のすべての Web 通信で SSL Decryption を有効化し、Umbrella Root CA で再署名すること。

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Policies > Policy Components > Bypass Lists > Add List`:
   * List Name: `Finance_Bypass_List`
   * Category: `Finance and Industry` を追加して保存。
2. `Policies > Management > Web Policies > Add Rule`:
   * Rule Name: `Corp_SWG_Policy`
   * Identity: `All Networks / Active Directory Users`
   * HTTPS Inspection: `Enabled`
   * HTTPS Inspection Options: `Bypass HTTPS Inspection for destinations in Finance_Bypass_List` にチェック。
3. Policy を保存して有効化。

#### 検証方法
1. クライアント PC から `https://drive.google.com` へアクセスし、証明書の発行元が `Cisco Umbrella Root CA` であることを確認。
2. `https://www.chase.com` (金融) へアクセスし、証明書の発行元が実際の金融機関 CA のままである（復号バイパスされている）ことを確認。

---

### サンプル 2: Cloud App Control - Block File Upload for Unapproved Cloud Storage

#### 問題
従業員が許可されていない個人用クラウドストレージ (Dropbox, Box, OneDrive) へファイルをアップロードすることを禁止し、閲覧およびダウンロードのみを許可する Application Control ポリシーを設定しなさい。

#### 要件
* Application Control Policy `Block_Cloud_Upload` を作成すること。
* 対象アプリ: `Dropbox`, `Box`, `OneDrive`.
* アクション: `Upload: Block`, `Download: Allow`.

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Policies > Policy Components > Application Control Settings > Add Policy`:
   * Policy Name: `Block_Cloud_Upload`
   * Select Applications: `Dropbox`, `Box`, `OneDrive` を検索して選択。
   * Controls 設定:
     * `Upload`: `Block`
     * `Download`: `Allow`
     * `Sharing`: `Block`
   * `Save` をクリック。
2. `Policies > Management > Web Policies` を開き、対象ルールに `Block_Cloud_Upload` ポリシーを紐付け。

#### 検証方法
1. クライアント PC から `Dropbox` (`https://www.dropbox.com`) へログインし、既存ファイルのダウンロードが成功することを確認。
2. 新規ファイルをドラッグ＆ドロップ（アップロード試行）し、通信が遮断され「Upload Blocked by Policy」画面が表示されることを確認。
3. Umbrella Console `Reporting > Activity Search` にて、該当の POST リクエストが `Blocked (Application Control)` としてログ記録されていることを検証。

---

### サンプル 3: Tenant Control - Restrict Microsoft 365 Access to Corporate Tenant Only

#### 問題
社内端末から Microsoft 365 サービス（Outlook Web, OneDrive, Teams 等）へのアクセスを、自社の公式企業テナント `corp-example.onmicrosoft.com` のみに制限し、個人の Outlook アカウントや他社テナントへのログインを遮断しなさい。

#### 要件
* Tenant Control Setting `M365_Corporate_Only` を作成すること。
* 許可するテナント: `corp-example.onmicrosoft.com`, Directory ID: `11111111-2222-3333-4444-555555555555`.
* Web Policy ルールに適用すること。

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Policies > Policy Components > Tenant Control > Add Setting`:
   * Setting Name: `M365_Corporate_Only`
   * Vendor: `Microsoft 365`
   * Allowed Tenants: `corp-example.onmicrosoft.com`, `corp-example.com`
   * Directory ID: `11111111-2222-3333-4444-555555555555`
   * `Save` をクリック。
2. `Policies > Management > Web Policies`:
   * 対象ルールの `Tenant Control` セクションで `M365_Corporate_Only` を有効化して保存。

#### 検証方法
1. ブラウザより `https://login.microsoftonline.com` へアクセスし、社内用アカウント (`user@corp-example.com`) でログオンが成功することを確認。
2. 個人用アカウントまたは他社テナントアカウントでログオンを試行。
3. 制限エラーメッセージが表示され、ログオンが拒否されることを確認。
4. ブラウザ F12 開発者ツールでリクエストヘッダーに `Restrict-Access-To-Tenants: corp-example.onmicrosoft.com` が注入されていることを確認。

---

### サンプル 4: Tenant Control - Restrict Google Workspace Access to Corporate Domain Only

#### 問題
Google Workspace サービス (Gmail, Google Drive, Google Docs 等) へのアクセスを、自社ドメイン `example.com` の企業アカウントのみに制限し、個人の `@Gmail.com` アカウントでのログインを遮断しなさい。

#### 要件
* Tenant Control Setting `Google_Corporate_Only` を作成すること。
* 許可する Google ドメイン: `example.com`.

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Policies > Policy Components > Tenant Control > Add Setting`:
   * Setting Name: `Google_Corporate_Only`
   * Vendor: `Google Workspace`
   * Allowed Domains: `example.com`
   * `Save` をクリック。
2. `Policies > Management > Web Policies`:
   * 対象ルールの `Tenant Control` セクションで `Google_Corporate_Only` を適用。

#### 検証方法
1. クライアント PC から `https://mail.google.com` へアクセスし、社内ドメインアカウント (`employee@example.com`) でログイン成功を確認。
2. 個人アカウント (`personal@Gmail.com`) への切り替えを試行。
3. アクセス拒否画面が表示され遮断されることを確認。
4. F12 Developer Tools にて HTTP リクエストヘッダーに `X-Goog-Allowed-Domains: example.com` が挿入されていることを確認。

---

### サンプル 5: App Discovery & Risk Rating Based Blocking (High-Risk Shadow IT App Block)

#### 問題
Umbrella App Discovery を用いてネットワーク内のクラウドアプリ利用状況を可視化し、リスクスコアが低く危険な「未承認アプリ (Unapproved Shadow IT Applications)」を動的に自動ブロックしなさい。

#### 要件
* App Discovery ダッシュボードでリスク評定を実施すること。
* アプリ `WeTransfer` および `MegaUpload` に `Unapproved` フラグを設定すること。
* DNS / SWG ポリシーで `Unapproved Applications` カテゴリを Block に設定すること。

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Reporting > App Discovery > Apps`:
   * アプリ一覧より `WeTransfer` を選択し `Set State > Unapproved` を選択。
   * 同様に `MegaUpload` にも `Unapproved` を設定。
2. `Policies > Management > DNS Policies` (または Web Policies):
   * 対象ポリシーを開き `Application Settings` セクションへ移動。
   * `Block Unapproved Apps` を有効化して保存。

#### 検証方法
1. クライアント PC から `https://www.wetransfer.com` へアクセス。
2. Umbrella によって通信が自動遮断され、Block Page が表示されることを確認。
3. `Reporting > Activity Search` にて `Application: WeTransfer`, `Action: Blocked` ログを確認。

---

### サンプル 6: Out-of-Band API CASB - Cloudlock OAuth App Remediation Policy

#### 問題
Cisco Cloudlock (Out-of-band API CASB) を用いて Google Workspace 内でユーザーが個別に許可したサードパーティ製 OAuth アプリ (Connected Apps) を監視し、要求スコープが過剰な高リスクアプリを自動的にアクセス取り消し (Revoke) しなさい。

#### 要件
* Cloudlock に Google Workspace API 連携を登録すること。
* Connected Apps Policy `Block_High_Risk_OAuth_Apps` を作成すること。
* リスク評定 `High Risk` かつ Full Drive Access を要求する OAuth アプリが検出された場合、自動的に `Revoke Access` アクションを実行すること。

#### 設定例 (Cloudlock Console GUI 設定手順)

1. `Platforms > Google Workspace`: API 連携状態が `Connected` であることを確認。
2. `Policies > Create Policy > Connected Apps Policy`:
   * Policy Name: `Block_High_Risk_OAuth_Apps`
   * Criteria: `Risk Rating = High` AND `Requested Scope contains drive.readonly OR drive.file OR drive`
   * Action: `Revoke App Access` & `Send Email Notification to User`
3. ポリシーを有効化 (`Enable Policy`)。

#### 検証方法
1. テスト用ユーザーアカウントでサードパーティ製アプリに Google アカウント権限（Full Drive Access）を付与。
2. 数分以内に Cloudlock API が違反を検知し、ユーザーのアカウント管理画面から該当アプリのアクセス許可が自動削除されることを確認。
3. Cloudlock インシデントログ (`Incidents`) に `Action Taken: Revoked` が記録されていることを確認。

---

### サンプル 7: Out-of-Band API CASB - DLP Rule for Sensitive File Exposure in Google Drive

#### 問題
Google Drive 内に保存されているドキュメントをリアルタイムスキャンし、機密データが含まれているファイルが「Public (誰でも知っているリンクでアクセス可能)」に設定された場合、自動的に共有設定を「Private (所有者のみ)」に変更し、セキュリティ管理者に通知しなさい。

#### 要件
* Cloudlock DLP Policy `Detect_Public_Sensitive_GoogleDrive` を作成すること。
* 露出条件: `Sharing State = Public on the Web` または `Public with Link`.
* 自動処置: `Unshare (Revoke External/Public Sharing)` および管理者通知。

#### 設定例 (Cloudlock Console GUI 設定手順)

1. `Policies > Create Policy > Data Loss Prevention Policy`:
   * Policy Name: `Detect_Public_Sensitive_GoogleDrive`
   * Asset Type: `Google Drive`
   * Exposure Criteria: `Public` OR `Public with Link`
   * Action:
     * `Automated Remediation`: `Remove Public/External Link`
     * `Notification`: `Email Security Admin`
2. Policy を保存し有効化。

#### 検証方法
1. Google Drive 内にテスト用ファイルを作成し、共有設定を「リンクを知っている全員」へ変更。
2. スキャン実行後、Cloudlock により共有設定が自動的に解除され、アクセス権が「非公開」に戻ることを確認。
3. 管理者メールボックスに「DLP Incident Alert: Exposure Remediation Executed」が届くことを検証。

---

### サンプル 8: Inline CASB & AnyConnect SWG Module Integration

#### 問題
リモートワーク環境の AnyConnect クライアント端末に対し、AnyConnect Umbrella SWG モジュール (Web Security Client) をデプロイし、オフネットワーク環境においても Umbrella SWG 経由で CASB および Tenant Control ポリシーを強制しなさい。

#### 要件
* AnyConnect SWG プロファイル (`OrgInfo.json`) を端末へ配置すること。
* 端末が社外にある場合でも、Web トラフィックを Umbrella SWG へトンネリングさせること。

#### 設定例 (AnyConnect & CLI / Profile 設定手順)

1. Umbrella Console より `OrgInfo.json` をダウンロード。
2. ASA / FTD または GPO 経由でクライアント端末の指定パスへ配置。
3. AnyConnect Client 上で Umbrella Module が `Enabled / Protected` であることを確認。

```bash
! --- ASA 側 AnyConnect WebAuth/SWG モジュール配信設定 ---
anyconnect-custom-data UmbrellaOrgInfo OrgInfo.json

group-policy Corp_VPN_Policy attributes
 webvpn
  anyconnect-modules value umbrella
```

#### 検証方法
1. クライアント PC をモバイル環境（社外ネットワーク）に接続。
2. AnyConnect UI にて Umbrella モジュールが「Protected」になっていることを確認。
3. 社外から個人用ストレージへのアップロードを試行し、社内と同様に Umbrella SWG CASB ポリシーによりアップロードが遮断されることを確認。

---

### サンプル 9: Hybrid CASB - ASA/FTD Log Upload for Offline App Discovery

#### 問題
Umbrella SWG を直接通過しないオンプレミス ASA / FTD 防火壁の Syslog / NetFlow データを Umbrella Cloud へ自動転送し、App Discovery によるシャドー IT 解析を有効化しなさい。

#### 要件
* ASA / FTD の Syslog サーバーとして Umbrella Log Unloader (`192.168.10.50`) を指定すること。
* 定期的にログが Umbrella アカウントへ同期され、App Discovery にデータが反映されること。

#### 設定例 (ASA CLI コンフィグ手順)

```bash
! --- ASA CLI Syslog 転送設定 ---

! 1. Umbrella Log Unloader サーバーの指定
logging host inside 192.168.10.50

! 2. 関連する Web 接続ログ (TCP 80/443) の有効化
logging list UMBRELLA_LOGS level informational class http
logging list UMBRELLA_LOGS level informational class flow
logging filter build syslog UMBRELLA_LOGS
logging enable
```

#### 検証方法
1. ASA 経由で社内端末から様々な Web サイトへアクセス。
2. Umbrella Log Unloader サービスにてログ変換・アップロードが正常終了していることを確認。
3. 24 時間以内に Umbrella Console `Reporting > App Discovery` にてオンプレミス経由のトラフィックデータが視覚化されることを確認。

---

### サンプル 10: Umbrella CASB & Cisco ISE SGT Dynamic Policy Enforcement

#### 問題
Cisco ISE の SGT (Security Group Tag) 情報を Cisco Umbrella SWG へ連携し、`SGT 10: Executives` に所属するユーザーにはクラウドストレージへのファイルアップロードを許可し、`SGT 20: Contractors` に所属するユーザーにはクラウドストレージへのアップロードを全面禁止する動的 CASB ポリシーを構成しなさい。

#### 要件
* Umbrella と ISE pxGrid 連携が確立されていること。
* Web Policy Rule 1: `SGT 10 (Executives)` -> Application Control Policy: `Allow_All_Upload`.
* Web Policy Rule 2: `SGT 20 (Contractors)` -> Application Control Policy: `Block_Cloud_Upload`.

#### 設定例 (Umbrella Console GUI 設定手順)

1. `Integrations > Identity Providers > Cisco ISE`: pxGrid 接続ステータスが `Active` であることを確認。
2. `Policies > Management > Web Policies > Add Rule`:
   * Rule 1 Name: `Exec_CASB_Rule`
     * Identity: `SGT: Executives (10)`
     * Application Control: `Allow_All_Upload`
   * Rule 2 Name: `Contractor_CASB_Rule`
     * Identity: `SGT: Contractors (20)`
     * Application Control: `Block_Cloud_Upload` (Dropbox/Box/OneDrive Upload Block)
3. ルールの優先順位を `Exec_CASB_Rule` > `Contractor_CASB_Rule` に設定して保存。

#### 検証方法
1. `SGT 10` が付与された役員 PC から Box へファイルアップロードを実行し、正常にアップロードが完了することを確認。
2. `SGT 20` が付与された請負業者 PC から Box へファイルアップロードを実行し、Umbrella SWG により遮断されることを確認。
3. `Activity Search` ログにて、SGT タグ情報と一致するルールが正しくヒットしていることを検証。


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を想定した実践問題と解答解説です。

### 問題 1 (コンフィグ読解・トラブルシューティング)
ある企業で Cisco Umbrella Tenant Control を導入し、`Microsoft 365` 向けに自社テナント `corp.onmicrosoft.com` のみを許可する設定を行った。しかし、ユーザーがブラウザで `https://portal.office.com` にアクセスすると、テナント制限ヘッダーが挿入されず、個人用アカウントでログインできてしまう。
Web Policy の設定を確認したところ、以下の項目が有効になっていた。

* Web Policy Action: Allow
* Tenant Control: `M365_Corp_Only` (Configured correctly)
* HTTPS Inspection: Disabled

このトラブルの原因と正しい対処方法を答えなさい。

#### 解答・解説
* **原因**: Tenant Control 機能は、SWG が HTTP リクエストヘッダーに `Restrict-Access-To-Tenants` などのカスタムヘッダーを動的に挿入することで動作します。HTTPS 通信においてヘッダーの読取および改変を行うには、SWG による **HTTPS Inspection (SSL Decryption)** が必須です。本環境では HTTPS Inspection が無効化されていたため、Encrypted トラフィック内の HTTP ヘッダーを操作できず、Tenant Control が動作していませんでした。
* **対処方法**: 対象の Web Policy ルールにおいて `HTTPS Inspection` を有効化 (Enabled) に変更します。また、クライアント端末に Umbrella Root CA 証明書が正しくインストールされていることを確認します。


---

### 問題 2 (Design・実装要件)
設計要件として、社内ユーザーが Google ドメインのサービスを利用する際、企業用ドメイン `@company.com` のアカウントのみログインを許可し、個人用 `@Gmail.com` アカウントの利用を禁止したい。また、通信はすべて Umbrella SWG 経由でプロキシされている。
Umbrella コンソールで構成すべき Tenant Control 設定の正確なベンダ選択とアトリビュート設定内容を説明しなさい。

#### 解答・解説
* **設定手順**:
  1. Umbrella Console の `Policies > Policy Components > Tenant Control` にて新規設定を作成。
  2. Vendor として **Google Workspace** を選択。
  3. `Allowed Domains` フィールドに自社の許可ドメイン名 `company.com` を入力して保存。
  4. 該当する `Web Policy` ルールの Tenant Control セクションにこの設定を適用。
* **動作メカニズム**: この構成により、Umbrella SWG は Google サービス宛ての HTTP リクエストに `X-Goog-Allowed-Domains: company.com` ヘッダーを自動挿入し、Google サーバー側で対象ドメイン以外のアカウントログインを自動拒否させます。

---

### 問題 3 (トラブルシューティング・証明書)
Umbrella CASB の Application Control (Upload Block) ポリシーを適用するため、SWG で HTTPS Inspection を有効化した。直後から社内の全 Windows 端末において、Google や Box などの HTTPS サイトへアクセスした際にブラウザで「TLS 証明書エラー (NET::ERR_CERT_AUTHORITY_INVALID)」が発生し、通信が遮断される障害が発生した。
この障害の原因と、ラボ試験で迅速に修正するための具体的な手順を答えなさい。

#### 解答・解説
* **原因**: SWG で HTTPS Inspection を有効にすると、SWG は中間プロキシとして宛先サーバーの TLS 証明書を遮断し、自身の Umbrella Root CA 証明書で動的再署名した証明書をクライアントへ提示します。クライアント端末の OS / ブラウザの「信頼された根元認証機関 (Trusted Root Certification Authorities)」ストアに Umbrella Root CA 証明書が登録されていないため、証明書検証エラーが発生していました。
* **対処手順**:
  1. Umbrella Console の `Policies > Management > Web Policies > Root Certificate` より `UmbrellaRootCA.cer` ファイルをダウンロード。
  2. Active Directory GPO を使用して全ドメイン参加 PC へ配布、または検証用 PC の Windows 証明書マネージャー (`certmgr.msc`) を開き、「信頼された根元認証機関」へインポート。
  3. ブラウザを再起動し、エラーなしで HTTPS サイトが表示され復号が行われることを確認。


---

### 問題 4 (アーキテクチャ・比較)
Inline CASB (SWG 経由) と Out-of-Band API CASB (Cloudlock 経由) のアーキテクチャ上の違いについて、①制御のリアルタイム性、②監視可能なデータ範囲、③ネットワーク接続要件の 3 つの観点から比較説明しなさい。

#### 解答・解説
1. **制御のリアルタイム性**:
   * **Inline CASB**: トラフィックがプロキシを通過する瞬間にインラインで検査・制御するため、ファイルアップロードや特定ボタンのクリックを **リアルタイム（即座）に遮断** 可能。
   * **Out-of-Band API CASB**: SaaS クラウド側の API / Webhook や定期スキャンを介して動作するため、ファイル保存や共有設定変更の検出・処置までに **数秒〜数分のタイムラグ** が生じる。
2. **監視可能なデータ範囲**:
   * **Inline CASB**: ネットワークを通過中のアクティブな通信トラフィックのみが対象。過去にアップロードされクラウド内に既に存在する静止データ (Data at Rest) は監視不可。
   * **Out-of-Band API CASB**: 過去に作成・保存されたファイル、ユーザーの権限設定、パブリック共有設定、およびサードパーティ製 OAuth アプリ (Connected Apps) を含め、クラウドストレージ全体を常時監視可能。
3. **ネットワーク接続要件**:
   * **Inline CASB**: 端末の通信が SWG プロキシ (IPsec/PAC/Agent) を通過している必要がある。
   * **Out-of-Band API CASB**: 端末のネットワーク接続状態やロケーションに依存せず、クラウド間で直接 API 連携するため常時監視が可能。

---

### 問題 5 (実装・トラブルシューティング)
クラウドストレージ Box において、全ユーザーのファイルダウンロードは許可しつつ、情報漏洩を防ぐためにファイルのアップロード機能のみをインラインでブロックしたい。
Umbrella Console でこれを実現するためのポリシー種別と具体的な構成手順を説明しなさい。

#### 解答・解説
* **ポリシー種別**: **Application Control Policy (Inline CASB)**
* **構成手順**:
  1. `Policies > Policy Components > Application Control Settings` へ移動し `Add Policy` を選択。
  2. 対象アプリケーションとして `Box` を検索・追加。
  3. アクション設定にて `Upload` を `Block` に変更し、`Download` および `View` を `Allow` に保持して保存。
  4. `Policies > Management > Web Policies` を開き、該当ユーザーを対象とする Web Policy ルールの `Application Control` セクションに作成したポリシーを紐付け。
  5. 対象ルールで `HTTPS Inspection` が有効であることを確認してポリシーを保存・適用。


---

## 🔗 参考リソース

Cisco 公式の Umbrella CASB、App Discovery、および Tenant Control に関するドキュメント一覧です。

* [Cisco Umbrella User Guide - Manage Application Control](https://docs.umbrella.com/umbrella-userguide/docs/manage-application-control)
* [Cisco Umbrella User Guide - Control Access to Cloud Applications (Tenant Control)](https://docs.umbrella.com/umbrella-userguide/docs/control-access-to-cloud-applications)
* [Cisco Umbrella User Guide - App Discovery Overview](https://docs.umbrella.com/umbrella-userguide/docs/app-discovery-overview)
* [Cisco Live BRKSEC-2042 - Advanced Cloud Access Security Broker (CASB) with Cisco Umbrella](https://www.ciscolive.com/global/on-demand-library.html)
* [Cisco Design Guide - Secure Access Service Edge (SASE) Deployment Guide with Cisco Umbrella](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/saas-umbrella-deployment-guide.html)

---

## 📝 補足（Notes）

### CASB ポリシー設計チェックリスト
* [ ] SWG HTTPS Inspection (SSL Decryption) が有効になっているか？
* [ ] Umbrella Root CA 証明書が全クライアント端末の信頼ストアに配布されているか？
* [ ] Microsoft 365 / Google Workspace の Tenant Control ヘッダー構文およびドメイン名/ID に誤りはないか？
* [ ] App Discovery で高リスク (Risk Score 1〜4) の Shadow IT アプリが抽出されているか？
* [ ] Out-of-band API 連携 (Cloudlock) の OAuth 管理者権限が正常に認証されているか？
