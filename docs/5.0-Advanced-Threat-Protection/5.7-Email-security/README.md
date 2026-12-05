---
layout: default
title: 5.7-Email-security
nav_order: 7
parent: 5.0-Advanced-Threat-Protection
---

# 5.7 Email security features

Cisco Secure Email Appliance (旧 Cisco Email Security Appliance: ESA) および AsyncOS は、組織の電子メール トラフィックにおけるインバウンド脅威防御（スパム、フィッシング、マルウェア、ランサムウェア、ビジネスメール詐欺: BEC）およびアウトバウンド データ漏洩防止（DLP、メール暗号化、DKIM 署名）を提供する統合 E-mail セキュリティ プラットフォームです。

---

## 📘 概要

Cisco Secure Email (ESA) は、MTA (Mail Transfer Agent) として電子メールのパイプライン処理を行い、接続レベルのフィルタリングからコンテンツ解析、高度な脅威検知、暗号化までを一元的に適用します。

### 機能概要

* **接続制御・Sender Base レピュテーション**: IP レピュテーション (Cisco Talos / SenderBase) に基づき、接続元 IP アドレスの信頼性を判定して、悪質な接続を SMTP ハンドシェイク段階で拒否 (Drop/Reject) またはレート制限 (Throttling) します。
* **Listener & アクセス制御 (HAT / RAT)**: インバウンド用 (Incoming) とアウトバウンド用 (Outgoing) の Listener を分離し、HAT (Host Access Table) で接続元 IP アドレス、RAT (Recipient Access Table) で宛先ドメインを厳格に制御します。
* **マルチレイヤー脅威防御**: Anti-Spam (CASE: Context Adaptive Scanning Engine)、Anti-Virus (Sophos / McAfee)、AMP (Advanced Malware Protection / Secure Endpoint)、Outbreak Filters による多重スキャンを実行します。
* **送信者認証・偽装対策**: SPF (Sender Policy Framework)、DKIM (DomainKeys Identified Mail)、DMARC (Domain-based Message Authentication, Reporting, and Conformance) および Forged Email Detection (FED) による差出人詐称防御を提供します。
* **コンテンツ制御と暗号化**: Message Filters (CLI) および Content Filters (GUI) を用いて、テキスト・添付ファイルの内容検査、DLP ポリシー適用、ならびに CRES (Cisco Registered Envelope Service / Secure Email Encryption) または S/MIME による自動暗号化を実現します。

### 利用目的

1. **インバウンドメール攻撃の防御**: 標的型攻撃メール、フィッシング、スパム、マルウェア添付ファイルを組織内メールサーバー (Exchange / Microsoft 365) 到着前に遮断します。
2. **送信者アイデンティティの保護と自社ドメインのレピュテーション維持**: 自社ドメインになりすましたなりすましメールの配信を防止し、DKIM 署名と SPF/DMARC ポリシーにより自社メールの到達性を確保します。
3. **データ漏洩防止 (DLP) と規制準拠**: クレジットカード番号やマイナンバー、機密文書の外部送信を自動検知し、暗号化または保留/破棄します。

### どのような場面で利用するか

* **オンプレミス・クラウドメールのフロントエンド Gateway**: Microsoft 365 や Exchange Server の前段に配置し、ファーストライン オブ ディフェンスとしてすべての SMTP トラフィックを検査する場合。
* **アウトバウンドメールの自動暗号化と DLP 適用**: 外部宛てメールに特定のキーワードや機密情報が含まれる場合、ユーザーの手動操作なしに安全なポータル (CRES) や TLS 暗号化で送信する場合。
* **フィッシング・なりすまし対策の強化**: 役員や重要部署になりすました BEC メールや、ドメインタイポスクワッティングを検知・無効化する場合。

---

## 🔑 要点

Cisco ESA の主要コンポーネントと設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | 独自 OS である AsyncOS 上で高並列スレッド処理を実行。受信から送信までの電子メール パイプラインが明確に分離。 |
| **用途** | スパム遮断、アンチウイルス、AMP サンドボックス解析、DLP、S/MIME / CRES 暗号化、SPF/DKIM/DMARC 送信者検証。 |
| **メリット** | Cisco Talos とのリアルタイム連携による高い脅威検知率。高度なルレベース処理 (Message Filter) による柔軟なトラフィック操作。 |
| **デメリット** | CLI (Message Filter) と GUI (Content Filter) で設定箇所や評価順序が分かれており、デバッグや管理に一定のスキルトレーニングが必要。 |
| **対応機種** | Cisco Secure Email Appliance (C195, C395, C695 / 仮想版 ESAv / Cloud Email Security: CES)。 |
| **制限事項** | Workqueue の処理容量上限、大容量添付ファイルのサンドボックス解析遅延による一時的な Quarantined 保留。 |
| **設計上の注意点** | Incoming / Outgoing Listener の IP/ポート分離設計。HAT/RAT の評価順序とデフォルトルールの誤適用防止。 |

---

## 🏗 動作原理

Cisco ESA の電子メール処理パイプラインは、**接続段階 (Connection Stage)**、**SMTP トランザクション段階 (SMTP Stage)**、および **Workqueue コンテンツ検査段階 (Workqueue Stage)** の 3 つのフェーズに分かれています。

