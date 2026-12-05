---
layout: default
title: 5.4.e-DLP
nav_order: 5
parent: 5.4-Cloud-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.4.e DLP policies in Cisco Umbrella

Cisco Umbrella における Data Loss Prevention (DLP; 情報漏洩防止) ポリシーは、Web トラフィックやクラウドサービス (SaaS) を経由した機密情報・個人情報・知的財産・各種コンプライアンス対象データ (PCI-DSS, GDPR, PII 等) の不正な漏洩をリアルタイムおよび API 経由で検知・遮断するための高度なクラウドセキュリティ制御機能です。

---

## 📘 概要

Cisco Umbrella DLP は、インラインで Web 通信を透過検査する **Real-time Inline DLP** と、SaaS ストレージやコラボレーション ツール内のデータを API 経由で非同期監視する **Out-of-band API DLP (Cloudlock 統合 / Umbrella Data Protection)** の 2 つのアプローチを統合したアーキテクチャを提供します。

### 機能概要

* **Real-time Inline DLP (SWG 統合型)**: Secure Web Gateway (SWG) を通過する HTTP/HTTPS トラフィック (Web アップロード、SaaS ファイル転送、フォーム送信) をリアルタイムでディープ パケット インスペクション (DPI) およびファイル解凍・解析し、機密データの漏洩を即座にブロックします。
* **Out-of-band API DLP (Cloudlock / API 型)**: Google Drive、Microsoft OneDrive、SharePoint、Box、Salesforce、Slack などのクラウドストレージ内に静止・共有されているデータを API で走査し、不適切なパブリック共有や外部共有リンクを自動検知して共有権限の修正や自動隔離 (Quarantine) を行います。
* **Data Identifiers (データ識別子)**: クレジットカード番号 (CCN)、社会保障番号 (SSN)、マイナンバー、医療情報 (HIPAA PII)、ソースコード、各種暗号化キーなどを識別する標準組込 Data Identifiers を多数実装しています。
* **Custom Identifiers & RegEx (カスタム識別子)**: 正規表現 (RegEx) やキーワード リストを用いて、企業独自のプロジェクト コード、機密マーク (Confidential 等)、社内規定フォーマットを任意に定義可能です。
* **Exact Data Match (EDM)**: データベース (顧客名簿、従業員リスト等) のハッシュ化インデックスを作成し、正確なデータフィールドの組み合わせによる誤検知の少ない厳格な漏洩検知を実現します。
* **Optical Character Recognition (OCR)**: スキャンされた PDF、画像ファイル (PNG, JPEG, TIFF) 内のテキストを解析し、画像化された機密文書の漏洩を防ぎます。

### 利用目的

1. **機密情報漏洩の防止**: クラウド ストレージや Web 掲示板、個人用 Gmail / Outlook への社内データアップロードを遮断します。
2. **コンプライアンス準拠**: PCI-DSS、GDPR、HIPAA、マイナンバー法などの各種規制に基づき、個人識別情報 (PII) や財務情報の外部流出を継続的に監視・記録します。
3. **シャドー IT / クラウド誤共有の無効化**: 認可・未認可 SaaS アプリケーションにおける危険なパブリック共有リンクや権限誤設定を自動検知して是正します。

### どのような場面で利用するか

* **ハイブリッドワークにおける出先・リモートワーカーのデータ保護**: AnyConnect SWG Agent や IPsec SIG トンネルを経由して直接インターネットへ通信する端末からの機密ファイルアップロードを制御する場合。
* **クラウド ストレージ共有設定の自動監査**: Microsoft OneDrive や Google Drive に保存された社内文書が誤って「リンクを知っている全員」に公開されていないかをバックグラウンドで監視・修復する場合。
* **画像化された機密文書の漏洩防止**: 契約書や設計図のスクリーンショット・スキャン画像が Web ブラウザ経由で外部ストレージへアップロードされるのを OCR で検知・遮断する場合。

---

## 🔑 要点

Cisco Umbrella DLP の主要な特徴と設計上の重要項目を以下の表にまとめます。

| 項目 | 内容 |
| --- | --- |
| **特徴** | Real-time Inline DLP (SWG) と Out-of-band API DLP (Cloudlock) のハイブリッド構成。HTTPS 復号との連携による透過的ディープインスペクション。 |
| **用途** | Web アップロード遮断、SaaS 外部共有修正、PII/PCI-DSS/知財漏洩防止、OCR 画像解析、EDM データベース照合。 |
| **メリット** | エージェントレス (API) とインライン (SWG) を組み合わせた包括的データ保護。クラウド単一コンソールでの一元管理。 |
| **デメリット** | Real-time Inline DLP には SSL/TLS Decryption (HTTPS 復号) の有効化が必須。非 HTTP/HTTPS トラフィックには直ちに適用不可。 |
| **対応プロトコル/形式** | HTTP/HTTPS (POST/PUT/Upload), 300 種類以上のファイル形式 (Office, PDF, Archive, Images), RegEx, EDM |
| **制限事項** | 大容量ファイル (例: SWG インライン検査上限サイズ超え) のバイパス設定、暗号化パスワード保護アーカイブの解凍不可。 |
| **設計上の注意点** | HTTPS Decryption Bypass リストに金融・医療サイトが含まれる場合の例外設計、誤検知 (False Positive) 回避のための Threshold (閾値) 調整。 |

---

## 🏗 動作原理

Cisco Umbrella DLP は、インライン検査と Out-of-band API 監視の 2 つのエンジンで通信およびストレージ データを監視します。

