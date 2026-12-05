---
layout: default
title: 5.4.c-RBI
nav_order: 3
parent: 5.4-Cloud-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.4.c RBI policies in Cisco Umbrella

Cisco Umbrella における **Remote Browser Isolation (RBI: リモート ブラウザ 隔離)** 機能は、未分類（Uncategorized）Web サイト、高リスク（Risky）Web サイト、または未知の Web コンテンツをクライアント ブラウザから物理的に隔離されたクラウド上のコンテナ内でレンダリングし、エンドポイントへのセキュリティ脅威やデータ漏洩を完全に防ぐ最先端の Web セキュリティ技術です。

---

## 📘 概要

Remote Browser Isolation (RBI) は、ゼロトラスト Web アクセス制御の重要コンポーネントであり、エンドポイント端末でアクティブ スクリプト（JavaScript、ActiveX 等）を直接実行させず、クラウド上のアイソレーション コンテナ（Isolation Container）内で実行・表示処理を行います。

### 機能概要

* **クラウド隔離レンダリング (Isolated Cloud Rendering)**: リモート コンテナで全 Web コンテンツを実行し、エンドポイント ブラウザへは安全な画面ストリーム（Pixel Streaming または安全に無害化された DOM Vector Graphics）のみを転送します。
* **分離レベル (Isolation Levels)**:
  * **Isolate All (フル隔離)**: ポリシー対象のすべての Web トラフィックを無条件に RBI クラウドへ誘導します。
  * **Isolate Risky (選択的/リスク隔離)**: Umbrella 脅威インテリジェンス（Talos/WBRS）により「Risky (リスクあり)」と評価された Web サイトや、未分類 URL、新規取得ドメイン（Newly Seen Domains）のみを動的に隔離します。
* **データ保護コントロール (Data Protection Controls)**: 隔離セッション内での「ファイルのダウンロード/アップロード制御」、「クリップボードのコピー＆ペースト制限」、「印刷 (Printing) 制限」、および「読み取り専用 (Read-Only) モード（フォームへのクレデンシャル入力防止）」を強制します。

### 利用目的

1. **未知の脆弱性および Drive-by Download の遮断**: ゼロデイ脆弱性を突く悪意のある JavaScript や自動ダウンロード実行コードがエンドポイント端末のブラウザ上で動作するのを原理的に阻止します。
2. **フィッシング・クレデンシャル搾取の防止**: 未知の危険な Web サイトを Read-Only モードで隔離表示し、ユーザーがパスワードや機密情報を入力できないよう制限します。
3. **安全な Web アプリケーション閲覧の実現**: 業務上アクセスが必要な未分類サイトや高リスク Web サイトに対し、アクセスの完全ブロックではなく安全な閲覧許可（RBI 経由）を提供し、生産性とセキュリティを両立させます。

### どのような場面で利用するか

* **未分類 URL / 新規取得ドメインへのアクセス保護**: セキュリティ チームがカテゴリ評価を完了していない Web サイトへのアクセスを、安全に隔離して許可する場合。
* **高リスク カテゴリ（ファイル共有、未評価 SNS、個人 Web メール）の制限**: 悪意のあるファイルやスクリプトが混入しやすい Web サイトへの閲覧を RBI 経由に強制する場合。
* **未管理端末 (BYOD) やサードパーティ ベンダーのアクセス保護**: 社内 Web リソースやクラウド アプリへのアクセス時、端末側からの悪意あるデータ読み込みや漏洩を完全に遮断する場合。

---

## 🔑 要点

Cisco Umbrella RBI ポリシーの主要な機能、対応構成、制限事項、設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | クラウド上の一次元隔離コンテナ内で Web ページを実行し、エンドポイントへ安全な画面ストリームのみを配信。 |
| **用途** | 未分類・高リスク URL への安全アクセス、Web 経由の脅威防止、クレデンシャル盗難防止、データ保護 (DLP)。 |
| **メリット** | エンドポイントへのエージェント追加インストール不要。ブラウザ脆弱性攻撃や不正ダウンロードを 100% 遮断。 |
| **デメリット** | リモート コンテナ経由による若干のレイテンシ増加。一部の高度なインタラクティブ Web アプリ（WebRTC 等）の動作制限。 |
| **制御対象** | HTTP/HTTPS トラフィック（Umbrella Secure Web Gateway (SWG) または Intelligent Proxy 経由）。 |
| **制限事項** | SSL Decryption (SSL 復号) が前提条件。非 Web プロトコル (FTP、SSH) や非ブラウザ アプリの直接通信には適用不可。 |
| **設計上の注意点** | SWG Web Policy との評価順序。クリップボード制御やファイル転送制限のセキュリティ ポリシー設計と例外設定。 |