```text
[ Client / Remote MTA ]
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ 1. Connection Stage (HAT: Host Access Table)            │
│  - Talos IP Reputation (SBRS) / IP Filter               │
│  - Actions: ACCEPT, REJECT, RELAY, CONTINUE             │
└────────────────────────┬────────────────────────────────┘
                         │ ACCEPT / RELAY
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 2. SMTP Transaction Stage (RAT / Sender Verification)   │
│  - Envelope Sender (MAIL FROM) & Recipient (RCPT TO)    │
│  - RAT (Recipient Access Table) Check                   │
│  - SPF / DKIM / DMARC Verification                      │
└────────────────────────┬────────────────────────────────┘
                         │ Accepted
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Workqueue Stage (Content Processing Engine)          │
│  - Message Filters (CLI-based, Global)                  │
│  - Anti-Spam (CASE Engine)                              │
│  - Anti-Virus (Sophos / McAfee Engine)                  │
│  - AMP (Advanced Malware Protection) / File Reputation  │
│  - Content Filters (GUI-based, Policy-based)            │
│  - Outbreak Filters (Virus Outbreak Protection)         │
└────────────────────────┬────────────────────────────────┘
                         │ Clean / Action Complete
                         ▼
┌─────────────────────────────────────────────────────────┐
│ 4. Delivery Stage                                       │
│  - Destination Routing (SMTP Routes)                    │
│  - Outbound DKIM Signing / CRES Encryption              │
│  - TLS Delivery to Next-hop MTA                         │
└─────────────────────────────────────────────────────────┘
```

### 1. HAT (Host Access Table)
* 接続元 IP アドレスまたはホスト名を評価するアクセス制御リスト。
* 送信元 IP の SenderBase Reputation Score (SBRS: -10.0 ～ +10.0) に基づき、接続グループ (BLACK_LIST, WHITE_LIST, SUSPECT_LIST, UNKNOWN_LIST) に分類します。

### 2. RAT (Recipient Access Table)
* ESA がリレー（中継）を許可する受信者ドメインを定義するテーブル。
* インバウンド Listener では、自社が所有するドメインのみを RAT に登録し、外部宛てのオープンリレーを防止します。

### 3. Workqueue (パイプライン処理エンジン)
* 受信したメッセージを一時キューに格納し、各種エンジンを順番に適用します。
* Message Filters (CLI) が最も先頭で評価され、その後 Anti-Spam -> Anti-Virus -> AMP -> Content Filters -> Outbreak Filters の順で処理されます。

---

## ⚙ 動作シーケンス

パケットおよび SMTP セッションがどのように処理されるかの詳細なシーケンスです。

1. **TCP SYN 接続確立**: クライアント（送信元 MTA）が ESA の Listener ポート 25 に接続要求を送信します。
2. **HAT 評価**: ESA は送信元 IP アドレスを HAT テーブルおよび SBRS スコアと照合します。
   * SBRS が低すぎる場合（例: -10.0 ～ -3.0）: 接続を強制切断 (Drop) または 554 エラーで拒否 (Reject)。
   * 正常な場合: SMTP バナーを返答し、セッションを継続。
3. **SMTP トランザクション (EHLO / MAIL FROM / RCPT TO)**:
   * `MAIL FROM` 受信時: SPF 検証を実施し、送信元 IP とヘッダーの不一致をチェック。
   * `RCPT TO` 受信時: RAT を照会。インバウンド Listener の場合、宛先ドメインが RAT に登録されていなければ 554 Recipient Rejected を返答。
4. **DATA コマンド受信とメッセージ受信完了**: メッセージ本文と添付ファイルが到達すると、ESA は 250 OK を返し、メッセージを Workqueue に投入します。
5. **Workqueue 内スキャン**:
   * **Message Filters**: グローバルルールを評価（ドロップ、ヘッダー追加、Quarantine 送りなど）。
   * **Anti-Spam / Anti-Virus**: CASE エンジンでスパムスコアを計算し、ウイルススキャンを実行。
   * **AMP (File Reputation / Analysis)**: 添付ファイルの SHA-256 ハッシュを Talos に照会。不明な実行ファイルは Threat Grid に送信。
   * **Content Filters**: 送信者/受信者/本文キーワード/DLP 識別子に基づく条件ルールを適用。
6. **配送またはアクション実行**:
   * 正常メール: SMTP Routes に従って内部メールサーバーへ TLS 配送。
   * 違反メール: Drop、Quarantine（Spam / Policy Quarantine）、または暗号化 (CRES) 処理。

---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における Cisco ESA の重要ポイント、頻出設定パターン、およびデバッグ確認手法を解説します。

### Blueprint で重要なポイント

* **Incoming & Outgoing Mail Policies の分離設計**: インバウンドとアウトバウンドで別々の Listener、HAT/RAT、および Policy を正しく構成できるか。
* **Sender Authentication (SPF / DKIM / DMARC / FED)**: インバウンドメールに対する SPF/DKIM/DMARC 検証ルールの構築、およびアウトバウンドメールへの DKIM 署名 (DomainKeys) の自動付与。
* **Message Filters (CLI) vs Content Filters (GUI)**: Message Filter の構文 (CLI `filters` コマンド) を正しく記述できるか。特にヘッダー操作、Quarantine 転送、Drop 条件の記述。
* **Advanced Threat Protection (AMP & Threat Grid)**: 添付ファイルのハッシュ照会 (File Reputation) および未確認ファイルのサンドボックス送信 (File Analysis) 設定。
* **DLP & Secure Email Encryption**: 機密情報 (Credit Card / SSN) を含むメールを自動検知し、CRES や TLS 強制へリダイレクトするルール記述。
* **Routing & Destination Controls (SMTP Routes / Altschedules)**: ドメインごとの宛先メールサーバー（内部 Exchange/M365）への適切なルーティング設定。

