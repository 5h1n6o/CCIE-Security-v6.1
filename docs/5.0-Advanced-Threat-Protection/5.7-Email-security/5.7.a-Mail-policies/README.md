---
layout: default
title: 5.7.a-Mail-policies
nav_order: 1
parent: 5.7-Email-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.7.a Mail policies

Cisco Secure Email Appliance (旧 ESA / AsyncOS) における **Mail Policies (メールポリシー)** は、受信メール (Incoming Mail Policies) および送信メール (Outgoing Mail Policies) に対して、スパム対策、ウイルス対策、マルウェア防御 (AMP)、アウトブレイクフィルター、コンテンツフィルター、およびデータ損失防止 (DLP) などのセキュリティエンジンをどのように適用するかを制御する中央処理エンジンです。

---

## 📘 概要

Cisco Secure Email Appliance (ESA) の Workqueue (ワークキュー) 内で実行される Mail Policies は、SMTP 接続確立およびメッセージ受信 (HAT / RAT / 宛先検証) の後に適用されるポリシー適用フレームワークです。

### 機能概要

* **Incoming Mail Policies (受信メールポリシー)**: 送信者 (Sender) や受信者 (Recipient) のアドレス、ドメイン、ネットワークグループに基づいてメッセージを分類し、Anti-Spam、Anti-Virus、Advanced Malware Protection (AMP)、Outbreak Filters、および Content Filters の各セキュリティ検査モジュールを個別に適用・動作調整します。
* **Outgoing Mail Policies (送信メールポリシー)**: 内部ネットワークから外部へ送信されるメールに対して分類を行い、DLP (Data Loss Prevention)、Anti-Virus、AMP、Content Filters、および CRES / Envelope Encryption (メール暗号化) を適用して、企業機密情報の漏洩防御とコンプライアンスの徹底を図ります。
* **Policy Matching Engine (ポリシーマッチングエンジン)**: 上から順に評価される階層型ルールベースであり、送信者 (Senders)、受信者 (Recipients)、および LDAP / AD グループメンバーシップの組み合わせにより最も具体的なポリシーが最初にマッチします。

### 利用目的

1. **多層防御セキュリティの制御**: メッセージの属性（送信元、送信先、ユーザー属性）ごとに、スパム判定スレッショルドやウイルススキャン動作、ファイル解析ポリシーをきめ細かく個別にカスタマイズします。
2. **情報漏洩防止とコンプライアンスの遵守**: 送信メールに対して DLP スキャニングや自動暗号化 (Cisco Registered Envelope Service: CRES / Cisco Secure Email Encryption) を適用し、規制遵守 (PCI-DSS、GDPR、個人情報保護法等) を実現します。
3. **特定部門・ユーザーへの例外処理適用**: 役員、セキュリティ担当者、コールセンターなど、部門ごとに異なるセキュリティ検査基準や添付ファイル制限ポリシーを動的に割り当てます。

### どのような場面で利用するか

* **特定の外部パートナーからの添付ファイル無害化回避**: 信頼できる特定パートナーからの特定の拡張子付き添付ファイルを、ウイルス検査・AMPスキャンを維持しつつコンテンツフィルターによる一括ブロックから除外する場合。
* **役員 (VIP) 宛てスパム判定の厳格化**: 一般社員用ポリシーと分け、VIP宛てメールに対してスパム判定スレッショルドを厳格化し、Suspect Spam を専用クアランティンへ自動分離する場合。
* **マイナンバーやクレジットカード番号を含む送信メールの自動暗号化**: Outbound Mail Policy において DLP 条件を検知した際、メッセージを暗号化ガバナンスエンジンへリダイレクトして自動暗号化送信させる場合。

---

## 🔑 要点

Cisco Secure Email Appliance における Mail Policies の主要機能と設計上の要点を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | 送信者・受信者・LDAPグループによる一括マッチング。Anti-Spam、Anti-Virus、AMP、Outbreak Filters、Content Filters、DLP のエンジン統合制御。 |
| **用途** | インバウンド脅威（スパム、マルウェア、フィッシング）の防御、アウトバウンド情報漏洩防止 (DLP) およびメール暗号化の適用。 |
| **メリット** | グローバル設定とは独立したユーザー/部門別セキュリティレベルの適用。同一 Workqueue 内での効率的なパイプライン処理。 |
| **デメリット** | ポリシー数や複雑な Regex コンテンツフィルターの増大に伴う CPU/メモリ負荷の増加およびメッセージ処理遅延。 |
| **対応機種** | Cisco Secure Email Appliance (C195, C395, C695, C695X, C100V, C300V, C600V) 全モデル、AsyncOS for Email Security。 |
| **制限事項** | 1つのメッセージに対してマッチする Mail Policy は最終的に1つのみ（最初のマッチで確定）。ただし複数の受信者が存在する場合、メッセージ分割 (Message Splintering) が発生。 |
| **設計上の注意点** | 最も具体的なルール (特定ユーザー/ドメイン) を上位に配置し、Default Policy を最下位に配置するルール順序設計。メッセージ分割によるリソース消費の最適化。 |

---

## 🏗 動作原理

Mail Policies は ESA のメッセージ処理パイプラインにおいて、SMTP 受信フェーズ (HAT/RAT) と SMTP 送信/配信フェーズの間に位置する **Workqueue (ワークキュー)** 内で処理されます。

