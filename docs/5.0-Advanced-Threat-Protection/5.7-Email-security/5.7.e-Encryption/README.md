---
layout: default
title: 5.7.e-Encryption
nav_order: 5
parent: 5.7-Email-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.7.e Encryption

Cisco Secure Email Appliance (ESA / AsyncOS for Email) における Encryption（電子メール暗号化）機能は、送信中および保存中の機密メールデータを保護し、盗聴・改ざん・なりすましを防ぐための高度なセキュリティ機能です。Cisco ESA は Cisco Secure Email Encryption Service (旧 CRES: Cisco Registered Envelope Service) を含むエンベロープ暗号化、TLS (Opportunistic / Mandatory / Mutual TLS) による送信途上の暗号化、および S/MIME (Secure/Multipurpose Internet Mail Extensions) や PGP によるメッセージレベル暗号化を包括的にサポートしています。

---

## 📘 概要

### 機能概要

Cisco ESA の暗号化機能は、メール送信経路やコンテンツの機密性要件に応じて複数の暗号化方式を提供します。

* **Cisco Secure Email Encryption Service (CRES / Envelope Encryption)**: 送信メッセージ全体（本文および添付ファイル）を AES-256 / AES-128 で暗号化し、自己復号型 HTML エンベロープにカプセル化して送信する技術です。受信者はブラウザ上で CRES クラウド キーサーバー（またはオンプレミス KeyServer）と通信して対称鍵を取得し、安全に閲覧・返信できます。
* **TLS (Transport Layer Security) 電子メール暗号化**: SMTP セッション自体を TLS (TLS 1.2 / TLS 1.3) で暗号化します。対向 MTA（Mail Transfer Agent）との間で暗号化チャネルを確立し、宛先ドメインごとに Opportunistic TLS（機会的 TLS）、Mandatory TLS（強制 TLS）、Mutual TLS（相互認証 TLS / mTLS）を柔軟に制御できます。
* **S/MIME & PGP メッセージレベル暗号化**: 公開鍵暗号基盤 (PKI) を利用し、メール受信者の公開鍵でメッセージ本文と添付ファイルを直接暗号化・電子署名します。ESA はゲートウェイ型 S/MIME 処理をサポートし、エンドユーザーの端末に証明書を個別に配布することなくゲートウェイ側で自動暗号化・復号を実行できます。

### 利用目的

1. **データ漏洩・盗聴の防止**: インターネット上を平文（TCP 25）で通過する SMTP 通信を暗号化し、第三者によるパケット盗聴や中間者攻撃 (MitM) から機密情報を保護します。
2. **規制・コンプライアンス準拠**: PCI-DSS、HIPAA、GDPR、個人情報保護法などで要求される「送信時データ暗号化」要件を確実に満たします。
3. **安全な双方向コミュニケーション**: 受信者が専用ソフトや特別な PKI 証明書を保持していなくても、標準Webブラウザのみで暗号化メールを安全に解読・返信できる仕組み（CRES）を提供します。

### どのような場面で利用するか

* **特定キーワード / DLP 連動の自動暗号化**: 件名に [SECURE] が含まれている場合や、DLP エンジンがマイナンバー・クレジットカード番号を検知した場合に、自動的に CRES 暗号化エンベロープへ変換して送信する場面。
* **金融機関・パートナー企業との mTLS 強制**: 特定のドメインとのメール送受信において、X.509 証明書による相互認証と TLS 1.3 暗号化を義務付け、証明書検証に失敗した場合は送信をブロックする場面。
* **B2B / 官公庁との S/MIME 連携**: 内部ネットワークから送信された標準メールを ESA ゲートウェイで受け取り、送信組織の秘密鍵で自動署名および宛先組織の公開鍵で自動暗号化して送信する場面。

---

## 🔑 要点

Cisco ESA における各種暗号化技術の主要な特徴・用途・比較を以下の表に整理します。

| 項目 | Cisco Secure Email Encryption (CRES) | TLS (Mandatory / Mutual TLS) | S/MIME / PGP Encryption |
| --- | --- | --- | --- |
| **特徴** | 送信メッセージを AES 暗号化し HTML エンベロープへカプセル化。クラウド KeyServer で鍵を管理。 | SMTP セッション（ホスト間通信）を SSL/TLS で暗号化。宛先ドメイン単位で制御。 | メッセージ本文・添付ファイルを受取人の公開鍵で暗号化。PKI/X.509 証明書を使用。 |
| **用途** | 不特定多数の外部受取人への機密メール送信（特別なクライアントソフト不要）。 | 特定パートナー企業やクラウドサービス (Office 365 等) との暗号化通信の強制。 | 高度な真正性保証とエンドツーエンド機密性が要求される特定の特定B2B通信。 |
| **メリット** | 受信者はWebブラウザのみで復号・返信可能。鍵の個別管理が不要。メールの開封・追跡・失効が可能。 | ユーザー操作が一切不要（完全透過的）。ヘッダー情報を含め通信路全体を防御。 | 暗号化状態がエンドポイントまで維持。ゲートウェイ処理により端末負荷と鍵配布コストを削減。 |
| **デメリット** | HTML 添付ファイルが開ける環境が必要。中央 KeyServer へのアウトバウンド HTTPS 接続が必須。 | 宛先 MTA の TLS 対応が必要。送信途中のリレー MTA で平文に戻るリスク（Hop-by-Hop）。 | 事前の証明書（Public Key）交換・登録が必要。LDAP / PKI インフラ依存。 |
| **対応機種 / ライセンス** | Cisco Secure Email Appliance (ESA) / Cisco Secure Email Encryption License 要。 | Cisco Secure Email Appliance (ESA) 標準機能（ライセンス不要）。 | Cisco Secure Email Appliance (ESA) 標準機能（内蔵 PKI エンジン利用）。 |
| **制限事項** | 大容量ファイル添付時のエンベロープサイズ上限（デフォルト 10MB〜20MB 推奨設定）。 | 相手先サーバーが TLS を拒否した場合、Mandatory TLS では配信不可（Bounce または Quarantine）。 | 受信者の有効な X.509 証明書が ESA または LDAP サーバー上に登録されていない場合は暗号化不可。 |
| **設計上の注意点** | ESA から CRES KeyServer (res.cisco.com / 443) への HTTPS 接続確保。フォールバック処理の設計。 | 証明書検証オプション（Verify Hostname / Verify CA）の適用レベルの調整。 | 証明書有効期限（CRL / OCSP）の監視と自動取得プロファイル設計。 |

