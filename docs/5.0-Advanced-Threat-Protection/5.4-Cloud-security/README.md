---
layout: default
title: 5.4-Cloud-security
nav_order: 4
parent: 5.0-Advanced-Threat-Protection
---

# 5.4 Cloud security

Cisco Cloud Security アーキテクチャは、Cisco Umbrella（DNS セキュリティ / SIG / SWG / Cloud Firewall / CASB）、Cisco Cloudlock（API 型 CASB / SaaS 保護）、Cisco Secure Network Analytics Cloud（旧 Stealthwatch Cloud / パブリッククラウド基盤の可視性と脅威検知）、Cisco Cloud Workload Protection（旧 Tetration / CWPP）、および Cisco Defense Orchestrator（CDO / マルチクラウド一元管理）で構成される、ハイブリッド・マルチクラウド環境全体をカバーする包括的なセキュリティ フレームワークです。

---

## 📘 概要

現代の企業ネットワークにおける「クラウドファースト」および「SASE (Secure Access Service Edge)」への移行に伴い、従来のデータセンター集中型セキュリティ（キャッスル＆モートモデル）から、ユーザーやデバイスの物理的所在地を問わず一貫したセキュリティ ポリシーを強制するクラウドネイティブ型セキュリティへの転換が不可欠となっています。

### 機能概要

* **Cisco Umbrella (Secure Internet Gateway - SIG)**: DNS レイヤーでの脅威ブロック、Secure Web Gateway (SWG) による Full Proxy / SSL 復号インスペクション、Cloud-Delivered Firewall (CDFW) による Layer 3-7 フィルタリング、Cloud Access Security Broker (CASB) による Shadow IT 可視化、および Remote Browser Isolation (RBI) を統合提供。
* **Cisco Cloudlock (API-based CASB)**: Microsoft 365, Google Workspace, Salesforce, Box などの SaaS アプリケーションと API 連携し、データ漏洩防止 (DLP)、サードパーティ OAuth アプリのセキュリティ評価、アカウント乗っ取り (UEBA) をエージェントレスで検知・是正。
* **Cisco Secure Network Analytics Cloud (Stealthwatch Cloud)**: AWS (VPC Flow Logs/CloudTrail)、Azure (NSG Flow Logs)、GCP (VPC Flow Logs) などのパブリッククラウド環境からフローログや API イベントを収集し、機械学習と行動モデリング（Behavioral Analytics）を用いてマルチクラウド基盤内の異常動作やデータ流出を自動検知。
* **Cisco Secure Workload (Tetration / CWPP)**: ハイブリッドクラウドやコンテナ環境上のワークロードに対し、マイクロセグメンテーション、プロセスレベルの可視化、脆弱性管理、および動的ポリシー適用を実現。
* **Cisco Defense Orchestrator (CDO)**: ASA、FTD、Meraki MX、Umbrella などの分散されたセキュリティ機器のコンフィグやオブジェクト定義をクラウド UI から一元管理・同期。

### 利用目的

1. **SASE 構成の実現とダイレクト インターネット アクセス (DIA) の保護**: 拠点やリモートワーカー（AnyConnect / Umbrella Roaming Module）がデータセンターを経由せず直接クラウドへアクセスする際のセキュリティを確保。
2. **Shadow IT および SaaS データ流出防止**: 企業が把握していない無許可 SaaS アプリの使用を制限し、OneDrive や GDrive 上の機密情報共有を監視。
3. **パブリッククラウド基盤のゼロトラスト化**: AWS/Azure/GCP 上で動作する IaaS ワークロード間の横移動（Lateral Movement）防止と設定ミス（CSPM / Cloud Security Posture Management）の発見。

### どのような場面で利用するか

* **リモートワーカーのオフネットワーク保護**: 社外に持ち出された Windows/macOS 端末に対し、VPN 未接続時でも Umbrella Roaming Client または AnyConnect Umbrella Module で DNS / Web 脅威を遮断。
* **クラウド電子メール・ストレージのガバナンス強化**: Cloudlock により、SaaS 内の社外共有リンク（Public Shared Files）から機密データ（PCI-DSS/個人情報）が漏洩していないかを自動スキャン・検知。
* **マルチクラウド VPC/VNet 間のセキュリティ監視**: Stealthwatch Cloud により、AWS VPC 内部で悪意あるインスタンスが外部 Command & Control (C2) サーバーと通信している挙動を検知。

---

## 🔑 要点

Cisco Cloud Security ソリューションの主要項目と設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | クラウドエッジ（SaaS / Anycast DNS / Cloud Proxy）および API 連携によるエージェントレス/エージェントハイブリッド型保護。 |
| **用途** | DIA 保護、SaaS DLP/CASB、DNS レイヤーセキュリティ、クラウドインフラ可視化、マルチクラウド一元管理。 |
| **メリット** | オンプレミス機器の増設なしに即座にスケールアウト可能。オン/オフネットワーク問わず共通ポリシー適用。 |
| **デメリット** | インターネット回線品質依存。SaaS API のレート制限。SSL 復号による証明書配布・プライバシー設計の複雑化。 |
| **対応コンポーネント** | Umbrella SIG, Cloudlock, Secure Network Analytics Cloud, Secure Workload, CDO, Cisco Secure Email Cloud. |
| **制限事項** | 暗号化 DNS (DoH/DoT) による Umbrella DNS リダイレクトの回避リスク。SAML SSO/IdP 連携がない場合の認可制限。 |
| **設計上の注意点** | IPsec VPN Tunnel / GRE Tunnel (Umbrella SIG 接続) の MTU/MSS 調整。DNS Egress IP アドレスと EDNS Client Subnet (ECS) の整合性。 |

---

## 🏗 動作原理

Cisco Cloud Security のコアコンポーネントである Umbrella SIG (Secure Internet Gateway) および Cloudlock (API-CASB) の動作メカニズムを解説します。

### 1. Umbrella SIG トラフィック処理アーキテクチャ