### ラボ試験で設定させられそうな内容

1. **特定ドメインからのメール拒否またはバイパス設定**: HAT Sender Group (`BLACK_LIST`, `WHITE_LIST`) の編集と、特定 IP/FQDN の追加。
2. **CLI による Message Filter 記述**: 特定の HTTP リンクや危険な拡張子 (`.exe`, `.scr`, `.bat`) を持つメールを受信時に破棄 (drop) または改変するフィルタ設定。
3. **DKIM 署名鍵の生成と適用**: CLI/GUI で DKIM Private/Public Key ペアを生成し、Outgoing Mail Policy に紐付ける設定。
4. **DMARC 検証と Failed 処理**: DMARC 検証を有効化し、`p=reject` または `p=quarantine` のポリシーに応じた適切な孤立化 (Policy Quarantine) 処理。
5. **TLS 送受信の必須化 (Enforced TLS)**: 特定パートナー企業ドメインとの通信において、TLS 1.2/1.3 接続および証明書検証を必須とする Destination Controls 設定。

### よくある設定ミス

* **インバウンド Listener の RAT 未設定 / 過剰許可**: RAT に `any` を許可してしまい、ESA がスパム中継サーバー (Open Relay) になってしまうミス。
* **Message Filter と Content Filter の評価順序誤認**: Message Filter は Workqueue の最頭で全メッセージに適用され、Content Filter は受信者ポリシーごとに適用される違いを理解していないことによる予期せぬ挙動。
* **DKIM Selector / Domain のタイポ**: DNS 側の TXT レコード (Selector) と ESA 上の Selector 名が一致せず、DKIM 署名検証が不合格となるミス。
* **SMTP Routes の指定漏れ**: インバウンドメールが処理された後、内部メールサーバーへの転送先が分からずドロップまたは宛先不明エラーとなるケース。

### show / CLI コマンドによる状態確認とログ読解

```bash
! --- ESA 状態・統計確認コマンド ---
status                          ! システム全体の動作状態、Workqueue 数、CPU/メモリ使用率の確認
status detail                   ! より詳細な各エンジンスキャン統計の確認
listenerconfig                  ! Listener, HAT, RAT の設定一覧・編集
rateconfig                      ! レート制限・アクセスコントロールの設定確認
policyconfig                    ! Incoming / Outgoing Mail Policy の設定編集
filters                         ! CLI Message Filters の作成・編集・削除
smtproutes                      ! 送信先ドメインと転送先 IP (SMTP Routes) の表示・編集
destconfig                      ! Destination Controls (TLS, コネクション数制限) の設定
domainkeys                      ! DKIM 署名鍵 (Signing Keys) および Profiles の管理
tail mail_logs                  ! リアルタイムの電子メール処理ログ (mail_logs) の表示
grep "MID 1234" mail_logs       ! 特定の Message ID (MID) の追跡解析
```

#### `mail_logs` 読解例

```text
Info: New SMTP ICID 50001 interface Management (192.168.10.1) address 203.0.113.50 reverse dns unknown host.
Info: ICID 50001 ACCEPT SBRS 4.5 match WHITE_LIST match SBRS_ACCEPT
Info: Start MID 10025 ICID 50001
Info: MID 10025 ICID 50001 From: <sender@external.com>
Info: MID 10025 ICID 50001 RID 0 To: <user1@company.com>
Info: MID 10025 SPF: Verified pass (identity mailfrom)
Info: MID 10025 DKIM: Verified pass (identity @external.com)
Info: MID 10025 DMARC: Verified pass
Info: MID 10025 Message-ID '<abc123xyz@external.com>'
Info: MID 10025 Subject 'Quarterly Report'
Info: MID 10025 ready 1500 bytes from <sender@external.com>
Info: MID 10025 matched policy DefaultInbound
Info: MID 10025 Custom Anti-Spam positive
Info: MID 10025 Interim disposition Spam Quarantine
Info: MID 10025 queued for delivery
```

---

## 🛠 設定方法

Cisco ESA の代表的な CLI コマンドおよび GUI 設定手順を示します。

### 1. CLI による基本構築 (Listener, HAT, RAT, SMTP Routes)

```bash
! --- 1. インバウンド Listener の作成と HAT の関連付け ---
listenerconfig
  edit IncomingMail
    ! Interface, IP, Port (25) の確認
    ! HAT (Host Access Table) の設定に移動
    hat
      edit SUSPECT_LIST
        add 198.51.100.0/24
      edit BLACK_LIST
        add 203.0.113.100
      exit
    exit

! --- 2. RAT (Recipient Access Table) の構成（オープンリレー防止） ---
ratconfig
  edit IncomingMail
    add company.com
    add corp.local
    exit

! --- 3. SMTP Routes (内部メールサーバーへの配信ルールの設定) ---
smtproutes
  add company.com 10.1.1.50:25
  add corp.local 10.1.1.51:25
  commit

! --- 4. CLI Message Filter の作成 (危険な拡張子の破棄) ---
filters
  new
    Block_Executables:
    if (attachment-filename == "(?i)\\.(exe|vbs|bat|scr)$") {
        drop();
    }
    .
  commit
```

### 2. GUI によるポリシー・セキュリティ機能設定

#### (1) SPF / DKIM / DMARC 検証の設定
1. `Mail Policies > Senders > SPF/DKIM Verification`:
   * SPF Verification を `Enable` に設定。
   * DKIM Verification を `Enable` に設定。
