---
layout: default
title: 5.7.c-Quarantine
nav_order: 3
parent: 5.7-Email-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.7.c Quarantine

Cisco Secure Email Appliance (ESA / AsyncOS) における Quarantine（隔離）機能は、スパムメール、マルウェア感染ファイル、フィッシングメール、ポリシー違反メッセージ、および outbreak（アウトブレイク）の疑いのあるトラフィックを一時的に安全な領域へ退避させ、管理者またはエンドユーザーによる確認・再評価・解放（Release）・削除（Delete）を行うための重要なコンテンツ セキュリティ機構です。

---

## 📘 概要

Cisco ESA の Quarantine 機能は、システム定義の標準クアランティン（Spam Quarantine, Virus Quarantine, Outbreak Quarantine など）および管理者が独自に作成するカスタム クアランティン（Policy Quarantine）から構成されます。

### 機能概要

* **Spam Quarantine (ISQ / External SMA)**: スパムと判定されたメッセージを保持し、エンドユーザーポータルまたは Email Digest 経由でユーザー自身が受信または削除を判断できるようにする機能。
* **Policy Quarantine (Custom Quarantine)**: メッセージフィルタ、コンテンツフィルタ、または DLP ポリシーによって条件合致したメッセージ（例：暗号化保留、機密情報検知、承認待ちメールなど）を隔離し、管理者が手動で検査・許可・破棄を行う機能。
* **Virus / Outbreak Quarantine**: アンチウイルスや Outbreak Filters (VOF) によって脅威レベルが確定するまで一時的にメッセージを保持し、Zero-Day 脅威の定義ファイル更新時に自動再照会（Dynamic Unquarantine）を行う機能。
* **Quarantine Management & PQL**: CLI (`policyquarantine`), WebUI, API, または Smart Search / Message Tracking を通じたクアランティン管理。

### 利用目的

1. **False Positive (誤検知) の救済**: スパムや DLP 違反と判定されたメールを即座に破棄（Drop）せず隔離することで、誤検知時にメッセージを安全に復元（Release）できるようにする。
2. **Zero-Day マルウェア・アウトブレイク防御**: 新種の脅威発生時、シグネチャが配信されるまでの間 Outbreak Quarantine にメッセージを滞留させ、定義ファイル更新後に安全性を再確認して配送する。
3. **ワークフローおよび人間によるレビュー**: DLP 違反や機密情報送信時に、承認者（Supervisor）やセキュリティ管理者のレビュー・手動解除ステップを挟む。

### どのような場面で利用するか

* **エンドユーザー自身によるスパム管理**: 毎朝送信される Spam Digest メールや Web ポータル (`https://esa.example.corp:8300`) を通じて、ユーザーが個別にスパムの確認・解放を行う場合。
* **DLP / 機密情報送信の承認フロー**: クレジットカード番号や個人情報を含むメールを Policy Quarantine `DLP_Review` に転送し、DLP 管理者が確認後に許可する場合。
* **アウトブレイク追跡**: 新型ウイルス流行時に Outbreak Quarantine の滞留時間を延ばし、Cisco Talos による最新脅威情報の反映を待ってから受信者へ届ける場合。

---

## 🔑 要点

Cisco ESA Quarantine の主要仕様および設計上の要点を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | メッセージ パイプライン内で検知されたトラフィックをメモリ/ディスク上の専用領域に隔離保存。 |
| **主な用途** | スパム確認、Zero-Day アウトブレイク一時滞留、DLP 審査、暗号化失敗時の退避、管理者承認。 |
| **メリット** | 誤検知による重要メール消失の防止。エンドユーザー セルフサービスによる管理者負担軽減。 |
| **デメリット** | ディスク容量の消費（Quarantine 保持上限を超過すると古いメッセージから自動削除/配送される）。 |
| **対応機種/コンポーネント** | Cisco ESA (C-Series, Virtual ESA), Cisco SMA (M-Series, Virtual SMA)。 |
| **制限事項** | クアランティン全体の保持容量制限（ディスク割り当て割合の設定が必要）。メッセージサイズ上限。 |
| **設計上の注意点** | Expiration Action (期限切れ時の動作: Drop か Deliver か) の厳格な設計。SMA 集中管理時の PQL 連携。 |

---

## 🏗 動作原理

Cisco ESA メッセージ パイプラインにおける Quarantine 処理の通信および制御フローを以下に示します。

