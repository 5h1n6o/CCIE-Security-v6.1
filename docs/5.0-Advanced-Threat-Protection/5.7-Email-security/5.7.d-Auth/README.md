---
layout: default
title: 5.7.d-Auth
nav_order: 4
parent: 5.7-Email-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.7.d Authentication

Cisco Secure Email Appliance (ESA / AsyncOS) における電子メール送信者検証・認証技術（SPF, DKIM, DMARC, DomainKeys, Forged Email Detection, S/MIME, SMTP Authentication, TLS/mTLS）は、送信元IPアドレスの偽装、ドメインスプーフィン名（なりすまし）、メッセージ改ざん、およびデータ盗聴を防ぎ、電子メール通信の信頼性と真正性を保証するための基幹セキュリティメカニズムです。

---

## 📘 概要

送信者認証技術（Email Authentication）は、SMTPプロトコル固有の脆弱性である「送信元アドレス（MAIL FROM や Header From）を容易に偽装できる問題」に対処するため、DNSレコード、公開鍵暗号、電子署名、証明書評価、およびポリシー照合を組み合わせて電子メールの送信元妥当性を評価・制限する一連の機能群です。

### 機能概要

* **SPF (Sender Policy Framework)**: ドメイン所有者がDNS txtレコードに公開した許可送信サーバーIPリストに基づき、SMTPセッションにおける `HELO/EHLO` および `MAIL FROM` (Envelope Sender) のIPアドレスが正当であるかを検証します。
* **DKIM (DomainKeys Identified Mail)**: 送信側ESAが秘密鍵を用いてメッセージのヘッダーおよび本文から暗号化ハッシュ署名（`DKIM-Signature` ヘッダー）を作成・付与し、受信側ESAが送信元ドメインのDNSから取得した公開鍵で署名を検証することで、ヘッダー/本文の改ざん防止と送信ドメインの証明を行います。
* **DMARC (Domain-based Message Authentication, Reporting, and Conformance)**: SPF検証とDKIM検証の結果、および `Header From` ドメインとのアライメント（一致関係：Strict / Relaxed）を統合評価し、送信側が宣言したポリシー（`none`, `quarantine`, `reject`）に従って不合格メールの処理（受入、隔離、拒否）を実施するとともに、失敗レポート（RUA / RUF）の送信・生成を行います。
* **DomainKeys**: DKIMの前身となるレガシーな電子署名検証・署名付与プロトコル。
* **Forged Email Detection (FED)**: ビジネスメール詐欺 (BEC / Executive Spoofing) 対策として、送信者のディスプレイ名（Display Name）や Header From アドレスが、社内の要職者（役員等）や保護対象ドメインと一致・酷似していないかをインスペクションし、なりすましメールを検知・処理します。
* **S/MIME (Secure/Multipurpose Internet Mail Extensions)**: X.509 PKI証明書を使用して、E2E（またはGateway-to-Gateway / Gateway-to-User）でメールの暗号化（機密性）およびデジタル署名（完全性・不可認性）と復号・署名検証を実行します。
* **SMTP Authentication (SASL)**: 送信クライアントまたはリレーサーバーがESA経由でメールを送信する際、SMTP AUTH（PLAIN, LOGIN, CRAM-MD5等）を用いてローカルデータベースや外部LDAP/RADIUSサーバーに対しユーザー認証を強制します。
* **TLS / mTLS (Transport Layer Security / Mutual TLS)**: SMTPセッション（TCP 25）をTLS/SSLで暗号化し、盗聴・改ざんを防ぐとともに、相互証明書検証（mTLS）によりピアサーバーのアイデンティティを証明します。

### 利用目的

1. **ドメインなりすまし・フィッシング防御**: 自社ドメインを騙った偽造メールの外部送信や、取引先・外部からの偽造メールの受信を水際でブロックします。
2. **ビジネスメール詐欺 (BEC) / CEO詐欺対策**: ディスプレイ名の偽装や類似ドメイン（タイポスクワッティング）による不正な送金指示・情報搾取要求を検出・無効化します。
3. **メール配信率 (Deliverability) の向上**: 自社送信メールにSPF, DKIM, DMARC署名を付与し、受信側メールサーバー（Gmail, Microsoft 365, 他社ESA）でのスパム判定リスクを大幅に低減します。
4. **通信途上の盗聴・改ざん防止**: S/MIMEによる本文・添付ファイルの暗号化およびTLS/mTLSによる通信経路暗号化により、機密情報の漏洩を保護します。

### どのような場面で利用するか

* **インバウンドメール受信時**: HAT (Host Access Table) または Mail Policies / HAT 段階で Incoming Verification (SPF / DKIM / DMARC / FED) を有効化し、なりすましメールを即座に拒否・パージ・隔離する場合。
* **アウトバウンドメール送信時**: Domain Keys / DKIM Signing 機能を有効化して自社ドメインの署名を付与し、DNSにSPF / DKIM / DMARC ポリシーを適用して自社ドメインの保護を図る場合。
* **リモートユーザー / サードパーティ送信時**: Outbound Listener で SMTP Authentication を要求し、認証されたユーザーのみにリレー（Relay）を許可する場合。
* **特定の重要パートナーとの通信時**: 特定のドメイン宛通信に対して Mandatory TLS または mTLS（クライアント証明書検証付き）を強制する場合。

---

## 🔑 要点

