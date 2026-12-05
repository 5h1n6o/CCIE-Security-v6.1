---
layout: default
title: 5.7.b-DLP
nav_order: 2
parent: 5.7-Email-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.7.b DLP

Cisco Secure Email Appliance (旧 ESA / AsyncOS) における **DLP (Data Loss Prevention: 機密情報漏洩防止)** は、組織外へ送信される電子メール（Outbound Email）に含まれる機密データ（クレジットカード番号、個人識別情報 PII、財務情報、知的財産、ソースコードなど）の意図的または偶発的な漏洩を検知・防御するための包括的なコンテンツ セキュリティ機能です。

---

## 📘 概要

Cisco ESA の DLP 機能は、高度なパケット・メッセージ解析エンジンと包括的な事前定義ポリシー辞書 (Predefined Policy Dictionaries) を活用し、アウトバウンド メール パイプライン内でリアルタイムにコンテンツを検査します。

### 機能概要

* **Outbound Mail Policy 連携**: DLP エンジンは Outbound Mail Policy のセキュリティ サービスとして統合され、メッセージ本文・ヘッダー・添付ファイル（圧縮ファイルや各種ドキュメントを含む）に対して深層スキャン (Deep Content Inspection) を実施します。
* **Classifier & Policy Dictionary**: RSA 社が提供する高度な分類エンジン（RSA Classifier）および 100 種類以上の業界/地域別事前定義 DLP ポリシー（PCI-DSS、HIPAA、GDPR、個人情報保護法、財務情報など）を標準実装し、正規表現 (RegEx)、文字パターン、近接単語分析 (Proximity Analysis)、およびルーンアルゴリズム (Luhn Algorithm) 検証により誤検知 (False Positive) を最小限に抑えます。
* **カスタム DLP ポリシー & コンテンツ分析**: カスタムパターン、特定キーワード、加重一致ルール (Weighted Matching)、および特定のドキュメントプロパティ・メタデータに基づく独自の漏洩防止ルールを柔軟に構築できます。
* **アクションと修復フロー**: 重症度 (Severity Level: Critical, High, Medium, Low) やスコア閾値に応じて、ドロップ (Drop)、バウンス (Bounce)、メッセージ隔離 (Quarantine: Policy Quarantine / Encryption Quarantine)、CRES (Cisco Registered Envelope Service) / Zix への自動暗号化リダイレクト、送信者/管理者への通知 (Notification)、およびヘッダー挿入/変更などの修復アクションを自動実行します。

### 利用目的

1. **法的規制および業界標準への準拠**: PCI-DSS (クレジットカード保護)、HIPAA (医療情報保護)、GDPR / 個人情報保護法 (PII 漏洩防止) などの規制要件に対し、メール経由の違法・不適切な外部送信を自動的にブロックまたは暗号化します。
2. **知的財産・企業秘密の保護**: 設計書、ソースコード、財務決算データ、顧客リストなどの重要な企業資産が電子メールを通じて外部に流出するリスクを防止します。
3. **誤送信防御とポリシー違反の可視化**: 従業員が誤って暗号化せずに送信した機密メールを検知し、ポリシー違反を警告するとともに、自動暗号化や一時隔離（承認キュー）に回すことで誤送信インシデントを防ぎます。

### どのような場面で利用するか

* **社外宛てメールのクレジットカード番号自動暗号化/遮断**: Outbound メールに含まれる 16 桁の 16進/10進番号をルーンチェックで照合し、有効な PCI 違反メールを検出して自動的に Cisco CRES で暗号化送信する場合。
* **マイナンバーやマイナンバーカード画像の外部漏洩防止**: 日本のマイナンバー形式（12桁の個人番号）や特定様式の添付ファイルを検知し、送信を拒否してセキュリティ管理者に通知する場合。
* **機密ドキュメント送信時の上長承認フロー構築**: 「社外秘」ヘッダーや特定キーワードを含むメールを Quarantine（隔離キュー）に送出し、管理者の手動レビュー・承認後に配信する場合。

---

## 🔑 要点

Cisco ESA DLP の主要な構成要素および設計パラメータを以下の表に整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | RSA 社提携の判定エンジンを搭載。ルーンチェック、近接分析、加重スコア評価により誤検知率を最小化。 |
| **用途** | Outbound メールの機密情報スキャン、自動暗号化 (CRES/PXE)、ポリシー隔離、通知・アラート発信。 |
| **メリット** | 事前定義された豊富で最新のコンプライアンス テンプレートが利用可能。CRES 暗号化とシームレスに統合。 |
| **デメリット** | パスワード保護された暗号化添付ファイル内部は分析不能（Outbreak/Content Filter との併用が必要）。 |
| **対応機種** | Cisco ESA (Secure Email Appliance) 全モデル、Cisco Secure Email Cloud Gateway。 |
| **制限事項** | **Outbound Mail Policy でのみサポート**（Inbound Mail Policy では DLP オプションは使用不可）。 |
| **設計上の注意点** | 暗号化アーカイブ（Password-protected ZIP）や未知のエンコーディングに対するフォールバック処理を事前定義すること。 |

---

## 🏗 動作原理

Cisco ESA のメール処理パイプラインにおける DLP のスキャン原理とアーキテクチャについて説明します。