---


## 🏗 動作原理

Cisco Umbrella RBI は、ユーザーの Web トラフィックが Secure Web Gateway (SWG) または Intelligent Proxy を通過する際、Web Policy ルールにヒットすることで発動します。

```text
+-------------------+             +-----------------------+             +-----------------------+             +-----------------------+
|  User Endpoint    |             | Cisco Umbrella SWG    |             |  Umbrella RBI Cloud   |             |  Destination Web      |
|  (Browser)        |             | (Web Policy Engine)   |             | (Isolated Container)  |             |  Server (Risky Site)  |
+---------+---------+             +-----------+-----------+             +-----------+-----------+             +-----------+-----------+
          |                                   |                                     |                                     |
          | --- 1. HTTP/HTTPS Request ------->|                                     |                                     |
          |    (e.g., https://example-site)   | --- 2. Evaluate Web Policy -------->|                                     |
          |                                   |    (Matches RBI Action)             |                                     |
          |                                   | --- 3. Forward to Isolation -------->|                                     |
          |                                   |                                     | --- 4. Fetch & Render Web Page ---->|
          |                                   |                                     |<--- 5. Return Raw HTML/JS/CSS ------|
          |                                   |                                     |                                     |
          |                                   |                                     | === 6. Execute Scripts in Container ==|
          |                                   |                                     |     (Sanitize / Render DOM)         |
          |<=== 7. Pixel Stream / DOM Stream =|=====================================|                                     |
          |     (Safe Encrypted Channel)      |                                     |                                     |
          |                                   |                                     |                                     |
```

### 1. トラフィックのハンドオフと識別
* **SWG インターセプト**: ユーザーからの Web 通信（80/443）は、PAC ファイル、IPsec トンネル、または AnyConnect/Secure Client SWG モジュール経由で Umbrella SWG に到達します。
* **SAML 認証**: 必要に応じてユーザーのアイデンティティ（AD ユーザー/グループ）を SAML SSO で識別します。

### 2. ポリシー評価と RBI へのリダイレクト
* **Web Policy Match**: Web Policy のルール順序（Top-Down）に従って評価され、アクションが `Isolate` に設定されたルールにマッチした場合、トラフィックは Umbrella RBI エンジンへ引き渡されます。
* **コンテナ生成**: RBI クラウド内でユーザー専用の孤立したブラウザ セッション（Ephemeral Container）が即座に起動します。

### 3. リモート レンダリングとインタラクション制御
* **孤立レンダリング**: 宛先 Web サーバーとの実際の通信（TCP/TLS 手順、アクティブコンテンツの実行、Cookie 処理）はすべて RBI コンテナ側で完了します。
* **ストリーミング転送**: エンドポイント ブラウザへは、描画結果（Pixel Stream または安全なベクトル データ）のみが暗号化通信経由で送信されます。
* **データ制限の適用**: ポリシー設定に基づき、コンテナ側でファイル ダウンロードのブロッキング、テキストのコピー＆ペースト遮断、フォーム入力不可（Read-Only）処理を適用します。

---

## ⚙ 動作シーケンス

Cisco Umbrella RBI におけるパケットおよびセッション処理の詳細な時系列シーケンスを記述します。

1. **Web リクエストの開始**: クライアントがブラウザから対象 URL へアクセスを試みます。
2. **Umbrella SWG による SSL 復号**: SWG は中間証明書を使用して TLS トンネルを復号し、詳細な HTTP リクエストヘッダー（URL、User-Agent、Cookie）を検査します。
3. **Web Policy の照合**:
   * SWG ポリシー エンジンは Identity、Destination List、Category、Security Risk を評価します。
   * ルール条件「Category = Uncategorized」かつ「Action = Isolate」にヒットします。
4. **RBI コンテナのプロビジョニング**: SWG はクライアント セッションを背景で RBI セッション インフラストラクチャへシームレスに転送します。
5. **リモート Web アクセス実行**: RBI コンテナは独自のエグレス IP アドレスから対象サイトへアクセスし、コンテンツを含む Web ページをロードします。
6. **コンテンツの無害化**: 悪意のあるスクリプトが実行されたとしても、影響は使い捨ての RBI コンテナ内に限定され、接続終了時にコンテナごと破棄されます。
7. **表示ストリームの転送**: RBI コンテナは描画フレームをクライアントのネイティブ ブラウザヘ安全にストリーミング配信します。ユーザーは違和感なく Web ページを閲覧・操作できます。

