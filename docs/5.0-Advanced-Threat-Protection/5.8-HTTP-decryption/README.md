---
layout: default
title: 5.8-HTTP-decryption
nav_order: 8
parent: 5.0-Advanced-Threat-Protection
---

# 5.9 Cisco SMA for centralized content security management

## 📘 概要

* **機能概要**: Cisco Security Management Appliance (SMA / Content Security Management Appliance) は、組織内に分散配置された Cisco Secure Email Appliance (ESA) および Cisco Secure Web Appliance (WSA) の管理、ログ収集、トラフィックレポート、スパム隔離 (Centralized Spam Quarantine / Policy Quarantine)、および構成同期 (Centralized Tracking / Reporting) を一元化する統合管理アプライアンスである。AsyncOS on SMA プラットフォーム上で動作し、複数の ESA / WSA からデータストリームを受信して単一の管理コンソールから全網羅的なセキュリティ可視性と統制を提供する。
* **利用目的**: 拠点ごとに複数台設置された ESA/WSA のポリシー一括適用、追跡ログ (Message Tracking / Web Tracking) の一元検索、スパム/ポリシー隔離メッセージの中央管理、集中レポートの自動生成、および PxGrid や REST API を通じた外部 SOC / SIEM システムとの統合を実現すること目的とする。
* **どのような場面で利用するか**: 
  - マルチサイトや冗長構成で多数の ESA / WSA を導入している企業ネットワーク。
  - セキュリティアナリストが単一のダッシュボードから全メール・Webトラフィックの脅威・追跡ログを横断検索したい場合。
  - エンドユーザー隔離機能 (Spam Quarantine) を分散型 ESA ではなく単一のパブリック DMZ 上の SMA に統合し、内部ネットワーク構造の隠蔽とアクセス制御を簡素化したい場合。

---

## 🔑 要点

| 項目 | 内容 |
| --- | --- |
| **特徴** | 複数台の ESA/WSA から Log Push / EUQ (End-User Quarantine) 連携を行い、一元管理ダッシュボード、集中 Message/Web Tracking、集中レポート、Centralized Policy Quarantine を提供 |
| **用途** | 集中メール追跡 (Centralized Message Tracking)、集中 Web 追跡 (Centralized Web Tracking)、集中スパム隔離 (ISQ / PQU)、集中ポリシー隔離 (Policy Quarantine)、環境全体のレポート統合 |
| **メリット** | 単一UIでの脅威追跡・ログ分析、エンドユーザー Quarantine ポータルの単一化、分散アプライアンスの運用管理負荷低減、REST API による外部連携の効率化 |
| **デメリット** | SMA 障害時に集中ログ検索やスパム隔離アクセスが停止するリスク（高可用性 HA / 二重化設計が必要）、アプライアンス間のクロック同期や IP コネクティビティ要求の厳格化 |
| **対応機種** | Cisco SMA (M-Series Hardware: M190, M390, M690 等) および Virtual SMA (SMAv) |
| **制限事項** | Centralized Management は同等の AsyncOS バージョンファミリー（あるいは互換マトリクス内）であることが必須。SMA から ESA/WSA への設定直接Pushは直接のクラスタリングとは異なり、主に管理・レポート機能に特化 |
| **設計上の注意点** | SSH (Port 22 / 2222) や HTTPS (Port 443) などの管理用・データ連携用ポートの疎通確保。ESA から SMA への接続認証キー (SSH Client Key) の正常同期。十分なディスク容量の確保（ログ保持期間依存） |

---

## 🏗 動作原理

Cisco SMA は、ネットワーク内の ESA (Email Security Appliance) や WSA (Web Security Appliance) と制御チャネル（暗号化 SSH / HTTPS API）およびデータ受信用チャネルを確立して動作する。

```text
+-----------------------------------+             +-----------------------------------+
|  Cisco Secure Email Appliance     |             |  Cisco Secure Web Appliance       |
|            (ESA)                  |             |            (WSA)                  |
+-----------------------------------+             +-----------------------------------+
        | (Message Tracking Log /                 | (Web Tracking Log /
        |  Spam Quarantine / Log Push)            |  Access Log / Reporting)
        v                                         v
+-------------------------------------------------------------------------------------+
|                      Cisco Security Management Appliance                            |
|                                    (SMA)                                            |
|  [ Centralized Tracking Engine ]  [ Centralized Quarantine ]  [ Reporting Engine ]  |
+-------------------------------------------------------------------------------------+
        |                                         |
        v                                         v
+-----------------------------------+     +-----------------------------------+
|     Security Administrator        |     |         End User Portal           |
|  (Centralized Management / SOC)   |     |   (Spam Quarantine / Release)     |
+-----------------------------------+     +-----------------------------------+
```