```text
[ Client Connection ]
        ↓
  [ HAT / Listener ]  <-- Connection Level Filtering (IP Reputation / SenderBase / SBRS)
        ↓
  [ RAT / Envelope ]  <-- Relay / Recipient Validation (SMTP Envelope RCPT TO)
        ↓
+-----------------------------------------------------------------------------------+
| Workqueue (Mail Policies Engine)                                                  |
|                                                                                   |
| 1. Policy Matching (Sender / Recipient / LDAP Group)                              |
|    └─> Message Splintering (必要に応じて受信者ごとにメッセージを分離)              |
|                                                                                   |
| 2. Anti-Spam Engine (CASE / IPAS)                                                 |
|                                                                                   |
| 3. Anti-Virus Engine (Sophos / McAfee)                                            |
|                                                                                   |
| 4. Advanced Malware Protection (AMP - File Reputation / File Analysis)            |
|                                                                                   |
| 5. Outbreak Filters (Threat Intelligence / URL Rewriting)                         |
|                                                                                   |
| 6. Content Filters (Incoming / Outbound Rules)                                    |
|                                                                                   |
| 7. DLP Engine (Data Loss Prevention - Outbound Only)                              |
+-----------------------------------------------------------------------------------+
        ↓
[ Delivery Engine ]  <-- Quarantine / Bounce / Encrypt / Deliver (SMTP)
```

### メッセージ分割 (Message Splintering / Message Split) のメカニズム

1 つの SMTP トランザクションで複数の受信者 (例: `userA@company.com` と `userB@company.com`) が指定されており、それぞれの受信者が異なる Incoming Mail Policy にマッチした場合、ESA は同一メッセージのコピーを内部的に生成します。これを **Message Splintering (メッセージ分割)** と呼びます。

* **動作**: `userA` 用のポリシー（厳格なスパムブロック）と `userB` 用のポリシー（一般的なフィルタリング）で異なるアクション（例: 配信 vs クアランティン）が指定された場合、メッセージは分離され、それぞれのポリシーに従って個別に Workqueue を通過・処理されます。
* **影響**: 受信者の数やポリシー設定の複雑さに比例して Workqueue 内のメッセージ数が増加するため、CPU およびディスク I/O への負荷を考慮した設計が必要です。

---

## ⚙ 動作シーケンス

パケットおよびメッセージが Mail Policies 内でどのように順序立てて処理されるかを詳細に説明します。

1. **メッセージの Workqueue 投入**: HAT (Host Access Table) および RAT (Recipient Access Table) で受け入れが許可されたメッセージは、Workqueue へ投入されます。
2. **送信者・受信者・グループのマッチング**: 
   * 送信者アドレス (`MAIL FROM` または `Header From`)、受信者アドレス (`RCPT TO`)、あるいは LDAP サーバー問い合わせによって得られた LDAP Group 属性と、Mail Policies のリストを上から順に照合します。
   * マッチした最初の Incoming/Outgoing Mail Policy が適用されます。複数受信者で異なるポリシーにマッチした場合は Message Splintering が実行されます。
3. **Anti-Spam スキャン (インバウンド)**:
   * CASE (Cisco Advanced Spam Engine) がメッセージを解析し、Spam Score (0〜100) を算出します。
   * スレッショルド設定に基づき、`Positively Identified Spam` (確実なスパム) または `Suspect Spam` (スパムの疑い) として判定された場合、設定されたアクション (Drop、Modify Subject、Add Header、Deliver to Spam Quarantine) を実行します。
4. **Anti-Virus スキャン**:
   * Sophos または McAfee エンジンがウイルス定義ファイルに基づきスキャンを実行します。
   * ウイルス検知時、Encrypted/Unscannable 時のアクション (Drop、Quarantine、Strip Attachment、Modify Subject) を適用します。
5. **AMP (Advanced Malware Protection) 解析**:
   * 添付ファイルの SHA-256 ハッシュ値を生成し、AMP Cloud (Cisco Talos) へ問い合わせます。
   * マルウェア判定時: 設定されたポリシー (Drop、Quarantine) を実行。
   * 未知のファイル判定時: 設定に応じて Threat Grid Cloud (サンドボックス) へファイルを自動送信 (File Analysis)。
6. **Outbreak Filters 評価**:
   * 未定義のゼロデイ脅威やフィッシング URL を検出します。
   * 脅威レベルに応じてメッセージを追跡クアランティン (Outbreak Quarantine) に一時保留するか、メッセージ内の悪意ある URL を安全なプロキシ URL (Cisco Umbrella / Outbreak Rewritten URL) へ書き換えます。
7. **Content Filters (コンテンツフィルター) 評価**:
   * 管理者が定義したカスタマイズルール (文字コード、特定の件名、キーワード、ファイル種別、ファイルサイズ、ヘッダーの有無等) を順次評価します。
   * 条件にマッチした場合、Drop、Bounce、Quarantine、Add Header、Modify Recipient、Encrypt などのアクションを実行します。
8. **DLP スキャン (アウトバウンド)**:
   * Outgoing Mail Policy の場合、DLP エンジンが機密情報 (クレジットカード番号、SSN、各種コンプライアンス辞書) を検出します。
   * マッチ時に Encrypt (CRES/PXM)、Block、Quarantine、Notify などのアクションを実行します。
9. **配信 (Delivery Engine)**:
   * すべてのセキュリティチェックを通過したメッセージは、Destination Control に従い宛先 MX サーバーへ SMTP 配信されます。

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において Mail Policies は Content Security 分野の必須設定項目であり、複雑な条件指定や例外処理の構築が要求されます。

### Blueprintで重要なポイント

* **Policy Order と Priority の概念**: Mail Policies は上から順に評価され、最初のマッチで停止します。特定ドメイン・送信者用のポリシーを必ずデフォルトポリシーより上に配置する必要があります。
* **User/Group ベースのポリシー分岐**: Active Directory / LDAP と連携し、特定 AD グループ (`CN=VIP_Group,OU=Groups,DC=corp,DC=local`) のユーザー宛てメールのみ別の Incoming Mail Policy を適用させる設定。
* **各セキュリティエンジンの個別の有効化/無効化**: ポリシー毎に Anti-Spam、Anti-Virus、AMP、Outbreak Filters を「Enable/Disable/Use Global」から正しく選択すること。
* **Custom Mail Handling Actions**:
  * スパム判定時の件名タグ挿入 (`[SPAM]`) および Header 追加 (`X-Spam-Header: True`)。
  * ウイルス検知時の添付ファイル削除 (Strip) と代替テキスト (`.txt`) の自動挿入。
  * Content Filter と組み合わせた通知メール (Notification) 発行および Quarantine 転送。