```text
+-----------------------------------------------------------------------------------------------------------------------+
|                                           Real-time Inline DLP (SWG Mode)                                             |
+-----------------------------------------------------------------------------------------------------------------------+
 Endpoint               Network / SIG Tunnel             Umbrella SWG (Inline DLP)             Cloud App / Internet
   |                             |                                  |                                       |
   | --- 1. HTTP/HTTPS POST ---> |                                  |                                       |
   |     (Upload Secret.docx)    | --- 2. Forward via IPsec/SWG ---> |                                       |
   |                             |                                  | --- 3. SSL/TLS Decryption ----------->|
   |                             |                                  | --- 4. File Unpack & DPI ------------>|
   |                             |                                  | --- 5. Data Identifier Match -------->|
   |                             |                                  |     (Matched: Credit Card Number)     |
   |                             |                                  | --- 6. Block Action Triggered ------->|
   |<============================|==================================|=== 7. Return 403 Block Page ========= |
   |                             |                                  |                                       |

+-----------------------------------------------------------------------------------------------------------------------+
|                                           Out-of-band API DLP (Cloudlock Mode)                                        |
+-----------------------------------------------------------------------------------------------------------------------+
 User                    Cloud App (Google Drive/OneDrive)           Umbrella Data Protection / Cloudlock API
   |                                     |                                              |
   | --- 1. Create Public Share Link --> |                                              |
   |     (Secret_Doc.pdf)                | --- 2. Webhook Event / API Notification ---->|
   |                                     |                                              | --- 3. Scan Document Content
   |                                     |                                              | --- 4. Evaluate DLP Rules
   |                                     |                                              |     (Matched: PII / RegEx)
   |                                     |<--- 5. API Call: Revoke Public Share --------|
   |                                     |<--- 6. API Call: Quarantine / Move File -----|
   |<--- 7. Email Notification to User --|                                              |
```

### 1. Real-time Inline DLP (SWG) 検査パイプライン

1. **トラフィックの転送**: エンドポイントからの Web トラフィックが AnyConnect SWG Roaming Client または IPsec SIG トンネル経由で Umbrella SWG に到着します。
2. **SSL/TLS 復号**: HTTPS トラフィックの場合、Umbrella Root CA を使用してトラフィックを暗号解除 (HTTPS Inspection) し、プレーンテキストの HTTP パケットおよびペイロードを取り出します。
3. **ファイル抽出とアーカイブ解凍**: リクエスト パリロードからファイルを抽出し、ZIP や RAR などの圧縮形式を多重解凍 (Decompression) します。
4. **Data Identifier / RegEx / EDM 照合**: 抽出されたテキストおよび OCR 解析テキストに対し、設定された DLP ルールの識別子 (クレジットカード、マイナンバー、RegEx パターン、EDM ハッシュ) を照合します。
5. **アクション発動**: 識別子の出現頻度 (Count/Threshold) が条件を満たした場合、リクエストをブロック (403 Block Page 返却) または監査ログ記録 (Log Only) を実施します。

### 2. Out-of-band API DLP (Cloudlock) 処理パイプライン

1. **イベント検知**: ユーザーが Google Drive や Microsoft 365 上でファイルを共有したり更新したりすると、クラウド アプリの Webhook または 定期 API ポーリングにより Umbrella/Cloudlock が検知します。
2. **コンテンツ評価**: Cloudlock エンジンが対象ファイルのテキストおよび権限属性を解析します。
3. **修復アクション (Remediation)**: 違反が確認された場合、管理者の介在なしに API リクエストを送信して共有アクセス権限を取り消し (Revoke Share)、ファイルを隔離フォルダへ移動 (Quarantine) し、ユーザーおよび管理者にアラート通知を送信します。

---

## ⚙ 動作シーケンス

パケットおよびデータ処理の詳細な時系列フローを順を追って説明します。

1. **トラフィック受信と識別**: エンドポイントから送信された HTTP POST/PUT リクエスト、または WebAuth ファイルアップロード通信が Umbrella SWG へ到達します。
2. **ポリシー評価順序の決定**: Umbrella は、送信元 Identity (IP, User, Group, SGT, Site) を特定し、合致する Web Policy / DLP Policy を検索します。
3. **SSL/TLS Decryption 処理**: テキストおよびバイナリ解析を行うため、Umbrella 中継プロキシが証明書を再署名して SSL セッションを端末 - プロキシ間、プロキシ - 宛先サーバー間で確立します。
4. **ファイル タイプ識別とテキスト抽出**: パケット ヘッダーの MIME タイプに依存せず、マジック バイト (Magic Bytes) によりファイル形式を正確に特定します。Office 文書、PDF、テキスト、アーカイブからプレーンテキストを抽出します。画像ファイルの場合は OCR エンジンへ送られます。
5. **データパターン評価 (Matching Engine)**:
   * **Built-in Data Identifiers**: ルーンアルゴリズムによるクレジットカード番号チェックや、ISO 国別マイナンバー/SSN フォーマットチェック。
   * **Custom RegEx**: 定義された正規表現パターンとのマッチング。
   * **EDM (Exact Data Match)**: データベースのハッシュテーブルと文字列ハッシュの完全一致検索。
6. **判定とアクション適用**:
   * マッチ数が指定された Threshold (例: 1 回以上、または 5 回以上) に達した場合、**Block** アクションを実行し、クライアントに Umbrella カスタム ブロック ページを返却します。
   * 条件を満たさない場合は、通常の Web Policy 評価へパスし、目的の 宛先サーバーへパケットを転送します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Cisco Umbrella DLP の実装およびトラブルシューティングで重要となるポイントを以下にまとめます。

### Blueprint で重要なポイント