---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Umbrella RBI に関して問われる可能性の高い重要ポイントおよび設定シナリオを整理します。

### Blueprint で重要なポイント

* **Web Policy と DNS Policy の違い**: RBI は Secure Web Gateway (SWG) の機能であり、単なる **DNS Layer Security では利用できません**。必ず SWG (Web Policy) または Intelligent Proxy (Selective Isolation) の構成が必要です。
* **SSL Decryption の必須化**: HTTPS トラフィックを隔離するためには、Web Policy 内で **SSL Decryption が有効** になっており、クライアント端末に **Umbrella Root CA 証明書** がインポートされていることが必須要件です。
* **RBI モードの違い**:
  * `Isolate All`: 対象の Identity/Destination に対するすべての Web アクセスを隔離。
  * `Isolate Risky`: リスク判定されたトラフィックのみを選択的に隔離。
* **Data Control 設定 (Controls)**:
  * `Block Uploads / Block Downloads`
  * `Block Clipboard (Copy/Paste)`
  * `Block Printing`
  * `Read-Only Mode` (フォーム入力遮断)

### ラボ試験で設定させられそうな内容

1. **特定の AD グループに対する未分類サイトの RBI 強制**:
   * `Identity = AD:Contractors` に対して `Content Category = Uncategorized` へのアクセスを `Isolate` アクションにするポリシー作成。
2. **高リスク カテゴリに対するデータ転送・クリップボード制御**:
   * 隔離セッション内での「ファイル ダウンロードの禁止」および「ローカル クリップボードへのテキスト コピー禁止」の設定。
3. **特定の社内/特定ドメインの RBI バイパス (Do Not Isolate)**:
   * 誤検知や動作不良を防ぐため、特定 FQDN (`*.trusted-partner.com`) を RBI 適用対象外 (Allow / Pass-through) とするルールの作成。

### よくある設定ミス

* **SSL 復号（SSL Decryption）の有効化漏れ**: SSL 復号がオフの場合、HTTPS トラフィックに対する URL/カテゴリレベルの判定ができず、RBI へのインスペクションを引き渡せません。
* **Umbrella Root CA 未信頼による証明書エラー**: クライアント端末の受動証明書ストアに Umbrella Root CA が登録されていないと、SWG 介入時および RBI リダイレクト時に TLS エラーが発生します。
* **Web Policy のルールの適用順序（Rule Order）ミス**: RBI アクションを設定したルールが、全許可（Allow）ルールの下に配置されていてヒットしない。

---

## 🛠 設定方法

Cisco Umbrella Dashboard における RBI ポリシーの設定手順および構成例を解説します。

### 1. Prerequisites (事前準備)

1. **Deployments > Core Identities**: AnyConnect SWG モジュール、PAC ファイル、または IPsec トンネルにより、SWG 経由でトラフィックが転送される環境を確保します。
2. **Policies > Policy Components > Root Certificate**: Umbrella Root CA 証明書をダウンロードし、クライアント PC に配布・信頼させます。

### 2. RBI Settings & Controls の定義

1. Umbrella Dashboard にログインし、`Policies > Policy Components > Isolation Settings` へ移動します。
2. `Add Setting` をクリックし、分離コントロール プロファイル（例: `Strict_RBI_Controls`）を作成します。
3. 以下の詳細ルールを設定します:
   * **Clipboard**: `Disable Copy & Paste` (または `Allow Copy only`)
   * **File Transfer**: `Block File Downloads` / `Block File Uploads`
   * **Printing**: `Disable Printing`
   * **Credential Protection / Read-Only**: `Enable Read-Only Mode for Uncategorized Sites`

### 3. Web Policy ルールの作成

1. `Policies > Management > Web Policy` へ移動します。
2. `Add Rule` をクリックし、新規 Web ポリシー ルールを作成します。
   * **Rule Name**: `Isolate_Uncategorized_Websites`
   * **Identities**: 適用対象のユーザー/グループ（例: `All Users` または `AD:Sales-Group`）を選択。
   * **Destinations / Categories**: `Content Categories > Uncategorized` および `Security Categories > Risky Sites` を選択。
   * **Action**: `Isolate` を選択。
   * **Isolation Setting**: 事前に作成した `Strict_RBI_Controls` を指定。