1. **集中追跡 (Centralized Tracking)**: ESA / WSA は発生したメッセージイベントや Web アクセスログのインデックス情報を SMA へリアルタイムまたはバッチで送信 (Push) する。SMA はこれらのログデータを正規化・データベース化し、管理者に高速なクロスアプライアンス検索環境を提供する。
2. **集中隔離 (Centralized Quarantine)**: ESA がスパムやポリシー違反と判断したメッセージの本体およびメタデータを SMA の Centralized Quarantine データベースに送出する。ユーザーは SMA の Web ポータルまたは Email Digest 経由でメッセージの確認・解放 (Release) / 削除 (Delete) を実施する。
3. **集中レポート (Centralized Reporting)**: 全 ESA / WSA から集約された脅威インテリジェンス、AV/AMP 検知数、DLP ブロック数、トラフィック統計を分析し、単一のレポートグラフィックおよび自動配信レポートとして出力する。

---

## ⚙ 動作シーケンス

Cisco SMA における通信およびログ処理の順番は以下の通りである。

```text
[ Sender / Internet ] ---> (1. SMTP) ---> [ ESA ] ---> (2. Deliver to Mail Server)
                                            |
                                            +---> (3. Log Push / Track Data: TCP 22/2222) ---> [ SMA ]
                                            |                                                    |
                                            +---> (4. Move Spam/Policy Msg) ---------------------+
                                                                                                 |
[ Administrator / User ] <--- (5. Query / Release via HTTPS Port 443) ---------------------------+
```

1. **トラフィック受信と処理**: ESA / WSA がメールまたは Web パケットを受信し、各種セキュリティエンジン（Anti-Spam, Anti-Virus, AMP, DLP, URL Filtering）でポリシー検査を実行する。
2. **ログおよびトラフィックデータの生成**: ESA/WSA 上で Message Tracking ログ、Access ログ、Quarantine ログが生成される。
3. **SMA へのデータプッシュ (Push/Sync)**:
   - ESA/WSA は設定された Push スケジュールまたはリアルタイムストリームに基づき、暗号化 SSH チャネル（デフォルト Port 22 または Port 2222）経由で SMA にログファイルを転送する。
   - Centralized Quarantine が有効な場合、該当メッセージは SMA の安全な隔離領域に転送される。
4. **SMA データベースインデックス作成**: SMA 内部のトラッキングエンジンおよび Quarantine サービスが転送されたデータをインデックス化し、即座に検索可能な状態にする。
5. **管理者・ユーザーによるアクセスと操作**:
   - セキュリティ管理者は SMA の Web UI / API からドメイン全体にわたるトラフィック追跡検索を実行。
   - エンドユーザーは SMA の EUQ ポータル（HTTPS Port 443）または Spam Notification メールから隔離メッセージを閲覧・解放する。


---

## 🎯 試験対策（CCIE Securityラボ試験）

### Blueprintで重要なポイント
* **ESA/WSA と SMA の認証接続設定**: SSH Key の交換および IP アドレス / サービスペアリングの設定（SMA 側での Management Appliance の承認と ESA/WSA 側での Centralized Services 有効化）。
* **Centralized Message Tracking の構成**: ESA 側で `trackingconfig` コマンドまたは Web UI から SMA への送信を設定し、SMA 側でメッセージ追跡インデックスが正しく更新されるか検証すること。
* **Centralized Spam / Policy Quarantine の構成**: ESA 側の Spam Quarantine を Local から Remote (SMA) に切り替え、SMA 上で End-User Quarantine (EUQ) サービスおよび HTTPS ポータルを有効化する設定。
* **SMA コネクティビティと通信ポートの把握**: SSH (Port 22 / 2222)、HTTPS (Port 443)、SMA 内部連携用ポートの要件確認。

### ラボ試験で設定させられそうな内容
1. ESA1 および ESA2 の Message Tracking ログおよび Reporting データを SMA1 に集約設定する。
2. ESA 上の Spam Quarantine を SMA1 の Centralized Spam Quarantine に統合し、エンドユーザーポータルアクセス（Port 443）を構成する。
3. WSA1 の Web Tracking ログおよび Access ログを SMA1 に送信する集中 Web 追跡を構成する。
4. SMA 上で内部ユーザー認証（Active Directory / RADIUS / LDAP）を有効化し、EUQ ログイン時のシングルサインオンまたは AD 資格情報認証を構成する。