Cisco ESAにおける電子メール認証・検証機能の主要コンポーネントと設計上の考慮事項を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | DNSベース検証（SPF, DKIM, DMARC）、公開鍵暗号署名（DKIM, S/MIME）、ヘッダーインスペクション（FED）、アクセス制御（SMTP Auth, TLS/mTLS）の多層防衛。 |
| **用途** | 送信者アドレス偽装防止、メール改ざん検知、BEC対策、暗号化通信の確保、リレー制御。 |
| **メリット** | インバウンド受信メールの信頼度向上、自社ドメインの評判（Reputation）保護、送信者認証失敗時の自動修復（Quarantine/Drop/Header Tagging）。 |
| **デメリット** | DNS参照依存によるルックアップ遅延リスク、S/MIME証明書管理（CRL/OCSP）の運用負荷、厳格すぎるDMARC rejectポリシーによる正当メール誤検知リスク。 |
| **対応機種** | Cisco Secure Email Appliance (ESA C-Series, Virtual ESA / Cloud Email Security)。 |
| **制限事項** | 転送メール（Forwarded Email）におけるSPFブレイク問題（SRS未導入時）、DMARCアライメント判定時のサブドメイン扱い（Strict vs Relaxed）の差違。 |
| **設計上の注意点** | SPFルックアップ制限（10 DNSルックアップ上限）、DKIM鍵長（1024bit / 2048bit）とDNS TXTサイズ制限、TLS暗号スイートの適合性、mTLS証明書SAN/CNチェック。 |

---

## 🏗 動作原理

電子メール認証プロトコルの基本構造と、ESA内部でのインバウンド検証処理フローを説明します。

### 1. SPF, DKIM, DMARC の概念とアライメント関係

* **SPF**: `MAIL FROM: <user@example.com>` (RFC 5321 Envelope Sender) のドメイン `example.com` に記載されたDNS SPFレコードと送信元IPアドレスを比較。
* **DKIM**: メッセージ内の `DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1; ...` ヘッダーからドメイン `d=` とセレクタ `s=` を取得し、DNS `selector1._domainkey.example.com` の公開鍵でヘッダー・本文ハッシュを検証。
* **DMARC**:
  1. `Header From: <user@example.com>` (RFC 5322) のドメインを取得。
  2. **SPF Alignment**: SPFで検証されたドメインと `Header From` ドメインが一致しているか判定（Relaxed: サブドメイン一致許容、Strict: 完全一致）。
  3. **DKIM Alignment**: DKIMで検証成功した `d=` ドメインと `Header From` ドメインが一致しているか判定。
  4. **DMARC Evaluation**: SPF Alignment かつ SPF Pass、または DKIM Alignment かつ DKIM Pass のいずれか一方でも満たせば **DMARC Pass**。両方失敗・非アライメントの場合は **DMARC Fail** となり、DNS DMARCレコード（`p=none/quarantine/reject`）に応じた処理を実行。

### 2. Forged Email Detection (FED) のインスペクション原理

* ESAの内部辞書（Dictionary）に役員名や重要ユーザーの表示名（例: "John Smith", "CEO", "CFO"）を登録。
* 着信メールの `Header From: "John Smith" <attacker@evil-domain.com>` をスキャン。
* 表示名が辞書と合致し、かつ送信者メールアドレスが社内正規アドレス（例: `john.smith@company.com`）でない場合、FED検知イベントを発行してヘッダー追加・隔離・拒否を実施。

---

## ⚙ 動作シーケンス

インバウンドメールがESAに到着した際、各認証機能がどのように順番に処理されるかをパケット・セッションレベルで解説します。

```text
[ Sender Server ]              [ Cisco ESA (Incoming Listener) ]               [ DNS Server / LDAP / Auth ]
       |                                       |                                             |
       | --- 1. TCP 25 Connection ------------>|                                             |
       |                                       | --- 2. Check HAT (Host Access Table) ------>|
       |                                       | --- 3. TLS Handshake / mTLS Verification -->|
       | --- 4. EHLO / HELO ------------------>|                                             |
       | --- 5. AUTH (SMTP SASL Auth) -------->| --- 6. Validate LDAP/Local Credential ----->|
       | --- 7. MAIL FROM: <user@domain.com> ->| --- 8. SPF Verification (DNS Lookup) ------>|
       | --- 9. RCPT TO: <dest@local.com> ---->|                                             |
       | --- 10. DATA (Headers + Body) ------->|                                             |
       |                                       | --- 11. DKIM Verification (DNS Public Key) ->|
       |                                       | --- 12. DMARC Evaluation & Alignment ------->|
       |                                       | --- 13. Forged Email Detection (FED Check) ->|
       |                                       | --- 14. S/MIME Decryption & Verification --->|
       |                                       | --- 15. Apply Workflows & Mail Policies --->|
       |<--- 16. 250 2.0.0 Message Accepted ---|                                             |
```

1. **Connection & HAT**: クライアントIPをHATで検証。ACCEPT / RELAY / REJECT / ACCEPT_TLS の評価。
2. **STARTTLS / mTLS**: リスナーの設定に基づきTLSハンドシェイク。mTLS指定時はクライアント証明書を検証。
3. **SMTP Auth (適用時)**: ユーザー名・パスワードの検証を実施。成功時のみリレー権限を付与。
4. **MAIL FROM & SPF**: `MAIL FROM` 受信時にDNSへSPFレコード（TXT）を問い合わせ、`Pass`, `Fail`, `SoftFail`, `Neutral`, `None`, `Temperror`, `Permerror` を判定。
5. **DATA & DKIM**: メッセージ本文受信後、`DKIM-Signature` ヘッダーからドメインとセレクタを抽出し、DNSから公開鍵を取得してハッシュ値を復号・照合。
6. **DMARC Evaluation**: `Header From` と SPF/DKIM のアライメントを評価。失敗時はDNSの `p=` ポリシーに従い `Reject` / `Quarantine` / `Header Tagging` 等のアクションを実行。
7. **FED & S/MIME**: ディスプレイ名偽装判定（FED）を実施。S/MIME暗号化メッセージの場合は受信者の証明書秘密鍵で復号し、署名を検証。
8. **Mail Policy Action**: 認証結果ヘッダー（`Authentication-Results`）を付与し、後続の Incoming Mail Policy や Message Filter / Content Filter に引き渡します。