3. ルールを保存し、ポリシーリストの上位に配置（Save & Reorder）します。

---

## 🔍 検証コマンド

Cisco Umbrella およびエンドポイントにおける検証確認項目を表形式で整理します。

| 目的 | 確認手順 / コマンド | 確認すべきポイント |
| --- | --- | --- |
| **SWG トラフィック転送確認** | <code>Web Proxy Test</code> | SWG プロキシ経由で通信が行われているか確認。 |
| **証明書信頼確認** | ブラウザの証明書ツリー確認 | 発行元が `Cisco Umbrella Root CA` になっているか検証。 |
| **RBI セッション発生確認** | Umbrella Dashboard <code>Reporting > Core Reports > Activity Search</code> | `Action = Isolated` および `Isolation Profile Name` の出力確認。 |
| **エンドポイント表示確認** | 閲覧中ページのアイコン表示 | アイコンが表示され、コンテナ経由で安全表示されていることを確認。 |
| **データ制限検証** | 隔離サイト上でのコピー、ファイルダウンロード試行 | ブロック メッセージの表示確認。 |

---

## 🚨 トラブルシュート

発生しやすい症状、原因、確認手順、対処方法を表形式でまとめます。

| 症状 | 原因 | 確認コマンド / 手順 | 対処方法 |
| --- | --- | --- | --- |
| **Web サイトが RBI 隔離されず直接表示される** | SWG Web Policy で RBI アクションルールより上位に Permit ルールが存在する。 | Umbrella `Policy Tester` または `Activity Search` でのマッチルール確認。 | Web Policy の順序を入れ替え、RBI ルールを上位に配置。 |
| **HTTPS サイト閲覧時に SSL エラーが表示される** | クライアント端末に Umbrella Root CA 証明書がインポートされていない。 | ブラウザの証明書検証エラー画面。 | GPO または MDM を使用して Umbrella Root CA をクライアントの信頼されたルート証明機関ストアへ配布。 |
| **RBI 隔離内で Web ページのレイアウトが著しく崩れる** | 複雑なスクリプトを多用する Web アプリ。 | ブラウザの開発者ツールの Console ログ。 | 信頼できる既知のアプリである場合、`Destination List` に登録し RBI 除外 (Allow) ルールを作成。 |
| **ファイルのダウンロードが失敗する** | Isolation Setting で `Block File Downloads` が有効化されている。 | Umbrella `Isolation Settings` の設定内容確認。 | 業務上必要な場合は、特定のセキュア ドメインに対してダウンロード許可ポリシーを作成。 |

---


## ⚠ 制限事項

* **プロトコル制限**: RBI は HTTP/HTTPS トラフィックのみをサポートします。非 Web プロトコル（例: SSH、FTP、RDP、VoIP）には適用できません。
* **セッションの永続性**: 使い捨てコンテナの性質上、一定時間の非アクティブ状態でコンテナが初期化されるため、長時間セッションを保持する Web アプリケーションでは再ログインが必要となる場合があります。
* **WebRTC / ストリーミングの制約**: 一部のリアルタイム双方向ビデオ会議 Web アプリは、ピクセル ストリーミングとの互換性により動作制限を受ける場合があります。

---

## 🔄 他技術との関連

Cisco Umbrella RBI と関連する主要技術の相互作用を整理します。

* **Secure Web Gateway (SWG)**: RBI の前提基盤。SWG が SSL 復号を行い、URL/カテゴリを認識して RBI エンジンへトラフィックをリダイレクトします。
* **Cisco Talos Threat Intelligence**: リアルタイムでドメインの危険度（Risky / Malicious）情報を提供し、Selective Isolation (Isolate Risky) の動的判定に使用されます。
* **Cisco AnyConnect / Secure Client (SWG Module)**: エンドポイントからの Web トラフィックを漏れなく Umbrella SWG クラウドへトンネリングします。
* **DLP (Data Loss Prevention)**: RBI 制御と連携し、隔離空間内からの機密データ（個人情報等）の外部アップロードを二重で防止します。

---

## 🧩 比較表

Web セキュリティ制御方式の比較を表形式で整理します。

