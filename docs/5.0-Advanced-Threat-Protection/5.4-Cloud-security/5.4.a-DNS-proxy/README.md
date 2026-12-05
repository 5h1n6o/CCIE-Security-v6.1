---
layout: default
title: 5.4.a-DNS-proxy
nav_order: 1
parent: 5.4-Cloud-security
grand_parent: 5.0-Advanced-Threat-Protection
---

# 5.4.a DNS proxy through Cisco Umbrella virtual appliance

Cisco Umbrella Virtual Appliance (VA) は、オンプレミス ネットワークにおける DNS トラフィックのプロキシおよびキャプチャ ノードとして機能し、エンドポイントの内部 IP アドレス、Active Directory (AD) ユーザー/コンピュータ情報、ネットワーク サイトの識別子を透過的に埋め込んで Cisco Umbrella クラウドへ安全に送信するセキュリティ コンポーネントです。

---

## 📘 概要

Cisco Umbrella VA は、企業内のエンドユーザー端末と内部 DNS サーバー、およびパブリック インターネット (Cisco Umbrella クラウド レゾルバ) の間に配置される軽量な仮想アプライアンス (ESXi, Hyper-V, KVM, Nutanix, AWS, Azure 上で動作) です。

### 機能概要

* **DNS プロキシ & アイデンティティ付与**: クライアントからの DNS クエリをパケット レベルでインターセプトし、送信元 IP アドレスおよび AD Connector 経由で同期された AD ユーザー/コンピュータ情報を EDNS0 (Extension Mechanisms for DNS) オプション ヘッダーに埋め込んで Umbrella クラウドに送信します。
* **ローカル ドメイン ルーティング (Local Domain Forwarding)**: 社内ドメイン (`*.corp.local` や内部 IP 逆引き) に対する DNS リクエストを識別し、クラウドへ送出することなく直接社内のローカル DNS サーバー (Active Directory DNS など) へフォワードします。
* **暗号化 DNS 転送**: Umbrella クラウド (208.67.222.222 / 208.67.220.220) へのパブリック DNS クエリ送信時、DNSCrypt または UDP/TCP ポート 443 / 53 を用いて通信を保護し、中間者攻撃や DNS 改ざんを防止します。
* **バイパス & キャッシュ機能**: 内部 DNS レコードのローカル キャッシュおよび条件付きフォワード機能により、DNS 応答速度の向上とクラウド障害時の高可用性を提供します。

### 利用目的

1. **内部アイデンティティの可視化と制御**: エージェント（AnyConnect Roaming Module 等）をインストールできない IoT 機器、プリンタ、BYOD 端末、Linux サーバーを含むすべてのオンプレミス端末において、誰が・どの端末が悪意あるドメインへ接続しようとしたかを特定・ブロックするため。
2. **DNS レベルの脅威防御**: マルウェアの Command & Control (C2) 通信、フィッシング サイト、ランサムウェアのドメインルックアップを IP 接続確立前の DNS 段階で即座に遮断するため。
3. **ローカル ネットワーク トラフィックの最適化**: 社内リソースへの通信を遅延なく内部 DNS に振り分けつつ、インターネット宛てトラフィックのみに Umbrella セキュリティ ポリシーを適用するため。

### どのような場面で利用するか

* **全社的な エージェントレス セキュリティ展開**: 全社端末への AnyConnect エージェント配布が困難な環境において、DHCP の DNS サーバー指定を VA の IP アドレスに変更するだけで即座に Umbrella 保護を導入する場合。
* **Active Directory 統合環境**: 社内 LAN のユーザー/グループ情報を照合し、特定の AD ユーザー・部署ごとに異なる Web フィルタリング ポリシー（例: 営業部は SNS 許可、製造部は制限）を適用する場合。
* **マルチ サイト / 分散拠点構成**: 各拠点に 2 台以上の VA を冗長配置し、拠点ごとのトラフィックを透過的に識別・保護する場合。

---

## 🔑 要点

Cisco Umbrella Virtual Appliance (VA) の主要項目と設計上のポイントを表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | 内部 DNS プロキシとして動作し、EDNS0 ヘッダーに AD ユーザー/IP 情報を付加して Umbrella クラウドへ転送。 |
| **用途** | オンプレミス エージェントレス セキュリティ、AD アイデンティティ別 DNS ポリシー適用、内部ドメインのローカル フォワード。 |
| **メリット** | 端末側へのソフトウェア インストール不要。DHCP の DNS 変更のみで全オンプレミス機器を即座に保護。 |
| **デメリット** | VA 仮想マシンの維持管理が必要。DNS トラフィックのボトルネック回避のため各サイト最低 2 台の冗長化が必須。 |
| **対応ハイパーバイザ/クラウド** | VMware ESXi, Microsoft Hyper-V, KVM, Nutanix AHV, AWS (AMI), Microsoft Azure, GCP。 |
| **制限事項** | クライアントと VA 間で DoH (DNS over HTTPS) や DoT (DNS over TLS) が有効な場合、DNS プロキシがクエリをパースできずバイパスされる。 |
| **設計上の注意点** | 内部ドメイン (Local Domains) の完全なリストアップが必須。設定漏れがあると内部 DNS 解決がループまたは失敗する。 |

---

## 🏗 動作原理