### よくある設定ミス
* **SSH Key の不整合・未承認**: ESA/WSA から SMA に接続を試みる際、SMA 側の Security Services 画面で該当機器の IP / Hostname および SSH Key を承認（Approve）していないため、ログ転送が接続拒否される。
* **クロック不一致 (NTP 未同期)**: ESA/WSA と SMA 間で NTP 同期が取れていない場合、Message Tracking のタイムスタンプがズレてインデックス作成に失敗したり、ログが検索結果に現れない。
* **AsyncOS バージョン不適合**: ESA/WSA と SMA の AsyncOS バージョン間に大きな乖離がある場合、集中レポーティングや Quarantine のスキーマ不一致が発生し同期エラーとなる。
* **ポートブロック**: Firewall や Router の ACL で ESA/WSA から SMA への SSH 通信 (Port 22/2222) がブロックされている。

### 制限事項・他機能との組み合わせ
* **Clustering との関係**: ESA/WSA が Central Management Cluster 構成であっても、SMA へのログ転送設定は各ノード単位または Cluster レベルで個別に一貫性を保って設定する必要がある。
* **Centralized Policy Quarantine の容量制限**: SMA のディスク容量は有限であるため、Quarantine メッセージの Retention Period（保持期間）や Max Size の設計が不十分だとディスクオーバーフローを引き起こす。

---

## 🛠 設定方法

### 1. SMA 側での Centralized Services (ESA/WSA 管理) 有効化

#### GUI 設定手順:
1. SMA にログインし、**Management Appliance > Centralized Services > Security Appliances** に移動。
2. **Add Security Appliance** をクリック。
3. Appliance 名、IP アドレス、接続タイプ (Email Security Appliance / Web Security Appliance) を指定。
4. 有効化するサービス（Centralized Reporting, Centralized Tracking, Centralized Quarantine）にチェックを入れる。
5. 表示された SSH Host Key / Client Key をコピー、または ESA 側から送信された接続リクエストを **Approve** する。

#### CLI 設定例 (SMA):
```bash
# SMA で Security Appliance を追加・承認
sma.lab.local> cmaconfig

Choose the operation you want to perform:
- ADD - Add a new appliance
- EDIT - Edit an appliance
- DELETE - Delete an appliance
> add

Enter the IP address or hostname of the appliance: 192.168.10.51
Select appliance type:
1. Email Security Appliance
2. Web Security Appliance
[1]> 1

Select services to enable for this appliance:
1. Centralized Reporting
2. Centralized Tracking
3. Centralized Spam Quarantine
Enter choices separated by commas: 1,2,3

Appliance added successfully. Commit changes.
sma.lab.local> commit
```

---

### 2. ESA 側での Centralized Management & Quarantine 設定

#### CLI 設定例 (ESA):
```bash
# ESA 上で Centralized Reporting & Tracking を有効化
esa1.lab.local> trackingconfig

Centralized Message Tracking is currently disabled.
Do you want to enable Centralized Message Tracking? [N]> Y

Enter the IP address or hostname of the Security Management Appliance: 192.168.10.70
Enter the SSH port number for SMA communication [22]: 22

Message Tracking configured to send data to SMA 192.168.10.70.

# ESA 上で Centralized Spam Quarantine を有効化
esa1.lab.local> quarantineconfig

Quarantine Configuration:
1. Spam Quarantine: Local
2. Policy Quarantine: Local

Select Quarantine to configure [1]> 1
Do you want to use Centralized Spam Quarantine on SMA? [N]> Y
Enter SMA Hostname/IP: 192.168.10.70
Enter SSH Port [22]: 22

esa1.lab.local> commit
```

---

### 3. Centralized Policy Quarantine の構成 (SMA & ESA)

#### GUI 設定手順 (SMA):
1. **Management Appliance > Centralized Services > Policy Quarantines** に移動。
2. **Add Policy Quarantine** をクリック。
3. Quarantine Name（例: `DLP_Hold_Quarantine`）、Retention Period（例: 7 days）、Max Disk Space、Expiration Action（Drop / Deliver）を設定。
4. ユーザーアクセス権限（管理ロール別アクセス）を指定して保存。

---

## 🔍 検証コマンド