| 項目 | DNS Layer Protection | SWG (Full Web Proxy) | Remote Browser Isolation (RBI) |
| --- | --- | --- | --- |
| **制御レイヤー** | DNS レイヤー (UDP/TCP 53) | HTTP/HTTPS レイヤー (80/443) | リモート コンテナ レイヤー (クラウド分離) |
| **悪意あるコードの実行場所** | クライアント端末上 | クライアント端末上 | クラウド上の孤立コンテナ内 |
| **ゼロデイ攻撃防御** | シグネチャ/カテゴリ依存 | AMP/Threat Grid サンドボックス | 100% 原理的防護 (実行させない) |
| **データ制御 (DLP/Copy-Paste)** | 不可 | ファイル拡張子/基本 DLP | コピペ、印刷、ダウンロードの完全制御 |
| **導入ハードウェア/要件** | DNS 変更のみ | 代理設定/PAC/IPsec/エージェント | SWG + SSL Decryption 必須 |

---

## 💡 ベストプラクティス

1. **段階的導入 (Phased Rollout)**: いきなり `Isolate All` を全ユーザーに適用するのではなく、まず `Uncategorized` および `Risky` カテゴリに対する `Isolate Risky` から導入を開始します。
2. **バイパス リストの整備**: 金融機関の Web サイトや動画配信サービス、コラボレーション ツールなど、互換性が重要なアプリケーションは事前検証のうえ除外ルール (Do Not Isolate) に登録します。
3. **クレデンシャル保護の強化**: 未知の外部サイトに対しては `Read-Only Mode` を適用し、ユーザーが誤って社内 ID/パスワードをフィッシング サイトに入力する事故を防止します。

---


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な 10 個の演習サンプルです。

---

### サンプル 1: 未分類 (Uncategorized) サイトに対する RBI 適用とダウンロード遮断

#### 問題
社内ユーザーがカテゴリ未評価の Web サイトへアクセスした際、ファイルのダウンロードを防ぐため、Umbrella SWG を介して Remote Browser Isolation (RBI) を強制しなさい。

#### 要件
* 対象 Identity: `All_Corporate_Users`
* 条件: `Content Category = Uncategorized`
* アクション: `Isolate`
* 隔離コントロール: ファイルのダウンロード (`Block File Downloads`) および印刷 (`Disable Printing`) を遮断すること。

#### 設定例 (Umbrella Dashboard 設定手順)
1. **Isolation Setting の作成**:
   * `Policies > Policy Components > Isolation Settings > Add Setting`
   * Name: `Sample1_RBI_Controls`
   * File Downloads: `Block`
   * Printing: `Disable`
   * Save をクリック。
2. **Web Policy ルールの追加**:
   * `Policies > Management > Web Policy > Add Rule`
   * Name: `Rule1_Isolate_Uncategorized`
   * Identity: `All_Corporate_Users`
   * Categories: `Uncategorized`
   * Action: `Isolate`
   * Isolation Setting: `Sample1_RBI_Controls`
3. ルールを保存し、ポリシーリストの先頭に配置。

#### 検証方法
1. クライアント PC からテスト用未分類 URL へアクセス。
2. 画面内に RBI のウォーターマークが表示され、ファイルのダウンロードボタンを押下した際にプロンプトがブロックされることを検証。

---

### サンプル 2: 特定 AD グループに対する Selective Risk Isolation (Risky Domains)

#### 問題
`Contractor-Group` に所属するユーザーが高リスクと判定された Web サイトにアクセスする際、自動的に選択的 RBI を適用する設定を行いなさい。

#### 要件
* Identity: `AD Group: Contractor-Group`
* 条件: `Security Category = Potentially Harmful / Risky Sites`
* アクション: `Isolate`

#### 設定例
1. `Policies > Management > Web Policy > Add Rule`
2. Name: `Contractor_Risky_Isolation`
3. Identity: `AD Users/Groups > Contractor-Group`
4. Security Categories: `Potentially Harmful`, `Risky Sites`
5. Action: `Isolate` -> Save & Reorder。

#### 検証方法
`Contractor-Group` ユーザーでログインした端末から高リスク テスト サイトへアクセスし、Activity Search で `Action: Isolated` と記録されることを確認。

---

### サンプル 3: フィッシング対策のための Read-Only モード適用

#### 問題
未評価の新規ドメイン (Newly Seen Domains) に対し、ユーザーがログイン情報を入力できないよう、RBI 上で Read-Only モードを構成しなさい。

#### 要件
* Identity: `All Users`
* 条件: `Security Category = Newly Seen Domains`
* アクション: `Isolate`
* 隔離コントロール: `Read-Only Mode = Enabled`