Cisco Umbrella VA の内部構成およびネットワーク内における DNS クエリのフローを以下に示します。

```text
+-------------------+        +--------------------+        +---------------------+        +-----------------------+
|  Internal Client  |        |  Umbrella VA       |        | Local AD DNS Server |        | Umbrella Cloud        |
| (192.168.10.50)   |        | (192.168.10.10/11) |        | (192.168.1.10)      |        | (208.67.222.222)      |
+---------+---------+        +---------+----------+        +----------+----------+        +-----------+-----------+
          |                            |                              |                              |
          | --- 1. DNS Query --------->|                              |                              |
          |    (www.malicious.com)     |                              |                              |
          |                            | --- 2. Check Local Domains ->|                              |
          |                            |     (No Match)               |                              |
          |                            |                              |                              |
          |                            | --- 3. Add EDNS0 Option ----------------------------------->|
          |                            |     (Client IP, AD GUID, Site ID via DNSCrypt/UDP 443/53)   |
          |                            |                              |                              |
          |                            |<--- 4. DNS Response (Blocked / Dynamic IP 146.112.61.107) ----|
          |<-- 5. DNS Response --------|                              |                              |
          |    (146.112.61.107)        |                              |                              |
          |                            |                              |                              |
          | --- 6. DNS Query --------->|                              |                              |
          |    (internal.corp.local)   |                              |                              |
          |                            | --- 7. Check Local Domains --|                              |
          |                            |     (Matches corp.local)     |                              |
          |                            |                              |                              |
          |                            | --- 8. Forward Query ------->|                              |
          |                            |<--- 9. Return Internal IP ---|                              |
          |<-- 10. DNS Response -------|                              |                              |
          |    (10.1.1.50)             |                              |                              |
```

### 1. EDNS0 (Extension Mechanisms for DNS) パディング

Umbrella VA の最大のコア機能は、RFC 6891 に準拠した EDNS0 オプションの付加です。VA はクライアントからパケットを受信すると、以下の情報を EDNS0 構造体 (Option Code `26946` 等) に追加して Umbrella クラウドへ転送します。

* **Client Internal IP Address**: クライアントの内部プライベート IP (例: `192.168.10.50`)
* **Active Directory User / Computer Object GUID**: AD Connector 経由で取得したユーザーまたはコンピューターの固有 GUID
* **Site Identifier**: Umbrella Dashboard で定義されたサイト ID (例: `Branch-Office-01`)
* **Virtual Appliance Identifier**: クエリを処理した VA の固有識別子

### 2. Active Directory Connector 連携メカニズム

AD 環境におけるアイデンティティマッピングは以下の流れで行われます。

1. **AD Log 収集**: Windows サーバー上にインストールされた **Cisco Umbrella AD Connector** が、Domain Controller (DC) のセキュリティ ログ (Event ID 4624 / 4768) を WMI または WinAPI で監視。
2. **IP-to-User マッピング同期**: AD Connector は `IP Address <-> AD User GUID / Computer GUID` のバインディング テーブルを構築し、暗号化通信 (Port 443/TCP) でオンプレミスの Umbrella VA へリアルタイム配信。
3. **VA メモリ領域での保持**: VA は受信したマッピング情報をメモリ上のルックアップ テーブルに登録し、DNS クエリ受信時に即座に照合。

---

## ⚙ 動作シーケンス

DNS パケットが端末から送信され、処理される時系列シーケンスをステップバイステップで説明します。

1. **DNS クエリの発行**: クライアント端末が `www.example.com` の A レコード解決のため、DHCP から指定された Umbrella VA (`192.168.10.10`) の UDP ポート 53 宛てにパケットを送信します。
2. **内部ドメイン判定 (Local Domain Check)**: VA は受信したクエリ FQDN (`www.example.com`) を自身の **Internal Domains リスト** (例: `corp.local`, `internal.net`, 内部 IP 逆引きゾーン `10.in-addr.arpa`) と照合します。
   * **マッチした場合**: VA はクエリを変更せず、設定されたローカル DNS サーバー (`192.168.1.10`) にフォワードします。ローカル DNS から返却された応答をそのままクライアントに返します。
   * **マッチしない場合**: ステップ 3 へ進みます。
3. **アイデンティティ情報の付与**: VA は送信元 IP (`192.168.10.50`) をキーにして内蔵 AD キャッシュ テーブルを検索し、該当する AD ユーザー `CORP\john.doe` の GUID を特定します。クエリの EDNS0 フィールドに内部 IP、AD GUID、Site ID を書き込みます。
4. **Umbrella クラウドへの安全な転送**: VA は EDNS0 を含んだ DNS パケットを、Umbrella Anycast DNS レゾルバ (`208.67.222.222` または `208.67.220.220`) へ転送します。転送時は設定に応じて DNSCrypt (UDP/TCP 443) または標準 DNS (UDP/TCP 53 または 443) を使用します。
5. **クラウド上でのポリシー評価 & レスポンス**: Umbrella クラウドは受信した EDNS0 内の AD GUID / Site ID にマッチする セキュリティ ポリシー（Malware/Phishing ブロック、Web カテゴリ制限）を評価します。
   * **安全なドメインの場合**: 実際のパブリック IP (例: `93.184.216.34`) を応答。
   * **悪意あるドメインの場合**: Umbrella Block Page の IP (例: `146.112.61.107`) を応答。