---

## 🏗 動作原理

Cisco ESA の代表的な暗号化技術である Cisco Secure Email Encryption (CRES / Envelope Encryption) および Mandatory / Mutual TLS (mTLS) の詳細な通信フローを解説します。

### 1. Cisco Secure Email Encryption (CRES) エンベロープ暗号化フロー

```text
+----------+        +-------------------+        +--------------------+        +---------------------+        +--------------------+
| Endpoint |        | Cisco ESA         |        | CRES KeyServer     |        | Recipient Mail Serv.|        | Recipient Browser  |
| (Sender) |        | (Outgoing Filter) |        | (res.cisco.com)    |        | (External Domain)   |        | (External User)    |
+----+-----+        +---------+---------+        +---------+----------+        +----------+----------+        +---------+----------+
     |                        |                            |                              |                           |
     | -- 1. Send Plain Mail->|                            |                              |                           |
     |    (Subject: [SECURE]) | -- 2. Match Content Policy |                              |                           |
     |                        |    & Generate Sym Key (K)  |                              |                           |
     |                        | -- 3. HTTPS Post Key K --->|                              |                           |
     |                        |    (Store Key K with ID)   |                              |                           |
     |                        |<-- 4. Key Stored Ack ------|                              |                           |
     |                        | -- 5. Wrap Mail with K & Create HTML Envelope HTML -------|                           |
     |                        | -- 6. Send Encrypted Envelope Mail (SMTP TCP 25) -------->|                           |
     |                        |                            |                              | -- 7. Deliver Encrypted ->|
     |                        |                            |                              |    HTML Mail              |
     |                        |                            |                              |<-- 8. Open HTML Envelope--|
     |                        |                            |<================== 9. HTTPS Authenticate ==================>|
     |                        |                            |    (User Credentials & Fetch Key K via TLS 443)            |
     |                        |                            | --- 10. Return Key K ----------------------------------->|
     |                        |                            |                                                          | -- 11. Decrypt & Render
     |                        |                            |                                                          |    Mail Content in Browser
```

### 2. Destination Controls における Mandatory / Mutual TLS (mTLS) フロー

```text
+---------------+                 +------------------+                 +---------------------+
| Sender ESA    |                 | Internet / DNS   |                 | Partner Remote MTA  |
+-------+-------+                 +--------+---------+                 +----------+----------+
        |                                  |                                      |
        | --- 1. Query MX for partner.com->|                                      |
        |<--- 2. Return Remote IP ---------|                                      |
        | --- 3. TCP Handshake (Port 25) ---------------------------------------->|
        |<--- 4. TCP Established -------------------------------------------------|
        |<--- 5. 220 Remote Banner (EHL0 / STARTTLS supported) -------------------|
        | --- 6. EHLO sender.com ------------------------------------------------>|
        |<--- 7. 250-STARTTLS ----------------------------------------------------|
        | --- 8. STARTTLS Command ----------------------------------------------->|
        |<--- 9. 220 2.0.0 Ready to start TLS ------------------------------------|
        | <=================== 10. TLS 1.3 Client Hello ========================> |
        | <=================== 11. TLS 1.3 Server Hello + Cert ==================> |
        | --- 12. Validate Server Cert against Trusted CA & Hostname -------------|
        | <=================== 13. Client Cert (If Mutual TLS / mTLS) ============> |
        | <=================== 14. TLS Encrypted Tunnel Established ==============> |
        | --- 15. Encrypted MAIL FROM / RCPT TO / DATA -------------------------->|
        |<--- 16. 250 2.0.0 OK Queue for Delivery --------------------------------|
```

---

## ⚙ 動作シーケンス

Cisco ESA 内部での暗号化処理パケット/メッセージシーケンスをステップバイステップで説明します。

1. **メッセージ受信とクラシフィケーション**:
   * ESA は内部ユーザーまたはアプリケーションから送信されたメッセージを受信します（Listener: Outgoing）。
   * HAT (Host Access Table) および RAT (Recipient Access Table) による送信制御を通過後、メッセージパイプラインに入ります。
2. **ポリシー評価 (Content Filters / DLP)**:
   * **Content Filter 評価**: メッセージの Subject、Header、Body、Attachment 内のテキストをスキャンし、暗号化フラグ（例: `Subject header contains [SECURE]`）や送信者グループを判定します。
   * **DLP 評価**: DLP (Data Loss Prevention) エンジンが動作し、マイナンバー、クレジットカード番号、機密文書タグなどのポリシー違反をスキャンします。違反アクションとして Encrypt（暗号化）が指定されている場合、暗号化フラグがメッセージメタデータに付与されます。
3. **暗号化エンジンの実行 (CRES / Envelope Encryption の場合)**:
   * 暗号化アクションが起動すると、ESA はメッセージ本文とすべての添付ファイルを抽出し、ランダムな対称鍵（AES-256 ビット鍵）を生成してデータを暗号化します。
   * ESA は CRES KeyServer (res.cisco.com または指定のオンプレミス KeyServer) へ HTTPS (Port 443) 経由で生成した対称鍵とユニークなメッセージ ID を安全にアップロード・登録します。
   * ESA は暗号化されたペイロード、JavaScript、および CRES ポータルへのリンクを格納した「HTML エンベロープファイル (secure-message.html)」を構築し、元のメッセージを置き換えます。
4. **送信制御と TLS アセンブリ (Destination Controls)**:
   * ESA は宛先ドメインに対する **Destination Controls** ポリシーを評価します。
   * 宛先ドメインに Mandatory TLS または Mutual TLS が設定されている場合、対向 MTA との SMTP 通信開始時に STARTTLS コマンドを発行し、TLS ハンドシェイクを実施します。
   * 証明書検証（Verify Hostname / Verify CA）が有効な場合、対向サーバーの X.509 証明書と信頼された CA チェーンを照合します。検証に成功した場合のみ暗号化セッション上でメッセージを送信します。
5. **配信と受信者アクセス**:
   * 宛先 MTA へ正常に暗号化メッセージ（HTML エンベロープまたは TLS 暗号化パケット）が配信されます。
   * CRES エンベロープメールの場合、受信者が添付の HTML ファイルをブラウザで開くと、CRES ポータルへの認証が要求され、認証成功後に KeyServer から対称鍵がブラウザに引き渡されて平文メールが復号表示されます。