2. `Mail Policies > DMARC Verification`:
   * `Enable DMARC Verification` にチェック。
   * Verification Option: `Reject Policy = Quarantine / Drop`, `Quarantine Policy = Policy Quarantine`.

#### (2) Advanced Malware Protection (AMP) と Threat Grid 設定
1. `Security Services > File Reputation and Analysis`:
   * `Enable File Reputation` をチェック。
   * `Enable File Analysis` をチェック（Threat Grid クラウドまたはオンプレミス Appliance アドレスを入力）。
2. `Mail Policies > Advanced Malware Protection`:
   * `Incoming Mail Policy` にて AMP スキャンを `Enable` 化し、Malware と判定された場合の動作を `Drop` または `Quarantine` に指定。

#### (3) CRES メール暗号化 (DLP / Content Filter) の設定
1. `Security Services > Cisco Encryption Service`:
   * CRES アカウント情報を設定しプロビジョニングを完了。
2. `Mail Policies > Incoming/Outgoing Content Filters`:
   * `Add Filter` -> Name: `Encrypt_Confidential`
   * Condition: `Subject or Body` に `[CONFIDENTIAL]` が含まれる、または `DLP Rule` でクレジットカード番号を検知。
   * Action: `Encrypt with Cisco Encryption Service` (CRES Profile 適用)。

---

## 🔍 検証コマンド

Cisco ESA の検証・診断で使用する主要コマンドを表形式で整理します。

| 目的 | コマンド |
| --- | --- |
| システム全体のステータス確認 | `<code>status</code>` または `<code>status detail</code>` |
| メッセージ処理ログの追跡 | `<code>tail mail_logs</code>` または `<code>grep "MID 1234" mail_logs</code>` |
| メッセージキュー (Workqueue) の確認 | `<code>workqueue status</code>` / `<code>showrecipients</code>` |
| Listener・HAT/RAT の設定確認 | `<code>listenerconfig</code>` -> `<code>display</code>` |
| SMTP ルーティングテーブルの確認 | `<code>smtproutes</code>` -> `<code>display</code>` |
| Destination Controls (TLS) の確認 | `<code>destconfig</code>` -> `<code>display</code>` |
| Message Filters (CLI) の確認 | `<code>filters</code>` -> `<code>list</code>` |
| DNS 解決および MX レコードテスト | `<code>dnslookup company.com</code>` |
| 特定ホストからの SMTP 接続テスト | `<code>smtpping 10.1.1.50</code>` |
| DKIM キーおよびプロファイルの確認 | `<code>domainkeys</code>` -> `<code>display</code>` |

---

## 🚨 トラブルシュート

Cisco ESA の運用や試験で遭遇しやすいトラブル、原因、確認コマンド、および対処方法を表形式で整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **外部からのメールが拒否される (554 Recipient Rejected)** | 宛先ドメインが RAT に登録されていない。 | `<code>ratconfig</code>` -> `<code>display</code>` | インバウンド Listener の RAT に対象ドメインを追加する。 |
| **正常メールが HAT で拒否・接続切断される** | 送信元 IP の Talos SBRS スコアが低く BLACK_LIST に一致。 | `<code>tail mail_logs</code>`, `<code>hatconfig</code>` | 送信元 IP を `WHITE_LIST` または例外グループに追加し、`ACCEPT` を適用。 |
| **内部からのアウトバウンドメールが送信できない** | 送信元 IP が アウトバウンド HAT の `RELAY` グループに含まれていない。 | `<code>listenerconfig</code>` -> `<code>hat</code>` | 内部メールサーバーの IP を アウトバウンド HAT の `RELAYLIST` に登録する。 |
| **TLS 配信が失敗しメールが滞留する** | Destination Controls で `Enforced TLS` が要求されているが相手が非対応、または証明書不整合。 | `<code>tail mail_logs</code>`, `<code>destconfig</code>` | 証明書チェーンの確認、または対象ドメインの TLS 要求を `Preferred` に一時降格。 |
| **Workqueue の滞留・メッセージキュー増加** | Anti-Spam / Anti-Virus のタイムアウト、または AMP/Threat Grid 解析遅延。 | `<code>status</code>`, `<code>workqueue status</code>` | スキャン エンジンのタイムアウト値調整、またはバイパスルールの不調を修正。 |
| **DKIM 署名検証が Fail になる** | ESA 上の Selector/PrivateKey と DNS の TXT レコード (Public Key) が不一致。 | `<code>domainkeys</code>`, `<code>dnslookup</code>` | DNS TXT レコードの Selector 名および公開鍵文字列を再検証・同期する。 |
| **特定メールが Message Filter にヒットしない** | フィルタ条件式 (RegEx) のミス、または大文字小文字区別問題。 | `<code>filters</code>` -> `<code>detail</code>` | 正規表現に `(?i)` (Case-insensitive) フラグを追加し、構文を修正。 |

---

## ⚠ 制限事項

* **Message Filter と Content Filter の処理限界**: Message Filter は全メールに対して Workqueue 入列直後に評価されるため、過度に複雑な RegEx を多数記述すると CPU 使用率が急増します。
* **AsyncOS バージョン依存**: DMARC や Forged Email Detection (FED)、AMP Threat Grid 連携は AsyncOS 9.x 以降で大きく拡張されており、古いバージョンではパラメータ指定が異なります。
* **Feature Key (ライセンス) 依存**: Anti-Spam、Anti-Virus (Sophos/McAfee)、AMP、DLP、CRES (Encryption) は個別の Feature Key が必要です。期限切れの場合、スキャンがスキップまたはバイパスされます。

---