6. **クライアントへの応答**: VA は Umbrella クラウドからの応答をそのままクライアント端末へ返却します。クライアントが悪意あるサイトへアクセスしようとした場合、ブラウザには Umbrella のブロック画面が表示されます。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験における Umbrella Virtual Appliance (VA) の出題ポイント、設定上の注意点、トラブルシュート技術を詳述します。

### Blueprintで重要なポイント

* **VA の初期設定と Umbrella Dashboard 登録**: CLI コンソール (`setup`) からの IP / Subnet / Gateway / DNS 設定、および Dashboard で取得した API キー / Organization Fingerprint による同期認証。
* **Local Domains (内部ドメイン) の正確な登録**: 内部 Active Directory ドメイン、プライベート ネットワークの逆引きゾーン (PTR)、および社内限定 Web サービスの FQDN を無漏洩で登録すること。
* **AD Connector と VA の連携確認**: AD Connector から VA への IP-to-User マッピング同期状態 (`show ad-status`) の確認と、障害時のフォールバック構成。
* **ネットワーク セキュリティ機器との協調**: 途中の ASA / FTD / ルーターにおいて、EDNS0 パケットのパディングがドロップされないよう、UDP 53 / 443 通信でのパケット サイズ制限（EDNS0 1280〜4096 バイト）や Inspect 規則の調整を行うこと。

### ラボ試験で設定させられそうな内容

1. **VA の CLI 設定**: 渡された ESXi 上の OVA インスタンスに対し、`setup` コマンドで指定 IP を設定し、Umbrella クラウドとのコンソール同期を完了させる。
2. **Local Domain リストのカスタマイズ**: `corp.local` だけでなく、`10.in-addr.arpa`, `168.192.in-addr.arpa` などの逆引きドメインを Internal Domains に追加する設定。
3. **DNS Forwarding ルール構成**: VA のインターフェース上で、内部ドメイン宛てクエリを指定された Local AD DNS (`192.168.1.10`) へ転送する構成。
4. **AD Connector インストール & 接続設定**: Windows Server 上で AD Connector を起動し、VA の IP アドレスを指定して暗号化マッピング同期を正常化させる。

### よくある設定ミス

* **Local Domains の設定漏れによる無限ループ / 解決失敗**: `corp.local` を Local Domains に登録し忘れた場合、VA は内部ドメインのクエリを Umbrella パブリック クラウドに送信してしまい、パブリック クラウドは内部 IP を解決できないため `NXDOMAIN` を返答、またはループが発生して内部 Web サイトへアクセス不能になる。
* **途中の Firewall による EDNS0 ドロップ / UDP 443 遮断**: ASA や FTD の DNS Inspection により、標準の 512 バイトを超える EDNS0 パケットや未知の Option Code を含むパケットがドロップされる、または UDP ポート 443 (DNSCrypt) がブロックされてクラウド同期が失敗する。
* **DHCP サーバーの DNS 通知ミス**: DHCP サーバーの DNS サーバー オプション (Option 6) にローカル AD DNS の IP を残してしまい、端末が VA をバイパスして直接 AD DNS に問合せを行ってしまう（この場合、Umbrella の保護およびアイデンティティ識別が機能しない）。

### トラブルシュート問題

* **「端末からインターネット接続はできるが、Umbrella Dashboard の Activity Search に内部 IP や AD ユーザー名が表示されない」**:
  * 原因 1: 端末の DNS 参照先が VA ではなく直接ローカル AD DNS または外部 DNS になっている。
  * 原因 2: AD Connector と VA 間の通信が遮断されている、または Connector サービスが停止している。
  * 原因 3: VA から Umbrella クラウドへの通信で EDNS0 パケットが途中のルーター/FW でドロップされている。


---

## 🛠 設定方法

Umbrella VA の初期セットアップ、Dashboard 構成、AD Connector 連携の詳細なステップを解説します。

### 1. VA CLI での初期ネットワーク構成

VA のコンソール画面にアクセスし、`setup` コマンドを実行して基本 IP を指定します。

```text
Welcome to the Cisco Umbrella Virtual Appliance Setup Wizard

Enter Virtual Appliance Hostname [va-01]: VA-BRANCH-01
Enter IP Address [192.168.10.10]: 192.168.10.10
Enter Netmask [255.255.255.0]: 255.255.255.0
Enter Default Gateway [192.168.10.1]: 192.168.10.1
Enter Primary Local DNS Server IP [192.168.1.10]: 192.168.1.10
Enter Secondary Local DNS Server IP [192.168.1.11]: 192.168.1.11

Do you wish to apply these settings? (y/n): y

Applying configuration...
Configuration successful!
```

### 2. Umbrella Dashboard での Registration (同期)

1. **Dashboard 操作**: `Deployments > Configuration > Sites and Active Directory` を開き、`API Keys` から Deployment 用の Registration 登録キーを発行。
2. **VA CLI での同期実行**:
   ```bash
   # クラウド登録コマンド
   config va registration key <REGISTRATION_KEY_VALUE>
   ```
3. **同期確認**: Dashboard 上の `Deployments > Core Components > Virtual Appliances` にて、`VA-BRANCH-01` が `Active` (緑色) になっていることを確認。

### 3. Internal Domains (ローカル ドメイン) の設定