---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における Email Security Encryption（5.7.e）は、単なる暗号化の設定だけでなく、Content Filters / DLP との条件連動、Destination Controls による厳格な TLS / mTLS 強制、KeyServer プロファイル構成、および暗号化不可時のフォールバック処理が極めて重要視されます。

### Blueprintで重要なポイント

* **CRES / KeyServer Profile の構成**: ESA CLI (encrypterconfig) または GUI (System Administration > Keyserver Profiles) での KeyServer URL、認証キー、HTTPS プロキシ設定。
* **Content Filter / DLP 規則による条件分岐**:
  * 件名プレフィックス（[SECURE], [CONFIDENTIAL]）検知による暗号化。
  * ヘッダータグ (X-Sensitive-Header: true) 検知による暗号化。
  * 外部特定ドメイン送信時の非暗号化メールブロックと自動暗号化変換。
* **Destination Controls による TLS 制御**:
  * Opportunistic / Preferred / Mandatory / Mutual TLS の使い分け。
  * 証明書検証オプション (Verify CA, Verify Hostname) の明示的な有効化。
  * 暗号化スイート（TLS 1.2 / 1.3, Perfect Forward Secrecy / ECDHE）の制限要求。
* **S/MIME Profile と Certificate Management**:
  * 内蔵 CA / 外部 CA 証明書のインポート、暗号化/署名用 S/MIME プロファイルの作成。
  * 宛先公開鍵の自動検索 (LDAP / Local DB) と欠損時のフォールバック動作（Quarantine / Bounce）。

### ラボ試験で設定させられそうな内容

1. **特定件名・DLP 違反メールの CRES 暗号化**:
   * 件名に [Encrypt] が入っているメール、または添付ファイルに秘密情報が含まれている場合、Cisco Envelope Encryption を適用して外部へ送信するコンフィグの作成。
2. **パートナー企業宛通信での Mandatory Mutual TLS (mTLS) 設定**:
   * 宛先 secure-partner.com に対し、TLS セッション確立、対向サーバーの CA 証明書検証 (Verify CA)、ホスト名検証 (Verify Hostname)、および ESA 側のクライアント証明書送信を義務付ける Destination Control の作成。
3. **TLS 接続失敗時の CRES フォールバック構成**:
   * 対向 MTA が TLS に未対応または証明書検証に失敗した場合、平文送信せず自動的に CRES 暗号化エンベロープへ切替えて送信する高度な連携ポリシーの作成。
4. **S/MIME ゲートウェイ自動署名・暗号化**:
   * 特定の送信者ドメイン宛てのメールに対し、ESA 上に保持された鍵ペアで自動的に S/MIME 署名を付与して送出する設定。

### よくある設定ミス

* **KeyServer Profile の無効状態**: GUI で KeyServer Profile を作成したものの、暗号化アクション（Content Filter 内の Encrypt Message）で作成した Profile ではなく Default を指定してしまい、KeyServer 認証エラーとなるケース。
* **CRES 用 Outbound HTTPS (Port 443) の遮断**: ESA から res.cisco.com（またはオンプレミス KeyServer）への Port 443 通信がファイアウォールでブロックされており、鍵の登録・取得に失敗してメールがバウンスする設定ミス。
* **Destination Control の ドメインネームワイルドカードミス**: .partner.com と partner.com の指定ミスによるポリシー非適用。
* **TLS 証明書チェーンの不備**: Mutual TLS において、ESA 側の送信証明書に中間 CA 証明書が含まれておらず、対向 MTA で TLS ハンドシェイクエラーが発生する現象。

### コンフィグ読み取り・show・debug・トラブルシュートのポイント

* **CLI 設定確認**: encrypterconfig（KeyServer Profile の作成・管理）、destconfig（Destination Controls の TLS 設定確認）、certconfig（証明書管理）。
* **ログ追跡**: mail_logs における暗号化イベント（Encrypted: Message X encrypted with profile Y）、TLS ハンドシェイク（TLS success: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384）、TLS エラー（TLS verification failed: Hostname mismatch）。
* **CLI trace コマンド**: trace コマンドを実行し、シミュレーションメールが想定通り Content Filter の Encrypt アクションを起動し、Destination Controls で TLS が強制されるかを確認。

---

## 🛠 設定方法

Cisco ESA における CRES エンベロープ暗号化および Destination Controls TLS の具体例を掲載します。

### 1. KeyServer Profile の作成 (CLI & GUI)

#### CLI 設定手順

```text
esa.lab.local> encrypterconfig

Choose the operation you want to perform:
- NEW - Create a new Encryption Profile
- EDIT - Edit an Encryption Profile
- DELETE - Delete an Encryption Profile
- LIST - List Encryption Profiles
[]> NEW

Enter the name for the Encryption Profile:
[]> CRES_Profile

Select the KeyServer type:
1. Cisco Registered Envelope Service (CRES)
2. On-Premise KeyServer
[1]> 1

Enter CRES KeyServer URL [https://res.cisco.com]: https://res.cisco.com
Enter Account Number / Organization ID: Org12345
Select Encryption Algorithm:
1. AES256
2. AES128
[1]> 1

Enable Read Receipt? [N]: Y
Enable Security Text in Envelope? [Y]: Y

Commit the changes? [N]: Y
```

### 2. 暗号化起動用 Content Filter の作成 (GUI / CLI)

#### GUI 設定手順

1. **Mail Policies > Outgoing Content Filters** に移動し、**Add Filter** をクリックします。
2. **Filter Name**: `Encrypt_Sensitive_Emails`
3. **Conditions**:
   * **Add Condition > Subject Header**: `Header Value contains case-insensitive [SECURE]`
   * OR **Add Condition > Sensitive Information / DLP Policy**: `DLP Policy Violations match High Severity`
4. **Actions**:
   * **Add Action > Encrypt Message (Cisco Envelope Encryption)**:
     * **Encryption Profile**: `CRES_Profile`
     * **Subject Prefix**: `[Encrypted]`
     * **HTML Envelope Template**: `Default Envelope`
5. **Submit** して **Commit Changes** を実行します。

#### Outgoing Mail Policies への割り当て