#### 設定例
1. `Policies > Policy Components > Isolation Settings > Add Setting`
2. Name: `ReadOnly_Isolation_Profile`
3. Credential Protection / Read-Only Mode: `Enabled` -> Save。
4. `Web Policy` にルールを追加し、`Newly Seen Domains` に本プロファイルを割り当て。

#### 検証方法
該当サイトのログイン フォームにテキスト入力を行おうとした際、カーソルが入らず入力が拒否されることを確認。

---

### サンプル 4: 特定信頼ドメインの RBI 除外 (Bypass) 設定

#### 問題
業務で頻繁に使用するサードパーティ アプリ (`*.partner-portal.com`) が RBI 隔離により表示崩れを起こすため、該当ドメインのみ RBI 適用から除外（Pass-through）しなさい。

#### 要件
* Destination List: `Trusted_Partner_Domains` (`*.partner-portal.com`)
* アクション: `Allow` / `Do Not Isolate`
* 順序: RBI 隔離ルールよりも上位に配置すること。

#### 設定例
1. `Policies > Policy Components > Destination Lists > Add List`
2. Name: `Trusted_Partner_Domains`, Type: `Allow`, Add Domain: `*.partner-portal.com` -> Save。
3. `Web Policy` にて上位に新規ルールを作成:
   * Name: `Bypass_RBI_Partner`
   * Destinations: `Trusted_Partner_Domains`
   * Action: `Allow` -> Save & Reorder (最上位へ配置)。

#### 検証方法
対象 Web ページへアクセスし、RBI アイコンが表示されず直接接続されることを確認。

---

### サンプル 5: クリップボード Copy/Paste の完全遮断ポリシー

#### 問題
機密データを扱う `Finance-Dept` グループに対し、Web 閲覧時のデータ連れ出しを防ぐため、隔離セッションからローカル端末へのコピー＆ペーストを禁止しなさい。

#### 要件
* Identity: `AD: Finance-Dept`
* 隔離コントロール: `Clipboard = Disable Copy and Paste`

#### 設定例
1. `Isolation Settings`: `Finance_No_Copy` を作成。
2. `Clipboard Actions`: `Disable Copy and Paste` に設定。
3. `Web Policy` で `Finance-Dept` 宛の Isolation ルールに `Finance_No_Copy` を適用。

#### 検証方法
隔離画面上のテキストを選択してコピーを実行後、ローカルに貼り付けを試み、コピーデータが空またはブロックされることを確認。

---

### サンプル 6: AnyConnect SWG モジュールと連携したモバイル端末の RBI 強制

#### 問題
リモートワーク中の AnyConnect 接続端末からの Web トラフィックに対し、常に Umbrella SWG を経由させ、特定カテゴリの Web アクセスに RBI を強制しなさい。

#### 要件
* AnyConnect SWG モジュールが有効であること。
* SWG Web Policy にて `Social Networking` カテゴリに対し `Isolate` アクションを設定すること。

#### 設定例
1. AnyConnect クライアント側で `SWG Profile` を有効化。
2. Umbrella Dashboard `Web Policy`:
   * Rule: `Remote_SWG_Social_Isolation`
   * Identity: `Roaming Computers`
   * Category: `Social Networking`
   * Action: `Isolate` -> Save。

#### 検証方法
社外の PC から AnyConnect 接続時、対象サイトが RBI セッション内で開くことを検証。

---

### サンプル 7: ファイル アップロード遮断による Web 経由 DLP 対策

#### 問題
全社ユーザーに対し、ウェブブラウザを介したファイルの外部送信を防止するため、未承認ストレージ サイトで RBI 隔離およびアップロード禁止を適用しなさい。

#### 要件
* Category: `File Storage`
* アクション: `Isolate`
* 隔離コントロール: `Block File Uploads = Enabled`

#### 設定例
1. `Isolation Settings`: `Block_Upload_Profile` (`File Uploads = Block`)。
2. `Web Policy`: `File Storage` カテゴリにマッチするルールを作成し、`Block_Upload_Profile` を割り当て。

#### 検証方法
ウェブストレージ上でファイル アップロードを試み、エラーが表示されて処理がキャンセルされることを確認。

---

### サンプル 8: 特定の IPsec 拠点トンネルからの全 Web トラフィックの Full Isolation (Isolate All)