```text
[ Outbound Client / Internal Mail Server ]
                   │
                   ▼ (SMTP: Port 25/587)
┌─────────────────────────────────────────────────────────┐
│ Cisco ESA (Outbound Mail Pipeline)                      │
│                                                         │
│  1. HAT / Sender Group (Relaylist / Authenticated)      │
│  2. RAT (Recipient Access Table)                        │
│  3. Outbound Mail Policy Match (Sender/Recipient)       │
│  4. Anti-Spam / Anti-Virus スキャン                     │
│  5. Advanced Malware Protection (AMP)                   │
│  6. Outbreak Filters                                    │
│                                                         │
│  ★ 7. Data Loss Prevention (DLP) Policy Scan           │
│     ├── メッセージ本文 & 全添付ファイルのテキスト展開   │
│     ├── RSA Classifier による辞書パターン照会           │
│     ├── ルーンアルゴリズム & 近接距離分析               │
│     └── マッチング スコア & 重症度 (Severity) 算出      │
│                                                         │
│  8. Content Filters (DLP アクション後の追加制御)       │
└──────────────────────────┬──────────────────────────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
[ アクション A: Pass/Encrypt ]   [ アクション B: Quarantine/Drop ]
 - 通常配送                     - Policy Quarantine 隔離
 - CRES 暗号化適用              - 送信者/管理者通知 & メッセージ破棄
```

1. **テキスト抽出と解凍**: メール本文および添付ファイル（ZIP, PDF, Office, TXT など）からテキスト データを抽出します。多重圧縮ファイルも自動解凍されます。
2. **パターンと規則の評価**: 抽出されたテキストに対し、指定された DLP ポリシーの「Classifier Dictionary Rule」を適用します。
   * **ルーンアルゴリズム (Luhn Check)**: クレジットカード番号の有効性を計算チェックし、適当な16桁の数字列（電話番号や注文ID等）を自動除外。
   * **近接分析 (Proximity Analysis)**: 「Card Number」や「EXP Date」などのキーワードが、該当する数値列の前後 200 文字以内に存在するか判定し、信頼度を高めます。
3. **重症度 (Severity) と一致アクション判定**: 一致したインスタンス数や加重スコアに基づき、Low, Medium, High, Critical の重症度レベルを確定し、設定されたアクションを呼び出します。

---

## ⚙ 動作シーケンス

Outbound メールが ESA 内で処理され、DLP 違反として判定される際のパケットおよび内部タスク処理シーケンスは以下の通りです。

1. **SMTP セッションの開始**: 内部メール サーバーから ESA の Outbound 側リスナ（例: OutboundInt）宛てに SMTP 接続が確立されます。
2. **Mail Policy の割り当て**: 送信者ドメインまたは送信元 IP（HAT RELAYLIST）に基づき、該当する Outbound Mail Policy（例: `DefaultOutbound` または `Executive_Outbound`）にメッセージがマッチします。
3. **DLP スキャン エンジンへの投入**: メッセージが DLP 処理ステージに到達すると、DLP エンジンは添付ファイルを解凍・パースして平文テキストを抽出します。
4. **規則照合と重症度計算**: 抽出データに対して「PCI-DSS Dictionary」が適用され、16桁の有効な Visa カード番号 3 件と近接ワード「CVV」を検出。重症度「High」と評価されます。
5. **DLP アクションの実行**:
   * **アタッチメント削除/暗号化**: メッセージに `X-ESA-DLP-Action` ヘッダーが付与され、アクションが `Encrypt` の場合は CRES 暗号化エンジンへ渡されます。
   * **Quarantine 配送**: アクションが `Quarantine` の場合、メッセージは `Policy Quarantine` に移動し、オリジナル宛先への外部送信は中断されます。
   * **通知生成**: 設定に基づき、送信者（`Sender Notification`）に DLP 違反の詳細（該当ポリシー名、検知数）を記載した自動通知メールが生成されます。
6. **ログ記録 (mail_logs)**: ESA の `mail_logs` に DLP 判定結果（Matched Policy, Action, Severity）が記録され、処理が完了します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において DLP (Data Loss Prevention) は、Content Security（ESA）領域の重要テーマです。単に DLP を有効化するだけでなく、特定要件（暗号化、Quarantine、ヘッダー挿入、送信者通知）との複合構成が頻出します。

### Blueprintで重要なポイント

* **Outbound Policy への制限適用**: DLP は Outbound Mail Policy 専用機能であるため、Inbound 宛てのトラフィックに対して設定を試みないこと。
* **CRES (Cisco Registered Envelope Service) / PXE 連携**: DLP 違反時に特定アクション（例: "Encrypt with CRES"）を選択させる問題が出題されます。
* **Severity (Critical, High, Medium, Low) ごとの異種アクション指定**: 例えば、Critical 重症度の場合は Drop、High の場合は Quarantine、Medium の場合は Encrypt と設定を分岐させる要件。
* **カスタム DLP 政策およびカスタムパターンの作成**: 事前定義ポリシーの適用に加え、特定のプロジェクトコード名や秘密保持契約（NDA）メタデータに基づくカスタム分類ルールの適用。

### ラボ試験で設定させられそうな内容

1. ESA WebUI / CLI (`dlpconfig`) を使用して DLP グローバル機能を有効化し、ライセンスキーがアクティブであることを確認する。
2. 事前定義 DLP ポリシー（例: `PCI-DSS` または `US Social Security Numbers`）を Outbound Mail Policy に適用し、Match 条件として特定スコア以上を指定する。
3. DLP 違反時のアクションとして、メッセージを Policy Quarantine (`DLP_Hold`) へ送出し、送信者へカスタムテキストを含む通知（Sender Notification）を発行する設定。
4. パスワード保護された ZIP などの暗号化添付ファイルが含まれ、DLP で解凍不可能な場合に、Content Filter と連動させて送出を遮断する設定。