1. **Mail Policies > Outgoing Mail Policies** に移動します。
2. 対象ポリシー（例: `Default Policy`）の **Content Filters** カラムをクリックします。
3. `Encrypt_Sensitive_Emails` にチェックを入れ、**Enable** を選択します。
4. **Submit** および **Commit Changes** を実行します。

### 3. Destination Controls による Mandatory Mutual TLS (mTLS) 設定

#### CLI 設定手順 (destconfig)

```text
esa.lab.local> destconfig

Choose the operation you want to perform:
- NEW - Add a new destination
- EDIT - Edit a destination
- DELETE - Delete a destination
- LIST - List destinations
[]> NEW

Enter the domain name for this destination:
[]> partner-bank.com

Destination Controls for partner-bank.com:

TLS Configuration:
1. None
2. Preferred (Opportunistic)
3. Required (Mandatory)
4. Required - Verify CA
5. Required - Verify Hostname
6. Required - Mutual TLS
[6]> 6

Select Client Certificate for Mutual TLS:
1. Default_Cert
2. Partner_mTLS_Cert
[2]> 2

Commit the changes? [N]: Y
```

---

## 🔍 検証コマンド

Cisco ESA における暗号化機能および TLS セッションの確認コマンドを表形式で整理します。

| 目的 | コマンド | 説明 |
| --- | --- | --- |
| KeyServer 設定確認 | `encrypterconfig status` | 構成済み KeyServer Profile と CRES 接続状態を表示 |
| Destination Controls 確認 | `destconfig list` | ドメインごとの TLS 強制レベル・証明書検証設定を表示 |
| TLS 動作状態確認 | `status detail` | システム全体での TLS 接続統計（成功・失敗・暗号スイート）を表示 |
| リアルタイム暗号化ログ追跡 | `tail mail_logs` | 暗号化処理・KeyServer 鍵登録・TLS ハンドシェイクを監視 |
| ログ内 TLS エラー検索 | `grep "TLS" mail_logs` | TLS ハンドシェイク失敗、証明書検証エラーメッセージを抽出 |
| ログ内 Encrypter 検索 | `grep "encrypted" mail_logs` | CRES エンベロープ暗号化が適用されたメッセージを検索 |
| メッセージ処理シミュレーション | `trace` | テスト送信をシミュレートし、Content Filter の暗号化判定を確認 |

---

## 🚨 トラブルシュート

Cisco ESA 暗号化機能における代表的な障害原因、確認コマンド、および対処方法を表形式でまとめます。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| CRES 暗号化時にメールが Bounce / Hold される | ESA から CRES KeyServer (res.cisco.com:443) への HTTPS 通信がファイアウォールでブロックされている | `tail mail_logs`<br>`telnet res.cisco.com 443` | アウトバウンド 443 通信の許可、および ESA の DNS/Proxy 設定を確認 |
| CRES KeyServer 登録エラー `Authentication Failed` | KeyServer Profile に設定した Account ID または Credentials が無効 | `encrypterconfig` | CRES アカウントポータルで Organization ID / Auth Key を再確認し修復 |
| Mandatory TLS 送信時に `TLS negotiation failed` | 対向 MTA が STARTTLS 非対応、または暗号スイートの不一致 | `grep "TLS" mail_logs`<br>`trace` | 対向 MTA の TLS 対応状況を確認し、一時的に `Preferred TLS` へ変更 |
| Mutual TLS 送信時に `Certificate verification failed` | 対向 MTA の Server Cert CA が ESA 上の Reliable CA に未登録、または Client Cert 不正 | `certconfig status`<br>`grep "TLS" mail_logs` | 対向 CA 証明書を ESA の Trusted Root CA に追加インポート、中間証明書の鎖を確認 |
| 受信者が CRES エンベロープを開けない | 受信者環境で Active Scripting / JavaScript が無効化されている | 受信者端末のブラウザ設定 | ブラウザの JavaScript 有効化、または CRES ポータルログイン用 URL 直接アクセスを案内 |
| 暗号化メールの件名プレフィックスが付与されない | Content Filter 内の `Encrypt Action` で Subject Prefix オプションが未設定 | Content Filter 設定 | Content Filter の Encrypt アクション設定で `Subject Prefix: [Encrypted]` を指定 |
| S/MIME 暗号化時に `Recipient Certificate Not Found` | 受信者の X.509 公開鍵証明書が ESA のローカル DB や LDAP に存在しない | `smimeconfig` | 受信者証明書を ESA に手動登録するか、証明書参照先 LDAP サーバーの設定を見直し |
| 大容量添付ファイルメールが CRES 暗号化に失敗 | エンベロープ生成時のメモリ制限または Max Message Size 超過 | `tail mail_logs` | 最大メッセージサイズ拡張、または CRES 大容量ファイル送信オプションを有効化 |

---

## ⚠ 制限事項

* **KeyServer 依存性**: CRES (Cisco Secure Email Encryption Service) は外部 CRES クラウド KeyServer へのアウトバウンド 443 接続が必須です。ネットワーク隔離環境ではオンプレミス KeyServer の構築が必要です。
* **HTML 制限**: エンベロープ暗号化（CRES）メッセージは HTML/JavaScript 添付ファイル構造となるため、受信側の厳格なセキュリティフィルター（添付ファイル拡張子拒否等）によってブロックされる可能性があります。
* **ライセンス要件**: CRES / Cisco Secure Email Encryption を利用するには、有効な **Cisco Secure Email Encryption License** が必要です（通常の Opportunistic/Mandatory TLS は標準機能に含まれます）。


---

## 🔄 他技術との関連

Cisco ESA の Encryption 機能は、単一のモジュールとして機能するのではなく、ESA 内部の多様なセキュリティエンジンおよびネットワーク技術と高度に連携します。

* **DLP (Data Loss Prevention)**: DLP ポリシーでマイナンバー、クレジットカード情報（PCI-DSS）、特許情報等の機密データを検出した際、遮断（Drop）する代わりに自動的に CRES 暗号化を適用して安全に送信する修復連携。
* **Content Filters**: 件名キーワード（[SECURE]）、カスタム X-Header、特定の送信者グループ・宛先ドメインなどの多様な条件に基づいて暗号化アクション（Cisco Envelope Encryption、S/MIME Encryption）を動的にトリガー。
* **Destination Controls**: 宛先ドメインごとの TLS 要求レベル（Opportunistic / Mandatory / Mutual TLS）、暗号化アルゴリズム、証明書検証ポリシーの一括強制管理。
* **External KeyServer / CRES Cloud Services**: クラウド基盤 (res.cisco.com) とリアルタイムに同期し、暗号鍵の生成・取得・失効・読破通知（Read Receipt）要求を処置。
* **SMA (Security Management Appliance)**: 複数台の ESA で発生した暗号化ログ、CRES 鍵生成イベント、TLS セッションレポートを集中収集・可視化。