```text
+---------------------+          +--------------------------+          +-----------------------------------+
| Endpoint / Branch   |          | Umbrella Anycast Edge    |          | Internet / Cloud Target           |
| (Roaming / AnyConnect)|        | (208.67.222.222/220.220) |          | (SaaS / Web Server)               |
+----------+----------+          +------------+-------------+          +-----------------+-----------------+
           |                                  |                                          |
           | --- 1. DNS Query (UDP 53) ------>|                                          |
           |     (Target: badsite.com)        | --- 2. Check Security Intelligence       |
           |<--- 3. DNS Response (Blocked) ---|     (Block Page IP Returned: 146.112.61.107)|
           |                                  |                                          |
           | --- 4. HTTP/HTTPS Request ------->|                                          |
           |     (via SWG Proxy / GRE Tunnel) | --- 5. Full Proxy / SSL Decryption ----->|
           |                                  |     (AMP File Scan / CASB Controls)       |<--- 6. Content Return
           |<--- 7. Filtered Response --------|                                          |
```

### 2. Cloudlock API-based CASB アーキテクチャ

```text
+-------------------+        +--------------------+        +---------------------+        +--------------------+
| Enterprise User   |        | SaaS App (M365/GD) |        | Cloudlock Engine    |        | SecOps Admin       |
+---------+---------+        +---------+----------+        +----------+----------+        +---------+----------+
          |                            |                              |                             |
          | --- 1. Upload File ------->|                              |                             |
          |     (Public Share)         | === 2. API Event Push ======>|                             |
          |                            |     (Webhook / Polling)      | --- 3. DLP Engine Scan      |
          |                            |                              |     (Match PCI/SSN Policy)  |
          |                            |<=== 4. API Remediation ======|                             |
          |                            |     (Revoke Share / Quarantine)                        |
          |                            |                              | --- 5. Alert Incident ----->|
```

---

## ⚙ 動作シーケンス

パケットおよび API イベンドがどのように処理されるか、時系列シーケンスで説明します。

### 1. Umbrella DNS + SWG リダイレクト シーケンス

1. **DNS リクエストの発生**: クライアントが `example.com` へのアクセスを開始すると、ローカル DNS 設定または Umbrella Roaming Client が宛先 DNS を Umbrella Anycast IP (`208.67.222.222` / `208.67.220.220`) へ送信します。
2. **DNS レイヤー判定**:
   * **Safe**: 本来の A レコード IP アドレスを返却。
   * **Malicious (Malware/C2/Phishing)**: Umbrella Block Page の IP アドレス (`146.112.61.107` 等) を返却。
   * **Suspicious (Gray Domain)**: Umbrella Selective Proxy (SWG) の IP アドレスを返却し、HTTP/HTTPS 通信を Full Proxy へ誘導。
3. **SWG インスペクション**: 誘導された Web 通信に対し、Umbrella SWG が SSL 復号（TLS Inspection）、URL カテゴリ フィルタリング、Cisco AMP ファイル ハッシュ スキャン、CASB テナント制御（例: 個人用 Gmail の書き込みブロック）を実施。
4. **アクセス確定**: ポリシーに準拠している場合は外部 Web サーバーへリクエストを転送し、違反している場合は Block Page を表示。

### 2. Cisco Cloudlock DLP 検知シーケンス

1. **SaaS イベント発生**: ユーザーが Google Drive 上のドキュメントにクレジットカード番号を入力し、アクセス権限を「リンクを知っている全員 (Public)」に変更。
2. **API イベントトリガー**: Google Drive API (Audit Log Push / Webhook) 経由で、Cloudlock にファイル変更イベントがリアルタイム通知される。
3. **DLP ポリシー評価**: Cloudlock のルールエンジンが非同期でドキュメントの内容をコンプライアンス ポリシー（PCI-DSS 正規表現マッチング）と照合。
4. **自動是正 (Remediation)**: ポリシー違反を検出した場合、Cloudlock は API 経由で対象ファイルのアクセス権限を即座に「Domain Only」または「Private」へ変更し、ユーザーと管理者に警告通知を送信。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Cloud Security 項目で問われる重要ポイント、設定ミス、および構成制限を整理します。

### Blueprint で重要なポイント

* **Umbrella Branch / ASA / FTD 統合**: ISR 4K / Catalyst 8000 での Umbrella Connector (DNS Crypt) 設定、および ASA/FTD における Umbrella DNS リダイレクト ACL 構成。
* **Umbrella SIG IPsec / GRE トンネル接続**: FTD や ASA から Umbrella クラウド デートウェイへの IPsec IKEv2 / GRE トンネル確立と、トンネル経由での Web トラフィック誘導（Policy-Based Routing - PBR または VTI Routing）。
* **Umbrella Roaming Client / AnyConnect Umbrella Module**: AnyConnect サプリカントへの `orgInfo.json` プロファイル組み込みと、EDNS0 / Internal Domain Bypass (Domain Management) の設計。
* **Cloudlock API 認証と Policy 作成**: OAuth2 クレデンシャルを用いた SaaS インテグレーションと、DLP レグラ・正規表現 (Regular Expression) ポリシー構成。
* **Stealthwatch Cloud (Secure Network Analytics Cloud) インテグレーション**: AWS CloudWatch / CloudTrail / VPC Flow Logs 用の IAM Role / AWS Access Key 設定とモニタリング。

### ラボ試験で設定させられそうな内容

1. **ルータ / ASA / FTD での Umbrella DNS コネクタ構成**:
   * DNS クエリに Organization ID および Device ID を付与して Umbrella サーバーへ転送する設定。
   * 内部ドメイン (`*.corp.local`) に対する Umbrella バイパス設定 (`ip name-server` や `domain-list`)。
2. **FTD / ASA から Umbrella SIG への IKEv2 IPsec トンネル構成**:
   * Anycast IP 宛てに IKEv2 トンネルを構築し、PSK (Pre-Shared Key) 認証を実施。
   * トンネルインターフェース経由で全 Outbound Web (TCP 80/443) トラフィックを Umbrella SWG へリダイレクト。
3. **Cloudlock DLP / CASB ルール構成**:
   * 機密情報 (SSN / Credit Card / Internal Top Secret Tag) を含むファイルを外部共有した際に自動的に共有を制限する Policy の定義。

### よくある設定ミス

* **Umbrella 内部ドメイン バイパス漏れ**: 内部 DNS レコード (`*.domain.local`) が Umbrella 経由で解決され、プライベート IP が引けなくなる、あるいは内部名前解決が失敗する。
* **SSL 復号証明書 (Umbrella Root CA) 未配備**: SWG で SSL Decryption を有効にした際、端末側に Umbrella Root CA 証明書がインポートされていないため、HTTPS ブラウジング時に証明書エラー (SEC_ERROR_UNKNOWN_ISSUER) が発生。
* **IPsec トンネル MTU / MSS 調整不足**: Umbrella SIG トンネル経由のパケットが PMTUD 失敗によりドロップし、一部の Web ページがロードされない（MSS 1360 Byte への調整が必須）。
* **DoH (DNS over HTTPS) による Umbrella 回避**: ブラウザ（Chrome / Firefox）の DoH 機能が有効な場合、通常の UDP 53 DNS クエリがスキップされ、Umbrella DNS レイヤー セキュリティが回避される。