---

## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Email Authentication は Cisco ESA 設定における最頻出テーマの一つです。単一の機能設定だけでなく、SPF/DKIM/DMARCの複合設定や、特定ドメインに対する Mandatory TLS / mTLS 強制、FED (Forged Email Detection) による役員なりすまし対策が組み合わせて出題されます。

### Blueprintで重要なポイント

* **SPF Verification Profile**: SPF判定結果（`SoftFail`, `Fail`, `Temperror`, `Permerror`）に応じたアクション（Mark Header, Drop, Quarantine）の個別に調整。
* **DKIM Verification & Signing**:
  * **Verification**: 公開鍵ルックアップ失敗時や署名不一致時のアクション。
  * **Signing**: Domain Keys / DKIM 鍵ペアの生成、Selector 名の定義、DNS TXT レコードの作成、Signing Profile と Outgoing Mail Policy / Destination Control の紐付け。
* **DMARC Verification Profiles**:
  * DMARC Policy (`none`, `quarantine`, `reject`) に対する ESA 側の動作マッピング。
  * Aggregate Reports (RUA) および Forensic Reports (RUF) の生成・送信設定。
* **Forged Email Detection (FED)**:
  * Content Filter での FED 条件定義。
  * 辞書（Dictionary）に役員名や保護ドメインを登録し、`Header From` 表示名との一致をインスペクション。
* **SMTP Authentication (SASL)**:
  * Incoming / Outbound Listener での SMTP AUTH 有効化。
  * LDAP Server プロファイルとのバインド（`mail-from` または `authenticated-user` に対するリレー許可）。
* **TLS & mTLS (Destination Controls & Incoming Listeners)**:
  * **Incoming Listener**: Preferred TLS vs Required TLS vs Required TLS with Client Certificate (mTLS)。
  * **Destination Controls**: `TLS Configuration`（Preferred, Mandatory, Mandatorywith Hostname Verification / Client Certificate）。

### ラボ試験で設定させられそうな内容

1. **自社ドメイン宛てインバウンドメールの DMARC 統合検証設定**:
   * SPF Verification Profile および DKIM Verification を有効化し、DMARC Profile を Incoming Mail Policy / Mail Flow Policies に適用。
   * DMARC `p=reject` のメールは即座に Drop し、`p=quarantine` のメールは `Policy Quarantine` へ隔離。
2. **送信メールに対する DKIM 署名の自動付与**:
   * ESA上で 2048-bit DKIM Key Pair を生成し、Selector `corp2026` を設定。
   * Outgoing DKIM Signing Profile を作成し、自社ドメイン `example.com` に紐付け。
3. **Forged Email Detection (FED) による CEO なりすましブロック**:
   * 表示名 "CEO Executive" および "CFO Executive" を辞書オブジェクト `Exec_Names` に登録。
   * Content Filter `Block_Executive_Spoofing` を作成し、FED条件で辞書合致かつ差出人が社内IP/認証済みユーザーでない場合に件名へ `[SUSPICIOUS CEO SPOOF]` を挿入し、Quarantine へ隔離。
4. **特定パートナー宛て通信に対する mTLS (相互TLS) 強制**:
   * Destination Controls でドメイン `partner.com` を追加。
   * TLS モードを `Mandatory - Secure (TLS)` に設定し、自社証明書を提出するとともに相手側 CA 証明書による検証を強制。

### よくある設定ミス

* **DMARC有効化時に SPF/DKIM 検証を有効にしていない**: DMARC は内部で SPF Verification および DKIM Verification の結果を利用するため、これらが無効化されていると DMARC 評価がすべて Fail または Skipped になります。
* **SPF ルックアップ上限オーバー**: SPF レコード内に `include:` が多数存在し、DNS ルックアップ数が 10 を超えると `Permerror` が返され、意図せずメールが拒否される。
* **DKIM Canonicalization の不一致**: 送信側で `relaxed/relaxed` や `simple/simple` を設定した際、中間 MTA（メールリレー等）でヘッダー改行や空白が調整され、受信側で DKIM 署名検証エラーになる。
* **Destination Controls での TLS 設定優先度勘違い**: Global Default の設定が優先され、個別ドメイン用の Destination Control エントリの作成を忘れる。

---

## 🛠 設定方法

Cisco ESA (AsyncOS) における各種認証機能の代表的な設定例を示します。

### 1. CLI による DKIM Signing Profile 作成と鍵ペア生成

```text
esa.corp.local> dkim-config

Choose the operation you want to perform:
- KEYS - Configure DKIM keys
- PROFILES - Configure DKIM signing profiles
[]> KEYS

Choose the operation you want to perform:
- CREATE - Add a new key
[]> CREATE

Enter the key name:
> corp_dkim_key

Select the key size:
1. 1024
2. 2048
[2]> 2

Key corp_dkim_key created.
Public key DNS TXT record for selector 'corp2026':
corp2026._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."

[]> PROFILES
Choose the operation you want to perform:
- CREATE - Add a new profile
[]> CREATE

Enter the profile name:
> Corp_DKIM_Profile

Select key to use:
1. corp_dkim_key
[1]> 1

Enter selector name:
> corp2026

Enter domain name:
> example.com

Enter Canonicalization algorithm:
1. relaxed / relaxed
2. simple / simple
[1]> 1

DKIM Signing Profile Corp_DKIM_Profile created and mapped to domain example.com.
```