### よくある設定ミス

* **DLP 機能をグローバルで無効のまま放置**: `dlpconfig` または GUI (`System Administration > Feature Keys` / `Mail Policies > Data Loss Prevention`) で DLP 有効化スイッチをオンにし忘れる。
* **Inbound Policy で DLP を探してしまう**: DLP 設定枠は Outbound Policy のみ存在するため、Inbound 側で設定しようとして混乱する。
* **Policy Quarantine 名の不一致**: DLP アクションで指定する Quarantine (例: `DLP_Quarantine`) が事前作成されておらず、メッセージの宛先迷子や不具合が発生する。
* **CRES 設定の不足**: 暗号化アクションを選択しているにもかかわらず、`Encryption Profiles` や CRES アカウント認証情報が構成されていない。


---

## 🛠 設定方法

Cisco ESA における DLP の GUI および CLI による設定手順を示します。

### 1. WebUI (GUI) による設定手順

#### Step 1: DLP グローバル有効化
1. `Mail Policies > Data Loss Prevention` へ移動します。
2. `Enable Data Loss Prevention Engine` をチェックし、`Submit` および `Commit Changes` をクリックします。

#### Step 2: カスタム/事前定義 DLP ポリシーの登録
1. `Mail Policies > DLP Policies` を開きます。
2. `Add DLP Policy` をクリックし、表示されるリスト（`PCI-DSS`, `HIPAA`, `Personal Identifiable Information` 等）から対象ポリシーを選択、または `Custom Policy` を作成します。
3. Severity スコアとアクションマッピングを設定します：
   * **Critical**: `Drop Message`
   * **High**: `Send to Policy Quarantine (DLP_Review)`
   * **Medium**: `Encrypt Message (CRES)`
   * **Low**: `Deliver with Subject Tag [DLP-Warning]`

#### Step 3: Outbound Mail Policy への DLP 適用
1. `Mail Policies > Outbound Mail Policies` を移動します。
2. 対象ポリシー（例: `DefaultOutbound`）の `DLP` カラムをクリックします。
3. `Enable DLP Scanning` を選択し、上記で作成した DLP ポリシーを追加・有効化して `Commit Changes` を実施します。

### 2. CLI による設定手順

```bash
! --- CLI による DLP グローバル有効化確認と Outbound Policy 設定 ---

! 1. DLP 機能のグローバル有効化
ESA1.local> dlpconfig

DLP is currently enabled.
Choose the operation you want to perform:
- DISABLE - Disable DLP engine
- EDIT - Edit DLP global settings
> edit

Enter global DLP settings for unidentified attachments:
1. Scan as plain text
2. Treat as unscannable
[1]> 2

! 2. Outbound Mail Policy への DLP 適用 (policyconfig)
ESA1.local> policyconfig

Choose the operation you want to perform:
1. Outbound Policies
2. Inbound Policies
> 1

Choose the policy you want to edit:
1. DefaultOutbound
> 1

Choose the feature to edit:
1. Anti-Spam
2. Anti-Virus
3. Advanced Malware Protection
4. Outbreak Filters
5. DLP
> 5

Enable DLP scanning for this policy? [Y]> Y
Select DLP policies to enable:
1. PCI_Data_Protection (Enabled)
2. Custom_Internal_Project (Enabled)
> 

! 変更の確定
ESA1.local> commit
```

---

## 🔍 検証コマンド

DLP の動作状態やログを確認するための主要コマンドを以下の表にまとめます。

| 目的 | コマンド |
| --- | --- |
| **DLP エンジン状態確認** | <code>dlpconfig</code> |
| **DLP ポリシー定義確認** | <code>dlppolicies</code> |
| **Mail Policy 適用確認** | <code>policyconfig</code> |
| **リアルタイム メール ログ監視** | <code>tail mail_logs</code> |
| **DLP 違反ログの抽出** | <code>grep "DLP" mail_logs</code> |
| **Quarantine メッセージ確認** | <code>quarantinecat -q DLP_Review</code> |
| **システム ステータス確認** | <code>statusdetail</code> |


## 🚨 トラブルシュート

DLP 導入・運用時に遭遇する代表的な障害と対処方法を表形式で整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **Outbound メールで DLP が適用されない** | グローバルで DLP が無効、または Outbound Policy で Enable になっていない。 | <code>dlpconfig</code> | グローバル設定および該当 Outbound Policy で DLP スキャンを有効化する。 |


| **暗号化添付ファイルが送信を通過してしまう** | パスワード保護 ZIP など DLP 解析不可能なファイルの処理が Pass に設定されている。 | <code>dlpconfig</code> | DLP グローバル設定の Unscannable アクションを Quarantine に変更するか、Content Filter でブロックする。 |
| **カード番号の誤検知 (False Positive) が頻発** | 近接語句チェック（Proximity）がオフ、またはルーンチェックが利用されていない。 | <code>dlppolicies</code> | 近接分析パラメータを有効化し、信頼度スコア (Confidence Threshold) の閾値を引き上げる。 |
| **暗号化（CRES）アクション実行時に配送エラーが発生** | CRES プロファイル未設定、または暗号化キー サーバー宛ての HTTPS (443) 通信が拒否されている。 | <code>tail mail_logs</code> | ESA から CRES クラウドへの Outbound 443 通信および Encryption Profile を確認する。 |
| **DLP 処理によりメール配送の遅延が発生** | 大容量ファイルや複雑な圧縮アーカイブの展開スキャンに時間がかかっている。 | <code>statusdetail</code> | DLP の最大スキャン ファイル サイズ上限を設定し、超える場合は Content Filter で隔離・事前制限する。 |