## 🔄 他技術との関連

* **Cisco SMA (Security Management Appliance)**: 複数台の ESA/WSA からログ、Spam Quarantine、Centralized Tracking、および Reporting を一元管理。
* **Cisco ISE (Identity Services Engine)**: Active Directory ユーザー情報を PassiveID / pxGrid 経由で参照し、送信者属性に応じた動的ポリシーを適用。
* **Cisco Threat Grid (Secure Malware Analytics)**: AMP で判別できない未知のファイルをサンドボックス環境に送信し、動的挙動解析を実行。
* **Cisco Umbrella**: DNS レベルで悪質な C2 サーバーやドメインへのアクセスを事前にブロックし、ESA のスパムフィルタと多層防御を形成。

---

## 🧩 比較表

### 1. Message Filters (CLI) vs Content Filters (GUI)

| 項目 | Message Filters (CLI) | Content Filters (GUI) |
| --- | --- | --- |
| **設定場所** | CLI (`filters` コマンド) | GUI (`Mail Policies > Content Filters`) |
| **評価タイミング** | Workqueue の最頭（全モジュール前） | Anti-Spam / Anti-Virus 処理後 |
| **適用範囲** | システム全体（グローバル） | ユーザー/グループごとの Policy 単位 |
| **条件の柔軟性** | 高（複合 if 条件、RegEx、変数操作が可能） | 標準（GUI プリセット条件中心） |

### 2. Spam Quarantine vs Policy Quarantine

| 項目 | Spam Quarantine | Policy Quarantine |
| --- | --- | --- |
| **目的** | スパム・フィッシング判定メールの一時保持 | DLP 違反・ポリシー違反・承認待ちメールの保留 |
| **エンドユーザー管理** | セルフサービス ポータル / 消化通知メールから解放可能 | 管理者 / モデレーターのみが内容を確認し解放可能 |
| **暗号化・保護** | データベース内圧縮保持 | 暗号化保持および厳格なログ監査 |

---

## 💡 ベストプラクティス

1. **HAT Sender Group の最小権限適用**: `WHITE_LIST` に不必要な IP 範囲を登録しないこと（スパムフィルターがバイパスされるリスクを回避）。
2. **Bounce Verification (BATV) の有効化**: 自社ドメインの差出人を偽装したバウンスバック攻撃 (Backscatter) を防止するため、BATV タグの検証を有効化する。
3. **DKIM Key の定期ローテーション**: 1024/2048 ビットの DKIM Key を生成し、少なくとも年に 1 回は Selector を変更して鍵をローテーションする。
4. **SMTP Routes と DNS 解決の最適化**: 内部配信宛てトラフィックは `smtproutes` で静的 IP を指定し、外部宛てトラフィックは内部 DNS ではなく信頼できる外部 DNS / Umbrella を参照させる。

---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: インバウンド/アウトバウンド Listener の構築と HAT/RAT の厳格化

#### 問題
Cisco ESA において、インバウンド用 (`IncomingMail`: IP `192.168.10.50:25`) およびアウトバウンド用 (`OutgoingMail`: IP `192.168.20.50:25`) の 2 つの Listener を作成し、オープンリレーを完全に防止するアクセスコントロールを構築しなさい。

#### 要件
* `IncomingMail` Listener では、自社ドメイン `company.com` 宛てのメールのみを受信許可 (RAT) し、送信元 IP `203.0.113.100` を `BLACK_LIST` として拒否すること。
* `OutgoingMail` Listener では、内部メールサーバー `10.1.1.0/24` からのメールのみを中継 (RELAY) 許可すること。

#### 設定例

```bash
! --- インバウンド Listener の作成 ---
listenerconfig
  new
    1
    IncomingMail
    192.168.10.50:25
    N
    Y
    ! HAT の編集
    hat
      edit BLACK_LIST
        add 203.0.113.100
        exit
      exit
    exit

! --- RAT (Recipient Access Table) の追加 ---
ratconfig
  edit IncomingMail
    add company.com
    exit

! --- アウトバウンド Listener の作成 ---
listenerconfig
  new
    2
    OutgoingMail
    192.168.20.50:25
    N
    Y
    hat
      edit RELAYLIST
        add 10.1.1.0/24
        exit
      exit
    exit

commit
```

#### 検証方法
1. 外部クライアント (`203.0.113.100`) から `192.168.10.50:25` へ Telnet 接続を試行し、即座に 554 接続拒否されることを確認。
2. 内部サーバー (`10.1.1.10`) から `OutgoingMail` (`192.168.20.50`) 経由で外部宛てメールを送信し、`status` および `tail mail_logs` で正常リレーを確認。

---

### サンプル 2: LDAP 受信者検証 (Recipient Validation) の設定

#### 問題
存在しない受信者アドレス宛てのスパムメールによる無駄な Workqueue 消費を抑止するため、Active Directory (LDAP) と連携した受信者検証 (Recipient Validation) を構築しなさい。

#### 要件
* Active Directory `10.1.1.100:389` (Bind DN: `CN=esa_ldap,OU=ServiceAccounts,DC=corp,DC=local`) を参照すること。
* 存在しない宛先の場合、SMTP ハンドシェイクの `RCPT TO` 段階で 550 Invalid Recipient エラーを返却し拒否すること。

#### 設定例 (GUI 手順)

1. **GUI 設定 (LDAP Server 登録)**:
   * `System Administration > LDAP > Add LDAP Server Profile`:
     * Profile Name: `AD_LDAP`
     * Server: `10.1.1.100:389`
     * Principal: `CN=esa_ldap,OU=ServiceAccounts,DC=corp,DC=local`, Password: `Password123!`
     * Base DN: `DC=corp,DC=local`
     * Test Connection を実施し Success を確認。