#### 問題
セキュリティ レベルの低い海外拠点 `Branch-Site-B` (IPsec 接続) からの全 Web トラフィックに対し、無条件で RBI (Isolate All) を強制しなさい。

#### 要件
* Identity: `Network Tunnel: Branch-Site-B`
* 条件: `All Web Traffic`
* アクション: `Isolate`

#### 設定例
1. `Web Policy > Add Rule`
2. Name: `BranchB_Full_Isolation`
3. Identity: `Network Tunnels > Branch-Site-B`
4. Destination/Category: `All Traffic` (または指定なし)
5. Action: `Isolate` -> Save。

#### 検証方法
`Branch-Site-B` 傘下の端末から任意の Web サイトへアクセスし、すべての Web 閲覧が RBI クラウド経由で行われることを確認。

---

### サンプル 9: RBI 閲覧時におけるカスタム ブロック/警告表示の設定

#### 問題
ユーザーが RBI 隔離セッション内で制限アクション（ファイルダウンロード禁止等）を発生させた際、社内のセキュリティ ポリシー案内を含むカスタム アラート メッセージを表示させなさい。

#### 要件
* Policy Components: `Block Page Settings` にてカスタム メッセージを構成。
* メッセージ文言: `"This action is blocked in accordance with Company Security Policy."`

#### 設定例
1. `Policies > Policy Components > Block Page Settings > Add Setting`
2. Name: `RBI_Custom_Warning`
3. Isolation Block Page Text: 上記文言を入力。
4. `Web Policy` の適用ルールの `Block Page` セクションで `RBI_Custom_Warning` を指定して保存。

#### 検証方法
隔離セッション内でファイルダウンロードを試み、指定したカスタム テキストがポップアップ表示されることを確認。

---

### サンプル 10: RBI とテナント コントロール (Tenant Control) の複合制御

#### 問題
クラウド ストレージ サービス（クラウド アプリ）に対し、許可テナントのみアクセスを許可し、未許可アクセス試行時は RBI 上で Read-Only モードにて閲覧のみ許可しなさい。

#### 要件
* Tenant Control ポリシーでアクセス範囲を制限。
* 未許可アクセス時は `Isolate` アクションおよび `Read-Only Mode` を適用。

#### 設定例
1. `Policies > Policy Components > Tenant Controls` にて `Corporate_Tenant_Only` を定義。
2. `Web Policy`:
   * Rule 1: Identity `All Users`, App `Cloud Storage`, Tenant Control `Corporate_Tenant_Only` -> Action `Allow`.
   * Rule 2: Identity `All Users`, App `Cloud Storage` -> Action `Isolate` (Isolation Setting = `ReadOnly_Profile`).

#### 検証方法
未許可アカウントでアクセスを試みた際、RBI 画面に遷移し、ファイルの編集・保存が拒否されることを検証。

---


## ❓ 想定試験問題

CCIE Security 記述・ラボ試験を想定した演習問題です。

### 問題 1 (Design)
Cisco Umbrella において、未分類（Uncategorized）Web サイトへのアクセスに対して Remote Browser Isolation (RBI) を導入することになった。DNS Layer Security のみを運用している既存環境に対して、RBI を有効化するために必要となる追加の技術要件として正しいものを 2 つ選べ。

A. Umbrella Virtual Appliance (VA) の二重化配置  
B. AnyConnect SWG モジュールまたは IPsec トンネル等による Secure Web Gateway (SWG) へのトラフィック転送  
C. クライアント端末への Umbrella Root CA 証明書の配布と HTTPS 復号 (SSL Decryption) の有効化  
D. SAML 2.0 アサーションによる DNS 暗号化 (DoH) の構成  

**解答**: B, C  
**解説**:  
RBI は DNS レイヤーの応答変更だけでは実現できず、Full Proxy である Secure Web Gateway (SWG) を通過する必要があります (B)。また、HTTPS トラフィックを検査・リダイレクトしてリモート コンテナへ接続するためには、SWG 上での SSL Decryption とクライアント側での Umbrella Root CA の信頼が必須要件となります (C)。

---

### 問題 2 (Implementation)
ある企業で、特定のアドバイザリー グループに対してのみ、隔離セッション内からのローカル PC へのファイル ダウンロードを禁止する RBI ポリシーを作成したい。Web Policy の設定手順として正しいものはどれか。