* **HTTPS Inspection (SSL Decryption) の必須性**: インライン DLP は平文データしか検査できないため、HTTPS トラフィックに対する SSL 復号ポリシーが正しく設定されていない場合、DLP ポリシーは機能しません。
* **Data Identifiers の選択と Threshold (閾値) の調整**: 単なる 1 回のマッチで遮断するか、複数回の出現 (例: 5 個以上の CCN) で遮断するかという要件を満たす設定。
* **Custom RegEx / Dictionary の作成**: 試験で提示される特定キーワード (例: `CONFIDENTIAL-INTERNAL`, `PROJECT-ALPHA-\d{4}`) に対する正確な RegEx 構文の適用。
* **Out-of-band API DLP (Cloudlock) の認証とスコープ**: OAuth 2.0 / API 連携におけるトークン権限と共有違反の自動修復 (Quarantine / Revoke Sharing) の構成。
* **EDM (Exact Data Match) 構成**: 送信元データベースの CSV インデックス化とハッシュ作成の手順理解。

### ラボ試験で設定させられそうな内容

1. **Umbrella Dashboard における Real-time Inline DLP ルールの追加**: 特定の Identity (グループ/SGT) に対して、金融情報 (PCI-DSS) の Web アップロードをブロックするポリシーの構成。
2. **Custom Data Identifier (RegEx) の定義とポリシー適用**: 正規表現を用いた機密コード検出ルールの作成。
3. **SSL Decryption Bypass と DLP の関係整理**: 医療・金融関係のバイパスサイトと、DLP 検査対象サイトの明確な分け方。
4. **Cloudlock / Out-of-band API による Google Drive / OneDrive 外部共有自動取り消し**: 外部ドメインへ共有されたファイルのアクセス権自動削除と管理通知。

### よくある設定ミス

* **SSL Decryption の未有効化**: SWG 側で HTTPS 復号をオンにし忘れたため、すべての HTTPS アップロードが DLP 検査を素通りしてしまう。
* **Umbrella Root CA の端末未配布**: HTTPS 復号を有効にした結果、端末側で SSL/TLS 証明書エラー (UNTYPED CA / MITM Warning) が発生し通信が遮断される。
* **RegEx 構文のエラー**: 正規表現のエスケープ処理ミスや大文字・小文字の不一致により、意図した機密文字がマッチしない。
* **バイパス リストへの広範な登録**: 例外サイト設定で広範なドメインをバイパスさせたため、DLP の抜け道になってしまう。

### コンフィグ / GUI 画面の読み取り問題

* Umbrella Dashboard の `Policies > Management > Data Loss Prevention Policy` 画面にて、Rule Priority (優先度) の上下関係を読み取り、どのルールが適用されるかを判定する問題。
* `Reporting > Core Reports > Activity Search` のログから、どの Data Identifier (例: Credit Card, Custom RegEx) にヒットして Block されたかを特定する問題。


---

## 🛠 設定方法

Cisco Umbrella Dashboard における Real-time Inline DLP ポリシーおよび Custom Identifier の標準的な設定手順を解説します。

### 1. SSL/TLS Decryption の有効化 (事前要件)

1. Umbrella Dashboard にログインし、`Policies > Policy Components > Root Certificate` へ移動。
2. `Umbrella Root CA` 証明書をダウンロードし、Active Directory GPO 等を用いてクライアント端末の「信頼されたルート証明機関」ストアへ配布。
3. `Policies > Management > Web Policy` を開き、対象ルールで `HTTPS Inspection` を `Enable` に設定。

### 2. Custom Data Identifier (RegEx) の定義

1. `Policies > Policy Components > Data Identifiers` を選択。
2. `Add Identifier` をクリックし、`Custom Identifier` を選択。
3. 以下の項目を設定:
   * **Name**: `Confidential_Project_Code`
   * **Description**: `Detects internal project codes`
   * **Pattern Type**: `Regular Expression (RegEx)`
   * **RegEx Pattern**: `(?i)PROJECT-(ALPHA|BETA|OMEGA)-\d{4}`
   * **Validation / Match Threshold**: `High Confidence`
4. `Save` をクリック。

### 3. Real-time Inline DLP ポリシーの構築

1. `Policies > Management > Data Loss Prevention Policy` を選択。
2. `Add Rule` をクリック。
3. **Step 1: Rule Details**:
   * **Rule Name**: `Block_PCI_and_Confidential_Uploads`
   * **Status**: `Enabled`
4. **Step 2: Identities**:
   * 適用対象の Identity (例: `AD Users`, `Network Devices`, `SGT: Contractors`) を選択。
5. **Step 3: Data Identifiers & Destinations**:
   * **Data Identifiers**: 組込 `Credit Card Numbers (CCN)` および作成した Custom `Confidential_Project_Code` を選択。
   * **Severity / Match Count**: `Count >= 1`
   * **Destinations**: `All Web Destinations` または `Cloud Storage Services`
6. **Step 4: Action & Notification**:
   * **Action**: `Block`
   * **User Notification**: `Display Custom Block Page` (例: "機密情報のアップロードがセキュリティ規定によりブロックされました")
7. `Save` をクリックしてルールを適用。


---

## 🔍 検証コマンド

Umbrella DLP の動作確認・ステータス検証、およびログ検索に使用する確認手段を以下の表にまとめます。

| 目的 | コマンド / 確認画面 | 確認ポイント / 期待される出力 |
| --- | --- | --- |
| **SWG 接続確認** | <code>curl -Iv https://swg.umbrella.com</code> | SSL 証明書が Umbrella Root CA によって再署名されているか確認。 |
| **DLP 動作ログ** | `Umbrella > Reporting > Core Reports > Activity Search` | Filter: `Event Type: Real-time DLP`, Action: `Blocked` にてヒットログを確認。 |
| **DLP 発動確認** | `Reporting > Threat Intelligence > DLP Diagnostics` | マッチした Data Identifier 名やファイル名を確認。 |
| **API DLP 状態** | `Umbrella Data Protection > Audit > External Shares` | 外部共有が検出・自動取り消しされたイベント ログの確認。 |


---

## 🚨 トラブルシュート

Umbrella DLP 運用時に発生しやすいトラブル、原因、確認コマンド、および対処方法を以下の表に整理します。