2. **Recipient Validation Query の設定**:
   * LDAP Query Type: `Recipient Validation`
   * Query String: `(&(objectClass=user)(mail={a}))`
3. **Mail Policies への適用**:
   * `Mail Policies > Recipient Access Table (RAT) > Edit Settings`:
     * Recipient Validation: `Enable`
     * LDAP Profile: `AD_LDAP`
     * Action on Invalid Recipient: `Reject (550 Invalid Recipient)`

#### 検証方法
1. 外部から存在しない宛先 `unknown_user999@company.com` 宛てに SMTP 接続を実施。
2. `RCPT TO:<unknown_user999@company.com>` 送信時に `550 5.1.1 User unknown` が返答されることを確認。

---

### サンプル 3: SPF / DKIM / DMARC 検証および不合格メールの Quarantine 隔離

#### 問題
自社ドメインの成りすましを防ぐため、インバウンドメールに対して SPF、DKIM、および DMARC 検証を有効化し、DMARC 検証に失敗したメールを `Policy Quarantine` へ隔離しなさい。

#### 要件
* DMARC ポリシーで `p=reject` または `p=quarantine` と宣言されている送信元からの不合格メールを自動的に Policy Quarantine へ転送すること。

#### 設定例 (GUI 手順)

1. `Mail Policies > Senders > SPF/DKIM Verification`:
   * SPF Verification: `Enable`
   * DKIM Verification: `Enable`
2. `Mail Policies > DMARC Verification`:
   * `Enable DMARC Verification` にチェック。
   * Action for Fail (p=reject): `Quarantine`
   * Action for Fail (p=quarantine): `Quarantine`
   * Destination Quarantine: `Policy` (または専用 Quarantine) を選択。
3. `Commit Changes` をクリック。

#### 検証方法
1. 偽装ヘッダーを持つ検証メールを外部から送信。
2. `tail mail_logs` を実行し、`DMARC: Verified fail` および `Interim disposition Policy Quarantine` のログ出力を確認。

---

### サンプル 4: アウトバウンドメールへの DKIM (DomainKeys) 署名の自動付与

#### 問題
自社 `company.com` から送信されるすべてのアウトバウンドメールに対し、2048 ビットの DKIM 鍵で自動署名を行うよう構成しなさい。

#### 要件
* Selector 名として `s2026` を使用すること。
* Outgoing Mail Policy にて DKIM Signing を有効化すること。

#### 設定例

```bash
! --- CLI による DKIM Signing Key の生成 ---
domainkeys
  keys
    create
      s2026
      2048
      exit
    exit
  profiles
    new
      company_dkim
      company.com
      s2026
      s2026
      exit
    exit
  commit
```

* **GUI 側で Outgoing Policy への適用**:
  1. `Mail Policies > Outgoing Mail Policies > Default Policy > Sender Signing`:
     * DomainKeys / DKIM Signing: `Enable`
     * DomainKeys Profile: `company_dkim` を選択して保存。

#### 検証方法
1. 内部クライアントから外部アドレスへメールを送信。
2. 受信側ヘッダーまたは ESA の `mail_logs` にて `DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; d=company.com; s=s2026; ...` が正常に付与されていることを確認。

---

### サンプル 5: CLI Message Filter による特定拡張子 (`.exe`, `.scr`, `.bat`) の自動ドロップ

#### 問題
スパムフィルターやアンチウイルスエンジンを通過する前に、拡張子が `.exe`, `.vbs`, `.scr`, `.bat` の危険な添付ファイルを持つインバウンドメールを Workqueue の先頭で即座に破棄 (drop) する Message Filter を作成しなさい。

#### 要件
* CLI コマンド `filters` を使用して構築すること。
* 条件にマッチした場合、ログにメッセージを残した上で即座に drop すること。

#### 設定例

```bash
filters
  new
    Block_Dangerous_Attachments:
    if (attachment-filename == "(?i)\\.(exe|vbs|bat|scr)$") {
        log-entry("Dropped due to dangerous executable attachment");
        drop();
    }
    .
  commit
```

#### 検証方法
1. 外部から `.exe` ファイルを添付したテストメールを送信。
2. `tail mail_logs` にて `Info: Filter rule Block_Dangerous_Attachments fired` および `Message 10050 dropped` のログが出力されることを確認。

---

### サンプル 6: Content Filter による機密情報 Protection と CRES 自動暗号化

#### 問題
アウトバウンドメールの本文または添付ファイルに DLP 機密情報識別子が含まれている場合、または件名に `[SECURE]` が含まれている場合、自動的に CRES (Cisco Encryption Service) で暗号化して送信しなさい。

#### 要件
* Outgoing Content Filter 名を `Encrypt_DLP` とすること。
* 条件として DLP プリセットルールまたは件名キーワード `[SECURE]` を指定すること。

#### 設定例 (GUI 手順)

1. `Mail Policies > Outgoing Content Filters > Add Filter`:
   * Name: `Encrypt_DLP`
   * Condition:
     * `Add Condition` -> `Subject Header` -> `contains` -> `[SECURE]`
     * OR `Add Condition` -> `DLP Policy Check`
   * Action:
     * `Add Action` -> `Encrypt with Cisco Encryption Service`
     * Select Encryption Profile: `CRES_Profile`