---

## ⚠ 制限事項

* **Inbound 不可**: DLP 機能は Outbound トラフィック専用であり、Inbound Mail Policy で適用することはできません。
* **暗号化添付ファイルの解析限界**: パスワードで保護された PDF/ZIP や未知の方式で暗号化されたデータ内部は DLP スキャンできません（非スキャン対象オブジェクトとしてフォールバック処理されます）。
* **画像 OCR 制限**: 一部の画像化された機密文書（スキャン画像）は、専用の OCR 拡張プラグインがない限り純粋なテキスト抽出では検知できません。

---

## 🔄 他技術との関連

* **Content Filters**: DLP アクション（ヘッダー追加など）に基づいて、後続の Content Filter で特定の Quarantine へ送出するなどのパイプライン連携が可能。
* **CRES (Cisco Registered Envelope Service)**: DLP で「Medium/High 違反」と判定された電子メールを自動的に PGP/S/MIME や Web ベースの CRES 封筒に変換して暗号化送信。
* **Policy Quarantine**: 機密漏洩の疑いがあるメッセージを管理者の承認キューに留め置き、手動レビューを可能にする。

---

## 🧩 比較表

### DLP vs Content Filters (ESA)

| 比較項目 | DLP (Data Loss Prevention) | Content Filters |
| --- | --- | --- |
| **主な目的** | 遵守・機密情報 (PCI/PII/IP) 漏洩防止 | メッセージ構造、ヘッダー、サイズ、拡張子制御 |
| **検知ロジック** | RSA Classifier、ルーンチェック、近接ワード、加重スコア | 単純なキーワード、RegEx、送信者/受信者、ファイル名 |
| **適用場所** | Outbound Mail Policy 専用 | Inbound / Outbound Mail Policy 双方向 |
| **事前定義辞書** | 100 以上の法規制テンプレート（PCI, GDPR 等）同梱 | 完全手動作成（カスタム構築） |

---

## 💡 ベストプラクティス

1. **二段階アクションの採用**: 軽度の疑い（スコア小）には CRES 自動暗号化を適用し、明確な違反（スコア大）には Policy Quarantine に隔離して管理者承認を必須とします。
2. **近接語句（Proximity）とルーンアルゴリズムの同時使用**: カード番号などの検出においては、16桁の数値パターン単体ではなく、「Card」「Visa」「CVV」などのキーワードが近接して存在する場合のみカウントするように設定して誤検知を排除します。
3. **パスワード保護ファイルのフォールバック設計**: DLP で解凍できない保護ファイルは `Unscannable_Quarantine` へ送出する Content Filter ルールを併用し、DLP の抜け道を防止します。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: PCI-DSS クレジットカード番号の検出と CRES 自動暗号化送信

#### 問題
組織から社外へ送信される電子メールにクレジットカード番号が含まれている場合、メールをブロックせず、自動的に Cisco CRES で暗号化して外部へ安全に送信する DLP 構成を構築しなさい。

#### 要件
* DLP ポリシー名 `PCI_Card_Policy` を作成し、`PCI-DSS` 辞書ルールを有効化すること。
* 重症度 `Medium` 以上の場合、アクションとして `Encrypt with CRES (Profile: CRES_Encrypt)` を実行すること。
* `DefaultOutbound` Mail Policy に上記 DLP ポリシーを適用すること。

#### 設定例

```bash
! --- 1. Encryption Profile の確認/設定 ---
ESA1.local> encryptionconfig

Choose the operation you want to perform:
- PROFILE - Manage encryption profiles
> profile

Name of profile: CRES_Encrypt
Engine: CRES
CRES User Key: Key12345
...

! --- 2. DLP ポリシーの作成 ---
ESA1.local> dlppolicies

Choose the operation you want to perform:
- NEW - Create a new DLP policy
> new

Enter policy name: PCI_Card_Policy
Select dictionaries to include:
1. PCI-DSS (Payment Card Industry Data Security Standard)
Choose option: 1

Set Severity Actions:
- Critical: Encrypt (Profile: CRES_Encrypt)
- High: Encrypt (Profile: CRES_Encrypt)
- Medium: Encrypt (Profile: CRES_Encrypt)
- Low: Pass

! --- 3. Outbound Policy への適用 ---
ESA1.local> policyconfig
> 1 (Outbound Policies)
> 1 (DefaultOutbound)
> 5 (DLP)
Enable DLP scanning? [Y]> Y
Select DLP Policy: PCI_Card_Policy

ESA1.local> commit
```

#### 検証方法
1. テスト送信端末から外部アドレスへ「Visa 4532xxxxxx」と記載したメールを送信。
2. ESA CLI にて `grep "DLP" mail_logs` を実行。
3. `DLP match: PCI_Card_Policy (Severity: High)` および `Encrypted using profile CRES_Encrypt` のログ出力を確認。

---

### サンプル 2: マイナンバー (PII) の外部送信検知と Policy Quarantine 隔離

#### 問題
日本のマイナンバー（12桁の個人番号）が含まれるメッセージが外部宛てに送信された場合、メッセージを直ちに阻止し、レビュー用隔離キュー `PII_Quarantine` に保管しなさい。