| 症状 | 原因 | 確認コマンド / 画面 | 対処方法 |
| --- | --- | --- | --- |
| **ファイルがアップロードされるが DLP が反応しない** | HTTPS 復号が有効化されていない、または対象サイトが Decryption Bypass リストに含まれている。 | `Policies > Web Policy > Selective Decryption` 画面 | 対象カテゴリ/ドメインの HTTPS Inspection を有効化し、Bypass リストから除外する。 |
| **ユーザーに証明書警告が表示される** | Umbrella Root CA 証明書がクライアント端末に配布されていない。 | ブラウザの証明書エラー詳細 (`NET::ERR_CERT_AUTHORITY_INVALID`) | Active Directory GPO または MDM を使用して Umbrella Root CA を全端末に適用。 |
| **正規のファイルが誤ってブロックされる (False Positive)** | RegEx の条件が緩すぎる、または Data Identifier の Match Count 閾値が低い。 | `Reporting > Activity Search > DLP Events` | RegEx に単語境界ルールを追加するか、Match Count 閾値を 1 から 5 等へ引き上げる。 |
| **アーカイブ内の機密ファイルが検出されない** | アーカイブがパスワード保護されている、または解凍階層制限を超えている。 | `Reporting > Core Reports > Activity Search` (Log: Uninspectable) | パスワード保護アーカイブのアップロード自体をブロックするポリシーを別途構成する。 |
| **API DLP で共有権限が解除されない** | Cloudlock / Umbrella API と SaaS 側の OAuth2.0 トークンが失効している。 | `Umbrella Data Protection > Settings > Cloud Accounts` | クラウド アプリ側の管理者アカウントで OAuth アプリ認証を再実施 (Re-authenticate)。 |


---

## ⚠ 制限事項

* **HTTPS Decryption 依存**: Real-time Inline DLP は暗号化された HTTP/HTTPS トラフィックを検査するため、SWG による SSL 復号機能が不可欠です。非復号対象 (Bypass) トラフィック内のデータは検査できません。
* **暗号化・パスワード保護ファイルの限界**: 暗号化された ZIP、7z、Protected PDF 内のテキストは解凍・解読できないため、内容検査は不可能です (Uninspectable としてバイパスまたは全体ブロックの選択が必要)。
* **ファイルサイズ制限**: インライン DLP エンジンが解凍・テキスト抽出できるファイルサイズにはシステム上限 (例: 100 MB) が存在します。上限を超える大容量ファイルは処理できません。
* **API 遅延 (Out-of-band DLP)**: Out-of-band API DLP (Cloudlock) は、SaaS アプリの API 通知やポーリングに依存するため、ファイル作成・共有から判定・共有解除まで数秒〜数分程度のタイムラグが発生します。

---

## 🔄 他技術との関連

* **Secure Web Gateway (SWG)**: Real-time Inline DLP の基盤として動作し、トラフィックの中継、SSL 復号、ファイル抽出を提供します。
* **Remote Browser Isolation (RBI)**: RBI 経由でアクセスされる Web セッションにおけるテキストのコピー＆ペースト、印刷、ローカルダウンロードの防止と相互補完の関係にあります。
* **CASB (Cloud Access Security Broker)**: App Discovery や Tenant Control と連携し、未許可 SaaS (Shadow IT) への通信を制御しつつ、許可された SaaS への DLP 検査を適用します。
* **AnyConnect / Cisco Secure Client**: Roaming Module を介して端末の Web トラフィックを Umbrella SWG へ透過的に転送し、オフネットワーク環境でも DLP を維持します。
* **Identity Management (ISE / AD / SAML)**: ユーザー・グループ・SGT (Security Group Tag) 情報を Umbrella に提供し、役職や権限に応じた差別化 DLP ポリシーを定義可能にします。

---

## 🧩 比較表

### Real-time Inline DLP vs Out-of-band API DLP (Cloudlock)

| 比較項目 | Real-time Inline DLP (SWG) | Out-of-band API DLP (Cloudlock) |
| --- | --- | --- |
| **制御タイミング** | 通信発生時の即時制御 (Pre-transmission Block) | データ保管・共有後の事後制御 (Post-storage Remediation) |
| **トラフィック要件** | SWG / IPsec / AnyConnect 経由の インライン接続 | 通信経路不問 (SaaS API 経由の直接接続) |
| **対象チャネル** | 全 Web サイト、SaaS への Web アップロード | 契約済み認可 SaaS (OneDrive, Google Drive, Box 等) |
| **SSL 復号の必要性** | 必要 (HTTPS Inspection 必須) | 不要 (API 経由で直接テキスト・ファイルを評価) |
| **修復アクション** | 通信遮断 (403 Block)、アップロードの拒否 | 共有権限の解除、ファイル隔離 (Quarantine)、共有変更 |

---

## 💡 ベストプラクティス

1. **段階的導入 (Audit Mode からの開始)**: 初期運用ではアクションを `Block` ではなく `Log Only` (Audit Mode) に設定し、False Positive (誤検知) の発生状況やトラフィックの傾向を分析した上で強固なブロックに移行します。
2. **証明書配布の徹底**: SWG HTTPS Inspection 用の Umbrella Root CA 証明書を Active Directory GPO や Intune / MDM を通じて全端末に確実に事前配布し、ユーザーのブラウザ エラーを回避します。
3. **高精度識別子 (EDM / RegEx 境界) の活用**: 番号識別には、Checksum (ルーンアルゴリズム等) や単語境界 (`\\b`) を含む定義を使用して誤検出を低減させます。
4. **暗号化ファイルの取扱ルールの明確化**: 検査不能なパスワード保護アーカイブに対しては、「暗号化ファイルのアップロードを拒否する」ルールを併用してバックドア漏洩を遮断します。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・詳細な設定例・検証方法を記載しています。