```text
+------------------+        +----------------------+        +------------------------+
|  Incoming Mail   | ---->  | ESA Mail Pipeline    | ---->  | Action: Quarantine     |
|  (SMTP Session)  |        | (Filters/Spam/Virus) |        | (Move to Quarantine)   |
+------------------+        +----------------------+        +---------------+--------+
                                                                            |
                                                                            v
+------------------+        +----------------------+        +------------------------+
| Admin / End-User | <----  | Quarantine Release / | <----  | Quarantine Storage     |
| (Web UI / Digest)|        | Expiration Action    |        | (Spam / Policy / VOF)  |
+------------------+        +----------------------+        +------------------------+
```

### 1. Quarantine への移動 (Enquarantine Action)
フィルタ（Message Filter / Content Filter）または機能モジュール（Anti-Spam / Outbreak Filters）がメッセージを隔離対象と判定した場合、アクションとして `quarantine("Quarantine_Name")` または既定のシステムクアランティン指定が実行されます。

### 2. メッセージの複製・隔離属性
メッセージが Quarantine に移動すると、元の送信ループからは離脱し、クアランティン データベースにメタデータ（送信者、受信者、判定理由、隔離日時、保持期限）とともに格納されます。

### 3. 解放（Release）と再投入（Re-injection）
管理者またはエンドユーザーが Web ポータルや CLI から「Release」操作を実行すると、メッセージは Quarantine 領域から出され、評価済みの状態でメッセージ パイプラインの後半（配送ステップ）へ再投入されます。

### 4. 期限切れ（Expiration）処理
メッセージが指定された retention period（保持期間）を超過した場合、設定された Expiration Action に従って「Drop（消去）」または「Deliver（通常配送）」が自動実行されます。

---

## ⚙ 動作シーケンス

Quarantine 処理におけるメッセージのパケット・イベント処理シーケンスを順序立てて説明します。

1. **メッセージ受信と評価**: ESA が SMTP でメッセージを受信し、ワークアライアンス（Anti-Spam, Anti-Virus, Content Filters, DLP）で評価します。
2. **Quarantine アクションの判定**: 評価の結果、条件にマッチした場合（例: Spam 判定、DLP 違反、VOF 判定）、メッセージは受信用キュースレッドから Quarantine エンジンへ引き渡されます。
3. **Quarantine Database への格納**: Quarantine エンジンはメッセージ本体とヘッダー情報を暗号化ストレージに保存し、ユニークな Quarantine ID を発行します。
4. **通知の生成 (オプション)**:
   * エンドユーザー スパム クアランティンの場合: 定時スケジュールに従い、Summary Digest メールがユーザーに送信されます。
   * 管理者 Policy Quarantine の場合: 管理者へ通知メール（Notification Email）が発信されます。
5. **手動または自動の解決**:
   * **手動 Release**: 管理者/ユーザーが操作を行い、ESA はメッセージをリレーキューへ再投入して宛先 MTA へ送信します。
   * **手動 Delete**: メッセージをストレージから安全に消去します。
   * **自動 Release (Outbreak Quarantine)**: Cisco Talos から新しい Anti-Virus シグネチャが更新された際、VOF クアランティン内のメッセージが自動再スキャンされ、脅威なしと判断された場合は自動解放（Dynamic Unquarantine）されます。

---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における 5.7.c Quarantine の重要ポイントおよび試験特有のトラップを整理します。

### Blueprint で重要なポイント
* **Policy Quarantine の作成と Content Filter との連携**: 特定のヘッダーや DLP 規則にヒットしたメッセージを指定したカスタム クアランティンへ送信する設定。
* **Expiration Action の指定**: 隔離期限（Retention Time）が切れた際、デフォルトの `Drop` から `Deliver` へ変更させる、あるいはその逆の要求。
* **Spam Quarantine の認証構成**: End-User Authentication に LDAP や Active Directory を指定し、ユーザーが自身のクレデンシャルでログインしてスパムを閲覧できるようにする設定。
* **External Spam Quarantine (SMA 連携)**: ESA から SMA へスパム クアランティンをオフロードする設定手順。

### よくある設定ミス・試験の注意点
* **Quarantine への移動アクションと Drop アクションの重複**: Content Filter のアクションで `Quarantine` と `Drop` を両方設定すると、メッセージが隔離されずに消去されてしまうミス。
* **Duplicate Message 処理の誤解**: `quarantine()` アクションを実行する際、メッセージのコピーを隔離領域に送るのか、元メッセージを移動するのか（通常は移動）。
* **通知メール送信元・URL 設定漏れ**: Spam Digest や Notification メール内の WebUI URL が間違っていると、ユーザーがアクセスできず検証失敗となる。
* **Retention Period や Space Allocation の上限超え**: クアランティン用ストレージの上限設定（Quota）が小さすぎると、テスト中にメッセージが自動削除される。