1. **Dashboard 操作**: `Deployments > Configuration > Domain Management > Internal Domains` を開く。
2. **ドメインの追加**:
   * `corp.local`
   * `internal.company.com`
   * `10.in-addr.arpa`
   * `168.192.in-addr.arpa`
3. これにより、上記パターンにヒットする DNS クエリは、VA から直ちにローカル DNS サーバー (`192.168.1.10`) へ転送されます。

### 4. Active Directory Connector のセットアップ

1. **AD 用アカウント作成**: AD 側でサービス アカウント `OpenDNS_Connector` を作成し、`Event Log Readers` グループに所属させる。
2. **AD Connector インストール**: Domain Controller と同一 LAN 上の Windows Server に Connector インストーラを実行。
3. **VA 接続構成**: Connector 設定画面にて、同期対象の Umbrella VA の IP (`192.168.10.10`, `192.168.10.11`) を指定。


---

## 🔍 検証コマンド

VA の動作状態確認、ステータス検証、および診断コマンドを表形式でまとめます。

| 目的 | コマンド / 手順 | 確認ポイント |
| --- | --- | --- |
| **VA 全体ステータス確認** | <code>show status</code> (VA CLI) | ネットワーク接続、クラウド同期、ローカル DNS 応答がすべて正常か確認。 |
| **AD 連携ステータス確認** | <code>show ad-status</code> (VA CLI) | AD Connector との通信状態および受信したユーザーマッピング数を確認。 |
| **内部ドメイン転送確認** | <code>show internal-domains</code> (VA CLI) | クラウドから同期されたローカル フォワード対象ドメイン一覧を確認。 |


| **DNS 診断テスト (Linux)** | <code>dig my-test-domain.com</code> | 応答レコードに識別子が含まれているか確認。 |
| **DNS 診断テスト (Windows)** | <code>nslookup -type=txt my-test-domain.com</code> | VA 経由で正常にクエリが到達しているかテスト。 |


---

## 🚨 トラブルシュート

発生しやすいトラブルの症状、原因、確認コマンド、および対処方法を整理します。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **VA が Dashboard で Inactive 表示** | VA から Umbrella クラウドへの UDP/TCP 443 または 53 通信がブロックされている。 | <code>show status</code> (VA CLI) | FW で VA IP から Umbrella レゾルバ IP への Port 53/443 出力を許可する。 |


| **社内の Web サーバーが解決できない** | 内部ドメインが Internal Domains に登録されていないため外部送信されている。 | <code>dig internal.corp.local</code> | Umbrella Dashboard の Internal Domains に対象ドメインを追加する。 |
| **内部 IP は出るが AD ユーザー名が表示されない** | AD Connector から VA へのマッピング同期が失敗している、または ログ読取権限不足。 | <code>show ad-status</code> | AD Connector サービスの再起動、および AD アカウントの権限を確認。 |
| **クライアントの DNS 解決が非常に遅い** | 指定された Primary Local DNS サーバーが停止している、または応答しない。 | <code>show status</code> | VA に設定した Local DNS IP の稼働状態および到達性を検証・修正。 |
| **EDNS0 情報が削除されポリシーが非適用** | 経路上の Firewall で DNS Inspection がヘッダー拡張を切除している。 | <code>show service-policy</code> | Firewall の DNS インスペクション設定で EDNS0 拡張または最大パケットサイズを許可する。 |


---

## ⚠ 制限事項

* **DoH / DoT (DNS over HTTPS / TLS) の未透過対応**: クライアント ブラウザや OS で DoH/DoT が有効化されている場合、DNS クエリが Port 443/853 で暗号化送信されるため、VA はパケットを捕捉できずバイパスされます。ネットワーク側の FW で標準外 DNS 通信をドロップする設定が必要です。
* **EDNS0 非対応ルーターでのパケット パディング切除**: ネットワーク経路上の古いレガシー ルーターや厳格な DNS インスペクション機能を持つ FW が EDNS0 オプションを削除した場合、Umbrella クラウド側で内部 IP や AD ユーザーの識別が不能になります。
* **スループットとハードウェア リソース制限**: 大規模拠点で多数の端末からの DNS クエリが集中する場合、VA の vCPU / RAM (推奨 1 vCPU, 1GB RAM〜2 vCPU, 4GB RAM) を拡張する必要があります。

---

## 🔄 他技術との関連

* **Cisco ASA / FTD**: ASA/FTD の Umbrella Connector や DNS Inspection 機能と連携。VA 経由のトラフィックにおいて EDNS0 ヘッダーが保持されるよう `edns0 pass-thru` を設定。
* **Cisco ISE (pxGrid / Dynamic SGT)**: ISE の PassiveID / SGT 属性と連携し、Umbrella セキュリティ ポリシーの評価条件として Identity Tag / Group を適用。
* **Cisco AnyConnect Roaming Security Module**: 社外（Off-network）での保護は AnyConnect Roaming Security が担当し、社内（On-network）では VA が透過型 DNS プロキシとして保護を担当する相互補完関係。
* **Active Directory Domain Services (AD DS)**: AD DC の Audit Event を AD Connector が監視し、ユーザー/コンピュータ GUID と IP の対応表を VA へリアルタイム供給。

---

## 🧩 比較表

DNS セキュリティの実装方式ごとの特徴を比較表で示します。