### 2. CLI による Destination Controls (Mandatory mTLS) 設定

```text
esa.corp.local> destconfig

Choose the operation you want to perform:
- NEW - Add a new destination profile
- EDIT - Modify a destination profile
[]> NEW

Enter domain name or wildcard:
> partner.com

Configure TLS Settings:
1. None
2. Preferred
3. Mandatory
4. Mandatory (Verify Domain Certificate)
5. Mandatory (Verify Hostname / Client Certificate)
[5]> 5

Select Client Certificate for mTLS:
1. Default_Self_Signed
2. Corp_Public_Cert
[2]> 2

Destination Control for partner.com updated with Mandatory mTLS.
```

---

## 🔍 検証コマンド

認証機能の状態確認およびデバッグ用 CLI コマンドを整理します。

| 目的 | コマンド |
| --- | --- |
| SPF / DKIM / DMARC 検証統計 | <code>statusdetail</code> |
| ドメイン別 Destination Control 照会 | <code>destconfig print</code> |
| DKIM 鍵ペア・プロファイル確認 | <code>dkim-config keys print</code> / <code>profiles print</code> |
| DMARC 構成プロファイル確認 | <code>dmarcconfig</code> |
| リアルタイム メール処理ログ監視 | <code>tail mail_logs</code> |
| SMTP セッション暗号化状態トレース | <code>trace</code> |
| DNS 解決および SPF/DKIM ルックアップ確認 | <code>dnslookup example.com txt</code> |

---

## 🚨 トトラブルシュート

発生しやすいトラブルの症状、原因、確認コマンド、および対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| DMARC 検証が常に `Skipped` または `None` になる | SPF Verification または DKIM Verification が無効になっている | <code>mailflowpolicy</code> | Incoming Mail Flow Policy で SPF/DKIM 検証を有効に設定 |
| DKIM 署名検証が失敗する (`dkim=fail (body hash did not verify)`) | 送信後に中間サーバー等で本文フッター付与や文字コード変換が行われた | <code>tail -f mail_logs \| grep -i dkim</code> | 中間 MTA での本文変更を停止するか、Canonicallization を `relaxed` に変更 |
| 相手先ドメインへの TLS 送信が `TLS negotiation failed` で拒否される | 相手側証明書の期限切れ、または対応暗号スイートの不一致 | <code>tail -f mail_logs \| grep -i tls</code> | 相手側証明書/Cipher を確認し、Destination Control で暗号スィートを調整 |
| mTLS 接続時に `Client Certificate Required` エラーで切断される | 送信側 ESA が TLS ハンドシェイク時にクライアント証明書を提出していない | <code>destconfig</code> | Destination Controls で該当ドメインに有効な Client Certificate を割り当て |
| 正常メールが Forged Email Detection (FED) に誤検知される | 辞書のキーワードが単語単位でなく部分一致しすぎている、または例外 IP アドレス未登録 | <code>tail -f mail_logs \| grep -i FED</code> | FED 条件に Sender IP/Header Exceptions を追加、または辞書キーワードの精緻化 |


---

## ⚠ 制限事項

Cisco ESAにおける電子メール認証機能の主な制限事項および注意点を整理します。

### 制限事項・サポート範囲

* **SPF ルックアップ制限 (RFC 7208)**: SPF 検証時の DNS A, AAAA, MX, INCLUDE, PTR 照会回数の合計が **10回** を超えた場合、結果は `Permerror` となり、DMARC 評価も失敗に終わる可能性があります。
* **転送メール (Email Forwarding) での SPF ブレイク**: 転送サーバーが Envelope Sender (`MAIL FROM`) を書き換えない場合、転送サーバーの IP アドレスが送信元ドメインの SPF レコードに含まれず、SPF Fail となります（SRS: Sender Rewriting Scheme や DKIM 署名の保持が必須）。
* **DMARC アライメントにおけるサブドメイン制限**: `Strict Alignment` の場合、`Header From: user@sub.example.com` と `MAIL FROM: user@example.com` は不一致（Fail）と判定されます（`Relaxed Alignment` ではパス可能）。
* **DKIM 鍵長制限**: DNS TXT レコードの 255 バイト制限により、2048-bit 以上の DKIM 公開鍵文字列は DNS 上で複数文字列（"string1" "string2"）に分割して登録する必要があります。
* **S/MIME 証明書失効チェック (CRL/OCSP)**: 高負荷時や失効検証サーバー（CA/OCSP）へのアウトバウンドアクセスがブロックされている場合、S/MIME 署名検証がタイムアウトし、未検証状態となる場合があります。

---

## 🔄 他技術との関連

Blueprintの他項目やセキュリティ機能との連携関係を説明します。

* **Access Control (HAT / Mail Flow Policies)**: 接続制御を行う HAT ポリシー（ACCEPT, RELAY等）において、SPF/DKIM/DMARC 検証の有効/無効スイッチが連動します。
* **Content Filters / Message Filters**: `spf-status`, `dkim-status`, `dmarc-status`, `forged-email-detection` 条件を用いて、特定の判定結果に対して隔離やヘッダー書き換え、通知等のカスタムアクションを実行します。
* **Outbreak Filters**: DMARC/SPF に失敗した低レピュテーションメールに対して、URL の書き換え（URL Rewriting）や一時的再試行隔離（Outbreak Quarantine）を自動適用します。
* **Cisco Secure Email Submission / SMA (Security Management Appliance)**: 認証失敗統計、DMARC 報告書（RUA / RUF）、およびなりすましログを集約・可視化します。
* **Identity Sources (LDAP / Active Directory)**: SMTP Auth 時のユーザークレデンシャル検証および FED（Forged Email Detection）でのユーザー名・メールアドレス自動マッピングに利用。