### show コマンド・状態判断
* `policyquarantine`: Policy Quarantine の作成・状態確認・メッセージ一覧の参照。
* `spamquarantineconfig`: Spam Quarantine の基本設定および外部 SMA 連携状態の確認。
* `quarantinediscconfig`: クアランティン全体のディスク容量割り当てと制限設定の確認。


## 🛠 設定方法

Cisco ESA における Quarantine 機能の基本設定手順を、CLI コンフィグおよび WebUI 設定手順の両面から解説します。

### 1. Policy Quarantine (カスタム クアランティン) の作成

#### CLI での構成 (`policyquarantine`)

```bash
! CLI によるカスタム Policy Quarantine の作成および保持期限設定
esa.corp.local> policyquarantine

Choose the setup action you wish to perform:
- NEW - Create a new policy quarantine.
- EDIT - Modify an existing policy quarantine.
- DELETE - Remove a policy quarantine.
- SETUP - Configure global settings for policy quarantines.
[]> NEW

Enter the name for the new policy quarantine:
[]> DLP_Quarantine

Enter the retention period (in days, hours, or minutes. e.g., 7d, 12h, 30m):
[7d]> 14d

Enter the expiration action:
1. Drop
2. Deliver
[1]> 1

Enter the notification email address for quarantine administrators:
[]> dlp-admin@corp.local

Policy quarantine "DLP_Quarantine" created.

! 変更のコミット
esa.corp.local> commit
```

#### WebUI での構成手順

1. **Policy Quarantine の新規追加**:
   * `Monitor > Policy Quarantines` (または `Mail Policies > Policy Quarantines`) へ移動。
   * `Add Policy Quarantine` をクリック。
   * **Quarantine Name**: `DLP_Quarantine`
   * **Retention Period**: `14 Days` (保持期間の設定)
   * **Expiration Action**: `Drop` (保持期限切れ時に破棄) または `Deliver` (配送)
   * **Administrative Users**: 管理者ユーザーグループへのアクセス権限割り当て。

---

### 2. Content Filter による Policy Quarantine への引き渡し

#### GUI 設定手順

1. `Mail Policies > Outgoing Content Filters` を開く。
2. `Add Filter` をクリックし、Filter Name を `Quarantine_DLP_Violations` とする。
3. **Conditions**: `DLP Policy Focus` -> `High Risk DLP Violation` を選択。
4. **Actions**: `Add Action` -> `Quarantine` -> Quarantine 名 `DLP_Quarantine` を選択。
5. `Submit` をクリックし、`Commit Changes` を実行。

---

### 3. Spam Quarantine および End-User Access 構成

#### WebUI 設定手順 (`Monitor > Spam Quarantine`)

1. **Spam Quarantine の有効化**:
   * `Monitor > Spam Quarantine > External Spam Quarantine` または `Spam Quarantine Settings` を開く。
   * `Enable Spam Quarantine` にチェックを入れる。
2. **End-User Authentication 設定**:
   * `End-User Authentication` タブを開く。
   * Authentication Method として `LDAP` (Active Directory) を選択。
   * 該当の LDAP Server プロファイルを選択し、ユーザーが AD パスワードで Spam Quarantine (`https://esa.example.corp:8300`) にログインできるように設定。
3. **Spam Digest (Notification Email) スケジュール**:
   * `Spam Digest` タブを開く。
   * `Enable Spam Digest` にチェックを入れ、配信時刻（例: 毎日 08:00）と差出人アドレス (`spam-digest@corp.local`) を構成。

---

## 🔍 検証コマンド

Cisco ESA CLI における Quarantine 関連の主要確認・デバッグ コマンドを表形式で整理します。

| 目的 | コマンド |
| --- | --- |
| Policy Quarantine 一覧確認 | <code>policyquarantine</code> |
| 特定 Quarantine 内のメッセージ確認 | <code>policyquarantine > DISPLAY > DLP_Quarantine</code> |
| Spam Quarantine 設定確認 | <code>spamquarantineconfig</code> |
| クアランティン ディスク容量確認 | <code>quarantinediscconfig</code> |
| リアルタイム メール ログ監視 | <code>tail mail_logs</code> |
| 該当メッセージの追跡検索 | <code>grep "Quarantine" mail_logs</code> |

### CLI でのメッセージ手動操作（Release / Delete）例

```bash
! Policy Quarantine 内のメッセージ手動参照・解放
esa.corp.local> policyquarantine

Choose the setup action you wish to perform:
- DISPLAY - Display messages in a policy quarantine.
- RELEASE - Release messages from a policy quarantine.
- DELETE - Delete messages from a policy quarantine.
[]> RELEASE

Select the quarantine to release from:
1. DLP_Quarantine
2. Suspect_Virus
[1]> 1

Enter the message ID(s) to release (separated by commas or ranges, or 'ALL'):
[]> 104521

Message 104521 successfully released from DLP_Quarantine.
```