2. `Mail Policies > Outgoing Mail Policies`:
   * `Content Filters` 列をクリックし、`Encrypt_DLP` にチェックを入れて有効化して Commit。

#### 検証方法
1. 件名に `[SECURE]` を付与したテストメールを外部宛てに送信。
2. 送信先で受信したメールが `.html` 添付ファイル付きの CRES 暗号化メールに変換されていることを確認。

---

### サンプル 7: AMP (Advanced Malware Protection) および Threat Grid サンドボックス連携

#### 問題
インバウンドメールに添付されたファイルに対し、AMP によるハッシュ照会 (File Reputation) を実行し、スコアが未確定な場合は Threat Grid へ送信して解析を行わせなさい。

#### 要件
* 不審なファイルが検出された場合、メッセージを `Virus Quarantine` へ隔離すること。

#### 設定例 (GUI 手順)

1. `Security Services > File Reputation and Analysis`:
   * `Enable File Reputation` にチェック。
   * `Enable File Analysis` にチェック。
2. `Mail Policies > Advanced Malware Protection`:
   * Edit AMP Settings for `DefaultInbound`:
     * File Reputation: `Enable`
     * File Analysis: `Enable`
     * Action for Blocked Files: `Quarantine` -> Select `Virus Quarantine`.

#### 検証方法
1. テストファイルを添付してメール送信。
2. ESA GUI `Monitor > File Analysis` ページにて提出ステータスおよび解析結果を確認。

---

### サンプル 8: 特定パートナー宛て通信における Enforced TLS 1.2/1.3 接続と Cipher 強制

#### 問題
金融パートナー企業 `partnerbank.com` 宛てのアウトバウンド通信において、TLS 1.2 以上かつ強力な暗号スイートの使用を強制し、相手側が TLS 非対応の場合は配送を拒否する設定を構築しなさい。

#### 要件
* Destination Controls を使用すること。
* TLS 設定を `Enforced` にし、証明書検証 (`Verify Certificate`) を有効化すること。

#### 設定例

```bash
destconfig
  new
    partnerbank.com
    ! TLS Status: Enforced
    ! Certificate Verification: Mandatory
    ! Minimum TLS Version: TLSv1.2
    exit
  commit
```

* **GUI の場合**:
  1. `Mail Policies > Destination Controls > Add Destination`:
     * Destination: `partnerbank.com`
     * TLS Support: `Enforced`
     * Certificate Verification: `Require Valid Certificate`
     * Minimum TLS Version: `TLSv1.2`

#### 検証方法
1. `smtpping -t partnerbank.com` または `tail mail_logs` を実行。
2. 接続ログで `TLS success: TLSv1.2 with cipher ECDHE-RSA-AES256-GCM-SHA384` が確立されていることを確認。

---

### サンプル 9: Bounce Verification (BATV / Backscatter 防御) の有効化

#### 問題
外部からの偽装バウンスバック攻撃 (Backscatter) を防ぐため、ESA で Bounce Verification (BATV) を有効化し、無効なバウンスメールを即座に破棄しなさい。

#### 要件
* 自社が送信していないメールのバウンス応答を受信した場合、Workqueue 投入前にドロップすること。

#### 設定例 (GUI 手順)

1. `Mail Policies > Bounce Verification`:
   * `Enable Bounce Verification` にチェック。
   * Shared Secret Key を設定。
2. `Mail Policies > Incoming Mail Policies > Default Policy`:
   * `Bounce Verification` タブを開き、`Enable` を選択。
   * Action on Invalid Bounce: `Drop` を選択して Commit。

#### 検証方法
1. 外部から不正な NDR (Non-Delivery Report) を送信。
2. `tail mail_logs` にて `Bounce Verification: Invalid key` が出力され、メールがドロップされることを確認。

---

### サンプル 10: Centralized Management (SMA 連携) と Centralized Quarantine 構成

#### 問題
複数台の ESA を統合管理するため、Cisco SMA (Security Management Appliance: `10.1.1.200`) に対して Spam Quarantine および Mail Tracking データを自動同期・統合する設定を構築しなさい。

#### 要件
* SSH トラフィック用の通信キーペアを構成し、SMA 側でデータを受信可能にすること。

#### 設定例 (GUI 手順)

1. `System Administration > Centralized Services > Security Management Appliance`:
   * `Enable Centralized Spam Quarantine` にチェック。
   * SMA IP Address: `10.1.1.200`
   * SSH Key: 表示された ESA Public Key を SMA 側の Trusted Keys に追加。
2. `System Administration > Centralized Services > Centralized Tracking`:
   * `Enable Centralized Tracking` にチェック。
3. `Commit Changes` をクリック。

#### 検証方法
1. ESA で処理されたスパムメールがローカルではなく SMA (`10.1.1.200`) の Spam Quarantine DB に正常転送されていることを確認。
2. SMA 上の Centralized Tracking 画面で全 ESA のログが一括検索できることを確認。

---

## ❓ 想定試験問題

CCIE Security ラボ試験・記述試験を想定した実践的な問題集です。

### 問題 1 (コンフィグ読解・トラブルシューティング)

**質問**:
ある企業で Cisco ESA を導入したところ、内部メールサーバーから外部へ送信したメールが相手先で「554 5.7.1 Relaying denied」となり送信に失敗します。以下の CLI 出力を確認し、原因と適切な対処コマンドを説明しなさい。