---

## 🧩 比較表

Cisco ESA がサポートする各種暗号化方式の技術仕様と特徴を徹底比較します。

| 比較項目 | Cisco CRES Envelope Encryption | Mandatory TLS (STARTTLS) | Mutual TLS (mTLS) | Gateway S/MIME Encryption |
| --- | --- | --- | --- | --- |
| **暗号化対象** | メッセージ本文・添付ファイル（ペイロード） | SMTP 伝送チャネル（通信路） | SMTP 伝送チャネル（通信路） | メッセージ本文・添付ファイル（ペイロード） |
| **暗号鍵の管理** | CRES クラウド / KeyServer が動的発行・管理 | 送信元/宛先 MTA の X.509 証明書 | 送信元/宛先 MTA の X.509 相互証明書 | 送信者・受信者の PKI/S/MIME X.509 証明書 |
| **受信者の要件** | 標準 Web ブラウザとインターネット接続のみ | STARTTLS 対応 SMTP サーバー | STARTTLS ＆ 相互証明書検証対応 SMTP サーバー | S/MIME 対応メールクライアント または 復号ゲートウェイ |
| **通信路上の安全性** | リレーサーバー上でも暗号化状態を保持 | 送信元〜宛先間のみ（中間リレーで平文化リスク） | 特定の直連パートナー間のみ（エンドツーエンド） | リレーサーバー上でも暗号化状態を保持 |
| **認証メカニズム** | 受信者の CRES パスワード / SSO 認証 | サーバー証明書検証（Option: CA / Hostname） | 相互 X.509 証明書検証 (Client + Server Cert) | 受信者の X.509 公開鍵による暗号化 |
| **メッセージ追跡・失効** | CRES ポータルで送信後に開封追跡・閲覧権限の即時失効が可能 | 不可（送信完了後は制御不可） | 不可（送信完了後は制御不可） | 不可（送信完了後は制御不可） |
| **主要用途** | 不特定多数の外部顧客・取引先への安全なメール送信 | 一般的な B2B 通信の送信時暗号化 | 金融機関・医療・政府関係者との厳格な相互認証通信 | 高度の機密性が要求される特定の取引先との通信 |

---

## 💡 ベストプラクティス

Cisco 公式ドキュメントおよび Cisco Live に基づく、ESA 暗号化機能の設計・運用ベストプラクティスを整理します。

1. **暗号化トリガーの冗長化設計**:
   * 単一の件名キーワード（[SECURE]）だけに頼るのではなく、DLP ポリシーや Content Filter を組み合わせ、ユーザーの失念による平文送信を防止します。
2. **KeyServer Profile の高可用性確保**:
   * オンプレミス KeyServer を使用する場合、プライマリおよびセカンダリ KeyServer URL をプロファイル内に登録し、自動フェイルオーバーを有効化します。クラウド CRES (res.cisco.com) を利用する場合は、ESA のアウトバウンド 443 通信の二重化経路を確保します。
3. **Destination Controls でのフォールバックポリシー設定**:
   * Mandatory TLS を設定するドメインに対しては、相手先サーバーのメンテナンスや証明書期限切れによる配信不能に備え、あらかじめ「TLS 失敗時に CRES エンベロープへ自動切替」または「Quarantine 保持＋管理者通知」のフォールバックアクションを定義しておきます。
4. **証明書検証の段階的導入**:
   * Destination Controls で突然 Verify Hostname や Mutual TLS を全ドメインに一括適用すると大規通信障害の原因となります。まず Preferred TLS でログを分析し、相手先 MTA の証明書チェーンが正しく検証できるか確認した上で特定ドメインに限定して適用します。
5. **暗号スイートとプロトコルの最適化**:
   * 非推奨となった SSLv3, TLS 1.0, TLS 1.1 を無効化し、TLS 1.2 / TLS 1.3 のみを許可します。また、Perfect Forward Secrecy (PFS / ECDHE) を優先する Cipher Suite スキャン順序を設定します。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### 演習サンプル 1: 件名キーワード `[SECURE]` による CRES 暗号化

#### 問題
社内ユーザーが送信する外部宛てメールの件名に `[SECURE]` または `[CONFIDENTIAL]` が含まれている場合、ESA で CRES エンベロープ暗号化を自動適用して送信してください。

#### 要件
1. 件名（Subject）でケースインセンシティブに `[SECURE]` または `[CONFIDENTIAL]` を検知すること。
2. CRES プロファイル名 `CRES_Corporate_Profile` を使用してエンベロープ暗号化を実行すること。
3. 暗号化後の件名プレフィックスとして `[Encrypted]` を自動付与すること。

#### 設定例

##### 1. CLI による KeyServer Profile の作成
```text
esa.lab.local> encrypterconfig

Choose the operation you want to perform:
- NEW - Create a new Encryption Profile
- EDIT - Edit an Encryption Profile
- DELETE - Delete an Encryption Profile
- LIST - List Encryption Profiles
[]> NEW

Enter the name for the Encryption Profile:
[]> CRES_Corporate_Profile

Select the KeyServer type:
1. Cisco Registered Envelope Service (CRES)
2. On-Premise KeyServer
[1]> 1

Enter CRES KeyServer URL [https://res.cisco.com]: https://res.cisco.com
Enter Account Number / Organization ID: Org998877
Select Encryption Algorithm:
1. AES256
2. AES128
[1]> 1

Enable Read Receipt? [N]: Y
Enable Security Text in Envelope? [Y]: Y

Commit the changes? [N]: Y
```

##### 2. GUI による Outgoing Content Filter の作成
* **Name**: `Filter_Trigger_CRES_Keyword`
* **Conditions**:
  * Condition 1: `Subject Header` -> `contains case-insensitive [SECURE]`
  * Condition 2: `Subject Header` -> `contains case-insensitive [CONFIDENTIAL]`
  * Condition Rule: `Match Any Condition`