---

## 🚨 トラブルシュート

Quarantine 運用で発生する代表的な問題と原因、確認コマンド、および対処方法を表形式で整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **隔離メッセージが自動消去される** | Quarantine の保持期限切れ、またはディスク容量超過による古いメッセージの自動追い出し。 | <code>quarantinediscconfig</code>, <code>tail mail_logs</code> | 保有日数 (Retention Period) または割り当てディスク容量 (Quota Size) を拡張する。 |
| **ユーザーが Spam Quarantine にアクセスできない** | HTTPS 8300 ポートの閉塞、または LDAP 認証プロファイル設定エラー。 | <code>tail gui_logs</code>, <code>testauth</code> | ファイアウォールで TCP 8300 を開放し、LDAP 認証プロファイルおよび Bind パスワードを確認する。 |
| **Quarantine 解放メッセージが相手に届かない** | 解放後のルーティング失敗、または再スキャン処理での再ブロック。 | <code>grep "MID 104521" mail_logs</code> | Message Tracking で Mid を追跡し、Next-Hop MTA やフィルタ動作を精査する。 |
| **Spam Digest メールが届かない** | Digest 送信元アドレスの拒否、または送信スケジュール未有効化。 | <code>tail mail_logs \| inc digest</code> | Digest スケジュールおよび送信元ドメインの SPF/Relay 許可を確認する。 |
| **SMA 連携時に Quarantine が同期されない** | ESA - SMA 間の EUQ (End-User Quarantine) 接続・証明書認証エラー。 | <code>tail mail_logs</code>, <code>smaconfig</code> | ESA と SMA 間の通信ポート (TCP 22/443/4433) および Trust Certificate を再登録する。 |

---

## ⚠ 制限事項

1. **ディスク容量の上限**: ESA のシステム ディスク全体における Quarantine 用領域の最大割り当て上限は 80% まで。超過時は最古のメッセージから強制消去（FIFO）されます。
2. **メッセージ サイズの制限**: 大容量ファイルを含むメッセージを大量に Quarantine へ転送すると、メッセージ データベースのインデックス作成が遅延する場合があります。
3. **SAML / SSO のバージョン依存**: Spam Quarantine ポータルでの SAML 2.0 SSO は AsyncOS 12.0 以降で完全サポート。それ以前のバージョンでは LDAP 認証のみ推奨。

---

## 🔄 他技術との関連

* **DLP (Data Loss Prevention)**: DLP 違反メッセージの安全な保護・承認待ち領域として Policy Quarantine が必須。
* **Outbreak Filters (VOF)**: 脅威スコア確定前の一次退避場所として Outbreak Quarantine を活用。
* **External SMA (Security Management Appliance)**: 複数台の ESA を運用する環境では、Spam Quarantine を Centralized SMA へ集約。
* **LDAP / Active Directory**: エンドユーザーログインおよび Spam Digest 送信先の認証情報源として密接に連動。

---

## 🧩 比較表

### System Quarantine vs Policy Quarantine

| 項目 | System Quarantine (Spam / Virus / VOF) | Policy Quarantine (Custom) |
| --- | --- | --- |
| **定義** | システムによって標準用意されている隔離領域。 | 管理者が用途に応じて自由に定義するカスタム領域。 |
| **対象メッセージ** | スパム、ウイルス、アウトブレイク判定メッセージ。 | Content Filter、Message Filter、DLP 違反メッセージ。 |
| **主な操作者** | エンドユーザー (Spam) および システム自動 (VOF)。 | システム管理者、セキュリティ監査人。 |
| **自動解放 (Auto-Release)** | VOF で脅威クリア時に自動解放あり。 | 通常なし（手動操作または保持期限切れ処理）。 |

---

## 💡 ベストプラクティス

1. **明確な Expiration Action の定義**: DLP や機密情報用 Policy Quarantine では、期限切れ時のアクションを `Drop` に設定し、誤配送を防止する。
2. **定期的な Disk Usage の監視**: `quarantinediscconfig` にてディスク上限を超過しないようアラート通知を設定する。
3. **SMA による中央集約管理**: 大規模構成では ESA ローカルでの Spam Quarantine 保持を避け、Centralized SMA へ集約してエンドユーザーのシングルサインオン環境を構築する。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・詳細な設定例・検証方法を記載しています。

---

### サンプル 1: Custom Policy Quarantine の作成および Expiration Action の設定

#### 問題
Cisco ESA において、監査チームが機密情報メールをレビューするためのカスタム Policy Quarantine `Audit_Hold` を作成しなさい。