#### 要件
* Policy Quarantine `PII_Quarantine` を作成すること。
* カスタム DLP ポリシー `Japan_PII_Policy` を作成し、12桁の数字パターンにマッチさせること。
* マッチした場合、アクション `Send to Policy Quarantine (PII_Quarantine)` を適用すること。

#### 設定例

```bash
! --- 1. Policy Quarantine の作成 ---
ESA1.local> quarantineconfig
> new
Enter quarantine name: PII_Quarantine
Retention period: 7 days

! --- 2. カスタム DLP ポリシー作成 ---
ESA1.local> dlppolicies
> new
Enter policy name: Japan_PII_Policy
Select custom dictionary or pattern: Japan_MyNumber_Pattern

Set Severity Actions:
- Critical: Send to Policy Quarantine (PII_Quarantine)
- High: Send to Policy Quarantine (PII_Quarantine)
- Medium: Send to Policy Quarantine (PII_Quarantine)
- Low: Pass

! --- 3. Outbound Mail Policy 適用 ---
ESA1.local> policyconfig
> 1 (Outbound) > 1 (DefaultOutbound) > 5 (DLP)
Enable DLP? [Y]> Y
Select DLP Policy: Japan_PII_Policy

ESA1.local> commit
```

#### 検証方法
1. 12桁のテストマイナンバーを記載したメールを社外宛に送信。
2. `quarantinecat -q PII_Quarantine` を実行し、メッセージが隔離されていることを確認。

---

### サンプル 3: 近接ワード (Proximity) とルーンアルゴリズムによる誤検知防止ルール

#### 問題
16桁の数値が単に記載されているだけではマッチさせず、前後 200 文字以内に「Card」「Visa」「CVV」「Expiration」などのキーワードが存在し、かつルーンチェックを通過した有効なカード番号のみを検出するルールを構成しなさい。

#### 要件
* DLP ポリシー `Strict_CreditCard_Check` を構築すること。
* ルーンアルゴリズム検証 (Luhn Check) を有効化すること。
* 近接語句距離 (Proximity Limit) を 200 文字に指定すること。

#### 設定例

```bash
! --- DLP ポリシーのチューニング ---
ESA1.local> dlppolicies
> edit
Select Policy: Strict_CreditCard_Check
Edit Classifier: Credit_Card_Classifier

Enable Luhn Algorithm Validation? [Y]> Y
Enable Proximity Analysis? [Y]> Y
Set Proximity Distance (bytes/chars) [200]> 200
Add Proximity Keywords: Card, Visa, Mastercard, CVV, Expiration

ESA1.local> commit
```

#### 検証方法
1. 「1234-5678-9012-3456」（無効な番号・キーワードなし）を送信 → 通過することを確認。
2. 「Visa Card Number: 4532-xxxx-xxxx-xxxx CVV: 123」（有効番号・キーワードあり）を送信 → DLP マッチすることを確認。

---

### サンプル 4: 重症度 (Severity) に応じた段階的アクション設定

#### 問題
機密情報の漏洩件数（スコア）に応じて、Critical・High・Medium・Low の各重症度で異なる修復アクションを実行するマルチレベル DLP ポリシーを構成しなさい。

#### 要件
* DLP ポリシー名 `MultiLevel_DLP` を作成すること。
* アクション定義:
  * **Critical (スコア 80+)**: Drop Message
  * **High (スコア 50-79)**: Send to Policy Quarantine (`DLP_High_Risk`)
  * **Medium (スコア 20-49)**: Encrypt with CRES
  * **Low (スコア 1-19)**: Deliver with Subject Prefix `[DLP-Warning]`

#### 設定例

```bash
! --- 多重アクション DLP ポリシーの定義 ---
ESA1.local> dlppolicies
> edit
Select Policy: MultiLevel_DLP

Configure Severity Thresholds & Actions:
- Critical Threshold (80): Drop
- High Threshold (50): Quarantine (DLP_High_Risk)
- Medium Threshold (20): Encrypt (CRES_Profile)
- Low Threshold (1): Modify Subject (Prefix: [DLP-Warning])

ESA1.local> commit
```

#### 検証方法
1. 1件のカード番号記載メールを送信 → 件名に `[DLP-Warning]` が付与されて送信されることを確認。
2. 10件のカード番号記載メールを送信 → `CRES` で暗号化されることを確認。
3. 50件以上のカード番号記載メールを送信 → `Drop` されることを確認。

---

### サンプル 5: カスタム DLP 分類辞書 (Custom DLP Policy) による秘密プロジェクト名検出

#### 問題
自社の社外秘プロジェクトコード「Project-Titan」および「Secret-Algorithm」が含まれるテキストや文書が送信された場合、即座にメッセージをドロップし、セキュリティ管理者に通知する DLP ルールを作成しなさい。

#### 要件
* カスタム分類辞書 `Custom_IP_Dictionary` を作成し、キーワード `Project-Titan`, `Secret-Algorithm` を追加すること。
* カスタム DLP ポリシー `IP_Protection_Policy` に組み込み、アクションを `Drop` および `Notify Admin` に設定すること。

#### 設定例