### よくある設定ミス・落とし穴

1. **Policy Matching の順序ミス**: 一般的な Default Policy を最上位に置いてしまい、その下に作成した特定ドメイン向けポリシーが一切評価されない。
2. **LDAP Group 条件での属性不一致**: LDAP Server 設定で指定した Group Attribute (例: `memberOf` や `sAMAccountName`) と、Mail Policy 内で選択した Group 名が一致しておらずポリシーにヒットしない。
3. **コンテンツフィルターの適用漏れ**: Content Filter ルールを作成しただけで、Incoming/Outgoing Mail Policies の `Content Filters` カラムで作成したルールを有効化 (Enable) し忘れる。
4. **Message Splintering に対する理解不足**: 複数宛先メールで特定ユーザーのみコンテンツフィルターで Drop した場合、他のユーザー宛てメールまで消失したと誤認する（分割されて正常に配信されているか `mail_logs` で確認が必要）。

### showコマンドおよびログ読解のポイント

* **`mail_logs` の追跡**: メッセージ MID (Message ID) および ICID (Incoming Connection ID) をキーとして、どの Policy にマッチしたか、どのセキュリティエンジンで何のアクションが実行されたかを確認する。
  * `Policy Default Match` / `Policy <Custom_Name> Match`
  * `MID 1234 matched policy Custom_Policy for size 1024 bytes`
  * `MID 1234 antispam positive spam verdict POSITIVE`

---

## 🛠 設定方法

AsyncOS WebUI および CLI での配置と基本設定手順を示します。

### 1. WebUI (GUI) での Incoming Mail Policy 追加手順

1. **Mail Policies** > **Incoming Mail Policies** を開きます。
2. **Add Policy...** をクリックします。
3. Policy Name を入力します (例: `VIP_Incoming_Policy`)。
4. **Add Sender...** または **Add Recipient...** を選択します:
   * **Senders**: `All` または特定のドメイン/IP/送信者グループ。
   * **Recipients**: `User LDAP Group` を選択し、AD の Group を指定 (例: `corp.local/Users/VIP_Users`)。
5. **Submit** をクリック後、テーブル上の各カラムで動作を設定します:
   * **Anti-Spam**: `Custom Settings` を選択し、Positive Spam Threshold を調整、Action を `Deliver` + `Subject Header: [SPAM]` に設定。
   * **Anti-Virus**: `Custom Settings` を選択し、`Sophos` / `McAfee` の検知時動作を `Strip Annexes` に指定。
   * **AMP**: `Enable` に設定し、`File Analysis` を有効化。
   * **Content Filters**: 定義済みの Incoming Content Filter (例: `Block_Executables`) を有効化。
6. 新作成したポリシーをテーブル上で Drag & Drop または **Change Order** で `Default Policy` より上に移動します。
7. **Commit Changes** を実行します。

### 2. CLI による Content Filter および Mail Policy リンク設定例

```text
! --- 1. Incoming Content Filter の作成 ---
esa.corp.local> policyconfig
Header, Directory, and CRES Encryption Configuration

Choose the setup task you want to perform:
1. Incoming Content Filters
2. Outbound Content Filters
[1]> 1

Choose the setup task you want to perform:
1. New Filter
2. Edit Filter
3. Delete Filter
[1]> 1

Enter filter name:
[]> Block_Executable_Attachments

Enter rule condition (e.g. attachment-filetype == "exe"):
[]> attachment-filename == "(?i)\\.exe$"

Enter action (e.g. drop, bounce, quarantine):
[]> strip-header("X-Passed"); add-header("X-Blocked-Attachment", "True"); quarantine("Policy_Quarantine")

! --- 2. Incoming Mail Policy へのコンテンツフィルター紐付け ---
esa.corp.local> policyconfig
[Incoming Mail Policies]> edit
Enter policy name or number to edit:
[]> VIP_Incoming_Policy

Choose the security engine to edit:
1. Anti-Spam
2. Anti-Virus
3. Advanced Malware Protection
4. Outbreak Filters
5. Content Filters
[5]> 5

Enable Content Filters for this policy? [Y]> Y
Select Content Filters to enable:
1. Block_Executable_Attachments
Choose filter numbers separated by commas: 1

esa.corp.local> commit
```

---

## 🔍 検証コマンド

Cisco Secure Email Appliance (ESA) CLI における動作確認およびデバッグコマンド一覧です。

| 目的 | コマンド |
| --- | --- |
| リアルタイムログ監視 | <code>tail mail_logs</code> |
| 特定メッセージ (MID) の詳細ログ検索 | <code>grep "MID 1234" mail_logs</code> |
| 特定送信者/受信者アドレスでのログ検索 | <code>grep "user@domain.com" mail_logs</code> |
| スパム・ウイルスエンジンのステータス確認 | <code>status detail</code> |
| AMP 接続およびハッシュ照会状況確認 | <code>ampstatus</code> |
| Workqueue メッセージ保持状況確認 | <code>workqueue status</code> |
| ポリシーマッチングのテスト実行 | <code>trace</code> |
| Quarantine オブジェクトおよび統計確認 | <code>quarantinespec status</code> |

### `trace` コマンドによるポリシーマッチングシミュレーション

`trace` コマンドを使用することで、実際のトラフィックを送信することなく、特定の送信者・受信者・添付ファイルに対する Mail Policies の評価フローを CLI 上で完全にシミュレートできます。