#### 要件
* クアランティン名: `Audit_Hold`
* 保持期間: `10 日間 (10d)`
* 保持期限切れ時のアクション (Expiration Action): `Drop` (自動削除)
* 管理者通知先: `audit-admin@corp.local`

#### 設定例

```bash
! CLI による Policy Quarantine の作成
esa.corp.local> policyquarantine

Choose the setup action you wish to perform:
- NEW - Create a new policy quarantine.
- EDIT - Modify an existing policy quarantine.
- DELETE - Remove a policy quarantine.
- SETUP - Configure global settings for policy quarantines.
[]> NEW

Enter the name for the new policy quarantine:
[]> Audit_Hold

Enter the retention period (in days, hours, or minutes. e.g., 7d, 12h, 30m):
[7d]> 10d

Enter the expiration action:
1. Drop
2. Deliver
[1]> 1

Enter the notification email address for quarantine administrators:
[]> audit-admin@corp.local

Policy quarantine "Audit_Hold" created.
esa.corp.local> commit
```

#### 検証方法
1. CLI にて `policyquarantine` を実行し `DISPLAY` を選択、`Audit_Hold` が Retention `10d`, Action `Drop` で登録されていることを確認。

---

### サンプル 2: Spam Quarantine Web Access および LDAP 認証の構成

#### 問題
エンドユーザーが Active Directory のパスワードを使用して自身の Spam Quarantine ポータル (`https://esa.corp.local:8300`) にログインできるように構成しなさい。

#### 要件
* 認証方式: LDAP
* LDAP サーバー設定プロファイル名: `Corp_AD`
* リスニング ポート: HTTPS `8300`

#### 設定例 (WebUI & CLI 手順)

* **WebUI 手順**:
  1. `Monitor > Spam Quarantine > End-User Authentication`:
     * Authentication Method: `LDAP` を選択。
     * LDAP Server: `Corp_AD` プロファイルを紐付け。
  2. `System Administration > Network Access > Spam Quarantine`:
     * Port: `8300` (HTTPS) 有効化。

```bash
! CLI による Spam Quarantine 認証確認およびテスト
esa.corp.local> testauth Corp_AD user01 Password123!
Authentication successful for user01.
```

#### 検証方法
1. クライアント PC から `https://esa.corp.local:8300` へアクセス。
2. AD ユーザー `user01` の資格情報を入力し、Spam ポータルに正常ログインできることを確認。

---

### サンプル 3: Outbreak Quarantine 保持時間の調整と Dynamic Unquarantine 構成

#### 問題
Outbreak Filters (VOF) で隔離されたサスペクト メッセージの最大保持期間を 3 日間に拡張し、新シグネチャ適用時の自動解放（Dynamic Unquarantine）を有効化しなさい。

#### 要件
* 対象クアランティン: `Outbreak` (System Quarantine)
* Maximum Retention Time: `3 Days (72 Hours)`
* 脅威定義更新時の動作: `Automatically Release Unsafe/Safe evaluated messages`

#### 設定例 (WebUI 手順)

1. `Security Services > Outbreak Filters > Edit Global Settings`:
   * Outbreak Quarantine Retention Time: `72 Hours`
2. `Security Services > Outbreak Filters > Dynamic Unquarantine`:
   * `Enable Automatic Release` にチェック。

#### 検証方法
1. `Security Services > Outbreak Filters` にて Retention Time が `72 Hours` に変更されていることを確認。

---

### サンプル 4: Content Filter による特定ヘッダー検知時の Policy Quarantine 送信

#### 問題
外部からの受信メールのうち、ヘッダー `X-Suspect-Source: True` が挿入されているメッセージを検知し、Policy Quarantine `Header_Review` へ転送する Incoming Content Filter を作成しなさい。

#### 要件
* クアランティン名: `Header_Review`
* Content Filter 名: `Filter_Suspect_Header`
* アクション: メッセージを `Header_Review` へ Quarantine 移動。

#### 設定例

```bash
! 1. Policy Quarantine の作成
esa.corp.local> policyquarantine
[]> NEW
[]> Header_Review
[]> 7d
[]> 1
[]> admin@corp.local

! 2. CLI による Content Filter (または WebUI で作成)
esa.corp.local> policyconfig
[]> Filter
[]> Edit
! (WebUI の手順):
! Mail Policies > Incoming Content Filters > Add Filter
! Name: Filter_Suspect_Header
! Condition: Header Membership -> Header Name: "X-Suspect-Source", Value: "True"
! Action: Action -> Quarantine -> "Header_Review"
```

#### 検証方法
1. 外部から `X-Suspect-Source: True` ヘッダーを含むテストメールを送信。
2. ESA の `tail mail_logs` にて `quarantined to Header_Review` のログ出力を確認。