---

## 🛠 設定方法

Cisco IOS-XE、ASA、FTD、および Umbrella CLI/GUI における代表的な設定例を示します。

### 1. Cisco IOS-XE (ISR 4K / Cat8K) Umbrella Connector 設定

```bash
! --- 1. Umbrella API / Token 登録およびプロファイル作成 ---
parameter-map type umbrella global
 token 1234567890ABCDEF1234567890ABCDEF
 local-domain corp.local internal.net
 dnscrypt
 public-key 9876543210FEDCBA9876543210FEDCBA

! --- 2. Umbrella DNS 転送インターフェースの適用 ---
interface GigabitEthernet0/0/1
 description INSIDE_LAN
 ip umbrella in global

! --- 3. 内部 DNS バイパス用ドメイン リスト ---
ip name-server 10.1.1.10
ip domain name corp.local
```

### 2. ASA から Umbrella SIG への IKEv2 IPsec VTI トンネル設定

```bash
! --- 1. IKEv2 Proposal & Policy ---
crypto ikev2 policy 10
 encryption aes-256
 integrity sha256
 group 14
 lifetime seconds 86400

! --- 2. IKEv2 Keyring & Profile ---
crypto ikev2 keyring UMBRELLA_KEYRING
 peer UMBRELLA_SIG
  address 146.112.97.8
  pre-shared-key MySecretPsk123!
 exit

crypto ikev2 profile UMBRELLA_IKEV2_PROFILE
 match identity remote address 146.112.97.8 255.255.255.255
 identity local email asa-branch@corp.local
 authentication remote pre-shared
 authentication local pre-shared
 keyring local UMBRELLA_KEYRING

! --- 3. IPsec Transform Set & Profile ---
crypto ipsec ikev2 ipsec-proposal UMBRELLA_PROPOSAL
 protocol esp encryption aes-256 integrity sha-256

crypto ipsec profile UMBRELLA_IPSEC_PROFILE
 set ikev2 ipsec-proposal UMBRELLA_PROPOSAL
 set ikev2 profile UMBRELLA_IKEV2_PROFILE

! --- 4. Virtual Template / Tunnel Interface ---
interface Tunnel100
 nameif tunnel_umbrella
 ip address 172.16.255.1 255.255.255.252
 tunnel source interface outside
 tunnel destination 146.112.97.8
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile UMBRELLA_IPSEC_PROFILE
 sys-opt connection tcpmss 1360

! --- 5. Policy-Based Routing (PBR) で Web トラフィックを SIG へ誘導 ---
access-list PBR_UMBRELLA extended permit tcp 192.168.10.0 255.255.255.0 any eq www
access-list PBR_UMBRELLA extended permit tcp 192.168.10.0 255.255.255.0 any eq https

route-map UMBRELLA_PBR permit 10
 match ip address PBR_UMBRELLA
 set interface tunnel_umbrella

interface GigabitEthernet0/1
 nameif inside
 security-level 100
 ip address 192.168.10.1 255.255.255.0
 policy-route route-map UMBRELLA_PBR
```

---

## 🔍 検証コマンド

設定および動作状態を確認するための主要コマンド一覧です。

| 目的 | コマンド |
| --- | --- |
| IOS-XE Umbrella Connector 確認 | <code>show parameter-map type umbrella global</code> |
| Umbrella 統計およびバイパス確認 | <code>show ip umbrella statistic</code> |
| ASA IKEv2 セッション確認 | <code>show crypto ikev2 sa detail</code> |
| ASA IPsec トンネル状態確認 | <code>show crypto ipsec sa inet</code> |
| ASA トンネル インターフェース確認 | <code>show interface Tunnel100</code> |
| ASA PBR マッチ確認 | <code>show route-map UMBRELLA_PBR</code> |
| ASA DNS リダイレクト状態確認 | <code>show service-policy inspect dns</code> |
| IOS-XE DNS Crypt 検証 | <code>debug platform condition feature umbrella level debug</code> |
| ASA IKEv2 デバッグ | <code>debug crypto ikev2 protocol 255</code> |

---

## 🚨 トラブルシュート

Cloud Security 実装時に発生する代表的な障害・症状・対処法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| 内部ドメイン (`*.local`) の名前解決が失敗する | Umbrella Connector が内部 DNS クエリもクラウドへ転送している | <code>show ip umbrella statistic</code> | `local-domain` パラメータに内部ドメインを追加登録。 |
| Umbrella SIG 経由の HTTPS 接続時に全ブラウザで警告が表示される | SWG SSL 復号用の Umbrella Root CA 証明書が端末に未インポート | ブラウザエラー: `SEC_ERROR_UNKNOWN_ISSUER` | Group Policy / MDM で Umbrella Root CA を信頼されたルート証明書機関へ配布。 |
| IPsec SIG トンネル経由の Web 通信が途中でハングアップする | パケットのフラグメンテーションおよび MTU/MSS 不整合 | <code>show interface Tunnel100</code> | トンネルおよび内側 IF で `sys-opt connection tcpmss 1360` (または MSS クランプ) を適用。 |
| DoH 有効化された Firefox で DNS ブロックが機能しない | DoH (DNS over HTTPS) により UDP 53 クエリがバイパスされている | <code>tcpdump port 443</code> (DoH Provider IP 照合) | DNS 側で `use-application-dns.net` を NXDOMAIN 応答させるか、Firewall で DoH パブリック IP への 443 通信を遮断。 |
| Cloudlock で SaaS ファイルの自動是正（Remediation）が失敗する | OAuth 2.0 API トークンの有効期限切れ、または管理者権限不足 | Cloudlock Dashboard > Incident Logs | SaaS 管理コンソールにて Cloudlock アプリの API 権限 (Read/Write/Admin) を再承認。 |


## ⚠ 制限事項

Cisco Cloud Security システムにおける主な制限事項およびサポート範囲を明記します。