---
### サンプル 1: PCI-DSS 準拠：クレジットカード番号 (CCN) のリアルタイム Web アップロード遮断

#### 問題
全社的な PCI-DSS コンプライアンス強化のため、社内ユーザーおよびリモート ユーザーが Web 掲示板や外部ストレージ、SNS へクレジットカード番号 (CCN) をアップロードする行為をインラインで即座に遮断する Umbrella DLP ポリシーを構成しなさい。

#### 要件
* クレジットカード番号 (16桁番号およびルーンアルゴリズム検証) の出現回数が 1 回以上の場合に即座にブロックすること。
* ブロック時にはユーザーにカスタムメッセージを表示すること。
* 対象は全 Web 宛先 (`All Web Destinations`) とすること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Policy Components > Root Certificate`:
   * Umbrella Root CA 証明書を全端末の信頼されたルート証明機関ストアへ配布済みであることを確認。
2. `Policies > Management > Web Policy`:
   * 全ユーザー対象のルールにて `HTTPS Inspection` を `Enable` に設定。
3. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Credit_Card_Uploads`
   * Status: `Enabled`
   * Identities: `All Identities` (または `All Users`)
   * Data Identifiers: `Credit Card Numbers (CCN)` (Built-in Identifier)
   * Severity / Match Count: `Count >= 1`
   * Destinations: `All Web Destinations`
   * Action: `Block`
   * Custom Block Page Message: `PCI-DSS 規定に基づき、クレジットカード番号を含むデータの Web アップロードは遮断されました。`
4. `Save` をクリックして適用。

#### 検証方法
1. クライアント端末のブラウザより、テスト用 Web アップロード フォーム (例: `https://httpbin.org/post`) へ移動。
2. テスト用 Valid クレジットカード番号を入力したテキストファイルを生成し、Web フォーム経由でアップロード試行。
3. Umbrella カスタム ブロック ページが表示され、アップロードが拒否されることを確認。
4. Umbrella Dashboard `Reporting > Core Reports > Activity Search` にて `Event Type: Real-time DLP`, Action: `Blocked`, Data Identifier: `Credit Card Numbers` のログが生成されることを確認。

---

### サンプル 2: 日本マイナンバー / PII データのインライン検出と警告通知

#### 問題
人事部門および総務部門を除く一般ユーザーに対し、マイナンバー (個人番号) または個人識別情報 (PII) が含まれるファイルの外部 Web サービスへのアップロードを遮断し、管理者へログ記録しなさい。

#### 要件
* マイナンバー識別子 (`Japan My Number`) のマッチ回数が 1 回以上で遮断すること。
* 人事グループ (`AD-Group-HR`) および総務グループ (`AD-Group-GA`) は例外として適用除外 (Exclusion) とすること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_MyNumber_Leakage_General_Users`
   * Identities: `All Users`
   * Exempt Identities (例外): `AD-Group-HR`, `AD-Group-GA`
   * Data Identifiers: `Japan My Number` (Built-in PII Identifier)
   * Match Count: `Count >= 1`
   * Destinations: `All Web Destinations`
   * Action: `Block`
   * Notification: `Default Block Page`
2. 保存してルール優先度を既存の汎用ルールより上位に配置。

#### 検証方法
1. 一般ユーザー端末 (`User-Sales01`) にて 12 桁のマイナンバーフォーマットを含むファイルを外部アップロードサイトへ転送試行し、ブロックされることを確認。
2. 人事ユーザー端末 (`User-HR01`) にて同ファイルをアップロード試行し、正常に転送が完了することを確認。

---

### サンプル 3: カスタム RegEx による社内極秘コード (PROJECT-ALPHA) 漏洩防止

#### 問題
開発中の新製品コードネーム `PROJECT-ALPHA-xxxx` (xxxxは4桁の数字) が含まれるソースコードやテキスト文書の外部 Web アップロードを防止する Custom Data Identifier を作成し、DLP ルールに適用しなさい。

#### 要件
* 正規表現 `PROJECT-ALPHA-\d{4}` (大文字小文字を区別しない) にマッチすること。
* マッチ回数が 1 回以上で即座に遮断すること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Policy Components > Data Identifiers > Add Identifier > Custom Identifier`:
   * Name: `Custom_Project_Alpha_ID`
   * Description: `Detects secret project alpha code`
   * Pattern Type: `Regular Expression (RegEx)`
   * Pattern: `(?i)PROJECT-ALPHA-\d{4}`
   * Match Threshold: `High Confidence`
   * Save をクリック。
2. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Project_Alpha_Code`
   * Identities: `Engineering-Group`
   * Data Identifiers: `Custom_Project_Alpha_ID`
   * Match Count: `Count >= 1`
   * Destinations: `All Web Destinations`
   * Action: `Block`
3. 保存して適用。

#### 検証方法
1. テストファイル `test_code.py` 内に `# Note: PROJECT-ALPHA-2026 build settings` と記述。
2. 同ファイルを GitHub や Pastebin 等へアップロード試行。
3. Umbrella SWG により 403 ブロックされることを確認。

---

### サンプル 4: Exact Data Match (EDM) を用いた顧客名簿 CSV の漏洩阻止

#### 問題
社内の重要顧客データベースから出力された CSV データ (顧客 ID, 氏名, 電話番号, メールアドレス) の外部流出を防ぐため、Exact Data Match (EDM) スキーマを登録し、DLP ポリシーを構成しなさい。

#### 要件
* 顧客名簿データベースのフィールド構造に完全一致するハッシュ付きインデックスを作成・登録すること。
* 2 フィールド以上 (例: 氏名 + 電話番号) の組み合わせが一致した場合にブロックすること。