---

### サンプル 5: Message Filter (CLI) を用いた大容量添付ファイルメッセージの Policy Quarantine 送信

#### 問題
50MB を超える添付ファイルを含む受送信メッセージを、メッセージ パイプラインの初期段階で捕捉し、Policy Quarantine `Large_File_Hold` へ退避させる CLI Message Filter を記述しなさい。

#### 要件
* フィルタ名: `Quarantine_Large_Attachments`
* 条件: 添付ファイルサイズ 50MB 超 (`attachment-size > 52428800`)
* アクション: `quarantine("Large_File_Hold")`

#### 設定例

```bash
! CLI による Message Filter 定義
esa.corp.local> filters

Choose the setup action you wish to perform:
- NEW - Create a new filter.
- EDIT - Modify an existing filter.
- DELETE - Remove a filter.
[]> NEW

Enter filter text. End with a line containing a single '.':
Quarantine_Large_Attachments:
if (attachment-size > 52428800) {
    quarantine("Large_File_Hold");
}
.

Message filter "Quarantine_Large_Attachments" created.
esa.corp.local> commit
```

#### 検証方法
1. 55MB の添付ファイルを付けたメールを送信。
2. `tail mail_logs` を監視し、`Matched filter Quarantine_Large_Attachments, quarantined to Large_File_Hold` を確認。

---

### サンプル 6: External Spam Quarantine (Cisco SMA 連携) 構成

#### 問題
Cisco ESA (`192.168.10.50`) で検知されたスパムメールを、外部の Cisco SMA (`192.168.10.100`) の Centralized Spam Quarantine へ転送する設定をしなさい。

#### 要件
* SMA IP: `192.168.10.100`
* 認証 Shared Key: `Cisco123Secret`
* ESA 側アクション: Local Spam Quarantine を無効化し、SMA へ Forward。

#### 設定例 (WebUI / CLI 手順)

```bash
! CLI での External Spam Quarantine 設定
esa.corp.local> spamquarantineconfig

Choose the setup action you wish to perform:
- SETUP - Configure Spam Quarantine.
[]> SETUP

Do you want to enable Spam Quarantine? [Y]> Y
Is this Quarantine local or external?
1. Local
2. External
[1]> 2

Enter the IP address or hostname of the External Spam Quarantine (SMA):
[]> 192.168.10.100

Enter the Shared Secret:
[]> Cisco123Secret

esa.corp.local> commit
```

#### 検証方法
1. スパム判定されるテストメールを送信。
2. ESA ログに `Quarantined to External Spam Quarantine 192.168.10.100` と表示されることを確認。

---

### サンプル 7: Policy Quarantine の管理者アクセスコントロール構成

#### 問題
セキュリティ監査チーム ユーザー `auditor_user` に対し、Policy Quarantine `DLP_Quarantine` のみの参照・解放権限を付与しなさい。

#### 要件
* 対象 Quarantine: `DLP_Quarantine`
* ユーザー名: `auditor_user`
* 権限: `View and Release` (削除・全般設定変更は不可)

#### 設定例 (WebUI 手順)

1. `System Administration > User Roles > Add Role`:
   * Role Name: `DLP_Auditor_Role`
   * Privileges: `Policy Quarantines` -> `DLP_Quarantine` のみチェック、権限を `Read/Release` に指定。
2. `System Administration > Users > Add User`:
   * Username: `auditor_user`
   * Role: `DLP_Auditor_Role` を紐付け。

#### 検証方法
1. `auditor_user` で ESA WebUI にログイン。
2. `DLP_Quarantine` のみが画面に表示され、他クアランティンが隠蔽されていることを確認。

---

### サンプル 8: DLP 違反メッセージの Policy Quarantine 保持および管理者通知ポータル連携

#### 問題
高リスク DLP ポリシー違反メッセージが発生した際、メッセージを `DLP_Critical_Hold` へ送ると同時に、管理者に通知メールを配信する構成をしなさい。

#### 要件
* クアランティン: `DLP_Critical_Hold`
* 通知先: `sec-admin@corp.local`
* 通知件名: `[DLP Alert] Critical Policy Violation Encapsulated`

#### 設定例

```bash
! Policy Quarantine 通知設定
esa.corp.local> policyquarantine
[]> EDIT
[]> DLP_Critical_Hold
! Administrative Notification Email Address: sec-admin@corp.local
! Custom Notification Subject: [DLP Alert] Critical Policy Violation Encapsulated
esa.corp.local> commit
```

#### 検証方法
1. クレジットカード番号が複数含まれるメールを送信。
2. `sec-admin@corp.local` 宛てに警告通知メールが即座に届くことを検証。

---