```bash
esa.corp.local> trace

Select the listener to use for the simulation:
1. IncomingMail (192.168.10.50:25)
[1]> 1

Enter the Envelope Sender (MAIL FROM):
[]> partner@external.com

Enter the Envelope Recipient (RCPT TO):
[]> vip_user@corp.local

SBRS Score: [0.0]> 3.5

Do you want to add an attachment? [N]> Y
Enter filename: > maldoc.exe

--- Trace Result Summary ---
1. Connection Accepted via HAT (ACCEPT)
2. RAT Evaluation: PASSED (Relay Allowed)
3. Incoming Mail Policy Matched: VIP_Incoming_Policy
4. Anti-Spam: PASSED (Clean, Score: 5)
5. Anti-Virus: PASSED (Clean)
6. AMP Evaluation: MALICIOUS (SHA-256 matched threat list)
7. Content Filter Matched: Block_Executable_Attachments
8. Final Action: Quarantined to "Policy_Quarantine"
```

---

## 🚨 トラブルシュート

Mail Policies 運用時によく発生する障害原因・確認コマンド・対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| 作成したカスタム Mail Policy にメッセージがマッチしない | ポリシー優先順序が Default Policy より下位にある、または条件（Sender/Recipient/LDAP Group）が不一致 | <code>grep "matched policy" mail_logs</code><br><code>trace</code> | Mail Policies テーブル上で対象ルールを最上位に移動。`trace` コマンドで LDAP グループ属性やドメイン表記を検証。 |
| 特定ユーザー宛てのメールでコンテンツフィルターが動作しない | Mail Policy 内の Content Filters カラムで該当ルールが `Disabled` になっている | <code>policyconfig</code><br><code>grep "Filter" mail_logs</code> | 対象 Mail Policy の Content Filters 設定を開き、作成したフィルターにチェックを入れて有効化する。 |
| 添付ファイルが削除・拒否されずにすり抜ける | コンテンツフィルターの条件が `Attachment Name` (ファイル名) のみになっており、拡張子偽装や MIME タイプに未対応 | <code>grep "attachment" mail_logs</code> | 条件を `Attachment Filetype` (MIME/Magic Byte 検査) に変更し、二重拡張子や圧縮ファイル内検査を有効化する。 |
| 複数宛先メールで一部の受信者にしかメールが届かない | Message Splintering によりメッセージが分割され、一方のポリシーで Drop / Quarantine された | <code>grep "splintered" mail_logs</code> | `mail_logs` で MID の分岐処理を追い、それぞれのポリシーで適用されたアクションを確認・調整する。 |
| スパムメールが誤って通過する (False Negative) | Anti-Spam スレッショルドが高すぎる、あるいは HAT 側で ALLOWLIST に登録されている | <code>grep "antispam" mail_logs</code><br><code>status detail</code> | Anti-Spam スレッショルドを引き下げる。HAT Sender Group (ALLOWLIST) から送信元 IP/ドメインを除外する。 |
| 大容量メール送信時に Workqueue が滞留する | 複雑な正規表現 (Regex) を含むコンテンツフィルターや多重圧縮ファイルの解剖処理による CPU 高負荷 | <code>workqueue status</code><br><code>status detail</code> | 正規表現パターンを最適化（壊滅的バックトラッキングの防止）。`max-depth` や圧縮ファイル解凍深さの制限値を調整。 |

---

## ⚠ 制限事項

* **1 メッセージ 1 ポリシーの原則**: 1 つの受信者に対する 1 つのメッセージ処理において、同時に複数の Incoming/Outgoing Mail Policy が適用されることはありません（最初のマッチで評価終了）。
* **Message Splintering の上限**: 1 つのメッセージから分割できるコピー数にはシステム制限があり、極端に多数の異なるポリシーが適用されるマルチキャストメールではリソースを急激に消費します。
* **DLP 処理の対象領域**: DLP Engine は Outgoing Mail Policies でのみサポートされ、Incoming Mail Policies では評価できません（インバウンドでの機密情報検出には Content Filters を使用します）。

---

## 🔄 他技術との関連

Mail Policies は ESA の他機能および外部セキュリティコンポーネントと密接に連携します。

* **HAT (Host Access Table) / SBRS (SenderBase Reputation Score)**: SMTP 接続段階での IP レピュテーション評価。SBRS が低すぎる通信は Mail Policy に到達する前段で HAT により DROP / REJECT されます。
* **LDAP / Active Directory Integration**: Mail Policies の受信者条件として LDAP Group メンバーシップを使用。また、受取人存在確認 (Recipient Verification) にも使用されます。
* **Cisco Threat Grid / AMP Cloud**: AMP 機能において未知のファイルを Threat Grid へ自動アップロードし動的サンドボックス解析を実行。
* **CRES (Cisco Registered Envelope Service) / PXM**: Mail Policies (または DLP) で暗号化アクションがトリガーされた際、メッセージをエンベロープ暗号化して外部へ安全に送信。

## 🧩 比較表

Mail Policies に関連する各種機能の相違点を表形式で比較・整理します。

### 1. Incoming Mail Policies vs Outgoing Mail Policies

| 比較項目 | Incoming Mail Policies | Outgoing Mail Policies |
| --- | --- | --- |
| **主な目的** | 外部からの脅威 (スパム、ウイルス、フィッシング) の遮断 | 内部からの情報漏洩防止 (DLP) および送信用暗号化 |
| **適用タイミング** | 外部からの SMTP インバウンド受信時 | 内部 MUA / SMTP リレーからのアウトバウンド送信時 |
| **Anti-Spam Engine** | **適用可能** (CASE / IPAS) | **通常無効** (内部スパム検知時のみ) |
| **DLP Engine** | **非対応** (Content Filters で代用) | **完全対応** (RSA DLP Engine / Compliance) |
| **暗号化アクション** | 復号 / TLS 検証 | CRES / PXM Envelope Encryption |
| **送信者条件** | 外部 IP / 外部ドメイン / Sender Group | 内部送信者 IP / 内部ドメイン / Sender Group |

### 2. Message Filters (CLI) vs Content Filters (GUI/Policy)