#### 設定例 (Umbrella Dashboard & EDM Indexer 手順)
1. 社内サーバーにて Umbrella EDM Indexer ツールを実行し、顧客名簿 CSV (`customers.csv`) からハッシュ定義ファイル (`customers.edm`) を生成。
2. Umbrella Dashboard `Policies > Policy Components > Exact Data Match`:
   * `Upload EDM Schema` を選択し、`customers.edm` をアップロード。
   * Schema Name: `Customer_Database_Schema`
3. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Customer_DB_Leakage`
   * Identities: `All Identities`
   * Data Identifiers: `Customer_Database_Schema` (Match Multi-field: `Name + Phone` or `Name + Email`)
   * Action: `Block`
4. 保存して適用。

#### 検証方法
1. 実際の顧客データの一部をコピーしたテキストファイルを作成。
2. 同ファイルを Web ブラウザ経由で外部メールに添付試行。
3. 単なる個別の電話番号ではなく、顧客名とセットで一致した際に正確にブロックされることを確認。

---

### サンプル 5: Optical Character Recognition (OCR) による機密文書スキャン画像検出

#### 問題
機密マーク (CONFIDENTIAL 印影) が押印された契約書のスキャン画像 (PNG/PDF) やスクリーンショットが Web サービスへアップロードされるのを防ぐため、OCR 機能を有効化した DLP ルールを構築しなさい。

#### 要件
* 画像ファイル (PNG, JPEG, TIFF) および画像埋め込み PDF に対して OCR スキャンを実行すること。
* テキスト解析により `CONFIDENTIAL` または `社外秘` の文字が抽出された場合にブロックすること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Policy Components > Data Identifiers > Add Identifier > Custom Identifier`:
   * Name: `Confidential_Mark_ID`
   * RegEx Pattern: `(?i)(CONFIDENTIAL|社外秘)`
   * Save をクリック。
2. `Policies > Management > Data Loss Prevention Policy > Settings`:
   * `Optical Character Recognition (OCR)` スイッチを `Enabled` に設定。
3. `Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Confidential_Image_Uploads`
   * Data Identifiers: `Confidential_Mark_ID`
   * Inspection Settings: `Enable OCR for Images & PDFs` にチェック。
   * Action: `Block`
4. 保存して適用。

#### 検証方法
1. 「CONFIDENTIAL 社外秘」と大きく記載された契約書画像を準備 (`confidential_spec.png`)。
2. 画像ファイルを Web ストレージ (例: Dropbox, Google Drive) へアップロード。
3. Umbrella DLP が OCR 処理を実行し、テキスト抽出・一致判定によりブロックすることを確認。


### サンプル 6: Microsoft 365 外部共有ファイルに対する Out-of-band API DLP 権限削除 (Quarantine)

#### 問題
Microsoft OneDrive および SharePoint 上に保存されている社内ファイルに対し、ユーザーが誤って「全ユーザー (Public / Anyone with the link)」へ共有権限を設定した場合、API 経由で即座にその共有リンクを削除する Out-of-band DLP ポリシーを構築しなさい。

#### 要件
* 対象クラウド アプリ: `Microsoft 365 (OneDrive / SharePoint)`
* 検出条件: `Public Sharing` または `External Domain Sharing`
* 対象データ: `PCI-DSS` または `PII` を含むファイル
* アクション: `Revoke External Sharing` (外部共有の即時解除) および `Quarantine File` (隔離フォルダ移動)

#### 設定例 (Umbrella Data Protection / Cloudlock GUI 手順)
1. `Umbrella Data Protection > Settings > Cloud Accounts`:
   * `Microsoft 365` アカウントを OAuth2.0 管理者権限で連携済みであることを確認。
2. `Umbrella Data Protection > Policies > Create Policy`:
   * Policy Name: `Revoke_M365_Public_Shares_PII`
   * Policy Type: `Data Exposure Policy`
   * Application: `OneDrive for Business`, `SharePoint Online`
   * Exposure Level: `Public (Anyone)`, `External`
   * Criteria / Data Identifiers: `PII (SSN, Passport, National ID)`
   * Actions:
     * `Revoke Public/External Link` にチェック。
     * `Move File to Admin Quarantine Folder` にチェック。
     * `Send Email Notification to User and Admin` にチェック。
3. ポリシーを有効化して保存。

#### 検証方法
1. ユーザーが OneDrive 上でマイナンバー情報を含むファイル `employees_pii.xlsx` の共有リンクを生成し、外部アドレスへ送信。
2. 数分以内に Umbrella Data Protection API がイベントを検知。
3. 外部共有リンクが自動削除され、ファイルが隔離フォルダへ移動し、ユーザーに警告メールが届くことを確認。

---

### サンプル 7: AnyConnect SWG Module 経由でのリモートワーカー Web アップロード DLP 制御

#### 問題
社外で作業するリモート ユーザーが VPN 未接続時であっても、AnyConnect SWG Roaming Client を介して透過的に DLP ポリシーを適用し、未認可 Web サイトへの機密データ転送を遮断しなさい。

#### 要件
* AnyConnect Roaming Security (SWG) モジュールを端末に導入すること。
* オフネットワーク環境でも SWG プロキシ経由で DLP 検査を行うこと。

#### 設定例 (Umbrella Dashboard & AnyConnect 設定)
1. `Deployments > Core Components > AnyConnect Roaming Security`:
   * Profile `OrgInfo.json` をダウンロードし、AnyConnect SWG モジュールに配置。
2. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Remote_Worker_Data_Leakage`
   * Identities: `Roaming Computers` (オフネットワーク端末)
   * Data Identifiers: `All Sensitive Identifiers`
   * Destinations: `Unapproved Cloud Services`
   * Action: `Block`
3. 保存して適用。

#### 検証方法
1. AnyConnect VPN を切断した状態で、カフェ等の外部 Wi-Fi に接続。
2. ブラウザで未認可ストレージへ社内機密文書をアップロード試行。
3. AnyConnect SWG モジュールにより通信が Umbrella SWG へ転送され、DLP ルールにヒットしてブロックされることを確認。

---

### サンプル 8: SGT (Security Group Tag 15: Contractors) 用の厳格な全ファイル送信禁止ポリシー

#### 問題
Cisco ISE から SXP / pxGrid 経由で同期された Security Group Tag (`SGT 15: Contractors`) が付与されている契約社員端末に対し、あらゆる外部 Web サイトへのファイル アップロード行為を一律禁止する DLP ルールを構成しなさい。

#### 要件
* 送信元 Identity として `SGT 15 (Contractors)` を使用すること。
* データ識別子の種類に関わらず、全てのファイル アップロード (Any File Upload) をブロックすること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Policy Components > Identities > Security Group Tags`:
   * Cisco ISE から SGT `15: Contractors` が正常に同期されていることを確認。
2. `Policies > Management > Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Strict_Block_All_Uploads_Contractors`
   * Identities: `SGT: Contractors (Tag 15)`
   * Data Identifiers: `Any Data / All File Types`
   * Destinations: `All Web Destinations`
   * Action: `Block`
   * Notification Message: `契約社員アカウントからのファイル アップロードは一律禁止されています。`
3. 保存して最優先ルールとして配置。

#### 検証方法
1. ISE で `SGT 15` が割り当てられた契約社員 PC より、任意のテキストファイルや画像を Web フォームへアップロード試行。
2. ファイルの内容に関わらず即座に 403 ブロックされることを確認。

---

### サンプル 9: 大容量圧縮アーカイブ (.zip/.tar.gz) のインライン多重解凍検査ルール

#### 問題
パスワード未設定の多重圧縮アーカイブ (.zip 内の .tar.gz) 内に隠された機密ファイルを検知し、漏洩を阻止する DLP ポリシーを構成しなさい。

#### 要件
* 3 階層までのネストされたアーカイブの解凍検査を有効化すること。
* アーカイブ内部のファイルが `Credit Card Numbers` にマッチした場合にブロックすること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. `Policies > Management > Data Loss Prevention Policy > Settings`:
   * `Archive File Inspection`: `Enabled`
   * `Decompression Depth Limit`: `3 Levels`
2. `Data Loss Prevention Policy > Add Rule`:
   * Rule Name: `Block_Nested_Archive_CCN`
   * Data Identifiers: `Credit Card Numbers (CCN)`
   * Destinations: `All Web Destinations`
   * Action: `Block`
3. 保存して適用。

#### 検証方法
1. クレジットカード番号を記載した `ccn.txt` を作成し、`level1.zip` に圧縮後、さらに `level2.zip` に重層圧縮。
2. `level2.zip` を Web サイトへアップロード試行。
3. Umbrella インライン DLP が多重解凍を実施し、内部の `ccn.txt` に含まれる CCN を検知してブロックすることを確認。

---

### サンプル 10: Umbrella SWG と Cloudlock のハイブリッド DLP 構成による多層防御

#### 問題
企業所有の認可 SaaS (Google Drive) と、個人用 Web サービスの両方からの情報漏洩を防ぐため、インライン DLP と Out-of-band API DLP を組み合わせた多層防御アーキテクチャを導入しなさい。

#### 要件
* 未許可 Web サイトへのデータ送信は SWG Inline DLP で事前遮断すること。
* 認可 Google Drive 上の不適切な外部共有は Cloudlock Out-of-band API で事後修復すること。

#### 設定例 (統合構成手順)
1. **Inline DLP (SWG)**:
   * 未許可 Web ストレージ (Dropbox, Mega 等) へのアップロードに対し、`Real-time Inline DLP Rule` で `Block` を適用。
2. **Tenant Control**:
   * `Policies > Policy Components > Tenant Control` にて Google Workspace の企業ドメイン (`company.com`) のみを許可し、個人 Gmail へのログインを制限。
3. **Out-of-band API DLP (Cloudlock)**:
   * 企業 Google Drive 内のパブリック共有リンクおよび外部共有ファイルを定期監視し、`Revoke External Sharing` アクションを無効化。

#### 検証方法
1. 個人用 Web ストレージへのファイル転送が SWG インライン DLP で即座にブロックされることを確認。
2. 許可された社内 Google Drive 上で外部共有を試みた場合、リアルタイム通信は許可されるが、数分以内に API によって共有権限が解除される多層防御動作を検証。


## ❓ 想定試験問題

CCIE Security ラボ試験および筆記試験を意識した実践的な想定問題と詳細な解説です。

---
### 質問 1 (コンフィグ/仕様理解)

Cisco Umbrella Real-time Inline DLP ポリシーを有効化し、クレジットカード番号のアップロードをブロックするルールを構成した。しかし、ユーザーが HTTPS Web サイト (`https://upload.example.com`) へファイルをアップロードした際、DLP ポリシーが発動せずファイルが送信されてしまった。原因として最も可能性が高いものを 1 つ選びなさい。

A. Umbrella SWG で SSL/TLS Decryption (HTTPS Inspection) が有効化されていない。  
B. Data Identifier の Match Count 閾値が 0 に設定されている。  
C. AnyConnect Roaming Client の DNS バイパス機能が誤って有効化されている。  
D. Umbrella Virtual Appliance (VA) が EDNS0 タグを削除したため。  

**正解**: A

**解説**:  
Real-time Inline DLP は、Web トラフィックのペイロード (ファイルデータ) を解凍・テキスト解析することで機密情報を検出します。HTTPS 通信は暗号化されているため、SWG 上で SSL/TLS Decryption (HTTPS Inspection) が有効化されていない場合、Umbrella は暗号化されたバイナリデータしか参照できず、DLP 検査を行うことができません。したがって正解は A です。

---