| 比較項目 | Umbrella Virtual Appliance (VA) | AnyConnect Roaming Module | Router/FW Umbrella Connector | Direct Forwarding (標準 DNS) |
| --- | --- | --- | --- | --- |
| **導入形態** | オンプレミス VM (ESXi/Hyper-V) | エンドポイント エージェント | IOS-XE / FTD 組み込み | 内部 DNS からの転送設定 |
| **内部 IP の識別** | ✅ 可能 (EDNS0) | ✅ 可能 (エージェント付与) | ❌ 不可 (WAN IP のみ) | ❌ 不可 (WAN IP のみ) |
| **AD ユーザー識別** | ✅ 可能 (AD Connector 連携) | ✅ 可能 (ログイン ユーザー) | ❌ 不可 | ❌ 不可 |
| **適用範囲** | LAN 内の全機器 (IoT/プリンタ含む) | エージェント導入端末のみ | ブランチ全機器 | ブランチ全機器 |
| **社外 (Off-Network) 保護** | ❌ 不可 (LAN 内限定) | ✅ 可能 | ❌ 不可 | ❌ 不可 |
| **内部ドメイン転送** | ✅ 可能 (Local Domains) | ✅ 可能 (Internal Domains) | ❌ 制限あり | ❌ 内部 DNS 側で制御 |

---

## 💡 ベストプラクティス

1. **各サイトへの二重化配置 (Redundant VA Deployment)**: DNS 障害による全社通信停止を防ぐため、各物理サイトまたは VPC ごとに最低 2 台の VA インスタンスを配置し、DHCP で Primary / Secondary DNS として通知する。
2. **Internal Domains の徹底的メンテナンス**: 企業内の全プライベート ドメイン、ドメイン コントローラ、内部 IP の逆引きゾーン (`10.in-addr.arpa` 等) を Umbrella Dashboard の Internal Domains に登録する。
3. **EDNS0 パケット サイズの適合**: ネットワーク内の全ルーター/FW において、DNS パケットの最大サイズ上限（デフォルト 512 バイト）を 1280〜4096 バイトまで拡張許可する。


---

## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: Umbrella VA の初期 CLI セットアップとネットワーク構成

#### 問題
新規にデプロイされた Cisco Umbrella Virtual Appliance (VA) に対し、オンプレミス ネットワーク環境に適合する基本ネットワーク設定を実施しなさい。

#### 要件
* ホスト名: `VA-HQ-01`
* IP アドレス: `192.168.10.10/24`
* デフォルト ゲートウェイ: `192.168.10.1`
* プライマリ ローカル DNS サーバー: `192.168.1.10`
* セカンダリ ローカル DNS サーバー: `192.168.1.11`

#### 設定例

```text
# VA コンソール接続後の対話型 setup コマンド実行

Welcome to the Cisco Umbrella Virtual Appliance Setup Wizard

Enter Virtual Appliance Hostname [va-01]: VA-HQ-01
Enter IP Address [192.168.10.10]: 192.168.10.10
Enter Netmask [255.255.255.0]: 255.255.255.0
Enter Default Gateway [192.168.10.1]: 192.168.10.1
Enter Primary Local DNS Server IP [192.168.1.10]: 192.168.1.10
Enter Secondary Local DNS Server IP [192.168.1.11]: 192.168.1.11

Do you wish to apply these settings? (y/n): y

Applying configuration...
Configuration successful!
```

#### 検証方法
1. VA CLI にて `show status` を実行。
2. ネットワーク インターフェース、ゲートウェイ、および Local DNS への Ping 応答がすべて OK であることを確認。

---

### サンプル 2: Umbrella Dashboard への Registration 接続の確立

#### 問題
初期ネットワーク構成が完了した Umbrella VA を、組織の Umbrella クラウド アカウントへ同期・登録しなさい。

#### 要件
* Dashboard より取得した Registration Key `<REGISTRATION_KEY_VALUE>` を使用すること。
* 同期完了後、Dashboard 上でステータスが `Active` になることを確認すること。

#### 設定例

```bash
# VA CLI での登録コマンド実行
config va registration key <REGISTRATION_KEY_VALUE>
```

#### 検証方法
1. VA CLI にて `show status` を実行し、`Cloud Registration: Complete` を確認。
2. Umbrella Dashboard `Deployments > Core Components > Virtual Appliances` にて `VA-HQ-01` のステータスが緑色 (Active) に変化していることを確認。

---

### サンプル 3: Internal Domains (ローカル フォワード対象) の完全構成

#### 問題
社内ドメインおよびプライベート IP アドレスの逆引きクエリが Umbrella クラウドに送出されず、社内 DNS サーバー (`192.168.1.10`) へローカル フォワードされるよう設定しなさい。

#### 要件
* 正引きドメイン: `corp.local`, `internal.company.net`
* 逆引きドメイン: `10.in-addr.arpa`, `168.192.in-addr.arpa`

#### 設定例 (Umbrella Dashboard 手順)
1. Umbrella Dashboard にログイン。
2. `Deployments > Configuration > Domain Management > Internal Domains` へ移動。
3. `Add` ボタンをクリックし、以下のドメインを登録:
   * `corp.local`
   * `internal.company.net`
   * `10.in-addr.arpa`
   * `168.192.in-addr.arpa`