* **Umbrella SIG IPsec トンネル上限**: 1 つの IPsec トンネルあたりの帯域幅上限（通常 250 Mbps 〜 1 Gbps / トンネル）。大容量拠点では ECMP や複数トンネルのロードバランシングが必要。
* **Cloudlock サポート対象 API**: リアルタイム API 監視は主要 SaaS (M365, GSuite, Salesforce, Box, Slack) に限定され、カスタムオンプレミス Web アプリには適用不可。
* **SSL Decryption の処理負荷とプライバシー制約**: SWG での SSL 復号は金融・医療などの特定カテゴリをバイパス（SSL Decryption Bypass List）する設計が必須。
* **AnyConnect Roaming Module と VPN の共存**: AnyConnect Full Tunnel VPN 接続時は、自動的に Umbrella Local DNS 解決モードへ切り替わり、VPN ヘッドエンド経由で DNS が処理される仕様。

---

## 🔄 他技術との関連

Cloud Security と他のセキュリティ技術 / Blueprint 項目との相互関連性を説明します。

* **NAT**: 拠点のパブリック IP アドレスが動的 (Dynamic IP) の場合、Umbrella Dashboard 上で Network Identity を登録する際に Anyconnect Roaming Client や Dynamic IP Updater アプリケーションの利用が必要。
* **Access Control (FTD / ASA)**: FTD の Access Control Policy (ACP) 内で Umbrella Connector または DNS Policy を連動させ、レイヤー 7 アプリケーション制御と DNS ブロックを二重適用。
* **VPN (FlexVPN / IPsec)**: ISR/Cat8K や ASA から Umbrella SIG への接続手段として IKEv2 VTI / GRE トンネルを構築。
* **Cisco ISE**: ISE の Posture や SGT (Security Group Tag) 情報を pxGrid 経由で Umbrella や Stealthwatch Cloud と同期し、ユーザー/デバイス状態に応じた動的クラウド ポリシーを実現。
* **Snort / IPS**: オンプレミス FTD Snort 3 エンジンと Umbrella SIG クラウド IPS がシームレスに脅威インテリジェンス (Cisco Talos) を共有。

---

## 🧩 比較表

Cisco Cloud Security の各ソリューションおよび接続方式の比較表です。

### 1. Umbrella DNS Security vs. Umbrella SIG (SWG)

| 項目 | Umbrella DNS Security | Umbrella SIG (SWG) |
| --- | --- | --- |
| **保護レイヤー** | DNS レイヤー (UDP/TCP 53, DoH) | Layer 7 Full HTTP/HTTPS Proxy + Layer 3/4 CDFW |
| **導入の容易さ** | 極めて容易 (DNS IP 変更のみ) | 中〜高 (GRE/IPsec トンネル または PAC File 配布) |
| **SSL 復号** | 不可 (Selective Proxy のみ一部対応) | 完全対応 (Full TLS Inspection) |
| **DLP / CASB** | アプリレベルの可視化・ブロックのみ | ファイルの送信/ダウンロード制御、DLP 検査、Tenant Control |
| **推奨用途** | 全拠点のファーストライン防御 | DIA (Direct Internet Access) の完全保護 |

### 2. API-based CASB (Cloudlock) vs. Inline CASB (Umbrella SWG)

| 項目 | API-based CASB (Cloudlock) | Inline CASB (Umbrella SWG) |
| --- | --- | --- |
| **アーキテクチャ** | SaaS との直接 REST API 連携 (Out-of-band) | ネットワークインライン プロキシ (In-line) |
| **エージェント/ネットワーク依存** | 完全不要 (社外/個人端末からのアクセスも監視) | ネットワーク通信が SWG を通過することが必須 |
| **リアルタイム遮断** | 一部遅延あり (API レスポンス依存) | リアルタイムで通信・アップロードを遮断可能 |
| **静止データ (Data-at-Rest) 検査** | 対応 (既存ストレージの全ファイルスキャン) | 不可 (通過する通信のみ検査) |

---

## 💡 ベストプラクティス

1. **DNS 多層防御の確立**: エンドポイントには Umbrella Roaming Client / AnyConnect Module を配置し、拠点ルータでは Umbrella Connector を有効化。さらに内部 DNS サーバーのフォワーダーを Umbrella Anycast IP へ設定し、抜け道のない DNS セキュリティを構築。
2. **証明書の一括自動配布**: SWG 導入前に、PKI / Active Directory Group Policy (GPO) を使用して Umbrella Root Certificate を全クライアントの「信頼されたルート証明書機関」へ事前に配布。
3. **Internal Domain Bypass の徹底**: 内部リソース (`*.corp.local` や内部 IP アドレス) へのアクセス障害を防ぐため、Umbrella Dashboard およびローカル コネクタ側で内部ドメインリストを正確に定義。
4. **IPsec/GRE トンネルの冗長化**: Umbrella SIG トンネル構築時は、地理的に最寄りの 2 つの Umbrella Data Center (Primary & Secondary Anycast/DC IP) へのデュアル トンネルを常時確立。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: Cisco IOS-XE における Umbrella Connector と DNScrypt の完全構築

#### 問題
拠点ルータ (ISR 4331 / IOS-XE) において、内部 LAN クライアントからの全 DNS リクエストを横取りし、Cisco Umbrella へ安全に暗号化転送 (DNScrypt) する Umbrella Connector を構築しなさい。

#### 要件
* Umbrella Organization Token を設定すること。
* DNS トラフィックの盗聴および改ざんを防ぐため、`dnscrypt` を有効化すること。
* 社内ドメイン `corp.local` および `internal.net` への DNS クエリは Umbrella クラウドへ転送せず、内部 DNS サーバー (`10.1.1.10`) へ直接転送すること。
* LAN インターフェース `GigabitEthernet0/0/1` に適用すること。

#### 設定例

```bash
! --- IOS-XE CLI コンフィグ設定 ---

! 1. 内部 DNS サーバーおよびドメイン定義
ip name-server 10.1.1.10
ip domain name corp.local

! 2. Umbrella Parameter Map の構成
parameter-map type umbrella GLOBAL_UMBRELLA
 token 1234567890ABCDEF1234567890ABCDEF
 local-domain corp.local
 local-domain internal.net
 dnscrypt

! 3. インターフェースへの適用
interface GigabitEthernet0/0/1
 description INSIDE_LAN_INTERFACE
 ip umbrella in GLOBAL_UMBRELLA
```