### サンプル 9: Spam Quarantine End-User Digest (Spam Digest) の定時配信構成

#### 問題
全社員に対し、毎朝 08:30 に Spam Digest メールを 自動配信するよう設定しなさい。

#### 要件
* 配信時刻: 毎日 08:30
* 差出人アドレス: `quarantine-noreply@corp.local`
* Digest 内のアクション リンク: `Direct Release Link Included`

#### 設定例 (WebUI 手順)

1. `Monitor > Spam Quarantine > Spam Digest`:
   * `Enable Spam Digest` を有効化。
   * **From Address**: `quarantine-noreply@corp.local`
   * **Schedule**: Daily at `08:30`
   * **Direct Release Links**: `Enabled` (ユーザーがログインなしで Digest 上から Release 可能)

#### 検証方法
1. スケジュール時刻通過後、受信用メールボックスに `Spam Digest` が届き、Release リンクが正しく動作することを確認。

---

### サンプル 10: Multi-Tenant / Multiple Listener における Quarantine 分離構成

#### 問題
ESA 上の 2 つの Listener (`Inbound_DomainA` と `Inbound_DomainB`) において、スパムメッセージの隔離先 Policy Quarantine を `Quarantine_DomainA` と `Quarantine_DomainB` に完全分離しなさい。

#### 要件
* DomainA 用 Policy Quarantine: `Quarantine_DomainA`
* DomainB 用 Policy Quarantine: `Quarantine_DomainB`
* 各ドメインの Content Filter にて判定・振り分け。

#### 設定例

```bash
! 1. ドメイン A 用 Incoming Content Filter アクション
! Condition: Recipient Received on Listener "Inbound_DomainA" AND Anti-Spam is Spam
! Action: Quarantine ("Quarantine_DomainA")

! 2. ドメイン B 用 Incoming Content Filter アクション
! Condition: Recipient Received on Listener "Inbound_DomainB" AND Anti-Spam is Spam
! Action: Quarantine ("Quarantine_DomainB")
```

#### 検証方法
1. DomainA 宛ておよび DomainB 宛てにそれぞれスパムテストメールを送信。
2. `policyquarantine` CLI にて各クアランティンに正しく分離格納されたことを確認。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を意識した想定問題を 6 問作成しました。

---

### 問題 1 (コンフィグ読解)
以下の ESA CLI 設定および Message Filter 記述を読み、メッセージがどのように処理されるか正しいものを 1 つ選べ。

```bash
quarantine_overweight:
if (body-contains("(?i)confidential")) {
    quarantine("Audit_Hold");
}
```
※ `Audit_Hold` の Expiration Action は `Deliver`、Retention Period は `3d` に設定されている。

A. 本メッセージは即座に削除され、ログに記録される。  
B. 本メッセージは `Audit_Hold` に送られ、管理者が 3 日間解放しなかった場合、受信者へ自動配送される。  
C. 本メッセージは `Audit_Hold` に送られ、3 日後に自動的に破棄（Drop）される。  
D. 本メッセージは送信者へエラー通知（NDR）とともにバウンスバックされる。  

**正解**: B  
**解説**: Expiration Action が `Deliver` に設定されているため、保持期間（3d）の間に管理者が明示的に削除しなかった場合、保持期限切れ（Expiration）のタイミングで自動的に本来の受信者へ配送されます。

---

### 問題 2 (トラブルシューティング)
エンドユーザーが Spam Quarantine ポータル (`https://esa.example.corp:8300`) にアクセスした際、ブラウザでタイムアウトエラーが発生しログイン画面が表示されない。考えられる原因として最も適切なものを 2 つ選べ。

A. ESA の管理用 IP ポート 22 (SSH) が閉塞している。  
B. ファイアウォールで TCP ポート 8300 通信がブロックされている。  
C. ESA 上で Spam Quarantine の HTTP/HTTPS サービス（Network Access）が有効化されていない。  
D. LDAP サーバーの Bind パスワードが間違っている。  
E. Anti-Spam シグネチャの更新に失敗している。  

**正解**: B, C  
**解説**: TCP 8300 は Spam Quarantine ポータルのデフォルト待受ポートです。ブラウザタイムアウトはネットワーク層（ポート閉塞）または ESA 上のサービス未起動（Spam Quarantine サービス無効）が原因です。LDAP パスワードエラーの場合はタイムアウトではなく認証エラー画面が表示されます。

---

### 問題 3 (Design / 動作原理)
Outbreak Quarantine (VOF) における Dynamic Unquarantine 機能の説明として正しいものを 1 つ選べ。