A. DNS Policy の Security Settings 内で `Block File Downloads` をチェックする。  
B. Isolation Settings で `Block File Downloads` を有効化したプロファイルを作成し、Web Policy で該当 Identity 宛ての `Isolate` ルールに紐付ける。  
C. SWG の File Policy にて `Block All Files` ルールを作成し、DNS Policy に適用する。  
D. Custom URL Category にファイル共有サイトを追加し、Access Policy で `Drop` を選択する。  

**解答**: B  
**解説**:  
RBI セッション内におけるファイル ダウンロードやコピー＆ペーストの制限は、`Policies > Policy Components > Isolation Settings` で定義し、Web Policy の `Isolate` アクションルールに適用します。

---

### 問題 3 (Troubleshooting)
ユーザーが RBI ポリシーの対象 Web サイトへアクセスした際、ブラウザ上に証明書エラーが表示され、ページが開けない。原因として最も可能性が高いものはどれか。

A. Umbrella SWG と RBI クラウド間の IPsec トンネルがダウンしている。  
B. クライアント PC に Cisco Umbrella Root CA 証明書がインストールされていない。  
C. Web Policy の Rule Order で Default Policy が最上位になっている。  
D. Umbrella VA が内部 DNS 問い合わせの転送に失敗している。  

**解答**: B  
**解説**:  
SWG による SSL 復号や RBI クラウドへのプロキシ転送時、Umbrella は中間証明書で証明書を再署名するため、クライアント PC に Umbrella Root CA が信頼されていない場合、証明書エラーが発生します。

---

### 問題 4 (Behavior Analysis)
Cisco Umbrella RBI の動作に関する記述のうち、正しいものを 1 つ選べ。

A. Web ページの JavaScript やアクティブ コンテンツはクライアント PC のブラウザ上で実行される。  
B. 悪意のあるコードやファイルが混入していた場合でも、影響はクラウド上の孤立コンテナ内に限定され、コンテナ破棄時に消滅する。  
C. RBI は SSH および FTP プロトコルの通信に対しても直接適用可能である。  
D. RBI を有効にすると、クライアント端末に専用のハイパーバイザ エージェントが自動的にインストールされる。  

**解答**: B  
**解説**:  
RBI ではすべてのコンテンツおよびスクリプトがクラウド上の独立した使い捨てコンテナ内で実行されるため、エンドポイントのブラウザは悪意あるコードから完全に保護されます。

---

### 問題 5 (Troubleshooting)
作成した RBI ポリシー（Isolate Uncategorized Sites）が意図通りに動作せず、未分類 Web サイトへ直接アクセスできてしまう。確認すべき項目として適切なものを 2 つ選べ。

A. Web Policy のポリシー リストにおいて、全アクセスを許可 (Allow) するルールが RBI ルールより上位に存在しないか確認する。  
B. DNS Policy の Forwarding Rules にて UDP 53 ポートがブロックされていないか確認する。  
C. クライアントの Web トラフィックが実際に SWG (Web Policy) を通過しているか確認する。  
D. Umbrella Dashboard の Internal Domains に対象の未分類 URL が登録されていないか確認する。  

**解答**: A, C  
**解説**:  
RBI は Web Policy (SWG) 上で評価されるため、トラフィックが SWG を通過していること (C) と、上位のルールで先取り許可（Allow）されていないこと (A) を確認する必要があります。

---

## 🔗 参考リソース

Cisco 公式の Umbrella RBI 関連ドキュメントおよび技術資料の一覧です。

* [Cisco Umbrella User Guide - Remote Browser Isolation (RBI)](https://docs.umbrella.com/)
* [Cisco Live: BRKSEC-2022 - Cloud Delivered Security with Cisco Umbrella SIG](https://www.ciscolive.com/)
* [Cisco Umbrella RBI Deployment and Configuration Guide](https://www.cisco.com/c/en/us/support/security/index.html)
* [Cisco Validated Design (CVD) - Secure Access Service Edge (SASE) Architecture](https://www.cisco.com/c/en/us/solutions/design-zone.html)

---

## 📝 補足（Notes）

* **学習のポイント**: CCIE Security ラボ試験では、単なる理論だけでなく「どのコンポーネント（SWG, Web Policy, Isolation Settings）で何を設定するか」のGUI操作フローおよびトラフィックフローの理解が重要です。
* **図解の再確認**: クライアント PC <-> SWG <-> RBI Container <-> 宛先 Web サーバーの 3 パート構造と、ストリーミング描画の仕組みを念頭に置いて学習を進めてください。