```bash
! --- カスタム辞書および DLP ポリシーの作成 ---
ESA1.local> dlpdictionaries
> new
Name: Custom_IP_Dictionary
Add Term: Project-Titan (Weight: 50)
Add Term: Secret-Algorithm (Weight: 50)

ESA1.local> dlppolicies
> new
Name: IP_Protection_Policy
Add Dictionary: Custom_IP_Dictionary
Severity Action (Score >= 50): Drop & Notify (admin@corp.local)

ESA1.local> policyconfig
> 1 (Outbound) > 1 (DefaultOutbound) > 5 (DLP)
Enable Policy: IP_Protection_Policy

ESA1.local> commit
```

#### 検証方法
1. 本文に「Project-Titan status report」と記載して外部へ送信。
2. メッセージがドロップされ、`admin@corp.local` へ通知メールが届くことを確認。


---

### サンプル 6: パスワード保護添付ファイル (Unscannable) のフォールバック処理と隔離

#### 問題
パスワード保護された ZIP や暗号化 PDF など、DLP エンジンで解凍・テキストスキャンが不可能な添付ファイルが検出された場合、外部への直接送信を阻止し、確認用隔離キュー `Unscannable_Hold` に送出しなさい。

#### 要件
* DLP グローバル設定にて、解凍不可オブジェクトの扱いを `Treat as Unscannable` に設定すること。
* Content Filter ルール `Catch_Unscannable_DLP` を作成し、Unscannable フラグにマッチした場合は `Policy Quarantine (Unscannable_Hold)` へ送出すること。

#### 設定例

```bash
! --- 1. DLP グローバル設定 ---
ESA1.local> dlpconfig
> edit
Unidentified attachments action: Treat as unscannable

! --- 2. Content Filter による捕獲設定 ---
ESA1.local> contentfilter
> new
Name: Catch_Unscannable_DLP
Condition: Message Body or Attachment > Attachment Unscannable
Action: Quarantine (Unscannable_Hold)

! --- 3. Outbound Mail Policy へ適用 ---
ESA1.local> policyconfig
> 1 (Outbound) > 1 (DefaultOutbound) > 6 (Content Filters)
Enable Content Filter: Catch_Unscannable_DLP

ESA1.local> commit
```

#### 検証方法
1. パスワードで保護した `encrypted.zip` を添付して外部へ送信。
2. ESA ログに `Attachment Unscannable matched: Catch_Unscannable_DLP` および `Quarantined to Unscannable_Hold` が表示されることを確認。

---

### サンプル 7: 特定送信者グループ (Executive_Outbound) への専用 DLP ポリシー適用

#### 問題
役員メンバー（`executives@corp.local`）からのアウトバウンド トラフィックに対して、一般社員よりも厳格な DLP ポリシー `Executive_Strict_DLP`（社内機密コード、役員個人情報保護）を個別適用しなさい。

#### 要件
* Outbound Mail Policy `Executive_Policy` を作成し、送信者 `executives@corp.local` にマッチさせること。
* `Executive_Policy` 内で DLP スキャンを有効化し、専用 DLP ポリシー `Executive_Strict_DLP` を選択すること。

#### 設定例

```bash
! --- 送信者限定 Outbound Policy と DLP 連携 ---
ESA1.local> policyconfig
> 1 (Outbound Policies)
> new
Policy Name: Executive_Policy
Add Senders: executives@corp.local

Edit Policy: Executive_Policy
Select Feature: DLP
Enable DLP? [Y]> Y
Select DLP Policy: Executive_Strict_DLP

ESA1.local> commit
```

#### 検証方法
1. `executives@corp.local` から送信されたメールが `Executive_Policy` にマッチして `Executive_Strict_DLP` スキャンが実行されることを検証。
2. 一般ユーザー `user1@corp.local` からのメールは `DefaultOutbound` にマッチすることを確認。

---

### サンプル 8: 送信者へのカスタマイズ違反通知 (Sender Notification) 発行

#### 問題
DLP ポリシーに違反してメッセージが暗号化または隔離された際、送信元ユーザーに対し「どの機密情報条件に一致したか」の概要とコンプライアンス ガイドラインを含むカスタマイズ通知メールを自動送信しなさい。

#### 要件
* カスタム通知テンプレート `DLP_Violation_Notice` を作成すること。
* DLP アクション設定にて `Notify Sender` を有効化し、上記通知テンプレートを指定すること。

#### 設定例

```bash
! --- カスタム通知テンプレートと DLP 連携 ---
ESA1.local> notificationconfig
> new
Name: DLP_Violation_Notice
Subject: [SECURITY NOTICE] Your email triggered a Data Loss Prevention rule
Body:
"Dear $sender,

Your email with subject '$subject' was held or encrypted because it contained
data matching corporate DLP policy ($matched_dlp_policy).
Please review the Security Policy Guide or contact sec-ops@corp.local."

ESA1.local> dlppolicies
> edit > Policy: PCI_Card_Policy
Actions > Enable Sender Notification > Select Template: DLP_Violation_Notice

ESA1.local> commit
```

#### 検証方法
1. 機密情報を記載してメール送信。
2. 送信者の受信トレイに上記カスタム件名・本文の通知メールが即座に送動届くことを確認。

---

### サンプル 9: DLP 違反メッセージへの `X-DLP-Violation` カスタムヘッダー挿入と Content Filter 連携

#### 問題
DLP で軽微な機密違反が検出された場合、メールを破棄せずメッセージ ヘッダーに `X-DLP-Violation: Flagged-Low` を挿入し、後続の Content Filter で件名に `[DLP-Reviewed]` タグを付与して正常送信しなさい。