| 目的 | コマンド |
| --- | --- |
| SMA アプライアンス接続状態の確認 | <code>showcmastatus</code> |
| 集中サービス動作状況の確認 | <code>cmastatus</code> |
| 追跡データ受信状態の確認 | <code>trackingstatus</code> |
| Centralized Quarantine 状態確認 | <code>quarantinestatus</code> |
| システムヘルス・ディスク使用量確認 | <code>status</code>, <code>status detail</code> |
| 通信疎通テスト (SSH Port 22/2222) | <code>telnet <SMA_IP> 22</code> |
| メッセージ検索・デバッグ用 CLI | <code>midquery</code>, <code>tuquery</code> |

---

## 🚨 トラブルシュート

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| ESA から SMA への Log Push が失敗する | SSH Key の不整合または SMA 側未承認 | <code>showcmastatus</code> (SMA)<br><code>tail mail_logs</code> (ESA) | SMA の **Security Appliances** 画面で ESA の SSH Key を承認（Approve）し直す |
| SMA 上で Message Tracking の結果が表示されない | ESA/SMA 間で時刻（NTP）がズレている、またはインデックス未生成 | <code>status</code> (両機)<br><code>trackingstatus</code> (SMA) | 両機器の NTP サーバー設定を確認・同期し、`trackingconfig` の接続を再リセットする |
| エンドユーザーが ISQ (Spam Quarantine) ポータルにアクセスできない | HTTPS Port 443 の未開放、または IP/Hostname 設定誤り | <code>netstat</code> (SMA)<br><code>quarantinestatus</code> | SMA の EUQ ポータル有効化設定を確認し、FW で TCP 443 の入力を許可する |
| Centralized Quarantine ディスクが満杯になる | Retention Period が長すぎる、または自動削除設定が無効 | <code>status detail</code> (SMA)<br><code>quarantineconfig</code> | 保持期間（Retention Period）を短縮し、古いログの Purge スケジュールを設定する |
| 外部 LDAP/AD 認証が EUQ ポータルで失敗する | SMA の LDAP クエリ設定誤り、または LDAP 通信遮断 | <code>ldaptest</code> (SMA) | SMA の LDAP ポート (389/636) 疎通を確認し、`ldaptest` コマンドで User Authentication をテストする |

---

## ⚠ 制限事項

* **AsyncOS バージョン互換性**: SMA は、管理対象となる ESA / WSA の AsyncOS バージョンと同等か、それより新しいバージョンを実行している必要がある。古すぎる SMA バージョンでは新しい ESA/WSA のログ形式を解析できない。
* **ライセンス要求**: Centralized Management、Centralized Tracking、Centralized Quarantine などの各機能を利用するには、SMA 上に該当する有効なフィーチャーライセンス（SMA Feature Key）が登録されている必要がある。
* **物理/仮想アプライアンスのリソース**: SMA への大量アプライアンス集約時、I/O スループットやストレージ IOPS がボトルネックとなりメッセージ追跡検索が遅延する場合があるため、適切な Sizing（アプライアンスモデル選定）が不可欠である。

---

## 🔄 他技術との関連

* **Cisco ESA (Email Security Appliance)**: Mail Policies、Spam/DLP/Virus 判定ログ、および Quarantine メッセージ本体を SMA に転送する主要情報源。
* **Cisco WSA (Web Security Appliance)**: Access Logs、Web Tracking、WCCP リダイレクト統計ログを SMA に転送する Web 情報源。
* **Cisco ISE / PxGrid**: SMA は PxGrid を介して ISE と連携し、脅威イベントや隔離アクターの context（IP/SGT/MAC）を共有・隔離アクションへ接続可能。
* **SIEM / Syslog (Splunk / QRadar)**: SMA は集約した高度なトラフィックログを統一フォーマットで外部 SIEM にフォワード（Syslog Push）可能。

---

## 🧩 比較表

| 比較項目 | Direct ESA/WSA Managed (スタンドアロン) | Cisco SMA Centralized Management |
| --- | --- | --- |
| **ログ検索範囲** | 該当アプライアンス単体のローカルログのみ | 全配下 ESA/WSA のログを単一画面から横断検索 |
| **Quarantine ポータル** | 各 ESA ごとに個別ポータルを保持（分散） | 唯一の統合ポータル (SMA EUQ) へ集約 |
| **レポート生成** | 機器ごとの個別統計（手動統合が必要） | 全網羅的な統合レポートおよび自動PDF配信 |
| **運用の複雑さ** | 多数の管理画面を行き来する必要あり | 単一 UI / REST API から一元運用 |
| **障害影響範囲** | 機器単体のログ/Quarantineのみ影響 | SMA 停止時に全体の検索・EUQ ポータルが影響（冗長化推奨） |