* **Actions**:
  * Action: `Encrypt Message (Cisco Envelope Encryption)`
    * **Profile**: `CRES_Corporate_Profile`
    * **Subject Prefix**: `[Encrypted]`
    * **HTML Template**: `Default Envelope`

##### 3. Outgoing Policy への適用
* **Mail Policies > Outgoing Mail Policies > Default Policy > Content Filters**:
  * `Filter_Trigger_CRES_Keyword` を有効化。
  * `Commit Changes` を実行。

#### 検証方法
```text
esa.lab.local> trace

Select the listener to trace:
1. OutgoingListener
[1]> 1

Enter sender address: user1@corp.local
Enter recipient address: external@partner.com
Enter Subject: Important Data [SECURE]

--- Trace Results ---
Policy Matched: Default Policy
Content Filter Matched: Filter_Trigger_CRES_Keyword
Action Taken: Encrypt Message (CRES_Corporate_Profile)
Status: Message Encrypted successfully and queued for delivery.
```

---

### 演習サンプル 2: DLP 高重症度違反メールの自動 CRES 暗号化

#### 問題
DLP ポリシーで重要情報の違反（High Severity）が発生した場合、メールを破棄せず自動的に CRES 暗号化を適用して外部へ送信してください。

#### 要件
1. DLP Policy `PCI_DSS_Policy` の High Severity にて暗号化アクションを設定すること。
2. 送信者に対して「暗号化されて送信された」旨の通知メール（Notification）を発行すること。

#### 設定例

##### 1. DLP Policy アクションの設定 (GUI)
* **Mail Policies > DLP Policy Manager > Custom Policy: PCI_DSS_Policy**:
  * **High Severity Action**:
    * **Action**: `Encrypt (Cisco Envelope Encryption)`
    * **Profile**: `CRES_Corporate_Profile`
    * **Subject Modification**: Prepend `[SECURE-DLP]`
    * **Sender Notification**: `Notify Sender with Custom Text: "Your email contained sensitive data and was automatically encrypted."`
* **Mail Policies > Outgoing Mail Policies > Default Policy**:
  * DLP カラムで `PCI_DSS_Policy` を指定し `Enable`。

#### 検証方法
```text
esa.lab.local> tail mail_logs

Info: MID 5052 DLP Policy 'PCI_DSS_Policy' matched (High Severity).
Info: MID 5052 Custom action triggered: Encrypting message with profile CRES_Corporate_Profile.
Info: MID 5052 Encrypted with CRES Key ID 8839201.
Info: MID 5053 Sender Notification sent to user1@corp.local.
```


### 演習サンプル 3: パートナー企業向け Mandatory TLS 制御
Destination Controls で partner-bank.com を登録すること。
TLS Configuration: Required - Verify Hostname
Info: DCID 9012 TLS success: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384
---

### 演習サンプル 6: 送信 S/MIME 自動署名・暗号化設定

#### 問題
社内送信者 user1@corp.local から送信される外部向けメールに対し、ESA ゲートウェイで自動的に S/MIME 署名および受信者の公開鍵による S/MIME 暗号化を適用してください。

#### 要件
1. ESA 上に Corp_Internal_SMIME_Profile を作成すること。
2. 受信者公開鍵を LDAP または ローカル DB から自動検索すること。

#### 設定例

##### 1. CLI での S/MIME Profile 作成
```text
esa.lab.local> smimeconfig

Choose the operation you want to perform:
- NEW - Add S/MIME Profile
- EDIT - Edit Profile
[]> NEW

Enter Profile Name: Corp_Internal_SMIME_Profile
Select Signing Certificate: Gate_Signing_Cert
Certificate Store: Local DB + Active Directory LDAP

Commit the changes? [N]: Y
```

##### 2. Content Filter での S/MIME 適用
* Condition: Envelope Sender matches user1@corp.local
* Action: S/MIME Sign and Encrypt with Profile: Corp_Internal_SMIME_Profile

#### 検証方法
```text
esa.lab.local> trace

Sender: user1@corp.local
Recipient: client@partner.com

--- Trace Results ---
Matched Content Filter: S/MIME_Auto_Sign_Encrypt
Action Taken: S/MIME Signed with 'Gate_Signing_Cert' and Encrypted with recipient public key.
```


---

### 演習サンプル 7: 受信 S/MIME 自動復号および署名検証

#### 問題
外部から ESA に着信した S/MIME 暗号化・署名メールを ESA ゲートウェイで自動復号・署名検証し、ヘッダーに検証結果を付与して内部メールサーバーへ配送してください。

#### 要件
1. S/MIME 署名検証結果をヘッダー X-SMIME-Verification: PASS/FAIL として挿入すること。
2. 復号失敗メールは SMIME_Failed_Quarantine に隔離すること。

#### 設定例

##### 1. Inbound S/MIME Decryption 設定 (GUI)
* Mail Policies > Inbound Mail Policies > Default Policy > S/MIME:
  * Decryption: Enabled
  * Verification: Enabled
  * Failed Decryption Action: Quarantine to SMIME_Failed_Quarantine

##### 2. Content Filter による検証結果ヘッダー挿入
* Condition: S/MIME Signature Verification Status is PASS
* Action: Add Header: X-SMIME-Verification: PASS

#### 検証方法
```text
esa.lab.local> tail mail_logs

Info: MID 8010 Inbound S/MIME Message detected.
Info: MID 8010 Decrypted successfully using local private key.
Info: MID 8010 S/MIME Signature verified (Signer: sender@partner.com, Status: Valid).
Info: MID 8010 Header 'X-SMIME-Verification: PASS' added.
```
---

### 演習サンプル 8: Outbound CRES KeyServer 接続用の Proxy 構成

#### 問題
ESA から CRES KeyServer (res.cisco.com) への直接 443 通信が禁止されている環境で、明示的 HTTP/HTTPS プロキシ 10.1.1.100:8080 経由で CRES 通信を行うよう設定してください。

#### 要件
1. Proxy Server オブジェクト Corp_Proxy (IP: 10.1.1.100, Port: 8080) を作成すること。
2. KeyServer Profile のアウトバウンド通信に Corp_Proxy を割り当てること。

#### 設定例