---

## 🧩 比較表

各種電子メール認証・暗号化プロトコルの特徴と役割の比較を示します。

### 1. SPF vs DKIM vs DMARC

| 比較項目 | SPF (Sender Policy Framework) | DKIM (DomainKeys Identified Mail) | DMARC |
| --- | --- | --- | --- |
| **検証対象** | Envelope Sender (`MAIL FROM` / `HELO`) | メッセージヘッダーおよび本文（`DKIM-Signature`） | `Header From` と SPF/DKIM の統合 & アライメント |
| **保護対象** | 送信元 IP アドレスの妥当性 | メッセージの完全性（改ざん防止）・差出人ドメイン | なりすましメール全般（ブランディング保護） |
| **DNS参照** | 送信元ドメインの TXT (SPF) レコード | セレクタ指定の TXT (DKIM) レコード | `_dmarc.domain` の TXT レコード |
| **転送時の耐性** | 弱（転送サーバー IP で Fail になりやすい） | 強（ヘッダー/本文が不変であれば Pass） | 強（DKIM が Pass すれば DMARC も Pass） |
| **レポート機能** | なし | なし | あり（RUA: 統計、RUF: 詳細フォレンジック） |

### 2. TLS vs mTLS vs S/MIME

| 比較項目 | Opportunistic TLS | Mandatory mTLS | S/MIME |
| --- | --- | --- | --- |
| **保護レイヤー** | 輸送層（Hop-by-Hop） | 輸送層（Hop-by-Hop 相互認証） | アプリケーション層（End-to-End） |
| **暗号化対象** | ESA 間の SMTP セッション全体 | ESA 間の SMTP セッション全体 | メール本文および添付ファイル |
| **証明書要求** | 送信側/受信側任意（検証なし） | 送信側・受信側ともに相互検証必須 | 差出人・受取人の X.509 証明書必須 |
| **適用レベル** | 接続ベース | ドメインベース（Destination Controls） | メッセージ/ユーザーベース |

---

## 💡 ベストプラクティス

Cisco推奨の電子メール認証設計・運用ポイントをまとめます。

1. **DMARC 段階的導入モデル**:
   * **Phase 1 (Monitoring)**: DNS DMARC レコードを `p=none` に設定し、ESA の RUA レポート生成機能で正当な送信元サーバーを洗い出す。
   * **Phase 2 (Quarantine)**: 正当な送信元への SPF/DKIM 適用完了後、`p=quarantine` に移行し、不合格メールを Policy Quarantine へ送る。
   * **Phase 3 (Enforcement)**: 最終的に `p=reject` へ完全移行し、なりすましメールを確実に水際拒否する。
2. **DKIM 鍵管理ベストプラクティス**:
   * 鍵長は 2048-bit を推奨。
   * 最低でも 1年に1回 は Selector を更新（Key Rotation）し、古い鍵を廃棄する。
3. **Forged Email Detection (FED) 誤検知防止**:
   * 同姓同名の社員や外部パートナーとの混乱を防ぐため、FED 辞書には表示名だけでなく、`Header From` アドレスの例外ルールを併用する。
4. **mTLS 設計における注意点**:
   * 送信相手の証明書有効期限切迫による突然の送信不能を防ぐため、証明書有効性チェックの運用アラートを定義する。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

### 【演習 1】自社ドメイン用 DKIM 署名プロファイル（2048-bit）の作成と送信メールへの適用

* **問題**: 組織の自社ドメイン `corp2026.lab` から送信されるすべてのメールに対し、DKIM 署名を付与して配信品質を向上させてください。
* **要件**:
  1. 鍵名 `dkim_key_2026` で 2048-bit の DKIM 鍵ペアを生成すること。
  2. セレクタ名 `sel2026`、ドメイン `corp2026.lab`、Canonicalization `relaxed/relaxed` の DKIM Signing Profile `Profile_Corp` を作成すること。
  3. Outgoing Mail Policy `Default` において、上記 DKIM 署名プロファイルを有効化すること。
* **設定例**:
  ```text
  esa.corp.lab> dkim-config
  Choose operation: KEYS
  Choose operation: CREATE
  Enter key name: dkim_key_2026
  Select key size: 2 (2048-bit)
  
  Choose operation: PROFILES
  Choose operation: CREATE
  Enter profile name: Profile_Corp
  Select key: dkim_key_2026
  Enter selector: sel2026
  Enter domain: corp2026.lab
  Enter canonicalization: 1 (relaxed / relaxed)
  
  esa.corp.lab> policyconfig
  Choose operation: OUTGOING_MAIL_POLICIES
  Edit policy: Default
  Edit DKIM Signing: Enable with profile 'Profile_Corp'
  
  esa.corp.lab> commit
  ```
* **検証方法**:
  * 内部から外部宛へテストメールを送信し、受信側ヘッダーで `DKIM-Signature: v=1; a=rsa-sha256; d=corp2026.lab; s=sel2026; ...` が存在することを確認。

---

### 【演習 2】インバウンド SPF 検証プロファイルの作成と SoftFail メールの件名書き換え