| 比較項目 | Message Filters | Content Filters |
| --- | --- | --- |
| **設定場所** | CLI (`netconfig` / `filters`) のみ | WebUI / CLI (`policyconfig`) |
| **処理ポイント** | Workqueue の**最先頭** (Mail Policies 評価前) | Workqueue 内 (Mail Policies 評価時) |
| **適用範囲** | グローバル (全メッセージに対して単一評価) | ポリシー毎 (Incoming/Outgoing Mail Policies に個別にバインド) |
| **柔軟性** | if-else 構文や複雑な論理演算子記述が可能 | GUI 上の条件/アクション定義に定義依存 |
| **処理性能** | パケット早期破棄が可能なため高速 | メッセージ分割 (Splintering) 後に評価 |

---

## 💡 ベストプラクティス

Cisco 公式デザインガイドおよび CVD (Cisco Validated Design) に基づく推奨設計ポイントです。

1. **ポリシー評価順序の最良設計**:
   * 最も具体的な一致条件（例: `VIP@corp.local` 向けポリシーや特定パートナー送信者向けポリシー）をリスト最上位に配置し、汎用的な社内全体ポリシー、最後に `Default Policy` を配置します。
2. **添付ファイル検出ルールのベストプラクティス**:
   * 拡張子名の比較 (`Attachment Name == "*.exe"`) ではなく、必ずファイルヘッダーのマジックバイトによる型判別 (`Attachment Filetype == "Executable"`) を使用し、拡張子偽装攻撃を防ぎます。
3. **Message Splintering の抑制**:
   * 無駄なメッセージコピーの発生を防ぐため、セキュリティ要求水準が同等の部門やドメインは同一の Mail Policy に集約します。
4. **DLP スキャンパフォーマンスの最適化**:
   * Outgoing Policy において大容量バイナリファイルや信頼された自動送信システムからのメールを DLP 評価対象から除外する例外ルールを適切に設定します。

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な 10 個の設定演習例です。すべてのシナリオに要件、設定コンフィグ、および検証方法を含みます。

---

### サンプル 1: VIP ユーザー向け高強度スパム防御ポリシーの構築

#### 問題
`VIP_Users` LDAP グループに所属する役員宛ての受信メールに対し、通常ユーザーよりも厳格なスパム判定を実施し、スパム判定されたメールは破棄せず専用クアランティン `VIP_Spam_Quarantine` に隔離する Incoming Mail Policy を構築しなさい。

#### 要件
* ポリシー名: `VIP_Incoming_Policy`
* 対象受信者: LDAP Group `CN=VIP_Users,OU=Groups,DC=corp,DC=local`
* Anti-Spam 設定:
  * Positively Identified Spam (Score >= 80): `VIP_Spam_Quarantine` へ隔離。
  * Suspect Spam (Score 50 - 79): 件名に `[VIP-SUSPECT]` を追加し、本文先頭に警告文を追加して配信。
* 他のセキュリティエンジンは Global 設定を継承すること。

#### 設定例 (CLI / AsyncOS Config Script)

```text
! --- 1. VIP 用 Quarantine の作成 ---
quarantineconfig
New
Enter Quarantine Name: VIP_Spam_Quarantine
Retention Period: 14 days
Retention Action: Delete

! --- 2. Incoming Mail Policy の作成および優先度設定 ---
policyconfig
Incoming Mail Policies
New
Enter policy name: VIP_Incoming_Policy
Add Recipient
Select Recipient Type: 3 (LDAP Group)
Enter LDAP Group DN: CN=VIP_Users,OU=Groups,DC=corp,DC=local

! --- 3. Anti-Spam カスタム設定 ---
edit
VIP_Incoming_Policy
1 (Anti-Spam)
Custom Settings
Positively Identified Spam Threshold: 80
Action for Positive Spam: Quarantine
Select Quarantine: VIP_Spam_Quarantine

Suspect Spam Threshold: 50
Action for Suspect Spam: Deliver
Modify Subject: [VIP-SUSPECT] $Subject
Prepend Text: "WARNING: This email is suspected as SPAM."

! --- 4. ポリシー順序を最上位に変更 ---
move
VIP_Incoming_Policy
Top
commit
```

#### 検証方法
1. `trace` コマンドを実行し、`RCPT TO: vip1@corp.local`、SBRS Score 0.0、Spam Score 85 のメッセージを送信テスト。
2. 出力ログにおいて `VIP_Incoming_Policy` にマッチし、`VIP_Spam_Quarantine` に転送されることを確認。
3. スコア 60 のテストメッセージを送信し、件名に `[VIP-SUSPECT]` が付与されて配信されることを確認。

---

### サンプル 2: 特定パートナーからの添付ファイル検査例外ポリシー

#### 問題
信頼できるビジネスパートナードメイン `partner-corp.com` から送信されるメールに対し、通常全社でブロックされている ZIP 圧縮ファイル内の受取を許可する例外ポリシーを作成しなさい。ただしウイルススキャンおよび AMP 解析は必須とする。

#### 要件
* ポリシー名: `Partner_Bypass_Policy`
* 対象送信者: Sender Group または ドメイン `partner-corp.com`
* Content Filters: ZIP ブロックルールを無効化。
* Anti-Virus & AMP: 有効化（検知時は即座に Drop）。

#### 設定例

```text
policyconfig
Incoming Mail Policies
New
Enter policy name: Partner_Bypass_Policy
Add Sender
Enter Domain/Email: partner-corp.com

edit
Partner_Bypass_Policy
5 (Content Filters)
Enable Content Filters? Y
Select Content Filters: (ZIP ブロックフィルターの番号を外し、他を有効化)

1 (Anti-Spam) -> Use Global
2 (Anti-Virus) -> Custom -> Action: Drop
3 (AMP) -> Custom -> Action: Drop

move
Partner_Bypass_Policy
Top
commit
```