#### 要件
* DLP ポリシー `Low_Severity_Policy` のアクションにて `Add Header: X-DLP-Violation: Flagged-Low` を指定すること。
* Outbound Content Filter `Add_Subject_Tag` にて上記ヘッダーの存在を条件とし、件名変更アクションを実行すること。

#### 設定例

```bash
! --- 1. DLP アクションでヘッダー挿入 ---
ESA1.local> dlppolicies
> edit > Policy: Low_Severity_Policy
Severity Low Action: Add Custom Header (Name: X-DLP-Violation, Value: Flagged-Low)

! --- 2. Content Filter でヘッダー検出と件名修復 ---
ESA1.local> contentfilter
> new
Name: Add_Subject_Tag
Condition: Other Header > Header Name: X-DLP-Violation, Value: Flagged-Low
Action: Strip/Add Subject Prefix ([DLP-Reviewed])

ESA1.local> policyconfig
> 1 (Outbound) > 1 (DefaultOutbound) > 6 (Content Filters)
Enable Content Filter: Add_Subject_Tag

ESA1.local> commit
```

#### 検証方法
1. 軽微なパターンの一致するメールを送信。
2. 受信側メールのヘッダーに `X-DLP-Violation` が存在し、件名が `[DLP-Reviewed] (元の件名)` に変更されていることを確認。

---

### サンプル 10: DLP スキャンと CRES Encryption Profile の完全統合構成

#### 問題
クレジットカード情報を含むメールが検出された場合、Cisco CRES (Cisco Registered Envelope Service) の大容量暗号化プロファイル `CRES_Max_Security` を呼び出してメッセージ全体を暗号化封筒として保護し、安全に外部へ配送しなさい。

#### 要件
* CRES Encryption Profile `CRES_Max_Security` が有効であること。
* DLP ポリシー `PCI_Mandatory_Encrypt` で判定されたメッセージをすべて `CRES_Max_Security` プロファイル経由で暗号化して送信すること。

#### 設定例

```bash
! --- 1. Encryption Profile の作成確認 ---
ESA1.local> encryptionconfig
> profile > new
Profile Name: CRES_Max_Security
Encryption Engine: CRES
Document Type: HTML Envelope
Remember Credentials: Disabled

! --- 2. DLP ポリシーヘの暗号化プロファイル割当 ---
ESA1.local> dlppolicies
> edit > Policy: PCI_Mandatory_Encrypt
Severity Actions (Critical, High, Medium):
- Action: Encrypt Message
- Select Profile: CRES_Max_Security

ESA1.local> policyconfig
> 1 (Outbound) > 1 (DefaultOutbound) > 5 (DLP)
Enable Policy: PCI_Mandatory_Encrypt

ESA1.local> commit
```

#### 検証方法
1. カード情報入りのメールを外部アドレスへ送信。
2. 受信者が `.html` 添付ファイル（Cisco Registered Envelope）として暗号化メールを受信し、認証後に復号・閲覧できることを確認。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を意識した実践的な想定問題と詳細解説を掲載します。

---

### 問題 1 (コンフィグ読解・動作判断)

以下の ESA コンフィグレーション抜粋において、内部ユーザーから外部宛てに送信されたメールが `PCI_DLP_Policy` にマッチし、重症度が `High` と判定された場合のメッセージの最終挙動として正しいものを 1 つ選びなさい。

```text
DLP Policy: PCI_DLP_Policy
  Classifier: PCI-DSS (Enabled)
  Severity Actions:
    Critical: Drop
    High: Encrypt (Profile: CRES_Corporate)
    Medium: Send to Quarantine (Policy_Review)
    Low: Pass

Outbound Mail Policy: DefaultOutbound
  Sender: ALL
  Recipient: ALL
  DLP Scanning: Enabled (Policy: PCI_DLP_Policy)
  Content Filters: Enabled (Filter: Flag_Outbound)

Content Filter: Flag_Outbound
  Condition: Message Body contains "CONFIDENTIAL"
  Action: Send to Quarantine (Filter_Hold)
```

1. メッセージは即座にドロップされる。
2. メッセージは CRES で暗号化され、外部宛てにそのまま配送される（後続の Content Filter の判定に関わらず）。
3. メッセージは CRES で暗号化された後、さらに本文に "CONFIDENTIAL" が含まれている場合は `Filter_Hold` クアランティンへ送出される。
4. メッセージは `Policy_Review` クアランティンへ移動し、配送が停止する。

#### 解答・解説
**正解: 3**

* **解説**: ESA のアウトバウンド処理パイプラインにおいて、DLP アクションが `Encrypt` の場合、メッセージには暗号化フラグが付与されますが、メッセージ処理自体はそのステージで即座に打ち切られず、後続の Content Filter スキャンへと継続します。そのため、本文に "CONFIDENTIAL" が含まれていれば `Flag_Outbound` フィルターにもマッチし、暗号化フラグが保持された状態で `Filter_Hold` クアランティンへ隔離されます。

---

### 問題 2 (トラブルシューティング)

管理者から「送信した暗号化 ZIP 添付ファイル（パスワード保護）付きのメールが DLP を通過して外部へ届いてしまう」との報告がありました。DLP エンジンで解凍できない暗号化添付ファイルを強制的に隔離・阻止するための設定変更として最も適切なものを 1 つ選びなさい。