* **問題**: 外部から着信するメールに対して SPF 検証を実施し、特定のアクションを実行してください。
* **要件**:
  1. SPF 検証プロファイル `SPF_Strict_Profile` を作成。
  2. SPF 結果が `Fail` の場合はメッセージを拒否（Drop）すること。
  3. SPF 結果が `SoftFail` の場合は、件名の先頭に `[SPF SOFTFAIL] ` を追加して配信すること。
* **設定例**:
  ```text
  esa.corp.lab> spfconfig
  Create profile: SPF_Strict_Profile
  Set Action for Fail: Drop
  Set Action for SoftFail: Edit Subject -> Prefix: [SPF SOFTFAIL] 
  
  esa.corp.lab> listenerconfig
  Edit Listener: IncomingMail
  Enable SPF Verification using profile 'SPF_Strict_Profile'
  
  esa.corp.lab> commit
  ```
* **検証方法**:
  * 許可されていない外部 IP から送信テストを実施し、SoftFail 時は件名が変更され、Fail 時は Drop されることを `tail mail_logs` で確認。

---

### 【演習 3】DMARC インスペクションプロファイルと Quarantine 隔離設定

* **Problem**: 外部ドメインの DMARC ポリシーを検証し、なりすましメールを遮断してください。
* **Requirements**:
  1. DMARC Profile `DMARC_Enforce` を作成。
  2. 相手先 DMARC レコードの `p=reject` の場合は Drop すること。
  3. `p=quarantine` の場合は `Policy Quarantine` (名称: `DMARC_Hold`) へ隔離すること。
  4. Incoming Mail Policy に DMARC 検証を適用すること。
* **Configuration**:
  ```text
  esa.corp.lab> dmarcconfig
  Create profile: DMARC_Enforce
  Action for p=reject: Drop
  Action for p=quarantine: Quarantine -> Destination: DMARC_Hold
  
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_MAIL_POLICIES
  Edit policy: Default
  Set DMARC verification: Enable with 'DMARC_Enforce'
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * `tail -f mail_logs | grep -i DMARC` で `DMARC verification result: FAIL` および隔離処理ログを確認。

---

### 【演習 4】Forged Email Detection (FED) による役員（CEO/CFO）なりすまし防止

* **Problem**: ビジネスメール詐欺 (BEC) 対策として、役員名を騙るスパムメールを無効化してください。
* **Requirements**:
  1. 辞書名 `Exec_Display_Names` に "Executive CEO", "Executive CFO" を登録。
  2. Incoming Content Filter `FED_Filter` を作成。
  3. FED 条件にて表示名が `Exec_Display_Names` に合致し、かつ送信者が社内IP/認証済みでない場合、メッセージを `BEC_Quarantine` へ送致し、管理者に通知。
* **Configuration**:
  ```text
  esa.corp.lab> dictionaryconfig
  Create dictionary: Exec_Display_Names
  Add entry: Executive CEO
  Add entry: Executive CFO
  
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_CONTENT_FILTERS
  Add Filter: FED_Filter
  Condition: Forged Email Detection -> Dictionary: Exec_Display_Names
  Action: Quarantine -> BEC_Quarantine
  Action: Add Header -> X-BEC-Alert: True
  
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_MAIL_POLICIES
  Edit Policy: Default -> Content Filters -> Enable 'FED_Filter'
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * 外部メールクライアントから差出人表示名を "Executive CEO <attacker@external.com>" としてメール送信し、`BEC_Quarantine` に自動格納されることを確認。

---

### 【演習 5】特定ドメイン宛て通信における Mandatory mTLS (相互TLS) 設定

* **Problem**: 機密パートナー `secure-partner.com` との通信において、暗号化および双方向証明書検証を強制してください。
* **Requirements**:
  1. Destination Control に `secure-partner.com` を追加。
  2. TLS モードを `Mandatory (Verify Hostname / Client Certificate)` に設定。
  3. 送信証明書として `Corp_Public_Cert` を使用すること。
* **Configuration**:
  ```text
  esa.corp.lab> destconfig
  Add destination: secure-partner.com
  TLS: Mandatory (Verify Hostname / Client Certificate)
  Client Certificate: Corp_Public_Cert
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * `secure-partner.com` 宛へメールを送信し、`mail_logs` に `TLS success: TLSv1.3 with cipher... Mutual TLS verified` が記録されることを確認。

---

### 【演習 6】Outbound Listener における LDAP 統合 SMTP 認証 (SMTP AUTH)

* **Problem**: 内部モバイルユーザーが Outbound Listener 経由でメールを外部へリレーする際、SMTP 認証を強制してください。
* **Requirements**:
  1. Outbound Listener `RelayListener` にて SMTP AUTH を有効化。
  2. 認証バックエンドとして LDAP プロファイル `Corp_AD` を使用。
  3. 認証成功したセッションのみ Relay を許可すること。
* **Configuration**:
  ```text
  esa.corp.lab> listenerconfig
  Edit Listener: RelayListener
  SMTP Auth: Enabled
  Auth Engine: LDAP Profile 'Corp_AD'
  Access Control: Allow Relay for Authenticated Users Only
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * `telnet esa.corp.lab 25` で `EHLO test` 送信後、`250-AUTH PLAIN LOGIN` が表示され、正当なクレデンシャルで `AUTH LOGIN` に成功することを確認。

---

### 【演習 7】S/MIME 自動復号と暗号化署名ポリシーの実装

* **Problem**: 内部の受信者宛てに暗号化されて届いた S/MIME メールを自動復号し、送信メールには自動的に S/MIME 署名を付与してください。
* **Requirements**:
  1. S/MIME 公開鍵・秘密鍵プロファイル `SMIME_Corp` を登録。
  2. Incoming Mail Policy で S/MIME Decryption & Verification を有効化。
  3. Outgoing Mail Policy で S/MIME Signing を有効化。