**解説・解答**:
* **原因**: 内部メールサーバー () がインバウンド Listener () の HAT において  に登録されていますが、 のデフォルトアクションは  であり、リレー許可 () ではありません。また、アウトバウンド専用の Listener が存在せず、 の RAT には自社ドメイン  のみが登録されているため、外部ドメイン宛てのメール送信がリレー拒否されています。
* **対処方法**:
  1.  の HAT にて内部サーバーの IP を （アクション: ）に追加する。
  2. または、独立したアウトバウンド専用 Listener () を作成し、内部サーバーからの接続に対して  を許可する。

---

### 問題 2 (設計・送信者認証)

**質問**:
Cisco ESA において DMARC 検証を導入する際、送信元ドメインの DMARC レコードが  と設定されているメッセージを受信した場合、ESA はどのように振る舞うべきか説明しなさい。

**解説・解答**:
*  (Monitoring Mode) は、送信元ドメイン所有者が不合格メールの破棄や隔離（Quarantine）を要求していない状態を意味します。
* したがって、SPF または DKIM 検証が不合格であっても、ESA はメッセージを拒否・隔離せず、正常に Workqueue 経由で配送を継続します。ただし、ESA は DMARC 集計レポート (Aggregate Report: RUA) または詳細レポート (Failure Report: RUF) 用のデータを蓄積し、送信元ドメインへレポートを送信可能にします。

---

### 問題 3 (CLI Message Filters 構文・実装)

**質問**:
特定の送信者  からのメールを受信した際、メールを即座に破棄するのではなく、管理者の確認用 Quarantine () へ隔離させ、かつヘッダーに  を追加する CLI Message Filter 構文を記述しなさい。

**解説・解答**:



---

### 問題 4 (TLS / Destination Controls トラブルシューティング)

**質問**:
特定パートナー  へのメール送信時に、Destination Controls で  を設定したところ、すべてのメールが  にて  と記録され滞留しました。この原因と 2 つの修正アプローチを説明しなさい。

**解説・解答**:
* **原因**: 相手先サーバー () の TLS 証明書が自己署名証明書であるか、中間 CA 証明書が不足しているか、あるいは ESA の Client Certificate (CA 信頼ストア) に相手側 CA 証明書がインポートされていないため、証明書検証エラーが発生しています。
* **修正アプローチ**:
  1. **セキュリティ維持**: 相手先サーバーのルート CA / 中間 CA 証明書を ESA の  に追加インポートする。
  2. **運用回避**: Destination Controls の  エントリにおいて Certificate Verification を  から  または  に変更する。

---

### 問題 5 (AMP & Threat Grid 挙動解析)

**質問**:
Cisco ESA の AMP において、ファイル評価結果が未決定と判定された添付ファイルが、どのようにして最終的に判定決定され追跡処理されるか、動作シーケンスを説明しなさい。

**解説・解答**:
1. **初回処理**: ファイルハッシュが Talos に照会されスコア未確定の場合、ESA は設定に従いファイルを Threat Grid クラウドへ自動提出します。その間、メールは設定（一時保留または通過）に従って処理されます。
2. **動的サンドボックス解析**: Threat Grid が仮想環境でファイルを実行し、挙動スコアを算出します。
3. **Retrospective Detection (追跡型判明)**: 解析結果で不審挙動が確定すると、Talos クラウド上のハッシュデータベースが更新されます。
4. **Retro-Alert 発行**: AMP は過去にそのハッシュを通過させた ESA に対して Retro-Alert（追跡警告）を発行し、管理者に通知するとともに、必要に応じて SMA/ESA 上で判定変更ログを更新します。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび各種標準規格へのリンク一覧です。

* [Cisco Secure Email Appliance Configuration Guides](https://www.cisco.com/c/en/us/support/security/email-security-appliance/products-installation-and-configuration-guides-list.html)
* [Cisco Secure Email Appliance Command Reference](https://www.cisco.com/c/en/us/support/security/email-security-appliance/products-command-reference-list.html)
* [Cisco Secure Email CLI Setup and Filtering Guide](https://www.cisco.com/c/en/us/support/docs/security/email-security-appliance/118315-config-esa-00.html)
* [DMARC, SPF, and DKIM Deployment Guide on Cisco ESA](https://www.cisco.com/c/en/us/support/docs/security/email-security-appliance/214857-deploy-dmarc-spf-and-dkim-on-cisco-email.html)
* [Cisco Secure Email and AMP Deployment Guide](https://www.cisco.com/c/en/us/td/docs/security/esa/esa14-0/user_guide/b_ESA_Admin_Guide_14-0.html)
* [Cisco Validated Design (CVD): Secure Email Architecture](https://www.cisco.com/c/en/us/solutions/design-zone/security-design-guides.html)
* [RFC 7208: Sender Policy Framework (SPF)](https://datatracker.ietf.org/doc/html/rfc7208)
* [RFC 6376: DomainKeys Identified Mail (DKIM) Signatures](https://datatracker.ietf.org/doc/html/rfc6376)
* [RFC 7489: DMARC Specifications](https://datatracker.ietf.org/doc/html/rfc7489)

---

## 📝 **補足（Notes）**

* **Message Filters のデバッグ**: CLI で  ->  を使用すると、既存メッセージやテストデータに対して作成した Message Filter が正しくマッチするか事前にテスト可能です。
* **図解: Header Mail From vs Envelope Mail From**:
  * **Envelope Mail From (MAIL FROM)**: SMTP トランザクション中に送信されるアドレス。SPF 検証およびバウンス宛先として使用。
  * **Header Mail From (From: ヘッダー)**: メール本文ヘッダーに記載され、メールクライアントに表示されるアドレス。DKIM / DMARC および FED 検証で使用。