4. `Save` をクリック。

#### 検証方法
1. 端末より社内ドメインの解決を実施:
   `dig @192.168.10.10 server.corp.local`
2. VA CLI にて `show internal-domains` を実行し、同期されたドメイン リストに含まれていることを確認。

---

### サンプル 4: Active Directory Connector のインストールと権限構成

#### 問題
オンプレミスの Active Directory ユーザー情報を Umbrella VA へ同期させるため、AD Connector 用のサービス アカウント作成および Connector のインストールを実施しなさい。

#### 要件
* アカウント名: `OpenDNS_Connector`
* 必要な最小限のセキュリティ権限 (`Event Log Readers`) を付与すること。

#### 設定例 (Windows PowerShell / GUI)

```powershell
# Active Directory でのアカウント作成と権限付与
New-ADUser -Name "OpenDNS_Connector" -SamAccountName "OpenDNS_Connector" -UserPrincipalName "OpenDNS_Connector@corp.local" -AccountPassword (ConvertTo-SecureString "ComplexPass123!" -AsPlainText -Force) -Enabled $true

# Event Log Readers グループへの追加
Add-ADGroupMember -Identity "Event Log Readers" -Members "OpenDNS_Connector"
```

* **AD Connector 設定**:
  1. AD Connector インストーラを Windows Server 上で実行。
  2. 認証資格情報として `OpenDNS_Connector` を指定。
  3. 同期対象 VA の IP アドレス (`192.168.10.10`, `192.168.10.11`) を指定してサービス開始。

#### 検証方法
1. VA CLI にて `show ad-status` を実行。
2. `AD Connector Status: Connected` およびマッピングされたユーザー数が表示されることを確認。

---

### サンプル 5: EDNS0 メタデータ付与と Umbrella 接続の診断

#### 問題
クライアント PC からの DNS リクエストに対し、VA が透過的に内部 IP および AD ユーザー情報を EDNS0 ヘッダーへ埋め込んでいるかを診断しなさい。

#### 要件
* `dig` または `nslookup` を使用して Umbrella の診断用特殊ドメインを照会すること。

#### 設定例 (クライアント CLI)

```bash
# Linux / macOS クライアントでの診断コマンド実行
dig @192.168.10.10 debug-check.example.com txt
```

#### 検証方法
1. 応答の TXT レコード内に以下のフィールドが含まれていることを確認:
   * `id`: 組織 ID
   * `va`: VA の識別 ID
   * `ip`: クライアントの内部 IP アドレス (`192.168.10.50`)

---

### サンプル 6: ASA ファイアウォールにおける EDNS0 パッシングの許可設定

#### 問題
Cisco ASA ファイアウォールを経由する DNS トラフィックにおいて、Umbrella VA が付加した EDNS0 拡張ヘッダー（512 バイト超）がドロップされないようインスペクション ポリシーを調整しなさい。

#### 要件
* EDNS0 パケットの通過を許可すること (`edns0 pass-thru`)。
* 最大 DNS パケット サイズを `4096` バイトに拡張すること。

#### 設定例 (ASA CLI)

```bash
! --- ASA DNS Inspection カスタマイズ ---

policy-map type inspect dns DNS_INSPECT_MAP
 parameters
  message-length maximum 4096
  edns0 pass-thru

policy-map global_policy
 class inspection_default
  inspect dns DNS_INSPECT_MAP

service-policy global_policy global
```

#### 検証方法
1. ASA CLI にて `show service-policy inspect dns` を実行。
2. クライアントからの DNS トラフィック発生時に、`edns0 pass-thru` のカウンターが増加することを確認。

---

### サンプル 7: DHCP サーバーにおける DNS オプション (Option 6) の VA への変更

#### 問題
LAN 内の全クライアント端末が自動的に Umbrella VA を DNS サーバーとして参照するよう、Cisco IOS ルーターの DHCP サーバー設定を更新しなさい。

#### 要件
* プライマリ DNS: `192.168.10.10` (VA-1)
* セカンダリ DNS: `192.168.10.11` (VA-2)

#### 設定例 (IOS CLI)

```bash
! --- IOS DHCP Pool 設定 ---

ip dhcp pool LAN_USERS
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.10 192.168.10.11
 domain-name corp.local
```

#### 検証方法
1. クライアント端末で IP 再取得 (`ipconfig /renew` または `dhclient`) を実施。
2. 参照 DNS サーバーが `192.168.10.10` および `192.168.10.11` になっていることを確認。

---

### サンプル 8: 二重化配置 (Dual VA Deployment) による高可用性設計

#### 問題
1 台の VA がメンテナス等で停止しても、DNS 解決および Umbrella 登録機能が中断しないよう 2 台の VA を並列構成しなさい。

#### 要件
* VA-1: `192.168.10.10`
* VA-2: `192.168.10.11`
* 双方が独立して Umbrella クラウドおよび Local DNS サーバー (`192.168.1.10`) と同期すること。

#### 設定例

```text
# VA-2 の CLI コンソール setup 実行

Enter Virtual Appliance Hostname [va-02]: VA-HQ-02
Enter IP Address [192.168.10.11]: 192.168.10.11
Enter Netmask [255.255.255.0]: 255.255.255.0
Enter Default Gateway [192.168.10.1]: 192.168.10.1
Enter Primary Local DNS Server IP [192.168.1.10]: 192.168.1.10
```