#### 検証方法
1. `partner-corp.com` からの送信で `.zip` 添付ファイルを模した `trace` テストを実行。
2. `Block_Zip_Attachments` コンテンツフィルターがパスされ、Anti-Virus / AMP のみ評価されて正常配信されることを確認。

---

### サンプル 3: 送信メールにおける DLP 機密情報漏洩防止設定

#### 問題
社内から外部へ送信されるメールに対して DLP (Data Loss Prevention) スキャンを実行し、マイナンバーや機密テキストが検出された場合、メッセージを自動的に CRES (Cisco Registered Envelope Service) で暗号化して送信しなさい。

#### 要件
* Outgoing Mail Policy 名: `Default Outgoing Policy` (または全社用送信ポリシー)
* DLP Policy: `Compliance_DLP_Profile` 有効化
* 検出アクション: `Encrypt with CRES` (Cisco Envelope Encryption)
* 送信者への通知 (Notification) を有効化すること。

#### 設定例

```text
dlpconfig
Enable DLP Engine: Yes

policyconfig
Outbound Mail Policies
edit
Default Outgoing Policy
6 (DLP)
Enable DLP: Yes
Select DLP Profile: Compliance_DLP_Profile
Action on High Severity Match: Encrypt
Select Encryption Profile: CRES_Encryption_Profile
Send Notification to Sender: Yes
Notification Template: Default_DLP_Sender_Notification

commit
```

#### 検証方法
1. 本文に定義済み機密テキストを含む外部宛てメールを送信。
2. `tail mail_logs` にて `DLP match Compliance_DLP_Profile` および `Encrypted via CRES` が記録されることを確認。

---

### サンプル 4: 悪意ある拡張子 (.exe / .bat / .ps1) 添付ファイルの自動除去とテキスト置換

#### 問題
すべての受信メールにおいて、実行可能ファイル (`.exe`, `.bat`, `.vbs`, `.ps1`) が添付されていた場合、添付ファイルのみを削除 (Strip) し、受取人に対してファイルが削除された旨のテキスト通知ファイルを添付して配信しなさい。

#### 要件
* Content Filter 名: `Strip_Executable_Attachments`
* 条件: `Attachment Filetype == Executable` または `Attachment Extension == exe, bat, vbs, ps1`
* アクション: `Strip Attachment`, `Add Sideband Notification Text`
* 適用対象: `Default Incoming Mail Policy`

#### 設定例

```text
policyconfig
Incoming Content Filters
New
Filter Name: Strip_Executable_Attachments
Condition: attachment-filetype == "Executable"
Action: strip-header("X-Attachment-Strip"); strip-attachment("(?i)\\.(exe|bat|vbs|ps1)$", "Security Alert: Executable attachment was stripped by Cisco ESA.");

Incoming Mail Policies
edit
Default
5 (Content Filters)
Enable: Strip_Executable_Attachments

commit
```

#### 検証方法
1. `.exe` ファイルを添付したテストメールを受信テスト (`trace` または実際の SMTP 投入)。
2. メール本文および受信トレイにて、`.exe` ファイルが除去され、代わりに `WARNING_ATTACHMENT_REMOVED.txt` が添付されていることを確認。

---

### サンプル 5: AMP 未知ファイル自動サンドボックス送信 (File Analysis) 設定

#### 問題
Incoming Mail Policy において、AMP (Advanced Malware Protection) 解析時にハッシュ判定が未知 (Unknown) であるすべての PDF / Office ドキュメントを Threat Grid Cloud へ自動送信して動的解析を実行させなさい。

#### 要件
* 対象ポリシー: 全 Incoming Mail Policies
* AMP File Reputation: 有効
* AMP File Analysis: 有効
* 対象ファイル拡張子: PDF, Microsoft Office (doc, xls, ppt, docx, xlsx, pptx)

#### 設定例

```text
ampconfig
Enable AMP Engine: Yes
Enable File Analysis: Yes
Cloud File Analysis Server: Threat Grid Global Cloud

policyconfig
Incoming Mail Policies
edit
Default
3 (Advanced Malware Protection)
Enable AMP: Yes
File Analysis Types: PDF, Microsoft Office Documents
Action for Malicious File: Drop

commit
```

#### 検証方法
1. `ampstatus` コマンドで Threat Grid Cloud への接続ステータスが `CONNECTED` であることを確認。
2. 未知の SHA-256 を持つ PDF ファイルを添付してメール送信し、`mail_logs` に `File Analysis submission queued` が記録されることを確認。

### サンプル 6: フィッシング対策 URL 書き換え (Outbreak Filters) の構成

#### 問題
Outbreak Filters を有効化し、脅威レベル (Threat Level) 3 以上のメッセージに含まれるすべての Web リンク (URL) を自動的に Cisco Umbrella 評価プロキシ URL へ書き換える (URL Rewriting) 構成を作成しなさい。

#### 要件
* 対象ポリシー: `Default Incoming Policy`
* Outbreak Filters Threat Level Threshold: `3`
* Action: `Enable URL Rewriting`

#### 設定例

```text
outbreakconfig
Enable Outbreak Filters: Yes

policyconfig
Incoming Mail Policies
edit
Default
4 (Outbreak Filters)
Enable Outbreak Filters: Yes
Threat Level Threshold: 3
Enable Web Interaction tracking / URL Rewriting: Yes

commit
```

#### 検証方法
1. 本文に未検証または低レピュテーションの Web リンクを含むメールを受信。
2. 受信したメール本文のリンクが Umbrella 評価用プロキシ URL に書き換えられていることを確認。

---

### サンプル 7: 送信元 IP レピュテーション (SBRS) に基づく例外インバウンドポリシー

#### 問題
SBRS スコアが不透明 (-1.0 〜 +1.0) な送信元からのメールに対してのみ、通常より厳しいコンテンツフィルターおよび Spam Quarantine 処理を強制する Incoming Mail Policy を構築しなさい。