#### 検証方法
1. ルータ CLI にて `show parameter-map type umbrella GLOBAL_UMBRELLA` を実行し、Status が `Applied` かつ DNScrypt が `Enabled` であることを確認。
2. `show ip umbrella statistic` を実行し、`Pkt In`, `Pkt Sent to Cloud`, `Bypass Pkt` のカウントが増加することを確認。
3. LAN 上のクライアント PC から `nslookup` を実行し、Umbrella サーバーからの応答が返り、かつ `corp.local` 宛ての問い合わせが内部 DNS サーバー `10.1.1.10` に向かうことを確認。

---

### サンプル 2: Cisco ASA から Umbrella SIG への IKEv2 IPsec VTI トンネルおよび PBR リダイレクト

#### 問題
Cisco ASA において、拠点から インターネット宛ての Web トラフィック (TCP 80, 443) を Cisco Umbrella SIG (Secure Internet Gateway) の SWG (Secure Web Gateway) へ転送するための IKEv2 IPsec VTI トンネルおよび PBR (Policy-Based Routing) を設定しなさい。

#### 要件
* SIG Primary Data Center IP: `146.112.97.8`
* PSK (Pre-Shared Key): `CiscoCloudSecurity2026!`
* Local Tunnel IP: `172.16.255.1/30`
* 内部サブネット `192.168.10.0/24` からの Web (TCP 80, 443) トラフィックのみを SIG トンネルへ誘導すること。
* パケット破棄を防ぐため、TCP MSS を `1360` に設定すること。

#### 設定例

```bash
! --- ASA CLI コンフィグ設定 ---

! 1. IKEv2 Proposal & Policy
crypto ikev2 policy 20
 encryption aes-256
 integrity sha256
 group 14
 lifetime seconds 86400

! 2. IKEv2 Keyring & Profile
crypto ikev2 keyring SIG_KEYRING
 peer UMBRELLA_SIG_PRIMARY
  address 146.112.97.8
  pre-shared-key CiscoCloudSecurity2026!
 exit

crypto ikev2 profile SIG_IKEV2_PROFILE
 match identity remote address 146.112.97.8 255.255.255.255
 identity local email branch-asa@corp.local
 authentication remote pre-shared
 authentication local pre-shared
 keyring local SIG_KEYRING

! 3. IPsec Proposal & Profile
crypto ipsec ikev2 ipsec-proposal SIG_PROP
 protocol esp encryption aes-256 integrity sha-256

crypto ipsec profile SIG_IPSEC_PROFILE
 set ikev2 ipsec-proposal SIG_PROP
 set ikev2 profile SIG_IKEV2_PROFILE

! 4. Virtual Template Tunnel Interface
interface Tunnel200
 nameif tunnel_sig
 ip address 172.16.255.1 255.255.255.252
 tunnel source interface outside
 tunnel destination 146.112.97.8
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile SIG_IPSEC_PROFILE
 sys-opt connection tcpmss 1360

! 5. PBR (Policy-Based Routing) の記述
access-list ACL_PBR_SIG extended permit tcp 192.168.10.0 255.255.255.0 any eq www
access-list ACL_PBR_SIG extended permit tcp 192.168.10.0 255.255.255.0 any eq https

route-map RM_SIG_PBR permit 10
 match ip address ACL_PBR_SIG
 set interface tunnel_sig

! 6. inside インターフェースへの PBR 適用
interface GigabitEthernet0/1
 nameif inside
 security-level 100
 ip address 192.168.10.1 255.255.255.0
 policy-route route-map RM_SIG_PBR
```

#### 検証方法
1. ASA CLI にて `show crypto ikev2 sa` および `show crypto ipsec sa` を実行し、`tunnel_sig` インターフェースで SA が確立していることを確認。
2. クライアント `192.168.10.50` から `http://www.cisco.com` へアクセスし、`show route-map RM_SIG_PBR` にて Match カウントが増加することを確認。
3. `show interface Tunnel200` にて TX/RX パケット カウントが増加していることを検証。

---

### サンプル 3: Cisco FTD (FMC 管理) における Umbrella DNS Policy 統合構成

#### 問題
Cisco FMC (Firepower Management Center) にて管理される FTD デバイスにおいて、出入りの DNS トラフィックを検知し、Cisco Umbrella クラウドへ端末の IP 情報およびドメインクエリを同期・保護する DNS Policy を定義しなさい。

#### 要件
* FMC 上に Umbrella API Key および Secret を登録し、Umbrella Organization と同期させること。
* FTD を通過するすべての DNS トラフィック (UDP/TCP 53) に対して Umbrella DNS Inspection を適用すること。
* 特定のサーバー サブネット (`10.200.0.0/24`) からの DNS クエリは Umbrella 評価から除外すること。

#### 設定例 (FMC GUI 設定手順)

1. **Umbrella アカウントの統合**:
   * `Integration > Cloud Services > Cisco Umbrella`
   * Umbrella Dashboard から取得した `API Key` および `Secret` を入力し `Enable` して `Save`。
2. **DNS Policy の作成**:
   * `Policies > DNS > Add DNS Policy`
   * Name: `FTD_Umbrella_DNS_Policy`
3. **DNS ルールの作成**:
   * Rule 1 (Bypass): Name `Bypass_Server_Subnet`, Action `Do Not Inspect DNS`, Source Networks `10.200.0.0/24`, Destination Ports `DNS (UDP/TCP 53)`.
   * Rule 2 (Umbrella Redirect): Name `Redirect_to_Umbrella`, Action `Inspect DNS with Umbrella`, Source Networks `Any`, Destination Ports `DNS (UDP/TCP 53)`.
4. **Access Control Policy (ACP) への割り当て**:
   * `Policies > Access Control > Corp_ACP` を開く。
   * `Advanced` タブ > `DNS Policy` にて `FTD_Umbrella_DNS_Policy` を選択。
   * FTD デバイスへ Deploy。

#### 検証方法
1. 一般端末 (`192.168.10.50`) よりテストドメインへの DNS 解決を試行し、応答を確認。
2. FMC `Analysis > Inline Inspection > DNS Events` にて、Umbrella によって評価されたログを確認。
3. サーバー `10.200.0.10` からの DNS 解決が `Bypass_Server_Subnet` ルールにヒットし、未検査で通過することを検証。

---

### サンプル 4: AnyConnect Umbrella Roaming Security Module プロビジョニング

#### 問題
Cisco ASA Remote Access VPN 環境において、接続ユーザーに対して AnyConnect Client の Umbrella Roaming Security モジュールおよび設定プロファイルを自動プロビジョニングし、社外持ち出し時にも Umbrella 保護を継続させなさい。