A. 隔離されたメッセージを一定時間経過後に無条件で外部の SMA へ転送する機能。  
B. Cisco Talos から新しい Anti-Virus 定義ファイルが配信された際、クアランティン内のサスペクトメッセージを自動再評価し、安全が確認されたものを自動解放する機能。  
C. 受信者が要求した際に、パスコードなしで直接メールを解放する機能。  
D. スパム判定されたメールを 24 時間ごとに自動的に受信用インボックスへ配信する機能。  

**正解**: B  
**解説**: Dynamic Unquarantine は、Outbreak Filters がサスペクトとして一時保留したメッセージに対し、最新のシグネチャが更新された時点で再検査を行い、脅威なしと判断された場合ユーザー介入なしで自動配送する機能です。


---

### 問題 4 (コンフィグ読解)
以下の CLI コマンド出力において、メッセージ `104521` の状態に関する説明として正しいものはどれか。

```bash
esa.corp.local> policyquarantine
RELEASE -> DLP_Quarantine -> Message ID: 104521
Message 104521 successfully released from DLP_Quarantine.
```

A. メッセージ `104521` は破棄され、復元不可能となった。  
B. メッセージ `104521` はクアランティンから出され、評価完了状態として宛先へ配送キューイングされた。  
C. メッセージ `104521` は送信者へ返送（Bounce）された。  
D. メッセージ `104521` は External SMA へ同期転送された。  

**正解**: B  
**解説**: `RELEASE` 操作を行うと、メッセージは Policy Quarantine 領域から解放され、メッセージ パイプラインの後続処理（配送ステップ）へ引き渡されます。

---

### 問題 5 (トラブルシューティング)
ESA の `mail_logs` に `Quarantine disk quota exceeded, deleting oldest message` という警告が出力され、重要な隔離メッセージが削除された。この問題を根本解決するための最適な対処法はどれか。

A. Anti-Spam エンジンを無効化する。  
B. `quarantinediscconfig` コマンドで Quarantine 用ディスク割り当て上限を拡張し、保持期間 (Retention Period) を見直す。  
C. SMTP リスナーの最大接続数を減らす。  
D. Policy Quarantine の Expiration Action をすべて `Drop` に変更する。  

**正解**: B  
**解説**: Quarantine のディスク割り当て上限 (Disk Quota) に達すると、ESA は FIFO（先入れ先出し）で古いメッセージから強制削除します。割当容量の増加または不要な保持期間の短縮が適切な対処法です。

---

### 問題 6 (実装・連携)
ESA から Cisco SMA へ Spam Quarantine を移設（External Spam Quarantine 構成）する際、ESA 側で必須となる設定はどれか。

A. `policyquarantine` で全てのクアランティンを削除する。  
B. `spamquarantineconfig` にて External 方式を選択し、SMA の IP アドレスと Shared Secret を設定する。  
C. ESA の IPsec VPN 機能を有効化する。  
D. SMA 側で Radius サーバーをローカル起動する。  

**正解**: B  
**解説**: 外部 SMA へのスパム隔離オフロードを行うには、ESA の `spamquarantineconfig` にて External 方式を選択し、対象 SMA の IP アドレスおよび共有鍵 (Shared Secret) を登録する必要があります。


## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の参照一覧です。

* Cisco Secure Email Appliance Configuration Guides
* Cisco Technical Paper: Configuring Spam Quarantine on AsyncOS for Cisco Email Security
* Cisco Live Presentation: Advanced Email Security and Quarantine Workflows
* Cisco TechNotes: Policy Quarantine Configuration and Troubleshooting on ESA
* Cisco Secure Email Appliance Command Reference

---

## 📝 **補足（Notes）**

### Quarantine 概念まとめ図

```text
[ Incoming / Outgoing Mail ]
            |
            v
+-----------------------+
|  ESA Engine Evaluation |
+-----------------------+
      |            |            |
      | Spam       | Virus/VOF  | DLP / Policy
      v            v            v
+-----------+ +-----------+ +------------+
| Spam      | | Outbreak  | | Policy     |
| Quarantine| | Quarantine| | Quarantine |
+-----------+ +-----------+ +------------+
      |            |            |
  User Release  Auto Release Admin Release / Drop
      |            |            |
      +------------+------------+
                   |
                   v
          [ Delivered to Destination ]
```

### ラボ試験直前チェックリスト
- [ ] policyquarantine コマンドでカスタム クアランティンを作成できるか？
- [ ] Expiration Action (Drop / Deliver) の違いを理解してコンフィグに反映できるか？
- [ ] Incoming / Outgoing Content Filter のアクションとして Quarantine を正しく選択できるか？
- [ ] spamquarantineconfig で LDAP エンドユーザー認証および Port 8300 を構成できるか？
- [ ] quarantinediscconfig でディスク容量の上限値・アラート閾値を調整できるか？