---

## 💡 ベストプラクティス

1. **SMA の二重化構成 (High Availability)**: Centralized Quarantine および Tracking の可用性を確保するため、2台の SMA を配置して冗長化し、ESA から両方の SMA にデュアル送信または Primary/Secondary 送信する設計を採用する。
2. **NTP 同期の徹底**: 全ての ESA, WSA, SMA で同一の信頼できる NTP サーバー（参照層）を指定し、タイムスタンプの完全な整合性を維持する。
3. **安全な通信チャネル確保**: ESA/WSA - SMA 間の通信には、標準ポート (Port 22) または非標準カスタムポート (Port 2222) を使用し、中間ファイアウォールで厳格に送信元・送信先 IP を制限する。
4. **定期的な Quarantine ディスククリーンアップ**: ディスク枯渇を防ぐため、自動期限切れルール (Auto-expiration Rules) を厳格に設定し、保持期間を運用要件に合わせて最適化する。


---

## 📝 ラボ学習・設定サンプル例

### 演習1: SMA と 2台の ESA (ESA1, ESA2) 間の Centralized Services 接続設定

#### [問題]
ESA1 (192.168.10.51) および ESA2 (192.168.10.52) の Message Tracking ログと Reporting データを SMA1 (192.168.10.70) に集約設定し、暗号化接続を確立してください。

#### [要件]
- 通信には SSH Port 2222 を使用すること。
- SMA1 上で両機器からの接続リクエストを承認すること。

#### [設定例]

```bash
# Step 1: ESA1 / ESA2 上で SMA への Centralized Tracking 設定
esa1.lab.local> trackingconfig

Centralized Message Tracking is currently disabled.
Do you want to enable Centralized Message Tracking? [N]> Y
Enter the IP address or hostname of the Security Management Appliance: 192.168.10.70
Enter the SSH port number for SMA communication [22]: 2222

esa1.lab.local> commit

# Step 2: SMA1 上で受信アプライアンスの承認
sma1.lab.local> cmaconfig

Choose the operation you want to perform:
- ADD - Add a new appliance
- EDIT - Edit an appliance
- DELETE - Delete an appliance
> add

Enter the IP address or hostname of the appliance: 192.168.10.51
Select appliance type:
1. Email Security Appliance
2. Web Security Appliance
[1]> 1
Select services to enable for this appliance:
1. Centralized Reporting
2. Centralized Tracking
Enter choices separated by commas: 1,2

Appliance 192.168.10.51 added. Please commit changes and approve the SSH client key.
sma1.lab.local> commit
```

#### [検証方法]
```bash
sma1.lab.local> showcmastatus

Appliance Name   IP Address      Type   Status      Services Enabled
--------------------------------------------------------------------------
ESA1             192.168.10.51   ESA    Connected   Reporting, Tracking
ESA2             192.168.10.52   ESA    Connected   Reporting, Tracking
```

---

### 演習2: Centralized Spam Quarantine (ISQ) の統合とポータル公開

#### [問題]
ESA1 のスパム隔離メッセージを SMA1 の Centralized Spam Quarantine に送出するよう構成し、エンドユーザーポータルを Port 443 で有効化してください。

#### [要件]
- 隔離メッセージの自動削除期間を 14 日間に指定すること。

#### [設定例]

```bash
# Step 1: SMA1 上で Spam Quarantine サービスを有効化
sma1.lab.local> quarantineconfig

Spam Quarantine Services: Disabled
Do you want to enable Centralized Spam Quarantine? [N]> Y
Enter HTTPS Port for EUQ Portal [443]: 443
Enter Retention Period in Days [14]: 14

sma1.lab.local> commit

# Step 2: ESA1 上で Spam Quarantine を Remote (SMA1) に切り替え
esa1.lab.local> quarantineconfig

Select Quarantine to configure:
1. Spam Quarantine: Local
2. Policy Quarantine: Local
[1]> 1

Do you want to send Spam Quarantine messages to SMA? [N]> Y
Enter SMA IP Address: 192.168.10.70
Enter SSH Port [22]: 2222

esa1.lab.local> commit
```

#### [検証方法]
```bash
sma1.lab.local> quarantinestatus

Quarantine Name            Messages Stored   Disk Used   Status
------------------------------------------------------------------
Centralized Spam           142               12.4 MB     Active
```

---