1. Inbound Mail Policy に DLP スキャンを追加し、暗号化ファイルを拒否する。
2. `dlpconfig` コマンドで `Unidentified Attachments` の扱いを `Treat as Unscannable` に変更し、無効化添付ファイルを検知する Content Filter で Quarantine 送出アクションを構成する。
3. DLP ポリシー内の RSA Classifier で「Password」という単語の重みを 100 に変更する。
4. HAT (Host Access Table) で RELAYLIST の接続制限パラメータを強化する。

#### 解答・解説
**正解: 2**

* **解説**: パスワードで保護された ZIP ファイル等は DLP エンジン内部で解凍できないため、デフォルト（Plain Text として透過）のままだと DLP チェックをそのまま通過してしまいます。`dlpconfig` にて解凍不可ファイルを `Unscannable` として扱うように指定し、ESA の Content Filter で `Attachment Unscannable` 条件を使って `Quarantine` に送出するのが正解です。


---

### 問題 3 (Design / アーキテクチャ)

マルチナショナル企業において、EU 域内と米国域内の各拠点で遵守すべきデータ保護規制（GDPR および HIPAA）が異なる場合、ESA 上で最適な DLP デザインを実現する構成方法はどれか。

1. 単一の Outbound Mail Policy に対し、GDPR と HIPAA の全辞書を同時に有効化した単一の DLP ポリシーを割り当てる。
2. 送信者の所属ドメイン（例: `@eu.corp.com` および `@us.corp.com`）ごとに別々の Outbound Mail Policy を作成し、それぞれに GDPR 専用および HIPAA 専用の DLP ポリシーを個別に割り当てる。
3. Inbound Mail Policy にて受信者アドレスに基づいて DLP スキャンを分岐させる。
4. CRES クラウド側で送信国を自動判定してポリシーを適用させる。

#### 解答・解説
**正解: 2**

* **解説**: DLP スキャンは Outbound Mail Policy 単位で割り当てられます。地域や送信者グループ（@eu.corp.com と @us.corp.com）ごとに Outbound Policy を分割し、それぞれに適合する地域専用 DLP ポリシー（GDPR 用、HIPAA 用）を適用するのが最小限の誤検知と最適な運用のためのデザインベストプラクティスです。

---

### 問題 4 (実装・コンフィグレーション)

DLP ポリシー違反時に、送信者に不適切なメールが送信された旨を通知したい。ESA で送信者通知（Sender Notification）を構成する際、設定が必要なコンポーネントの組み合わせとして正しいものを 1 つ選びなさい。

1. `quarantineconfig` で作成した通知ルールと Inbound Mail Policy。
2. `notificationconfig` で作成したメッセージ テンプレートと、DLP ポリシー内の `Actions > Notify Sender` 設定。
3. `dlpdictionaries` で登録したメッセージ文面と HAT RELAYLIST。
4. CRES Encryption Profile 内の Notification スイッチ。

#### 解答・解説
**正解: 2**

* **解説**: ESA では、`notificationconfig` CLI（または GUI `System Administration > Notification Templates`）にて送信者へ送るカスタマイズ通知文章のテンプレートを作成し、それを DLP ポリシーの重症度別アクション（Actions）内にある `Notify Sender` オプションで選択・紐付けることで通知が動作します。


---

### 問題 5 (Troubleshooting / ログ分析)

`mail_logs` において以下のログが出力されました。このログが意味する現象として正しい説明を選びなさい。

```text
Info: MID 4501 DLP match 'PCI_Data_Policy' severity 'High' (Score: 65)
Info: MID 4501 matched DLP action 'Encrypt' profile 'CRES_Default'
Info: MID 4501 Outending SMTP Message to CRES engine failed: Connection Refused
```

1. DLP エンジンが重症度 High の違反を検出したが、CRES 鍵サーバー宛ての通信が拒否されたため、暗号化処理が失敗した。
2. DLP スキャン中に CPU オーバーロードが発生し、メッセージがドロップされた。
3. メッセージが Inbound 宛てであったため、DLP スキャンがキャンセルされた。
4. CRES 登録ユーザーが存在しないため、送信者がブロックされた。

#### 解答・解説
**正解: 1**

* **解説**: ログの1行目と2行目より、MID 4501 は `PCI_Data_Policy` にマッチし（重症度 High、スコア 65）、`CRES_Default` プロファイルによる暗号化アクションが選択されています。しかし3行目で Connection Refused と出力されており、ESA から CRES 鍵サーバー（または暗号化処理プロキシ）への通信が拒否されて暗号化処理が失敗したことを示しています。


---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の一覧です。

* Cisco Secure Email Appliance Configuration Guides
* Cisco ESA User Guide - Data Loss Prevention Chapter
* Cisco Secure Email DLP Policy Dictionary Reference Note
* Cisco Live BRKSEC-2101 - Advanced Email Security with Cisco ESA
* Cisco Registered Envelope Service (CRES) Configuration Example

---

## 📝 **補足（Notes）**

* **Outbound 専用の徹底**: ラボ試験の緊張下で Inbound Mail Policy に DLP を探そうとして時間を浪費しないよう、DLP は Outbound 専用という原則を意識してください。
* **暗号化プロファイル依存関係**: CRES 暗号化アクションをテストする際は、あらかじめ Encryption Profiles が作成され、鍵サーバー宛て Outbound ポート (HTTPS 443 / SMTP) が通信可能であることを確認してください。
* **Quarantine 名の事前作成**: DLP アクションで Quarantine を選ぶ問題では、アクション設定画面に入る前に Policy Quarantines 画面で指定された名前のクアランティンを作成しておくことがトラブルを防ぐコツです。