#### 要件
* ポリシー名: `Suspect_SBRS_Incoming_Policy`
* 送信者条件: Sender Group `SUSPECT_SENDER_GROUP` (SBRS -2.0 to +1.0)
* スパム判定時アクション: `Deliver to Spam Quarantine`

#### 設定例

```text
listenerconfig
edit
Inbound
HAT
Edit Sender Group: SUSPECT_SENDER_GROUP
Add SBRS Range: -2.0 to 1.0

policyconfig
Incoming Mail Policies
New
Name: Suspect_SBRS_Incoming_Policy
Add Sender: Sender Group -> SUSPECT_SENDER_GROUP

edit
Suspect_SBRS_Incoming_Policy
1 (Anti-Spam) -> Custom -> Positive Spam: Quarantine (Spam Quarantine)
move
Suspect_SBRS_Incoming_Policy
Top
commit
```

#### 検証方法
1. `trace` コマンドで `SBRS Score = -0.5` を指定してシミュレーション。
2. `Suspect_SBRS_Incoming_Policy` にマッチし、スパム判定時に Spam Quarantine へ送られることを確認。

---

### サンプル 8: 特定ヘッダーに基づく条件付きメール転送・BCC アクション

#### 問題
外部から送信されたメッセージのヘッダーに `X-Audit-Required: True` が含まれる場合、メッセージを破棄せずに無条件で監査用メールボックス `audit-archive@corp.local` へ BCC 転送する Content Filter を適用しなさい。

#### 要件
* Content Filter 名: `BCC_Audit_Header`
* 条件: `Header Header-Name("X-Audit-Required") == "(?i)true"`
* アクション: `Bcc ("audit-archive@corp.local")`

#### 設定例

```text
policyconfig
Incoming Content Filters
New
Name: BCC_Audit_Header
Condition: header-clause("X-Audit-Required", "(?i)true")
Action: bcc("audit-archive@corp.local")

Incoming Mail Policies
edit
Default
5 (Content Filters) -> Enable: BCC_Audit_Header
commit
```

#### 検証方法
1. `X-Audit-Required: True` ヘッダーを付与したメッセージをテスト送信。
2. `mail_logs` にて `BCC generated MID xxx for audit-archive@corp.local` の出力を確認。

---

### サンプル 9: 受信者存在確認 (Recipient Verification) 失敗時のカスタム動作

#### 問題
RAT (Recipient Access Table) で許可されたドメイン宛てであっても、Active Directory 内に存在しない受取人宛てのメッセージを SMTP セクション段階で Reject せず、Mail Policy にて安全に Drop して Bounce Storm (戻りメール暴風) を防止しなさい。

#### 要件
* LDAP Recipient Verification を使用。
* 存在しない受取人宛てメールのアクション: `Drop Message`

#### 設定例

```text
ldapconfig
Edit LDAP Server: Corp_AD
Enable Recipient Verification: Yes

listenerconfig
edit
Inbound
Recipient Verification: Enabled via Corp_AD
Invalid Recipient Action: Drop (or Custom Mail Policy Drop)

commit
```

#### 検証方法
1. 存在しないユーザー宛てに SMTP 通信を試行。
2. `mail_logs` にて `LDAP recipient validation failed` および `Message dropped` が出力されることを確認。

---

### サンプル 10: メッセージサイズ制限と大容量添付ファイル用クアランティン処理

#### 問題
10MB を超える添付ファイルを含む受信メールに対し、メッセージ全体を破棄せずに `Large_File_Quarantine` へ隔離し、受取人には容量超過のため保留中である旨の通知を届けるポリシーを作成しなさい。

#### 要件
* Content Filter 名: `Quarantine_Large_Files`
* 条件: `Body Size >= 10485760` (10MB)
* アクション: `Strip Attachments`, `Quarantine ("Large_File_Quarantine")`, `Notify Recipient`

#### 設定例

```text
quarantineconfig
New Name: Large_File_Quarantine

policyconfig
Incoming Content Filters
New
Name: Quarantine_Large_Files
Condition: body-size >= 10485760
Action: quarantine("Large_File_Quarantine"); notify-recipient("Your incoming email contained a large attachment (>10MB) and was held in Quarantine.")

Incoming Mail Policies
edit
Default
5 (Content Filters) -> Enable: Quarantine_Large_Files
commit
```

#### 検証方法
1. 大容量添付ファイルを付けたメールを送信。
2. `Large_File_Quarantine` にメッセージが隔離され、受取人に通知メールが届くことを確認。

## ❓ 想定試験問題

CCIE Security ラボ試験を想定した実践的な 5 個の問題と詳細な解答解説です。

---

### 問題 1 (コンフィグ読解・動作予測)

以下の AsyncOS mail_logs 出力を読み取り、質問に答えなさい。

```text
05 Dec 2026 10:15:20 (ANTISPAM) MID 5021 matched policy VIP_Policy for size 2048 bytes
05 Dec 2026 10:15:21 (ANTISPAM) MID 5021 antispam positive verdict POSITIVE
05 Dec 2026 10:15:21 (ANTISPAM) MID 5021 custom action: quarantine "VIP_Spam_Quarantine"
05 Dec 2026 10:15:21 (SPLINTER) MID 5021 splintered into MID 5022 for recipient user2@corp.local
05 Dec 2026 10:15:21 (POLICY) MID 5022 matched policy Default for size 2048 bytes
05 Dec 2026 10:15:22 (ANTISPAM) MID 5022 antispam positive verdict POSITIVE
05 Dec 2026 10:15:22 (ANTISPAM) MID 5022 custom action: add subject header "[SPAM]"
```

**質問**:
1. 元のメッセージ MID 5021 に指定されていた複数の受取人のうち、VIP_Policy にマッチしたのはどの受取人か？
2. user2@corp.local 宛てのメッセージに適用された最終的なアクションは何か？