### 演習3: Centralized Policy Quarantine (DLP_Hold) の作成と ESA 連携

#### [問題]
DLP ルール違反メールを一時保持するための Policy Quarantine `DLP_Hold` を SMA1 上に作成し、ESA1 の DLP Policy アクションと連携させてください。

#### [要件]
- 保持期間を 7 日間、上限サイズを 5000 MB とすること。
- 期限切れ時のアクションは Deliver とすること。

#### [設定例]

```bash
# Step 1: SMA1 上で Custom Policy Quarantine を作成
sma1.lab.local> policyquarantineconfig

Choose action: ADD / EDIT / DELETE
> add

Enter Quarantine Name: DLP_Hold
Enter Retention Period (in days) [7]: 7
Enter Expiration Action (1. Drop, 2. Deliver) [1]: 2
Enter Maximum Capacity in MB [5000]: 5000

sma1.lab.local> commit

# Step 2: ESA1 上の Incoming/Outgoing Policy アクションで DLP_Hold を指定
# (GUI: Mail Policies > Outgoing Mail Policies > DLP > Action: Quarantine to DLP_Hold on SMA1)
```

#### [検証方法]
```bash
sma1.lab.local> policyquarantinestatus

Name        Retention    Max Size   Current Count   Status
------------------------------------------------------------
DLP_Hold    7 Days       5000 MB    5               Normal
```

---

### 演習4: WSA から SMA への Centralized Web Tracking ログ送信構成

#### [問題]
WSA1 (192.168.10.61) の Web Access ログおよび Web Tracking ログを SMA1 に集約送信するよう設定してください。

#### [要件]
- WSA1 上で Centralized Web Tracking を有効化すること。

#### [設定例]

```bash
# Step 1: WSA1 上で Centralized Tracking の有効化
wsa1.lab.local> trackingconfig

Centralized Web Tracking is currently disabled.
Enable Centralized Web Tracking? [N]> Y
Enter SMA Hostname/IP: 192.168.10.70
Enter SSH Port [22]: 2222

wsa1.lab.local> commit

# Step 2: SMA1 上で WSA1 の追加と承認
sma1.lab.local> cmaconfig
> add
IP: 192.168.10.61
Type: 2 (Web Security Appliance)
Services: 1 (Reporting), 2 (Tracking)
> commit
```

#### [検証方法]
```bash
sma1.lab.local> tuquery --appliance=192.168.10.61 --last=1h
# 過去1時間以内の WSA1 からの Web トラッキングデータを受信していることを確認
```

---

### 演習5: SMA EUQ ポータルにおける Active Directory (LDAP) 認証構成

#### [問題]
エンドユーザーが SMA の EUQ ポータル (HTTPS 443) にログインする際、Active Directory (192.168.10.10) の資格情報で認証できるように構成してください。

#### [要件]
- LDAP Server: 192.168.10.10 (Port 389)
- Base DN: `DC=corp,DC=lab`
- User Attribute: `sAMAccountName`

#### [設定例]

```bash
# CLI または GUI (System Administration > LDAP) にて設定
sma1.lab.local> ldapconfig

Choose operation: ADD / EDIT / DELETE
> add

Enter Profile Name: AD_EUQ_Auth
Enter Primary Server IP: 192.168.10.10
Enter Port: 389
Enter Base DN: DC=corp,DC=lab
Enter User Query: (sAMAccountName={username})

# Test LDAP authentication
sma1.lab.local> ldaptest AD_EUQ_Auth user1
Auth result: SUCCESS. User DN: CN=User One,OU=Users,DC=corp,DC=lab
```

#### [検証方法]
クライアントブラウザから `https://sma1.lab.local/euq` にアクセスし、AD ユーザー `user1` で正常ログインできることを確認。

---

### 演習6: SMA PxGrid 統合による ISE Adaptive Network Control (ANC) 連携設定

#### [問題]
SMA1 上で脅威イベントを発生させたクライアントの IP アドレスを識別した際、Cisco ISE へ PxGrid 経由で ANC Quarantine イベントを発行するよう構成してください。

#### [要件]
- ISE PxGrid Node: 192.168.10.20
- ANC Policy Name: `ANC_Quarantine`

#### [設定例]

```bash
# GUI: System Administration > PxGrid Client Configuration
# 1. PxGrid サーバー IP (192.168.10.20) および Client Certificate をアップロード
# 2. PxGrid ノードの登録・承認 (ISE GUI 上で Approve)
# 3. SMA 上で Threat Remediation アクションとして ANC Policy "ANC_Quarantine" を紐付け
```