#### 要件
* ASA Group Profile 内で Umbrella モジュールの自動更新・自動インストールを有効化すること。
* Umbrella Dashboard から取得した設定 JSON プロファイルを ASA Flash 内に保存し、AnyConnect クライアントへ配信すること。

#### 設定例

```bash
! --- ASA CLI コンフィグ設定 ---

! 1. プロファイル JSON ファイルを ASA flash へアップロード (前提)
! copy tftp://10.1.1.50/umbrella_profile.json flash:/umbrella_profile.json

! 2. AnyConnect Client Profile としてプロファイルを定義
webvpn
 anyconnect profiles Umbrella_Profile disk0:/umbrella_profile.json

! 3. Group Policy への Profile および Enable 割り当て
group-policy VPN_EMPLOYEE_POLICY attributes
 webvpn
  anyconnect modules value umbrella
  anyconnect profiles value Umbrella_Profile type umbrella
```

#### 検証方法
1. クライアント端末から ASA へ AnyConnect VPN 接続を実施。
2. VPN 確立後、端末の AnyConnect ディレクトリにプロファイル JSON が正常に配置されたことを確認。
3. 端末のタスクバーに Umbrella アイコンが表示され、Status が `Protected and Open` となっていることを検証。

---

### サンプル 5: Umbrella SWG (Secure Web Gateway) 用 Selective Proxy および Root CA 証明書の構成

#### 問題
Umbrella SIG 環境において、Gray Domain (グレーゾーン ドメイン) に対して Full HTTP/HTTPS Proxy 検査（Selective Proxy）を実行するため、Cisco ASA および クライアント端末に対する証明書構成と判定ポリシーを確立しなさい。

#### 要件
* SWG SSL Decryption 時にブラウザ警告を回避するため、Umbrella Root CA 証明書を生成・取得し、企業内クライアント PC の「信頼されたルート証明書機関」ストアへ適用すること。
* ASA にて HTTPS リダイレクト用トラフィックがブロックされないよう、アクセスリストを設定すること。

#### 設定例 (グループポリシー GPO & ASA CLI)

```bash
! --- 1. ASA 側で Selective Proxy 用 HTTPS 通信を許可する ACL 設定 ---
access-list OUTSIDE_IN extended permit tcp any host 146.112.61.107 eq https
```

#### 検証方法
1. クライアント端末より Selective Proxy 検証ドメインへアクセス。
2. ブラウザで証明書情報を表示し、発行者 (Issuer) が `Cisco Umbrella Root CA` に差し替わっていることを確認。
3. 証明書警告エラーが発生せず、正常に SSL 復号と Web ページ表示が行われることを確認。


---

### サンプル 6: Umbrella Cloud-Delivered Firewall (CDFW) ポリシーと Application Visibility Control (AVC)

#### 問題
拠点ルータ / AnyConnect 経由で Umbrella SIG クラウドへ転送されるトラフィックに対し、Umbrella Dashboard の Cloud-Delivered Firewall (CDFW) を用いて、特定アプリケーション (BitTorrent, Tor) の Layer 7 遮断および 非標準ポートへの Outbound SSH 通信を制限しなさい。

#### 要件
* CDFW Rule 1: Layer 7 Application `BitTorrent`, `Tor` を全拠点から Deny すること。
* CDFW Rule 2: Destination Port `SSH (TCP 22)` 以外の非標準 SSH 通信 (例: TCP 2222, 2200) を Deny すること。
* ログ記録 (Logging) を有効化すること。

#### 設定例 (Umbrella Dashboard 設定手順)

1. **Application Rule の構成**:
   * `Policies > Firewall Policy > Add Rule`
   * Name: `Block_P2P_Tor`
   * Action: `Block`
   * Applications: `BitTorrent`, `Tor` を検索して選択
   * Logging: `Enabled`
2. **Egress Port Rule の構成**:
   * `Policies > Firewall Policy > Add Rule`
   * Name: `Allow_Standard_SSH_Only`
   * Action: `Allow`
   * Protocol: `TCP`, Destination Port: `22`
   * Name: `Block_NonStandard_SSH`
   * Action: `Block`
   * Applications: `SSH`
   * Logging: `Enabled`
3. ポリシーを保存し、ポリシー適用順序 (Rule Order) を `Block_P2P_Tor` -> `Allow_Standard_SSH_Only` -> `Block_NonStandard_SSH` に配置。

#### 検証方法
1. 拠点端末より Tor Browser の起動を試行し、接続が CDFW でリセットされることを確認。
2. `ssh -p 2222 user@remote-server.com` を実行し、接続が拒否されることを確認。
3. Umbrella Dashboard `Reporting > Core Reports > Firewall Logs` にて、該当リクエストの Block ログを確認。

---

### サンプル 7: Cisco Cloudlock API 接続設定と Google Drive DLP ポリシー

#### 問題
Cisco Cloudlock において、Google Workspace (Google Drive) との API インテグレーションを確立し、クレジットカード番号 (PCI-DSS) が含まれるドキュメントが社外に一般公開 (Public Shared) された場合、自動的にファイル共有を「Domain Only」へ変更する DLP ポリシーを構築しなさい。

#### 要件
* Cloudlock アプリを Google Workspace Marketplace から追加し、OAuth 2.0 承認を完了させること。
* DLP Policy 名 `DLP_PCI_Public_Share_Block` を作成すること。
* 検出対象パターン: クレジットカード番号 (PCI-DSS Predefined RegEx)。
* 自動是正措置 (Remediation Action): `Unshare Public Link` および `Set Sharing to Domain Only`。

#### 設定例 (Cloudlock Dashboard 設定手順)

1. **API Integration 登録**:
   * `Settings > Platforms > Add Platform > Google Workspace`
   * Google Workspace Admin アカウントで OAuth2 認証を承認し、Status が `Connected` であることを確認。
2. **DLP Policy の定義**:
   * `Policies > Incident Policies > Create Policy`
   * Name: `DLP_PCI_Public_Share_Block`
   * Policy Type: `Data Exposure`
   * Platform: `Google Drive`
   * Exposure Criteria: `Public`, `Public with Link`, `External`
   * Match Criteria: `Predefined Matchers > PCI - Credit Card Numbers`
   * Remediation Actions: `Remove Public Access`, `Send Email Notification to User`