**解答・解説**:
1. user2@corp.local 以外の受取人 (例: VIP_Policy に設定された受取人)。ログにおいて MID 5021 から user2@corp.local 宛てに MID 5022 が Splinter (分離) され、MID 5022 は Default ポリシーに再マッチしているため。
2. **件名に `[SPAM]` が付与されて正常配信された** (DELIVER with Subject Header modification)。MID 5022 は Default ポリシーの抗スパムアクションに従い `[SPAM]` が追加されている。

### 問題 2 (トラブルシューティング)

**状況**:
送信メールに対して DLP ポリシーを設定し、機密情報が含まれるメールを自動暗号化するように構築した。しかし、ユーザーが機密情報を記載したメールを送信しても暗号化されずにプレーンテキストのまま外部へ配信されてしまう。

**ログ出力**:
```text
(POLICY) MID 8102 matched policy Default Outgoing Policy for size 4096 bytes
(DLP) MID 8102 dlp evaluation skipped: engine disabled
```

**質問**:
障害の根本原因と、それを修正するための設定手順を説明しなさい。

**解答・解説**:
* **根本原因**: Outgoing Mail Policy で DLP を選択しているものの、ESA 全体の **DLP Engine (グローバル設定) が有効化されていない** (`dlp evaluation skipped: engine disabled`)。
* **対処手順**:
  1. CLI で `dlpconfig` を実行（または GUI の **Mail Policies > DLP Policy Manager** を開く）。
  2. `Enable DLP Engine` を `Yes` に変更して有効化する。
  3. `commit` を実行して変更を確定する。

---

### 問題 3 (実装・設計)

**要件**:
役員グループ (`VIP_Group`) から送信される外部宛てメールについては、添付ファイルの有無に関わらず常に DLP スキャンを実施し、それ以外の一般社員からの送信メールについては添付ファイルが存在する場合のみ DLP スキャンを実施したい。

**質問**:
この要件を満たすための Outgoing Mail Policies の配置構成を説明しなさい。

**解答・解説**:
1. **VIP 用 Outgoing Policy の作成**:
   * ポリシー名: `VIP_Outgoing_Policy`
   * 送信者条件: LDAP Group `VIP_Group`
   * DLP 設定: `Enable` (条件なしで全メッセージを DLP スキャン)
2. **一般社員用 Outgoing Policy の作成**:
   * ポリシー名: `General_Outgoing_Policy`
   * DLP 設定: `Custom` で Content Filter または DLP 条件に「添付ファイルあり (`has-attachment == True`)」を条件として組み合わせる。
3. **ポリシー優先度**:
   * `VIP_Outgoing_Policy` を上位に配置し、その下に `General_Outgoing_Policy` (または Default) を配置する。

### 問題 4 (コンフィグ解釈)

以下の CLI 設定コードの動作結果として正しいものを選択しなさい。

```text
policyconfig
Incoming Content Filters
New
Filter_1: attachment-filename == "(?i)\\.exe$"
Action: drop
Incoming Mail Policies
edit
Default
5 (Content Filters) -> Enable: Filter_1
commit
```

* (A) 拡張子が `.exe` であるすべての添付ファイル付きメールが拒否される。
* (B) ファイル名が `exe` で終わるメッセージ本文が破棄される。
* (C) 拡張子が `.exe` に偽装された画像ファイルもマジックバイトで判別して破棄される。
* (D) 送信者が拡張子を `.EXE` (大文字) に変更した場合、フィルターをすり抜ける。

**解答・解説**:
* **正解**: **(A)**
* **解説**: `(?i)` は正規表現で大文字小文字を区別しない (Case-Insensitive) フラグであるため、`.EXE` も正しくマッチします。ただし、`attachment-filename` 判定であるため、ファイルヘッダーのマジックバイトによる型判別 (`attachment-filetype`) とは異なり、拡張子を変更・偽装された場合はすり抜ける可能性があります。

---

### 問題 5 (デザイン・セキュリティ)

**質問**:
Cisco Secure Email Appliance において、Message Filters (CLI) と Content Filters (GUI/Policy) の使い分けに関する記述として最も適切なものを 1 つ選びなさい。

* (A) Message Filters は Outgoing メールにのみ適用でき、Content Filters は Incoming メールにのみ適用できる。
* (B) Message Filters は Workqueue の先頭で全メッセージに対して実行されるため、DOS 攻撃や大量スパムの早期破棄に適している。
* (C) Content Filters は Message Filters よりも前に評価されるため、処理優先度が高い。
* (D) Message Filters では LDAP Group 属性を使用した一致条件を作成できない。

**解答・解説**:
* **正解**: **(B)**
* **解説**: Message Filters は Workqueue の最初に評価されるため、無駄な処理コスト（メッセージ分割や各セキュリティエンジンの起動）をかけずに特定の有害トラフィックを早期破棄（Drop/Reject）するのに適しています。

## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の一覧です。

* Cisco Secure Email Appliance Configuration Guides
* Cisco AsyncOS for Cisco Secure Email Appliance Command Reference
* Cisco Content Security Management Appliance User Guide
* Cisco Live Presentation: Advanced Email Security Deployment and Best Practices
* Cisco Technical Notes: Understanding Message Splintering on ESA
* Cisco Technical Notes: Configure and Troubleshoot Outgoing Mail Policies and DLP

---

## 📝 **補足（Notes）**

### Mail Policy 設定・運用時のチェックリスト

* 最も具体的ルール（特定ユーザー/特定ドメイン）が上位、Default Policy が最下位になっているか？
* LDAP Group 条件を設定する際、LDAP Server のベース DN およびグループ属性が正しく引き込めているか？
* 添付ファイル遮断ルールにおいて attachment-filename だけでなく attachment-filetype (MIME/Magic Byte) を使用しているか？
* 複数宛先メッセージで分割 (Message Splintering) が発生した際、mail_logs の MID 派生を正しく追跡できているか？
* trace コマンドを使用して、作成した Incoming / Outgoing Policy の試行結果を実機で事前検証したか？