```text
esa.lab.local> proxyconfig

Choose the operation you want to perform:
- NEW - Create Proxy Profile
[]> NEW

Enter Proxy Profile Name: Corp_Proxy
Enter Proxy Host IP/FQDN: 10.1.1.100
Enter Proxy Port: 8080
Requires Authentication? [N]: N

Commit changes? [N]: Y

esa.lab.local> encrypterconfig
Choose operation: EDIT
Select Profile: CRES_Corporate_Profile
Use Proxy Profile for CRES Connections? [N]: Y
Select Proxy Profile: Corp_Proxy

Commit changes? [N]: Y
esa.lab.local> commit
```

#### 検証方法
```text
esa.lab.local> encrypterconfig status

Profile Name: CRES_Corporate_Profile
KeyServer URL: https://res.cisco.com
Proxy Profile: Corp_Proxy (10.1.1.100:8080)
KeyServer Connectivity Test: SUCCESS (HTTP 200 OK via Proxy 10.1.1.100)
```
---

### 演習サンプル 9: TLS 1.3 および Perfect Forward Secrecy (PFS) 暗号スイートの制限

#### 問題
すべての Destination Controls における TLS 通信で、脆弱な暗号スイートを排除し、TLS 1.2 / TLS 1.3 または ECDHE / Perfect Forward Secrecy (PFS) 対応スイートのみを許可してください。

#### 要件
1. Minimum TLS Version を TLSv1.2 に設定すること。
2. Cipher Suite 文字列として ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:TLS_AES_256_GCM_SHA384 を強制すること。

#### 設定例

```text
esa.lab.local> ciphersconfig

Select Listener or Destination Controls Ciphers:
1. Inbound Listener Ciphers
2. Outbound Destination Controls Ciphers
[2]> 2

Enter Cipher String:
[]> ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:TLS_AES_256_GCM_SHA384

Commit the changes? [N]: Y
esa.lab.local> commit
```

#### 検証方法
```text
esa.lab.local> destconfig testpartner.com

Testing TLS handshake with cipher suite restrictions...
Info: TLS Handshake Successful using TLSv1.3 (TLS_AES_256_GCM_SHA384). PFS Enabled.
```

---

### 演習サンプル 10: 暗号化添付ファイルの検出と CRES 再暗号化ポリシー

#### 問題
外部へ送信されるメールに「パスワード保護された ZIP 添付ファイル」が含まれている場合、セキュリティポリシー違反として自動的に解凍不可能メッセージを CRES 暗号化エンベロープで包み直して送信してください。

#### 要件
1. Attachment Scanning で Encrypted / Password-Protected Archives を検出すること。
2. メッセージ全体を CRES プロファイル CRES_Corporate_Profile で再暗号化して送出すること。

#### 設定例

##### 1. Outgoing Content Filter の作成 (GUI)
* Name: Filter_Encrypted_Attachment_ReEncrypt
* Condition: Attachment File Info > Encrypted / Password Protected is True
* Actions:
  * Add Header: X-Encrypted-Attachment-Detected: True
  * Encrypt Message (Cisco Envelope Encryption): CRES_Corporate_Profile
  * Subject Prefix: [SECURE-CONTAINER]

##### 2. Policy 適用とコミット
* Mail Policies > Outgoing Mail Policies > Default Policy > Content Filters:
  * Filter_Encrypted_Attachment_ReEncrypt を有効化してコミット。

#### 検証方法
```text
esa.lab.local> trace

Sender: user1@corp.local
Recipient: client@external.com
Attachment: archive.zip (Password Protected)

--- Trace Results ---
Condition Matched: Attachment Encrypted/Password Protected = True
Content Filter Matched: Filter_Encrypted_Attachment_ReEncrypt
Action Taken: Message Encrypted via CRES_Corporate_Profile with Subject Prefix [SECURE-CONTAINER].
```


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験を想定した実践的な試験問題と解答解説です。コンフィグ読解、トラブルシューティング、デザイン、および実装をバランスよく集録しています。

---

### 問題 1（トラブルシューティング）

**背景・シナリオ:**
組織の ESA から特定の取引先宛てにメールを送信した際、すべてのメールが配信されずにキューに溜まり、最終的にバウンスしてしまいます。mail_logs を調査したところ、以下のログが出力されていました。

```text
Info: DCID 4010 Connecting to 192.0.2.25:25 port 25.
Info: DCID 4010 Connected to 192.0.2.25.
Info: DCID 4010 Sending EHLO esa.corp.local
Info: DCID 4010 Capabilities: 250-STARTTLS
Info: DCID 4010 Sending STARTTLS
Info: DCID 4010 TLS success: TLSv1.3 with cipher TLS_AES_256_GCM_SHA384
Warn: DCID 4010 TLS verification failed: Certificate chain validation failed. Local issuer certificate not found.
Warn: DCID 4010 Delivery failed: Mandatory TLS verification error.
```

**質問:**
1. この通信障害の根本原因を説明してください。
2. ESA 側の設定変更のみで、通信の機密性を維持しつつ問題を解決するための適切な処置を答えてください。

**解答と解説:**
1. **根本原因**: Destination Controls で対象ドメインに対し Required - Verify CA または Required - Verify Hostname が設定されていますが、相手先サーバーが提示した証明書を署名したルート CA が、ESA 側の信頼できる CA 証明書ストアに登録されていないため、証明書チェーンの検証に失敗してセッションが切断されています。
2. **処置**:
   * **根本対策**: 対向のルート CA 証明書を取得し、ESA の System Administration > Certificates > Trusted Certificate Authority にインポートします。
   * **緊急対策**: 一時的に Destination Controls の当該ドメイン設定で TLS 要求レベルを Required (Mandatory)（証明書検証なしの強制 TLS）へ変更します。
---

### 問題 2（コンフィグ読解・ポリシー動作判定）

**背景・シナリオ:**
以下は ESA の CLI コンフィグの一部および適用されている Outgoing Content Filter の定義です。

```text
Destination Controls Policy:
Domain: partner-domain.com
TLS Configuration: Required - Mutual TLS
Client Certificate: System_Default_Cert

Outgoing Content Filter 'Filter_Encrypt_Check':
Condition: Envelope Sender matches "@corp.local" AND Subject Header contains "[CONFIDENTIAL]"
Action: Encrypt Message (Cisco Envelope Encryption: Profile 'CRES_Default')
```