### 質問 2 (トラブルシューティング)

Umbrella DLP ポリシーで RegEx パターン `(?i)CONFIDENTIAL` を用いた Custom Data Identifier を設定した。しかし、テキストファイル内に `CONFIDENTIAL` の文字が含まれているにもかかわらず、ブロッキングが行われない。トラブルシューティングとして確認すべき項目として不適切なものを 1 つ選びなさい。

A. 対象 Web サイトが SSL Decryption Bypass リストに含まれていないか確認する。  
B. クライアント端末に Umbrella Root CA 証明書が正しくインストールされているか確認する。  
C. DNS ポリシーで該当ドメインの IP アドレスがブロックされているか確認する。  
D. DLP ルールの適用対象 (Identities) に該当ユーザーまたは端末が含まれているか確認する。  

**正解**: C

**解説**:  
DLP ポリシーは SWG (HTTP/HTTPS プロキシ) レベルで評価されます。DNS ポリシーでドメインの IP アドレスをブロックすると通信自体が破棄され SWG への HTTP リクエストが発生しなくなりますが、これは DLP 検査が行われない理由のトラブルシューティングとしては不適切です (DLP 自体の動作確認ではありません)。A, B, D はすべてインライン DLP が正しくパケットを復号・識別・評価するために必要な検証項目です。

---

### 質問 3 (デザイン・アーキテクチャ)

認可されたクラウドストレージ (Google Drive / OneDrive) 内の既存ファイルに対する「外部ドメインへの共有設定」をバックグラウンドで監視し、不適切な共有権限を自動的に取り消したい。最も適した Umbrella / Cloud Security アーキテクチャを選びなさい。

A. AnyConnect SWG Module による Real-time Inline DLP  
B. Umbrella Virtual Appliance (VA) による DNS 制御  
C. Out-of-band API DLP (Umbrella Data Protection / Cloudlock)  
D. Cisco Umbrella Remote Browser Isolation (RBI)  

**正解**: C

**解説**:  
すでにクラウドストレージ上に存在するファイルの共有権限変更や静止データの走査・自動修復 (Quarantine / Revoke Share) は、インライン通信の制御ではなく API を経由した Out-of-band 処理が必要です。Cisco Umbrella Data Protection (Cloudlock API 統合) がこの要件に合致するため、正解は C です。

---

### 質問 4 (実装・制限事項)

Umbrella Real-time Inline DLP において、暗号化パスワードで保護された ZIP アーカイブファイルがアップロードされた場合の動作として正しい説明を選びなさい。

A. Umbrella SWG がパスワードを自動解読して内部のテキストを評価する。  
B. 暗号化アーカイブは内容のテキスト抽出が不可能なため (Uninspectable)、設定された例外ポリシー (Bypass または Block) に従って処理される。  
C. 暗号化アーカイブは自動的に解凍されず、常に無条件で許可される。  
D. API 経由で暗号化キーをクライアント端末から取得して解凍する。  

**正解**: B

**解説**:  
パスワード保護された ZIP や encrypted PDF は、平文テキストを抽出できないためインライン DLP エンジンでは「Uninspectable (検査不可)」として扱われます。Umbrella では検査不可ファイルに対するグローバル設定またはポリシー設定にて、これをブロックするか通過させるかを管理者が指定します。したがって正解は B です。

---

### 質問 5 (技術比較)

Real-time Inline DLP と Out-of-band API DLP の違いについて、正しい記述を 1 つ選びなさい。

A. Real-time Inline DLP はデータ送信前に即時ブロックできるが、SSL 復号が必要である。  
B. Out-of-band API DLP はトラフィックをインラインで遅延させるため、Web ブラウジングの速度が低下する。  
C. Real-time Inline DLP は未契約のサードパーティ SaaS ストレージ内の共有設定を変更できる。  
D. Out-of-band API DLP は AnyConnect SWG モジュールの導入が必須である。  

**正解**: A

**解説**:  
Real-time Inline DLP (SWG) は、Web 通信の発生と同時にパケットをインライン検査し、送信を即時ブロック (Pre-transmission Block) できますが、HTTPS トラフィックの復号が必要です。Out-of-band API DLP は API 経由で非同期にストレージを監視するためインラインの通信遅延は発生せず、AnyConnect も不要です。したがって正解は A です。


## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の参照リンク集です。

* [Cisco Umbrella Data Loss Prevention (DLP) User Guide](https://docs.umbrella.com)
* [Cisco Umbrella Secure Web Gateway (SWG) Datasheet](https://www.cisco.com)
* [Cisco Cloudlock / Umbrella Data Protection Overview](https://www.cisco.com)
* [Cisco Live Technical Sessions](https://www.ciscolive.com)
* [Cisco Umbrella Exact Data Match (EDM) Configuration Guide](https://docs.umbrella.com)
* [Cisco Secure Client Integration Guide](https://www.cisco.com)

---

## 📝 補足（Notes）

### 1. DLP 導入における設計チェックリスト
* **Root CA 証明書の集中配布完了確認**: GPO / MDM で全クライアント端末に配布されているか。
* **Selective Decryption Policy の設計**: 決済・医療サイト等、復号禁止カテゴリを Decryption Bypass リストに定義しつつ、一般的なストレージや SNS は復号対象にする。
* **RegEx 誤検知 (False Positive) の防止**: 単純な数字パターンだけではなく、検証アルゴリズムや前後キーワードとの併用条件を定義する。

### 2. インライン DLP と API DLP の組み合わせ要約

* **ゲートウェイ保護 (Inline DLP)**: Umbrella SWG + Inline DLP により、未認可/認可 Web へのファイル送信をリアルタイム遮断。
* **クラウド保護 (Out-of-band API DLP)**: Umbrella Data Protection (Cloudlock API) により、認可 SaaS 内のファイル外部共有取り消し・隔離。