* **Configuration**:
  ```text
  esa.corp.lab> smimeconfig
  Add Profile: SMIME_Corp -> Import Cert & Key
  
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_MAIL_POLICIES
  Edit Policy: Default -> S/MIME: Decrypt & Verify using 'SMIME_Corp'
  
  Choose operation: OUTGOING_MAIL_POLICIES
  Edit Policy: Default -> S/MIME: Sign using 'SMIME_Corp'
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * S/MIME 暗号化メールを受信した際、`mail_logs` に `S/MIME message successfully decrypted` と記録され、プレーンテキスト化されて着信するのを確認。

---

### 【演習 8】Content Filter を使用した Authentication-Results ヘッダーに基づくカスタムフィルタリング

* **Problem**: SPF または DKIM 検証結果が失敗したメールに対し、後続の Content Filter で警告フラグを挿入してください。
* **Requirements**:
  1. Content Filter `Tag_Auth_Failures` を作成。
  2. 条件: `Authentication-Results` ヘッダーに `spf=fail` または `dkim=fail` が含まれること。
  3. アクション: 件名の先頭に `[UNAUTHENTICATED] ` を付与。
* **Configuration**:
  ```text
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_CONTENT_FILTERS
  Add Filter: Tag_Auth_Failures
  Condition: Header Header-Header Match -> Header: Authentication-Results, Pattern: (spf=fail|dkim=fail)
  Action: Edit Subject -> Prefix: [UNAUTHENTICATED] 
  
  esa.corp.lab> policyconfig
  Choose operation: INCOMING_MAIL_POLICIES
  Edit Policy: Default -> Enable 'Tag_Auth_Failures'
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * SPF/DKIM 不一致メールを受信させ、件名に `[UNAUTHENTICATED]` が付与されることを確認。

---

### 【演習 9】DMARC レポート (RUA / RUF) の自動送信構成

* **Problem**: ESA から自社ドメイン宛て DMARC 検証統計およびエラー詳細レポートを生成・送信してください。
* **Requirements**:
  1. DMARC レポート生成機能を有効化。
  2. RUA (Aggregate Report) の送信インターバルを 24 時間に設定。
  3. レポート送信元アドレスを `dmarc-reports@corp2026.lab` に設定。