#### 検証方法
1. VA-1 のネットワーク インターフェースを Shut down。
2. クライアント側で継続して外部 FQDN が問題なく解決され、Umbrella Dashboard のログに VA-2 経由のリクエストが記録されることを確認。

---

### サンプル 9: Umbrella Dashboard での AD ユーザー別 Web アクセス ポリシーの適用

#### 問題
Umbrella Dashboard 上において、Active Directory の `Finance-Dept` グループに所属するユーザーに対してのみ、制限対象 Web サイトへのアクセスをブロックするポリシーを構成しなさい。

#### 要件
* アイデンティティ条件として AD Group `corp.local/Finance-Dept` を使用すること。
* ブロック カテゴリとして `Restricted-Category` を指定すること。

#### 設定例 (Umbrella Dashboard 手順)
1. Dashboard `Policies > Management > All Policies > Add` を開く。
2. `What would you like to protect?` で `Active Directory Groups > corp.local/Finance-Dept` を選択。
3. `Category Enforcement` にて `Restricted-Category` にチェックを入れ `Block` を指定。
4. ポリシー名 `Finance_Security_Policy` を入力して `Save`。

#### 検証方法
1. `Finance-Dept` ユーザーで端末にログインし、制限ドメインをアクセス試行。
2. ブラウザに Umbrella Block Page が表示され、Dashboard Activity Search にユーザー名が表示されることを確認。

---

### サンプル 10: VA 迂回防止用のルーター/FW Egress アクセス制御

#### 問題
悪意あるユーザーやマルウェアが、パブリック DNS サーバーへ直接 UDP/TCP 53 通信を行って VA を迂回する行為を阻止する ACL を Cisco IOS ルーターに適用しなさい。

#### 要件
* VA (`192.168.10.10`, `10.11`) から外部への UDP/TCP 53 および 443 通信のみを許可。
* 一般端末サブネット (`192.168.10.0/24`) から外部への直接 UDP/TCP 53 通信を拒否。

#### 設定例 (IOS CLI)

```bash
! --- Egress Access List 設定 ---

ip access-list extended PREVENT_DNS_BYPASS
 ! 1. VA から外部への DNS 通信を許可
 permit udp host 192.168.10.10 any eq domain
 permit tcp host 192.168.10.10 any eq domain
 permit udp host 192.168.10.11 any eq domain
 permit tcp host 192.168.10.11 any eq domain
 permit udp host 192.168.10.10 any eq 443
 permit udp host 192.168.10.11 any eq 443

 ! 2. 一般端末からの外部直接 DNS を拒否
 deny udp 192.168.10.0 0.0.0.255 any eq domain
 deny tcp 192.168.10.0 0.0.0.255 any eq domain

 ! 3. その他のトラフィックを許可
 permit ip any any

interface GigabitEthernet0/0
 ip access-group PREVENT_DNS_BYPASS out
```

#### 検証方法
1. クライアント端末からパブリック DNS へ直接問い合わせを実施:
   `dig @198.51.100.8 www.example.com`
2. リクエストがタイムアウトし、ルーターの ACL ヒット カウンターが増加することを確認。


---

## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および記述試験を想定した実践問題と詳細な解説です。

---

### 問題 1 (コンフィグ読解)

以下の Cisco ASA コンフィグにおいて、Umbrella Virtual Appliance 経由の DNS 通信で発生する潜在的な問題を指摘し、その理由と修正方法を説明しなさい。

```bash
access-list DNS_ACL extended permit udp any any eq domain

policy-map type inspect dns MAP_DNS
 parameters
  message-length maximum 512

policy-map GLOBAL_POLICY
 class inspection_default
  inspect dns MAP_DNS

service-policy GLOBAL_POLICY global
```

#### 正解・解説
* **問題点**: `message-length maximum 512` の設定により、DNS レスポンスおよびクエリ パケットが 512 バイトに制限されているため、Umbrella VA が付加する EDNS0 オプション情報（内部 IP、AD GUID、Site ID）を含む拡張 DNS パケットが ASA によってドロップまたは切り詰められる。
* **理由**: EDNS0 は 512 バイトを超えるパケット（通常 1280〜4096 バイト）を生成するため。
* **修正方法**: `message-length maximum 4096` に変更し、さらに `edns0 pass-thru` を追加して EDNS0 ヘッダーの透過を許可する。

---

### 問題 2 (トラブルシューティング)

拠点の端末が社内イントラネット サイト `portal.corp.local` へアクセスしようとした際、`NXDOMAIN` エラーが返却されてアクセスに失敗した。端末の Primary DNS は Umbrella VA (`192.168.10.10`) に設定されている。考えられる原因を 2 つ挙げ、確認コマンドおよび解決策を提示しなさい。

#### 正解・解説
* **原因 1**: Umbrella Dashboard の `Internal Domains` リストに `corp.local` が登録されていないため、VA がクエリをローカル AD DNS ではなく Umbrella パブリック クラウドに送信してしまっている。
  * **確認手順**: VA CLI にて `show internal-domains` を実行し、`corp.local` が存在するか確認。
  * **解決策**: Umbrella Dashboard の `Internal Domains` に `corp.local` を追加する。