ユーザーが件名 `Important Plan [CONFIDENTIAL]` で partner-domain.com の宛先へメールを送信しました。対向の MTA は STARTTLS に対応していますが、ESA 側の Client Certificate System_Default_Cert が有効期限切れとなっています。

**質問:**
このメールは最終的にどのように処理され、受信者に届くか否かを理由とともに説明してください。

**解答と解説:**
* **処理結果**: メールは対向 MTA へ配信されず、送信失敗としてバウンスされます。
* **理由**:
  1. Content Filter の条件に合致し、メッセージは CRES 暗号化エンベロープ（HTML ファイル）に変換されます。
  2. メッセージ送信時、Destination Controls により partner-domain.com に対して Required - Mutual TLS が要求されます。
  3. Mutual TLS のハンドシェイク時、ESA は System_Default_Cert を提示しますが、証明書が有効期限切れであるため対向 MTA によって TLS セッションの確立が拒否されます。
  4. CRES 暗号化されたメッセージであっても、Destination Controls の Mandatory Mutual TLS 要件をクリアできないため、SMTP レベルで送信がブロックされます。

---

### 問題 3（デザイン・要件定義）

**背景・シナリオ:**
社内の特定の送信グループからの外部宛てメールで件名に `[PUBLIC]` が含まれていない場合は必ず CRES 暗号化を適用し、パートナー `auditor-partner.com` の場合のみ相互認証 TLS (mTLS) で送信するポリシーを設計します。

**質問:**
この要件を実現するための ESA ポリシー構成を説明してください。

**解答と解説:**
1. **Destination Controls の構成**:
   * Global Default: Preferred (Opportunistic TLS)
   * Domain auditor-partner.com: Required - Mutual TLS
2. **Outgoing Content Filter の作成**:
   * Filter Name: Mandatory_CRES_Filter
   * Condition: Sender matches Group AND Subject does NOT contain [PUBLIC] AND Recipient Domain does NOT match auditor-partner.com
   * Action: Encrypt Message (Cisco Envelope Encryption: CRES_Profile)
3. **Outgoing Mail Policy への割り当て**: 上記 Content Filter を対象ポリシーに適用。
---

### 問題 4（実装・トラブルシューティング）

**背景・シナリオ:**
ESA で CRES エンベロープ暗号化を適用したメールを外部ユーザーへ送信したところ、複数の受信者から「添付の HTML ファイルを開こうとするとブラウザでタイムアウトエラーになり、暗号化メールが解読できない」というクレームが発生しました。

**質問:**
1. 考えられるネットワーク的原因を 2 つ挙げてください。
2. ESA 管理者および受信者側で確認・対処すべき項目をそれぞれ説明してください。

**解答と解説:**
1. **考えられる原因**:
   * **原因 A**: 受信者側のネットワーク・ファイアウォールで、CRES クラウド KeyServer (res.cisco.com:443) へのアウトバウンド HTTPS 接続がブロックされている。
   * **原因 B**: 受信者端末のブラウザまたはアクティブコンテンツセキュリティポリシーにより、HTML エンベロープ内の JavaScript 実行（KeyServer への非同期通信）が遮断されている。
2. **確認・対処項目**:
   * **受信者側の対処**:
     * 受信者端末から https://res.cisco.com へ直接ブラウザでアクセスできるか確認（ポート 443 の開通確認）。
     * ブラウザの JavaScript 有効化、または CRES ログインポータル URL へ直接アクセスしてメール本文を表示させる。
   * **ESA 管理者側の対処**:
     * CRES エンベロープテンプレートのテキストに「解読できない場合は https://res.cisco.com に直接アクセスしてください」との注記を追加する。

---

### 問題 5（総合理解・ベストプラクティス）

**質問:**
Cisco ESA における「CRES エンベロープ暗号化」と「Mandatory TLS」のセキュリティ保護範囲の違いを、通信経路とデータ保存の観点から比較・説明してください。

**解答と解説:**
* **Mandatory TLS**:
  * **保護範囲**: 送信元 ESA と対向 MTA 間の「ネットワーク伝送チャネル (Transport Layer)」のみを暗号化。
  * **制限**: 対向 MTA に到着した時点でメッセージは平文に復号され、以降のリレーや相手のメールサーバー内では平文で保存されます。
* **CRES エンベロープ暗号化**:
  * **保護範囲**: メッセージ本文および添付ファイル自体の「データ (Payload)」を端末まで直接暗号化。
  * **利点**: 中間リレー MTA や宛先メールサーバー上でもメッセージは暗号化された HTML エンベロープとして保存され、受信者が CRES KeyServer で認証を成功させるまで平文データが露出することはありません。


---

## 🔗 参考リソース

Cisco 公式ドキュメント、Cisco Live 資料、Configuration Guide、および Technical Notes へのハイパーリンク集です。

* [Cisco Secure Email Gateway Configuration Guides](https://www.cisco.com/c/en/us/support/security/email-security-appliance/products-installation-and-configuration-guides-list.html)
* [Cisco Secure Email Encryption Service Documentation](https://www.cisco.com/c/en/us/support/security/email-encryption/tsd-products-support-series-home.html)
* [Cisco Technical Support: TLS Configuration on Cisco Secure Email](https://www.cisco.com/c/en/us/support/docs/security/email-security-appliance/118029-config-esa-00.html)
* [Cisco Design Zone: Security Architecture Guides](https://www.cisco.com/c/en/us/solutions/design-zone/security-design-guides.html)

---

## 📝 **補足（Notes）**

### 学習メモ・要点まとめ

1. **暗号化プロトコルの階層的理解**:
   * **Transport Layer (TLS)**: MTA 間通信の保護（Hop-by-Hop）。
   * **Message Payload Layer (CRES / S/MIME / PGP)**: メッセージ本体の保護（End-to-End または Gateway-to-End）。
2. **CRES トラブルシューティングの3大ポイント**:
   * Outbound Port 443 (HTTPS) の到達性確認。
   * Account Organization ID / Auth Key の整合性。
   * 受信者ブラウザでの閲覧認証とネットワーク接続の確認。
3. **Destination Controls の優先度順位**:
   * ドメイン固有設定は Global Default 設定より常に優先されます。
   * 証明書検証エラー時はデフォルトでメッセージが一時保留またはバウンスされるため、Verify Hostname 導入時は対向サーバーの FQDN 事前検証が必須です。