3. ポリシーを有効化 (`Enable Policy`)。

#### 検証方法
1. Google Drive 上でテスト ドキュメントを作成し、クレジットカード番号パターン（テスト用ダミー番号）を記述してアクセス権を「リンクを知っている全員」に設定。
2. 数分以内に Cloudlock エンジンが API イベントを解析し、ファイルの共有設定が自動的に「ドメイン内のみ」へ格下げされることを確認。
3. Cloudlock Dashboard `Incidents` タブにて対象ファイル・ユーザーの是正ログを確認。

---

### サンプル 8: Cisco Cloudlock OAuth アプリケーション セキュリティ評価と自動アクセス取消設定

#### 問題
Cisco Cloudlock において、ユーザーが個人アカウントやサードパーティ製アプリケーションに対して Google/M365 の企業 OAuth トークンを連携（SSO 承認）させた際、セキュリティ リスク スコアが高リスク (`High Risk / Score 250+`) のアプリを自動検知し、アクセス権限を即座に失効させるポリシーを構成しなさい。

#### 要件
* Cloudlock Apps Firewall 機能を有効化すること。
* Community Trust Rating および Permissive Scopes に基づき、Risk Score 250 以上のアプリを `Revoke` すること。

#### 設定例 (Cloudlock Dashboard 設定手順)

1. **Apps Policy の作成**:
   * `Policies > Connected Apps Policies > Create Policy`
   * Name: `Block_High_Risk_OAuth_Apps`
   * Criteria: `Risk Score >= 250`
   * Action: `Revoke Application Access`
   * User Notification: `Notify User with Custom Message ("High risk app blocked by SecOps")`
2. ポリシーの適用。

#### 検証方法
1. テスト ユーザー アカウントで未承認のサードパーティ アプリ（フルアクセス権限を要求する未認証アプリ）に SSO ログイン試行。
2. ログイン後、Cloudlock がアプリを検知し、数分以内に Google/M365 側の OAuth アクセス トークンを自動失効 (`Revoked`) させることを確認。

---

### サンプル 9: Cisco Secure Network Analytics Cloud (Stealthwatch Cloud) AWS VPC Flow Logs 連携設定

#### 問題
Cisco Secure Network Analytics Cloud (SWC) において、AWS 上の全 VPC 通信ログ (VPC Flow Logs) および CloudTrail イベントを自動取得し、パブリッククラウド環境内の異常通信（例: C2 通信、データ大量転送）を機械学習により検知する構成を実施しなさい。

#### 要件
* AWS 側に SWC 用の IAM Role `StealthwatchCloudRole` を作成し、ReadOnlyAccess および CloudWatch/S3 読み取り権限を付与すること。
* External ID を用いて クロスアカウント 認証を構成すること。
* SWC Dashboard にて Amazon Web Services (AWS) サービスを追加し、Status を `Active` にすること。

#### 設定例 (AWS IAM & SWC Dashboard 設定手順)

1. **AWS IAM Role の構築**:
   * AWS IAM Console > `Roles > Create Role > Another AWS Account`
   * Account ID: SWC 提示のアカウント ID, External ID: SWC 提示のユニーク ID
   * Policy 割り当て: `SecurityAudit`, `AmazonVPCFullAccess` (ReadOnly 相当)
   * Role Name: `StealthwatchCloudRole`
2. **SWC Dashboard へのインテグレーション登録**:
   * SWC UI > `Settings > Integrations > Amazon Web Services`
   * Role ARN: `arn:aws:iam::123456789012:role/StealthwatchCloudRole`
   * `Save` をクリックし、Data Ingestion Status が `Processing Logs` になることを確認。

#### 検証方法
1. SWC UI `Dashboards > AWS Observations` を開き、VPC Flow Logs の受信グラフが表示されていることを確認。
2. AWS EC2 インスタンスから外部 Unknown IP 宛てに多数のポートスキャンを発生させ、SWC にて `Abnormal External Traffic` または `Scanner Observation` がアラートとして検出されることを検証。

---

### サンプル 10: Cisco Defense Orchestrator (CDO) を用いた ASA / FTD / Umbrella ポリシー一元同期

#### 問題
Cisco Defense Orchestrator (CDO) を使用して、拠点の ASA Firewall、FTD デバイス、および Cisco Umbrella クラウド アカウントを一元インポートし、共通のネットワーク オブジェクト (`Corp_Internal_Subnets`) を定義して各デバイスおよび Umbrella ポリシーへ一括適用・同期しなさい。

#### 要件
* CDO 上に ASA, FTD (via FMC/FDM), Umbrella アカウントをオンボーディングすること。
* オブジェクト不整合 (Object Inconsistency) を自動検出・クリーンアップすること。

#### 設定例 (CDO GUI 設定手順)

1. **Device のオンボーディング**:
   * CDO UI > `Devices & Services > Add Device`
   * ASA / FTD / Umbrella を選択し、Management IP / API Key を入力して追加。
2. **一元オブジェクトの作成と同期**:
   * `Objects > Networks > Add Network Object`
   * Name: `Corp_Internal_Subnets`, Value: `10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16`
   * 対象オブジェクトを ASA, FTD ACP, Umbrella Destination List へ割り当て。
3. **ポリシー展開 (Deploy)**:
   * `Changes > Deploy All` を実行し、全ターゲット デバイスへ同期。

#### 検証方法
1. CDO UI `Policy Config Config Conflicts` 画面にて、ASA と FTD 間のオブジェクト定義に差分（Unused / Duplicate Objects）がないことを確認。
2. 各 ASA/FTD CLI および Umbrella Dashboard を開き、`Corp_Internal_Subnets` が正しく反映されていることを検証。


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験を意識した実践的な想定問題を 5 問作成しました。

---

### 問題 1 (トラブルシューティング - Umbrella SWG & MSS)

#### 質問
拠点の ASA から Cisco Umbrella SIG へ IKEv2 IPsec VTI トンネルを構築し、内部端末からの Web 通信 (TCP 80/443) を PBR で SIG トンネルへ転送するように設定しました。HTTP サイトへのアクセスは問題なく動作しますが、一部の大型画像を含む HTTPS Web サイトにアクセスした際、ブラウザのロードが途中で停止（タイムアウト）する現象が発生しています。考慮すべき原因と、ASA CLI での解決方法を説明しなさい。