#### [検証方法]
```bash
sma1.lab.local> pxgridstatus

PxGrid Node Status: CONNECTED
Node Name: pxgrid.ise.corp.lab
Active Subscriptions: ANC Mitigation Service
```

---

### 演習7: SMA から外部 SIEM への Centralized Syslog Forwarding 構成

#### [問題]
SMA1 に集約された全 ESA/WSA の追跡ログ・脅威イベントを、外部 SIEM (192.168.10.100:514 / UDP) にリアルタイム転送するよう構成してください。

#### [要件]
- Syslog Facility: `local6`

#### [設定例]

```bash
# SMA 上で Log Subscriptions 設定
sma1.lab.local> logconfig

Choose action: NEW / EDIT / DELETE
> new
Select log type:
1. Message Tracking Logs
2. Web Tracking Logs
3. System Logs
[1]> 1

Select Destination:
1. Local File
2. Syslog Push
[2]> 2

Enter Syslog Server IP: 192.168.10.100
Enter Protocol (UDP/TCP): UDP
Enter Port [514]: 514
Enter Facility [local6]: local6

sma1.lab.local> commit
```

#### [検証方法]
SIEM サーバー側で UDP Port 514 宛てに SMA1 から `local6` ファシリティのメッセージを受信していることを確認。

---

### 演習8: SMA アプライアンスの冗長化 (SMA1 & SMA2) と ESA 側デュアル送信設定

#### [問題]
スパム隔離の可用性を確保するため、ESA1 の Spam Quarantine を SMA1 (192.168.10.70) および SMA2 (192.168.10.71) の両方に送信するよう冗長化設定を行ってください。

#### [要件]
- 接続不能時のフェイルオーバーおよび両系動作を確認すること。

#### [設定例]

```bash
# ESA1 上で Primary & Secondary SMA を指定
esa1.lab.local> quarantineconfig

Select Quarantine: 1. Spam Quarantine
Send to Remote SMA? [Y]: Y
Enter Primary SMA IP: 192.168.10.70
Enter SSH Port: 2222

Do you want to configure a Secondary SMA for Failover? [N]> Y
Enter Secondary SMA IP: 192.168.10.71
Enter SSH Port: 2222

esa1.lab.local> commit
```

#### [検証方法]
```bash
esa1.lab.local> showquarantine

Quarantine Mode: Remote Redundant
Primary SMA (192.168.10.70): CONNECTED
Secondary SMA (192.168.10.71): STANDBY / CONNECTED
```

---

### 演習9: SMA レポーティングデータおよびトラッキング機能の外部連携構成

#### [問題]
外部 SOC ツールから SMA1 の中央トラッキング API を利用し、メッセージ追跡イベントの統計ログを取得する環境を設定・テストしてください。

#### [要件]
- レポーティング専用の閲覧ロールを持つ管理者を登録すること。

#### [設定例]

```bash
# SMA 上での閲覧アカウント登録
sma1.lab.local> userconfig

Choose action: ADD / EDIT / DELETE
> add
Enter Username: soc_monitor
Select Role:
1. Administrator
2. Operator
3. Read-Only Administrator
[3]> 3

sma1.lab.local> commit
```

#### [検証方法]
SMA API エンドポイントへアクセスし、レスポンスデータが取得できることを確認。

---

### 演習10: Centralized Quarantine ディスク閾値警告および自動 Purge ポリシー設定

#### [問題]
SMA1 上の Policy Quarantine において、ディスク使用率が 85% を超えた際に警告メールを管理者に送信し、保持期間（7日間）を超過した古いメッセージを自動削除する規則を設定してください。

#### [要件]
- Alert Email: `admin@corp.lab`

#### [設定例]

```bash
# SMA 上で Alert 宛先と Quarantine Alert Threshold の設定
sma1.lab.local> alertconfig

Enter Admin Email Address for Alerts: admin@corp.lab
Enter Disk Capacity Alert Threshold (%): 85

sma1.lab.local> policyquarantineconfig

Set Auto-Expiration Action for Expired Messages: DROP
Set Auto-Purge Interval: EVERY 1 HOUR

sma1.lab.local> commit
```

#### [検証方法]
```bash
sma1.lab.local> alertstatus

System Health Alerts: Active
Disk Alert Threshold: 85% (Current Usage: 42%)
Auto-Purge Schedule: Enabled (Hourly)
```

---

## ❓ 想定試験問題