* **原因 2**: VA 上に設定されている Local DNS Server (`192.168.1.10`) がダウンしている、または VA からローカル DNS へのネットワーク到達性がない。
  * **確認手順**: VA CLI にて `show status` を実行し、Local DNS サーバーのステータスを確認。
  * **解決策**: ローカル DNS サーバーの動作状態および VA との間のルート/FW 設定を修正する。

---

### 問題 3 (Design / アーキテクチャ)

マルチ サイト企業において、各拠点に Umbrella Virtual Appliance を配置し、Active Directory ユーザー別のセキュリティ ポリシーを適用する設計を行う。高可用性とセキュリティ維持観点からの必須要件を 3 点説明しなさい。

#### 正解・解説
1. **各サイトへの冗長配置**: 1 サイトあたり最低 2 台の VA を並列配置し、DHCP の Option 6 で両方の IP を端末に通知する。
2. **AD Connector の導入とログ収集権限**: 固有の AD ユーザーを特定するため、各ドメイン コントローラに AD Connector を配置（または WMI/WinAPI 監視）し、`Event Log Readers` 権限で IP-to-User マッピングを暗号化送信させる。
3. **Egress アクセス制御によるバイパス防止**: 端末が VA を迂回してパブリック DNS (`198.51.100.8` 等) や DoH/DoT へ直接接続することを防ぐため、境界 FW で端末から外部への UDP/TCP 53 および DoH 通信を明示的に拒否する。

---

### 問題 4 (実装)

ある企業で、全端末の DNS を Umbrella VA (`192.168.10.10`) へ向けるように切り替えたところ、Umbrella Dashboard の Activity Search ログに「端末のプライベート IP」は表示されるが、「Active Directory ユーザー名」が表示されない。考えられる構成ミスと修正手順を述べよ。

#### 正解・解説
* **構成ミス**: Active Directory Connector と Umbrella VA 間の接続・同期が確立されていない、または Connector サービス アカウントのイベント ログ参照権限が不足している。
* **修正手順**:
  1. AD サーバー上で Umbrella AD Connector サービスが `Running` であることを確認。
  2. AD アカウント `OpenDNS_Connector` が `Event Log Readers` セキュリティ グループに追加されているか確認。
  3. VA CLI にて `show ad-status` を実行し、Connector からの接続が `Connected` となりユーザー マッピングが同期されているかを検証。

---

### 問題 5 (コンフィグ読解)

クライアント端末から以下のコマンドを実行した際の出力結果の解説をしなさい。

```bash
$ dig @192.168.10.10 test-debug.example.net txt

;; ANSWER SECTION:
test-debug.example.net. 0 IN TXT "id 123456"
test-debug.example.net. 0 IN TXT "orgid 98765"
test-debug.example.net. 0 IN TXT "va 10.1.1.10"
test-debug.example.net. 0 IN TXT "ip 192.168.10.50"
```

#### 正解・解説
* **出力結果の意味**:
  * `id`: 組織に割り当てられた Umbrella アカウント ID。
  * `orgid`: Umbrella Dashboard 上の Organization ID。
  * `va`: クエリを処理した Umbrella VA の内部 IP または ID (`10.1.1.10`)。
  * `ip`: DNS リクエストを発行した端末の内部プライベート IP (`192.168.10.50`)。
* **診断的評価**: クライアントから VA への DNS クエリが正常に到達し、VA が内部 IP を EDNS0 ヘッダーに埋め込んで Umbrella クラウドに正しく転送できていることが証明される。


---

## 🔗 参考リソース

Cisco 公式ドキュメントおよびテクニカル ガイドの一覧です。

* [Cisco Umbrella Virtual Appliances Setup Guide](https://docs.umbrella.com/umbrella-user-guide/docs/virtual-appliances)
* [Cisco Umbrella Integration for Active Directory](https://docs.umbrella.com/umbrella-user-guide/docs/active-directory-setup-guide)
* [Cisco Umbrella Local Configuration Reference](https://docs.umbrella.com/umbrella-user-guide/docs/local-configuration-reference)
* [Cisco Umbrella Internal Domains Overview](https://docs.umbrella.com/umbrella-user-guide/docs/internal-domains-overview)
* [Cisco Technical Note: Verify and Troubleshoot Umbrella Virtual Appliance](https://www.cisco.com/c/en/us/support/docs/security/umbrella/215456-verify-and-troubleshoot-umbrella-virtual.html)
* [Cisco Live Presentation: Securing DNS with Cisco Umbrella](https://www.ciscolive.com/global/on-demand-library.html)
* [Cisco Umbrella Command Line Interface Commands Guide](https://docs.umbrella.com/umbrella-user-guide/docs/va-cli-commands)

---

## 📝 **補足（Notes）**

* **EDNS0 パケット処理の注意点**: レガシーなルーターや他社製ファイアウォールでは、デフォルトで 512 バイト以上の UDP DNS パケットがフラグメントまたはドロップされるケースがあります。事前動作確認として診断クエリ検証を必ず実施してください。
* **DNSCrypt のポート設計**: Umbrella VA はデフォルトで 208.67.222.222 / 208.67.220.220 宛ての UDP/TCP 443 通信 (DNSCrypt) を優先して使用します。アウトバウンド ファイアウォールで Port 443/UDP が遮断されている場合、標準の Port 53/UDP に自動フォールバックします。