#### 解答・解説
* **原因**: IPsec VTI トンネルによるヘッダー追加（ESP ヘッダーおよび Outer IP ヘッダー）により、パケットの実行 MTU が超過しています。パス上に PMTUD (Path MTU Discovery) を阻害する ICMP ブロックが存在する場合、TCP フラグメンテーションが発生できず、巨大な HTTPS ペイロード パケットがドロップすることが原因です。
* **解決方法**: ASA の VTI トンネル インターフェースにて TCP MSS を `1360` (またはそれ以下) に明示的に制限します。
  ```bash
  interface Tunnel200
   sys-opt connection tcpmss 1360
  ```

---

### 問題 2 (設計 - DoH/DoT による DNS ブロック回避の防止)

#### 質問
Cisco Umbrella DNS レイヤー セキュリティを導入した企業ネットワークにおいて、従業員が Firefox ブラウザの DNS over HTTPS (DoH) 機能を有効化したため、Umbrella の DNS 判定が回避されていることが判明しました。ネットワーク管理者として、DoH による回避を防止するための Cisco セキュリティ構成（2 パターン）を述べなさい。

#### 解答・解説
1. **Canary Domain (NXDOMAIN 応答) による DoH 自動無効化**:
   * 内部 DNS サーバーまたは Umbrella DNS にて、Mozilla の Canary ドメインに対するクエリに対し、明示的に `NXDOMAIN` を返却するように設定します。Firefox はこの応答を受け取ると、DoH を自動的に無効化し標準の OS DNS 解決へフォールバックします。
2. **Firewall (FTD / ASA) での DoH 通信遮断**:
   * FTD の Access Control Policy (ACP) / AVC (Application Visibility and Control) ルールにて、Application `DNS-over-HTTPS` を指定して `Block` に設定するか、主要 DoH プロバイダーへの 443 通信を Access List で遮断します。

---

### 問題 3 (コンフィグ読解 - IOS-XE Umbrella Connector)

#### 質問
以下の Cisco IOS-XE ルータ コンフィグを読み取り、(1) この設定が果たす役割、および (2) `ip name-server 10.1.1.10` と `local-domain corp.local` の設定が必要な理由を説明しなさい。

```bash
parameter-map type umbrella MAP1
 token TOKEN_STRING_HERE
 local-domain corp.local
 dnscrypt

interface GigabitEthernet0/0/2
 ip umbrella in MAP1
```

#### 解答・解説
* **(1) 役割**: `GigabitEthernet0/0/2` (LAN インターフェース) に到着したクライアントからの DNS リクエストを横取りし、Umbrella クラウドへ暗号化 (DNScrypt) して安全に転送・評価する設定です。
* **(2) 設定理由**: `local-domain corp.local` の指定により、社内アクティブ ディレクトリやローカル サーバーのドメイン (`*.corp.local`) に対するクエリを Umbrella クラウドへ転送せずバイパスさせます。バイパスされたクエリはルータに登録された内部 DNS サーバー (`ip name-server 10.1.1.10`) へ転送されるため、内部名前解決の失敗や内部 IP 情報の外部漏洩を防止できます。


---

### 問題 4 (トラブルシューティング - Cloudlock DLP 誤検知/未検知)

#### 質問
Cisco Cloudlock を使用して Google Drive 内の機密情報漏洩を監視する DLP ポリシーを構成しました。しかし、公開設定されたドキュメント内に該当タグが含まれているにもかかわらず、Cloudlock Incident が生成されません。確認すべき設定項目および原因を 3 つ挙げなさい。

#### 解答・解説
1. **SaaS アカウントの API 連携ステータス確認**: `Settings > Platforms` にて Google Workspace の OAuth2 トークンが有効であり、API ガバナンス権限（Audit Log 読み取り権限）が正常に保持されているか確認。
2. **ポリシーのスコープ (Exposure Criteria) 設定確認**: DLP ポリシーのトリガー条件として `Public` や `External` が正しく選択されているか確認。`Private` ファイルのみがスコープ対象になっている場合、公開ファイルが評価から漏れる可能性があります。
3. **正規表現 (RegEx) および Context Matcher の閾値確認**: キーワード判定ロジックにおいて、Match Count 閾値が高すぎないか、または文字コードの相違がないか確認。

---

### 問題 5 (実装・比較 - Umbrella SIG GRE vs IPsec トンネル選定)

#### 質問
拠点ルータと Cisco Umbrella SIG を接続する際、GRE トンネル と IPsec トンネル の 2 つの選択肢があります。両者の技術的な違い、および「暗号化が不要でルータ CPU 負荷を最小化したい拠点」と「暗号化が必須で動的 IP を持つ拠点」のそれぞれに対してどちらを選択すべきか答えなさい。

#### 解答・解説
* **技術的違い**:
  * **GRE**: 暗号化オーバーヘッドがなくスループットが高いが、通信は平文。パブリック IP アドレスの静的登録が必要。
  * **IPsec (IKEv2)**: 通信が ESP で暗号化されるため安全。IKEv2 識別子 (User FQDN / Email) を使用できるため、拠点が Dynamic IP（動的 IP）であっても接続可能。
* **選定基準**:
  * **暗号化不要・CPU 負荷最小化拠点**: **GRE トンネル** を選択。
  * **暗号化必須・動的 IP 拠点**: **IPsec トンネル (IKEv2)** を選択。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよび技術資料の一覧です。

* Cisco Umbrella Configuration Guides
* Cisco Umbrella SIG Integration Guide for ASA and FTD
* Cisco Cloudlock Administrator Guide
* Cisco Secure Network Analytics Cloud Setup and Integration Guide
* Cisco Live Presentation: SASE Architecture and Cisco Umbrella SIG Deep Dive

---

## 📝 補足（Notes）

### 1. Umbrella Roaming Client の動作モード一覧

* **Protected and Open**: Umbrella クラウドに接続され、正常に保護されている状態。
* **Protected and Encrypted**: DNScrypt により DNS 通信が完全に暗号化されて保護されている状態。
* **Unprotected**: ネットワーク障害やプロキシ阻害により Umbrella サーバーへ疎通できず、バイパス（ローカル DNS 使用）されている危険な状態。

### 2. SASE & Zero Trust 推進における Cloud Security の位置付け

* Remote Worker / Branch Office -> Cisco Umbrella SIG -> Public Internet / SaaS
* Cloud Identity -> Cisco Cloudlock -> M365 / Google / Box
* Workload Protection -> Secure Network Analytics Cloud / Secure Workload -> AWS / Azure / GCP