* **Configuration**:
  ```text
  esa.corp.lab> dmarcconfig
  Configure Reporting:
  Enable Aggregate Reports (RUA): Yes
  Report Interval: 86400 seconds (24h)
  From Email Address: dmarc-reports@corp2026.lab
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * `dmarcconfig print` で Reporting 設定を確認し、指定時刻に XML 形式の RUA レポートメールが生成・送信されることをログで確認。

---

### 【演習 10】DomainKeys レガシープロファイルから DKIM への移行共存構成

* **Problem**: 旧システムとの互換性のため、送信メールに DomainKeys 署名と DKIM 署名の両方を同時付与してください。
* **Requirements**:
  1. DomainKeys Profile `DK_Legacy` (Selector: `dk1024`) を作成。
  2. DKIM Profile `DKIM_Modern` (Selector: `dkim2026`) を作成。
  3. Outgoing Mail Policy に両プロファイルを適用し、ヘッダーに二重署名を生成。
* **Configuration**:
  ```text
  esa.corp.lab> domainkeysconfig
  Create Profile: DK_Legacy -> Selector: dk1024, Key: legacy_1024
  
  esa.corp.lab> dkim-config
  Create Profile: DKIM_Modern -> Selector: dkim2026, Key: modern_2048
  
  esa.corp.lab> policyconfig
  Choose operation: OUTGOING_MAIL_POLICIES
  Edit Policy: Default -> DomainKeys: Enable 'DK_Legacy', DKIM: Enable 'DKIM_Modern'
  
  esa.corp.lab> commit
  ```
* **Verification**:
  * 送信メールのヘッダーに `DomainKey-Signature:` と `DKIM-Signature:` の両方が存在することを確認。


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験・記述試験を想定した実践的な問題を 5 問掲載します。

### 問題 1 (コンフィグ読解・DMARC アライメント)

ある組織で DMARC 検証を導入したところ、外部サービスから送信された正規のメールが DMARC Fail と判定され拒否されました。送信メールのヘッダー情報は以下の通りです。

```text
Envelope Sender (MAIL FROM): sender@vendor-domain.com
Header From: news@corp2026.lab
DKIM-Signature: d=vendor-domain.com; s=mkt1;
SPF Result: Pass (IP 192.0.2.50 is authorized for vendor-domain.com)
```

このメールが DMARC Fail になった技術的理由と、DMARC を Pass させるための対処方法として最も適切なものはどれか？

1. SPF が失敗したため。対処法は `vendor-domain.com` の SPF に送信 IP を追加する。
2. SPF および DKIM の検証自体は成功しているが、`Header From` ドメイン (`corp2026.lab`) とのアライメントがどちらも成立していないため。対処法は DKIM 署名ドメインを `d=corp2026.lab` に変更して送信させるか、`MAIL FROM` を自社サブドメインに変更し SPF アライメントを成立させる。
3. DKIM 署名のハッシュ長が不足しているため。対処法は 4096-bit 鍵へ変更する。
4. DMARC レコードの `p=reject` を `p=none` に固定する。

* **正解**: **2**
* **解説**: DMARC が Pass するためには、単に SPF/DKIM 検証が成功するだけでなく、検証成功したドメインが `Header From` ドメインと一致（アライメント）する必要があります。本問では `Header From` が `corp2026.lab` であるのに対し、SPF 検証ドメインおよび DKIM 署名ドメインが共に `vendor-domain.com` であるため、非アライメントとなり DMARC Fail になりました。


---

### 問題 2 (トラブルシューティング・Destination Controls mTLS)

パートナー企業 `partner.com` との相互 TLS 通信が確立できず、ESA の `mail_logs` に以下のエラーが記録されました。

```text
2026-12-05T10:15:22+09:00 Info: DCID 5052 MID 9102 TLS failed: Verification of client certificate failed: certificate has expired (depth 0)
2026-12-05T10:15:22+09:00 Info: DCID 5052 Message 9102 step to next MX or retry
```

このトラブルの直接の原因と、ESA 側で即座に試行すべき確認・対処手順はどれか？

1. 自社 ESA の秘密鍵が破損している。暗号鍵を再生成する。
2. 接続先 `partner.com` のサーバーが提示した証明書（または自社が提示した証明書）の有効期限が切れている。`destconfig` で相手先証明書の期限および自社送信証明書の期限を確認・更新する。
3. DNS MX レコードが未解決である。`dnsconfig` でキャッシャーをクリアする。
4. SMTP 認証プロトコルが非対応である。SASL PLAIN を有効化する。

* **正解**: **2**
* **解説**: ログの `certificate has expired (depth 0)` は、ハンドシェイク時に交換された証明書の有効期限が切れていることを示します。Destination Controls で設定された証明書（送信時クライアント証明書、または受信時検証証明書）の期限を確認し、有効な証明書へ更新する必要があります。

---

### 問題 3 (Design・送信者表示名検証)

送信者が表示名を役員名 `Executive Name` に設定し、外部アドレスから社内宛てに送信を行いました。ESA の Display Name Verification 機能を活用してこの影響を回避する設計として、正しい記述はどれか？

1. 送信者表示名検証は外部 DNS の TXT レコードのみを参照するため、社内辞書登録は不要である。
2. 表示名辞書（Dictionary）に 'Executive Name' を追加し、Content Filter で『表示名に一致』かつ『送信者が社内ネットワーク IP または認証済みユーザーでない』場合に Quarantine 隔離または件名警告付与を行う。
3. 送信者表示名検証は S/MIME 暗号化が有効なメールにしか適用できない。
4. 有効にすると、同姓同名の外部差出人からのメールもすべて例外なく無条件で Drop されるため、導入は推奨されない。

* **正解**: **2**
* **解説**: 送信者表示名検証機能は、Content Filter 内で表示名辞書（Dictionary）と比較し、送信元が社内正規アドレスや許可 IP でない場合に判定します。条件に例外（社内 IP / 認証済みユーザー）を設定することで、誤検知を防ぎつつ効果的に防御可能です。


---

### 問題 4 (実装・SPF ルックアップ制限)

送信元ドメインの SPF レコードに多数の `include:` 構文が含まれており、ESA が SPF 検証を実行した際に `spf=permerror` と評価されました。この動作に関する RFC 7208 の規定として正しいものはどれか？

1. SPF 検証時の DNS ルックアップ回数が 5 回を超えた場合に Permerror となる。
2. SPF 検証時の A, AAAA, MX, INCLUDE 等の DNS ルックアップ回数が 10 回を超えた場合に Permerror となる。
3. SPF レコードの文字列長が 128 バイトを超えた場合に Permerror となる。
4. ESA は include 構文を一切サポートしていない。

* **正解**: **2**
* **解説**: RFC 7208 により、SPF 検証中の DNS ルックアップ数（`include`, `a`, `mx`, `ptr`, `exists` 等）は最大 **10 回** に制限されています。これを超えると DNS ルックアップ過多として `Permerror` になります。

---

### 問題 5 (コンフィグ読解・SMTP Authentication)

以下の ESA CLI コンフィグ抜粋について説明した文として正しいものはどれか？

```text
listenerconfig -> IncomingMail -> Auth -> Enable -> Engine: LDAP (AD_Global) -> Allow Relay: Yes (for Authenticated Users)
```

1. この設定により、インバウンドリスナー宛てのすべての未認証通信が遮断される。
2. この設定により、社外から接続するクライアントでも LDAP 認証に成功すれば、ESA を経由したメールリレー（外部送信）が許可される。
3. この設定により、S/MIME 復号が強制実行される。
4. この設定は Outbound Listener でしか使用できない。

* **正解**: **2**
* **解説**: リスナー上で SMTP Auth を有効化し、認証成功したユーザーに対して Allow Relay を許可することで、モバイルユーザーやリモートクライアントが ESA をオープンリレーにすることなく、安全にメールリレーを行えるようになります。


---

## 🔗 参考リソース

* [Cisco Secure Email Appliance User Guide](https://www.cisco.com/c/en/us/support/security/email-security-appliance/series.html)
* [Cisco Technical Support & Documentation](https://www.cisco.com/c/en/us/support/index.html)

---

## 📝 補足（Notes）

* **SPF/DKIM/DMARC 依存関係**: DMARC を動作させるためには、必ず前提として SPF Verification および DKIM Verification を ESA 上で有効化しておく必要があります。
* **表示名検証の運用上の注意**: 役員名（Display Name）が一般的な名前の場合、外部の同姓同名送信者からの正常メールが検知されるリスクがあるため、Content Filter でのアクションは拒否ではなくヘッダー・件名タグ付けや Policy Quarantine 隔離に留めるのが推奨されます。
* **mTLS デバッグ**: mTLS 確立失敗時は `mail_logs` の `depth` 表示を確認し、証明書チェーンに欠落がないか精査してください。