### 質問1 (コンフィグ読解・診断)
以下の SMA コマンド出力における問題点と対処方法を答えてください。

```text
sma1.lab.local> showcmastatus

Appliance Name   IP Address      Type   Status            Services Enabled
---------------------------------------------------------------------------------
ESA1             192.168.10.51   ESA    Key Exchange Req  Reporting, Tracking
ESA2             192.168.10.52   ESA    Connected         Reporting, Tracking
```

* **解答**: ESA1 のステータスが `Key Exchange Req` となっており、SSH 鍵交換の要求が出ているが SMA 側でまだ承認（Approve）されていない。GUI の **Management Appliance > Security Appliances** 画面で ESA1 の行を選択し **Approve Key** をクリックするか、CLI から承認処理を行うことで `Connected` 状態に遷移する。

---

### 質問2 (トラブルシューティング)
ESA1 で生成されたスパムメールが SMA1 の Centralized Spam Quarantine に届かず、ESA1 内部のローカルキューに留まったまま接続拒否エラーがログに記録されている。考えられる原因を2つ挙げてください。

* **解答**:
  1. SMA1 側で SSH 受信ポート（デフォルト 22 または 2222）のリスナーが動作していないか、中間ファイアウォールでブロックされている。
  2. ESA1 上の `quarantineconfig` で指定した SSH ポート番号が、SMA1 側の待ち受けポート番号と一致していない。

---

### 質問3 (設計・要件適合)
マルチサイト環境（東京・大阪）にそれぞれ ESA が配置されており、SMA1 を東京データセンターに配置して集中スパム隔離 (ISQ) を統合設計する場合、ネットワーク障害時の可用性を確保するためのCisco推奨構成を説明してください。

* **解答**: 大阪データセンターまたは東京の別セグメントに 2台目の SMA (SMA2) を配置し、各 ESA の `quarantineconfig` において Primary SMA (SMA1) と Secondary SMA (SMA2) を冗長設定（Failover 構成）にする。これにより、東京 DC への WAN 障害発生時も自動的に SMA2 へスパム隔離メッセージがリダイレクトされ、サービス停止を回避できる。

---

### 質問4 (実装・コマンド解釈)
ESA 上で `trackingconfig` コマンドを実行し SMA の IP を登録したが、SMA 上で追跡ログを検索しても直近の通信がヒットしない。NTP 同期と SSH 疎通以外の観点で確認すべきポイントを述べてください。

* **解答**: SMA 側の `cmastatus` で Centralized Tracking サービスがその ESA に対して有効（Enabled）になっているか確認する。また、ESA 側でログプッシュの更新インターバルやバッファ送信が滞っていないか、`status` コマンドで Message Tracking デーモンの動作状態を確認する。

---

### 質問5 (トラブルシューティング)
エンドユーザーが SMA の EUQ ポータル (HTTPS) にアクセスした際、Active Directory ユーザーでログインを試みると認証エラーが返される。`ldaptest` コマンドの確認手順と原因の特定方法を説明してください。

* **解答**: SMA の CLI で `ldaptest <AD_Profile_Name> <username>` を実行し、入力した資格情報に対する LDAP サーバーからのバインド応答および Search 応答のログを確認する。LDAP ポート (389/636) への疎通、Base DN のスペルミス、User Attribute (`sAMAccountName`) の指定誤り、または Bind DN アカウントの期限切れが原因として特定できる。

---

## 🔗 参考リソース

* Cisco Content Security Management Appliance Configuration Guide
* Cisco SMA Command Reference
* Cisco Security Management Appliance Compatibility Matrix
* Cisco Live: Advanced Centralized Management with Cisco SMA
* Cisco Technical Notes: Troubleshoot ESA to SMA Centralized Tracking and Quarantine

---

## 📝 **補足（Notes）**

### 統合管理モデルの概要

- **中央トラッキングと集中レポート**: SMA はネットワーク全体の全 ESA / WSA からのイベントログを統合し、単一の可視性を提供します。
- **SSH Key ペアリング**: ESA/WSA を追加した後は、必ず SMA 側で鍵交換リクエストを承認 (Approve) する必要があります。
- **データ保持設定**: ディスク容量枯渇を回避するため、Spam/Policy Quarantine の保持期間 (Retention Period) を運用要件に合わせて最適化し、自動パージを有効化してください。
- **通信ポート**: 管理およびデータ同期には SSH (Port 22 / 2222) を、Web ポータルアクセスには HTTPS (Port 443) を使用します。
