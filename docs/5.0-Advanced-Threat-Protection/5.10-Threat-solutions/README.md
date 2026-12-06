---
layout: default
title: 5.10-Threat-solutions
nav_order: 10
parent: 5.0-Advanced-Threat-Protection
---

# 5.10 Cisco advanced threat solutions and their integration

CCIE Security v6.1 Blueprint 5.10「Cisco advanced threat solutions and their integration: Cisco Stealthwatch, Cisco FMC, Cisco AMP, Cisco CTA, Threat Grid, ETA, Cisco WSA, Cisco SMA, Cisco Threat Response, and Cisco Umbrella」における各脅威防御ソリューションの相互連携アーキテクチャ、API/PxGrid/Threat Intelligence統合、暗号化トラフィック解析（ETA）、およびクロスプラットフォーム追跡・自動防御連携に関する学習メモです。

---

## 📘 概要

現代のサイバー脅威は高度に分散化され、TLS/SSL 暗号化通信の多用、ゼロデイ攻撃、DNS/Web/Email/Endpoint を跨ぐ多層的な攻撃インフラを使用します。Cisco Advanced Threat Architecture は、単一製品の防御能力に依存するのではなく、ネットワーク（FTD/FMC, WSA, Stealthwatch/Secure Network Analytics）、エンドポイント（AMP for Endpoints/Secure Endpoint）、クラウド/DNS（Umbrella, CTA/Cognitive Threat Analytics）、サンドボックス（Threat Grid/Secure Malware Analytics）、メール（ESA/SMA）、および統合SOAR/XDRプラットフォーム（Cisco Threat Response / CTR / SecureX）を密に連携させることで、組織全体の脅威検知・追跡・自動隔離（Mitigation）を実現します。

### 主な利用目的と適用シーン

* **脅威インテリジェンスの一元化と自動同期**: Threat Grid や Umbrella、TALOS から得られる Threat Intelligence（SHA-256、C2 IP/Domain、URL）を FMC、WSA、ESA、Secure Endpoint へ即座に配信し、インライン遮断を実行。
* **暗号化トラフィックの復号なし脅威検知（ETA）**: FMC/FTD および Stealthwatch (SMC/Flow Collector) が連携し、Encrypted Traffic Analytics (ETA) により TLS Client Hello の Initial Data Packet (IDP) や Sequence of Packet Lengths and Times (SPLT) を機械学習解析。
* **アイデンティティとコンテキストの統合（PxGrid）**: ISE から取得した User-to-IP、SGT (Security Group Tag)、Device Profile 情報に基づき、Stealthwatch や FMC、WSA、SMA がコンテキストに応じたアクセス制御と異常検知を実施。
* **クロスドメイン事件調査と迅速な隔離 (CTR / Cisco Threat Response)**: CTR (現 Cisco XDR / SecureX) の API 連携により、単一の検索で Umbrella、Secure Endpoint、FMC、WSA、SMA、Threat Grid 内の IOC (Indicators of Compromise) を横断調査し、ワンクリックで Host Isolation や Custom Block List 追加を敢行。

---

## 🔑 要点

Cisco 脅威防御ソリューションの主要コンポーネントとその相互連携における役割・特徴を表形式にまとめます。

| コンポーネント | 役割・主な機能 | 連携する主要インターフェース / プロトコル | 対応製品 / ハードウェア | 設計・実装上の注意点 |
| :--- | :--- | :--- | :--- | :--- |
| **Cisco Stealthwatch (Secure Network Analytics)** | ネットワーク全体のフロー解析（NetFlow/IPFIX/ETA）、行動アノマリー検知、内感染拡大追跡 | NetFlow v9/IPFIX, PxGrid (ISE), Stealthwatch API | SMC (Management Console), Flow Collector, Flow Sensor | 大容量フロー受信時のキャパシティ設計、ISE PxGrid 連携時の証明書インポート要件 |
| **Cisco FMC (Firepower Management Center)** | NGFW/NGIPS の一元管理、Security Intelligence (SI) 配信、ETA 受信、Threat Grid サンドボックス連携 | FMC REST API, PxGrid, eStreamer, Threat Grid API | FMC 1600/2600/4600, FMCv | FMC と FTD 間の NTP 同期厳守、Threat Grid API Key の正確な登録 |
| **Cisco AMP (Secure Endpoint)** | エンドポイントにおけるファイルハッシュ照会、軌跡追跡 (Device Trajectory)、Quarantine 隔離 | AMP Cloud API, CTR integration, FMC AMP Cloud | Windows, macOS, Linux, iOS, Android | クラウド接続（443/TCP）の常時確保、プロキシ環境での証明書バイパス設定 |
| **Cisco CTA (Cognitive Threat Analytics)** | Web トラフィックおよび Proxy ログの機械学習解析による Command & Control (C2) やデータ漏洩検知 | WSA Log Export, Umbrella Integration, CTA API | WSA, Umbrella, Secure Endpoint | WSA からの W3C ログ自動送信バッチ設定、Umbrella API との同期設定 |
| **Cisco Threat Grid (Secure Malware Analytics)** | 動的静的ファイルサンドボックス解析、Behavioral Indicators 算出、Threat Score 付与 | Threat Grid REST API, Cloud / On-Prem Appliance | Threat Grid Cloud, Threat Grid Appliance (vTGA/TGA) | On-Premise 構成時の静的 IP/DNS 設計、FMC/WSA/ESA からの自発的ファイル提出 quota 管理 |
| **Encrypted Traffic Analytics (ETA)** | TLS 復号を行わずにマルウェア通信や暗号化 C2 を検知（IDP/SPLT 解析） | Enhanced NetFlow (IPFIX exporter: FTD, Catalyst 9000) | Catalyst 9000 series, FTD v6.2+, Stealthwatch | スイッチ/ルータの Enhanced NetFlow 有効化、SMC 側の ETA ライセンス有効化 |
| **Cisco WSA (Web Security Appliance)** | Web フィルタリング、AVC、CTA ログ連携、Threat Grid ファイル提出、Umbrella 連携 | WCCPv2, ICAP, WSA REST API, PxGrid | WSA S190/S390/S690, S000v | WCCP リダイレクト時の非対称ルーティング防止、SSL 復号ポリシーの除外設定 |
| **Cisco SMA (Security Management Appliance)** | ESA/WSA のログ・レポーティング・Spam/Policy Quarantine の中央一元管理 | SSH (Port 22/2222), REST API, SMA Centralized Services | SMA M190/M390/M690, M000v | ESA/WSA 側での IP/Key 承認手続き、証明書（SSL）の有効性確保 |
| **Cisco Threat Response (CTR / SecureX)** | API 統合による多層セキュリティ製品の相関分析、キャンバス視覚化、一元レスポンス | REST API (SecureX Orchestration), SSE (Security Services Exchange) | Cloud-based SaaS | 各機器との API Credentials / OAuth Token の管理、SSE Device Connector の接続状態監視 |
| **Cisco Umbrella** | DNS レベル脅威防御、Cloud SWG、CASB、RBI、IP Tunnel / SIG 連携 | DNS (UDP/TCP 53), IPsec SIG, Umbrella API | Cloud SaaS, Umbrella VA | 内部 DNS サーバでの EDNS0 拡張保持、Umbrella VA 経由での内部 IP / User 識別 |

---

## 🏗 動作原理

統合脅威防御アーキテクチャでは、データプレーンでの即時遮断と制御プレーン/アナリティクスプレーンでの相関解析が並行して動きます。

* **データ収集と標準化**: ネットワークエッジ（FTD / Catalyst 9000）は流量データ（NetFlow/IPFIX）および ETA メタデータ（IDP/SPLT）を Stealthwatch Flow Collector に送信。WSA/ESA は Web/Mail トラフィックログを SMA および CTA へバッチ/リアルタイム転送。Secure Endpoint は端末上のプロセス・ファイル生成・レジストリ変更イベントを AMP Cloud へ送信。
* **マルチステート脅威判定と自動フィードバック**: 未知のファイルが FTD、WSA、ESA、Secure Endpoint を通過する際、まず SHA-256 ハッシュを AMP Cloud へ照会。ハッシュが未知（Unknown）の場合、ファイルを Threat Grid へ自動アップロードし動的サンドボックス解析を実行。Threat Grid がマルウェアと判定した場合（Threat Score > 75 等）、AMP Cloud の判定が Malicious へ更新され、Retrospective Detection（追跡型検知）アラートを発行。
* **CTR (Cisco Threat Response) による一元相関・捜査**: 管理者は CTR キャンバス上で特定 IOC (IP, Domain, SHA-256) を検索。CTR は登録された各ソリューション（FMC, Secure Endpoint, Umbrella, WSA, Threat Grid）へ API 照会を同時平行実行し、どの端末が該当 IP/Domain/SHA-256 と通信・保持しているかをグラフ表示。

---

## ⚙ 動作シーケンス

未知の高度標的型攻撃（APT）がメール経由で侵入し、C2 トラフィックを発生させた際の統合処理シーケンス：

1. **初期侵入試行**: 攻撃者が未知のマルウェア添付ファイルを外部から組織内ユーザー（Victim PC）へ送信。
2. **インスペクションと未知ファイルの検出**: Cisco ESA はスパム/アンチウイルススキャンを実施後、ファイルの SHA-256 を AMP Cloud へ照会。AMP Cloud の回答は "Unknown"。
3. **サンドボックス提出**: ESA は設定された Policy に基づき、ファイルを Threat Grid（Cloud または On-Premise）へ自動送信。
4. **一時配信制御 / 送信**: 設定に応じて ESA はサンドボックス結果を待つか、隔離または注意注記付きでメールを配送。
5. **動的解析と脅威スコアリング**: Threat Grid 内で仮想マシンがファイルを動的実行。プロセス生成、C2 接続試行、レジストリ書き換え等の振る舞いから Threat Score 95（Malicious）を算出。
6. **グローバル脅威情報の同期**: Threat Grid は解析結果を AMP Cloud へフィードバック。AMP Cloud 上で該当 SHA-256 の判定が "Malicious" に更新される。
7. **Retrospective Alerting（追跡型検知）の自動発動**: AMP Cloud は過去にこの SHA-256 を受信・参照したすべてのデバイス（Secure Endpoint 端末、FMC、WSA、ESA）へ Retrospective Detection アラートを一斉送信。
8. **Secure Endpoint による自動隔離**: Victim PC 上で稼働する Secure Endpoint Agent は、AMP Cloud からの追跡通知を受け、即座に該当プロセスを殺し、ファイルを隔離（Quarantine）。
9. **C2 通信の検知と ETA 解析**: マルウェアが一時的に動作し、暗号化（TLS 1.3/ESNI 等）された C2 通信を試行した場合、FTD または Catalyst 9000 が ETA (Encrypted Traffic Analytics) データを生成。Initial Data Packet (IDP) と SPLT フローが Stealthwatch Flow Collector に送られ、Stealthwatch が「暗号化トラフィック内の未知の C2 通信」として高深刻度アラートを発行。
10. **CTR (Cisco Threat Response) による迅速な全社捜査と統合レスポンス**: セキュリティ管理者は CTR を開き、マルウェアの SHA-256 または C2 IP を入力。CTR は FMC, Secure Endpoint, Umbrella, WSA の API 経由でログを照会し、被害端末を即座に特定。管理者は CTR の画面上から直接「Block Domain on Umbrella」「Isolate Host on Secure Endpoint」を実行し、即時に全社レベルで一次対応を完了。

---


## 🎯 試験対策（CCIE Securityラボ試験）
CCIE Security v6.1 ラボ試験において、Blueprint 5.10（Advanced Threat Solutions Integration）は単独製品の設定だけでなく、複数製品間の API 接続、証明書交換、ログ連携、および統合レスポンスの構築能力が問われます。

### 1. ラボ試験で頻出・重要なポイント

* **FMC と Threat Grid の API 連携構成**: FMC GUI 上での Threat Grid API Key 登録、File Policy での「Block Malware」および「Dynamic Analysis (Threat Grid submission)」の正しいアクション選択。
* **Stealthwatch (SMC) と ISE の PxGrid 連携**: ISE PxGrid Node の有効化、SMC 側での Certificate 相互インポート、PxGrid Client Approval、ユーザー/SGT コンテキストの正常受信確認。
* **ETA (Encrypted Traffic Analytics) のデータパス構築**: Catalyst 9000 または FTD での Flow Exporter/Record 設定（`option et-analytics`）、Stealthwatch Flow Collector への IPFIX 送信、SMC での ETA 判定確認。
* **Cisco Threat Response (CTR) / SecureX への API Credentials 登録**: CTR 側で API Client を作成し、FMC (via SSE/Cloud Gateway)、Secure Endpoint (AMP)、Umbrella、Threat Grid の API Key/Secret を登録して集約アライアンスを確立。
* **WSA と CTA (Cognitive Threat Analytics) / Umbrella / SMA の連携**: WSA での W3C ログフォーマット設定、CTA への自動アップロード設定、Umbrella DNS リダイレクト/Intelligent Proxy 連携、SMA への Centralized Tracking 送信。

### 2. よくある設定ミスとトラブルポイント

* **NTP/時刻の不一致**: FMC、FTD、Stealthwatch、ISE、SMA、WSA 間で NTP サーバが同期していない場合、API トークンの検証失敗や PxGrid セッション切断、TLS ハンドシェイク失敗（証明書期限判定不可）が多発する。
* **Threat Grid API Key の権限不足**: Threat Grid アカウントの API Key が FMC に登録されているが、アカウントの提出上限（Submission Limit）を超過している、またはアカウントがアクティブでないため Dynamic Analysis が「Upload Failed」になる。
* **ISE PxGrid 証明書の CN/SAN ミスマッチ**: Stealthwatch SMC から ISE へ PxGrid 接続する際、証明書の Self-Signed / CA 署名において FQDN が不一致で PxGrid ペアリングが Pending のまま完了しない。
* **WSA ログフォーマットの不適合**: CTA 解析用に WSA からログを自動送信する際、W3C カスタムログフィールド（`c-ip`, `cs-username`, `cs-method`, `cs-uri`, `sc-status` 等）の記述形式が Cisco 推奨テンプレートとズレており CTA 側でパースエラーとなる。

---

## 🛠 設定方法

### 1. FMC と Cisco Threat Grid の統合設定

FMC GUI から Threat Grid Cloud へファイルを自動送信し、マルウェア解析を行う手順。

#### Step 1: FMC への Threat Grid API Key / Account 登録
1. FMC GUI にログイン: **Objects > Object Management > Threat Grid Intelligence** (または **AMP > Threat Grid Management**)
2. **Add Threat Grid Cloud Account** を選択（米国クラウド `panacea.threatgrid.com` または 欧州クラウド `panacea.threatgrid.eu`）。
3. Threat Grid ポータルから取得した API Key を入力し、**Test Connection** をクリックして「Successful」を確認。

#### Step 2: Access Control Policy (ACP) および File Policy の構成
1. **Policies > Access Control > Malware & File**
2. **Create Policy** を選択（例: `Lab_Advanced_Threat_File_Policy`）。
3. ルールを追加:
   * **Categories / File Types**: Executables (EXE, DLL), PDF, Office Documents (DOC, XLS, PPT), Archives (ZIP, RAR)
   * **Action**: **Block Malware**
   * **Inspection Option**: **Dynamic Analysis (Threat Grid)** にチェックを入れる。
4. Access Control Policy の該当ルール（例: `Inside-to-Outside-HTTP`）の **Inspection** タブで、上記で作成した File Policy (`Lab_Advanced_Threat_File_Policy`) を割り当てる。
5. **Deploy** を実行し、FTD デバイスへ反映。

---

### 2. Catalyst 9000 & FTD における ETA (Encrypted Traffic Analytics) 設定

IOS-XE スイッチ（Catalyst 9300 等）から Enhanced NetFlow (IPFIX) を抽出して Stealthwatch Flow Collector (192.168.10.100) へ送信する設定。

```bash
! --- Catalyst 9000 (IOS-XE) ETA Configuration ---
! 1. Enable Global ET-Analytics
et-analytics
 ip flow-export destination 192.168.10.100 2055
 inactive-timer 15
 active-timer 60

! 2. Configure Interface to Export ETA Data
interface GigabitEthernet1/0/1
 description Internal Client VLAN Facing Interface
 ip address 10.1.10.1 255.255.255.0
 et-analytics enable

! 3. Verify ET-Analytics Configuration
show et-analytics global
show et-analytics interfaces
```

FTD / FMC 側での ネットワーク分析ポリシー (NAP) における ETA 有効化手順：
1. FMC GUI: **Policies > Access Control > Network Analysis Policy (NAP)**
2. 該当ポリシーの **Advanced Options** または **Preprocessors** に移動。
3. **Encrypted Traffic Analytics** を有効化し、IDP (Initial Data Packet) および SPLT (Sequence of Packet Lengths and Times) メタデータの抽出を許可。

---

### 3. Stealthwatch SMC と Cisco ISE の PxGrid 統合

1. **ISE 側の準備**:
   * **Administration > System > Deployment**: PxGrid Persona を有効化。
   * **Administration > pxGrid Services**: PxGrid サービスが Enable であることを確認。
2. **Stealthwatch SMC 側での展開**:
   * SMC Web GUI: **Global Settings > Identity Services Engine (ISE)**
   * ISE PAN の IP アドレス (例: `192.168.10.50`) を指定。
   * SMC の PxGrid クライアント名（例: `SMC_PxGrid_Client`）を入力。
   * ISE の Client Certificate および Root CA 証明書を SMC にインポート。
3. **ISE 側での Client Approval**:
   * ISE GUI: **Administration > pxGrid Services > Live Data**
   * SMC からの接続要求 (`SMC_PxGrid_Client`) が Pending に表示されたら **Approve** をクリック。
   * Status が **ENABLED** / **CONNECTED** に変化することを確認。

---

### 4. Cisco Threat Response (CTR / SecureX) 統合アライアンス構成

1. **CTR ポータル (visibility.amp.cisco.com) へログイン**
2. **Integrations > Module Manager > Available Integrations**
3. **Secure Endpoint (AMP) モジュールの追加**:
   * AMP Console 側で API Client (3rd Party API Credentials) を作成 (Read/Write 権限)。
   * CTR 画面で AMP Client ID と API Key を入力。
4. **Cisco Umbrella モジュールの追加**:
   * Umbrella Management Console: **Admin > API Keys** で `Management Device API` キーを作成。
   * CTR 画面で API Key と Management API Key を入力。
5. **Cisco Threat Grid モジュールの追加**:
   * Threat Grid API Key を入力。

---

## 🔍 検証コマンド

各コンポーネントにおける統合ステータスおよびデバッグ確認コマンドの一覧：

| 目的 | 対象機器 | コマンド / 操作手順 | 正常な確認ポイント |
| :--- | :--- | :--- | :--- |
| **ETA 動作・フロー出力確認** | Catalyst 9000 | <code>show et-analytics global</code> | Total packets analyzed が増加し、Export Status が Active |
| **ETA イネーブル インターフェース確認** | Catalyst 9000 | <code>show et-analytics interfaces</code> | 該当ポートの ET-Analytics が Enabled に表示される |
| **FTD ファイル検査・AMP 状態確認** | FTD CLI | <code>sftunnel-status-check.sh</code> (または <code>system support diagnostic-cli</code> 経由) | FMC および AMP Cloud への Secure Tunnel が Connected |
| **Snort ファイルポリシー判定確認** | FTD CLI (expert mode) | <code>grep -i "AMP" /ngfw/var/log/messages</code> | SHA-256 lookup ログと Disposition (Clean/Malicious/Unknown) の表示 |
| **Threat Grid 送信ログ確認** | FMC CLI | <code>tail -f /var/opt/CSCOns/log/sfmgr.log</code> | Dynamic Analysis サンドボックスへのアップロード成功ログ |
| **Stealthwatch PxGrid 接続確認** | SMC CLI / Web | Web GUI: **ISE Status** / CLI: <code>tail -f /lc/log/sw-engine.log</code> | ISE Session State: Connected, Node Subscribed |
| **WSA CTA ログ送信ステータス** | WSA CLI | <code>status</code> または <code>tail-log cta_client</code> | Log transfer to CTA cloud successful (HTTP 200/204) |
| **SMA 接続・同期状態確認** | ESA / WSA CLI | <code>smahealth</code> または <code>shmoo</code> | Centralized Reporting/Tracking Service が Active |
| **デバッグ: ETA フロー出力詳細** | Catalyst 9000 | <code>debug et-analytics all</code> | IDP/SPLT パケット生成と IPFIX パケットの出力ログ |
| **デバッグ: FTD sftunnel 接続** | FTD Expert | <code>pmtool status \| grep sftunnel</code> | sftunnel プロセスが RUNNING |

---

## 🚨 トラブルシュート

脅威防御統合システムで発生する典型的な障害パターン、原因、確認コマンド、および対処方法：

| 症状 | 原因 | 確認コマンド | 対処方法 |
| :--- | :--- | :--- | :--- |
| **FMC から Threat Grid へのファイル送信が Failure になる** | Threat Grid API Key の不整合、またはネットワークプロキシ/ファイアウォールで `panacea.threatgrid.com` (ポート 443) が遮断されている | FMC CLI: <code>curl -vk https://panacea.threatgrid.com/api/v2/samples/enqueued</code> | API Key を再生成して FMC に登録。プロキシ/FTD 側で Threat Grid 宛て通信の SSL バイパスと Access Allow を設定。 |
| **Stealthwatch で ETA アラートが一切検知されない** | スイッチ側で `et-analytics enable` が漏れているか、Flow Collector 側の UDP 2055 ポートでパケットが落とされている | Switch: <code>show et-analytics global</code><br>SMC: <code>tcpdump -i eth0 udp port 2055</code> | 該当 VLAN/物理ポートで `et-analytics enable` を追加。スイッチ〜Flow Collector 間の FW で UDP 2055 を通過許可。 |
| **Stealthwatch と ISE の PxGrid 接続が Pending のまま失敗する** | ISE 側で PxGrid アプリケーション承認 (Approval) が未実施、または CA 証明書の検証エラー | ISE GUI: **pxGrid Services > Live Data**<br>SMC: <code>tail -f /lc/log/sw-engine.log</code> | ISE GUI で `SMC_PxGrid_Client` を Approve。SMC と ISE の相互 CA 証明書 チェーンを正しくインポート。 |
| **Cisco Threat Response (CTR) で Secure Endpoint の結果が返ってこない** | CTR 上の AMP Integration モジュールに設定した API Key の権限不足（Read 権限欠如）または API Endpoint URL 選択ミス（US/EU/APJC の地理的ミスマッチ） | CTR GUI: **Integrations > Module Status** | AMP Console で API Key の Scope を「Read & Write」に更新。CTR 上で AMP アカウントの Region（US/EU/AP）を正しく再選択。 |
| **WSA から CTA (Cognitive) へのログ転送が Stop する** | WSA の W3C ログフォーマットに必須フィールドが不足している、または WSA 上の HTTPS Client 証明書が無効 | WSA CLI: <code>tail-log cta_client</code> | Cisco 推奨の W3C ログフォーマット文字列を WSA に適用。WSA の時刻同期 (NTP) と Root CA 証明書ストアを更新。 |

---


## ⚠ 制限事項

* **Threat Grid File Size Limit**: Threat Grid サンドボックスへ自動送信できるファイルサイズの上限は規定値で 10MB（設定により拡大可能だがネットワーク負荷増）。
* **ETA Support Matrix**: ETA (Encrypted Traffic Analytics) はすべてのスイッチ/ルータで利用可能なわけではなく、Catalyst 9000 シリーズ（Cat 9200 は除く、Cat 9300/9400/9500/9600）および ASR 1000, ISR 4000, CSR1000v / C8000v などの特定 Cisco IOS-XE ハードウェア/ソフトウェアが必要。
* **PxGrid 3rd-Party Session Limit**: Cisco ISE PxGrid Node は同時に接続できるクライアント数（SMC, FMC, WSA, 3rd Party SIEM 等）に上限（例: ISE 3.x で最大 50 クライアント）があり、過剰な API 照会は Node 負荷を高める。
* **Umbrella VA (Virtual Appliance) Local Forwarding**: Umbrella VA は内部ドメイン（Local Domains）のクエリを登録された内部 DNS サーバへ直接フォワードするが、EDNS0 拡張ヘッダーのオプションタグ（Subscriber ID/IP）は追加されない。

---

## 🔄 他技術との関連

* **Cisco ISE (Identity Services Engine)**: PxGrid を介して FMC, Stealthwatch, WSA へアイデンティティ（Username, IP-to-User, Active Directory Group）および SGT (Security Group Tag) を動的同期。異常検知時に Adaptive Network Control (ANC) により Quarantine VLAN へ強制変更。
* **Access Control Policy (ACP / FTD)**: FMC の ACP ルール内で Security Intelligence (SI) リスト（C2 IP/Domain/URL）や File Policy (Threat Grid) を適用し、データプレーンで即時トラフィック遮断。
* **Snort 3 / NGIPS**: 署名ベースの脅威検知と Threat Grid/AMP の動的・統計解析を組み合わせ、Known Threat と Unknown Threat の両方を多層防御。
* **WCCPv2 (Web Cache Control Protocol)**: ASA/FTD/IOS-XE から WSA へ Web トラフィックを透過リダイレクトし、WSA での AVC/URL Filtering および CTA/Threat Grid ログ収集を実現。

---

## 🧩 比較表

Cisco の主要脅威検知・解析ソリューションの機能比較表：

| 項目 | Cisco Stealthwatch | Cisco Threat Grid | Cisco CTA (Cognitive) | Cisco Umbrella | Cisco Secure Endpoint (AMP) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **主たる解析対象** | ネットワークフロー (NetFlow/IPFIX, ETA) | 孤立ファイル (Executables, PDF, Office) | Web/Proxy ログ (W3C, Umbrella Logs) | DNS クエリ, HTTP/HTTPS トラフィック | エンドポイントプロセス・ファイル動態 |
| **解析手法** | 機械学習, 統計的行動アノマリー検知 (NBA) | 静的・動的サンドボックス実行 (Behavior Indicators) | 機械学習, C2 通信相関パターン分析 | DNS レピュテーション, Cloud SWG, RBI | シグネチャ, ヒューリスティック, 軌跡追跡 |
| **適用タイミング** | トラフィック通過中 / 事後分析 | ファイル通過時 (Real-time / Batch) | ログ転送後の非同期分析 | 通信開始前 (DNS 解決時) / HTTP 接続時 | ファイルアクセス時 / 常時プロセス監視 |
| **オンプレミス対応** | あり (SMC / Flow Collector) | あり (vTGA / TGA Appliance) | なし (Cloud SaaS) | なし (Cloud SaaS + VA) | クラウド管理 (Private Cloud 版あり) |

---

## 💡 ベストプラクティス

1. **多層防御と Threat Intelligence の全社自動同期**: FMC, WSA, ESA, Umbrella などの全セキュリティコンポーネントを Cisco Threat Response (CTR) および AMP Cloud に接続し、一度検知された Malicious SHA-256 / C2 IP が全製品で即座に遮断されるアライアンスを確立する。
2. **ETA (Encrypted Traffic Analytics) の優先導入**: SSL/TLS 復号が不可能な環境（高スループット幹線やプライバシー保護通信）において、Catalyst 9000 + Stealthwatch による ETA を展開し、復号に伴う遅延や CPU 負荷なしで暗号化マルウェアを検出する。
3. **時刻同期 (NTP) と証明書ライフサイクル管理の徹底**: 全ソリューション間で同一の NTP サーバを参照させ、証明書の自動有効性チェック（OCSP/CRL）および API Token 認証エラーを防止する。
4. **自動隔離（Host Isolation / ISE ANC）の段階的運用**: Threat Grid や Stealthwatch のアラートに基づく自動 Quarantine は、誤検知によるビジネス中断を防ぐため、初期段階では通知（Alert Only）で検証し、運用確立後に自動アクションへ移行する。

---


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

### サンプル 1: FMC と Threat Grid の統合および File Policy による未知ファイル自動提出

#### 問題
組織内の FTD 経由でダウンロードされる未知の実行ファイル（.exe, .dll）および Office 文書（.doc, .xls）を自動的に Threat Grid サンドボックスへ送信し、静的・動的解析を実施する構成を完成させてください。

#### 要件
1. FMC 上に Threat Grid アカウント（`panacea.threatgrid.com`）の API Key を登録すること。
2. File Policy 名 `FP_ThreatGrid_AutoSubmit` を作成し、実行可能ファイルおよび Office 文書に対して Action を `Block Malware` に設定し、`Dynamic Analysis` (Threat Grid) を有効化すること。
3. Access Control Policy `ACP_Enterprise` の Inside-to-Outside ルールに本 File Policy を割り当てること。

#### 設定例
```bash
# 1. FMC GUI: Objects > Object Management > Threat Grid Intelligence
#    - Click Add Threat Grid Cloud Account
#    - Cloud Name: ThreatGrid_US_Cloud
#    - Server: panacea.threatgrid.com
#    - API Key: <Enter_Lab_Threat_Grid_API_Key>
#    - Click Test Connection -> Verify Success -> Save

# 2. FMC GUI: Policies > Access Control > Malware & File
#    - Click Add File Policy
#    - Name: FP_ThreatGrid_AutoSubmit
#    - Add Rule 1:
#      - Application Protocol: Any
#      - Direction of Transfer: Any
#      - Action: Block Malware
#      - File Categories: Executables (exe, dll), Office Documents (doc, xls, docx, xlsx)
#      - Inspection Options: Check [x] Store Files, Check [x] Dynamic Analysis
#    - Save Policy

# 3. FMC GUI: Policies > Access Control > ACP_Enterprise
#    - Edit Rule: Inside_to_Internet
#    - Inspection Tab -> File Policy: FP_ThreatGrid_AutoSubmit
#    - Save and Deploy to FTD-1
```

#### 検証方法
```bash
# FTD 側でのファイル転送と AMP/Threat Grid 照会ログの確認
system support diagnostic-cli
show dynamic-analysis status

# FMC CLI での Threat Grid 送信ログ確認
expert
tail -f /var/opt/CSCOns/log/sfmgr.log | grep -i "ThreatGrid"
```

---

### サンプル 2: Catalyst 9300 での Enhanced NetFlow (ETA) 設定と Stealthwatch Flow Collector 連携

#### 問題
Catalyst 9300 スイッチにおいて、暗号化トラフィック解析 (ETA) を有効化し、Initial Data Packet (IDP) および SPLT 情報を Stealthwatch Flow Collector (192.168.10.100:2055) へ送出するコンフィグを作成してください。

#### 要件
1. 全局的な ET-Analytics を有効化し、Export 宛先を IP `192.168.10.100` UDP ポート `2055` に設定すること。
2. インターフェース `GigabitEthernet1/0/10`（User VLAN 10 Facing）で ET-Analytics を有効化すること。
3. Active タイマーを 60 秒、Inactive タイマーを 15 秒に構成すること。

#### 設定例
```bash
! --- Catalyst 9300 ETA Configuration ---
configure terminal
et-analytics
 ip flow-export destination 192.168.10.100 2055
 inactive-timer 15
 active-timer 60
exit

interface GigabitEthernet1/0/10
 description User_VLAN10_Interface
 switchport mode access
 switchport access vlan 10
 et-analytics enable
end
write memory
```

#### 検証方法
```bash
# ETA グローバルステータスの確認
show et-analytics global

# ETA 有効化インターフェースの確認
show et-analytics interfaces

# ETA キープアライブおよびパケットカウントの確認
show et-analytics cache
```

---

### サンプル 3: Stealthwatch SMC と Cisco ISE の PxGrid 相互認証・コンフィグレーション

#### 問題
Cisco Stealthwatch SMC (192.168.10.150) と Cisco ISE (192.168.10.50) 間で PxGrid セッションを確立し、ISE から認証ユーザー名および SGT 情報を Stealthwatch に同期させる設定を実施してください。

#### 要件
1. ISE 上で PxGrid Persona を有効化すること。
2. SMC Web GUI から ISE PAN IP `192.168.10.50` および クライアント名 `SMC_PxGrid` を登録すること。
3. ISE 側で SMC からの PxGrid 接続リクエストを承認 (Approve) すること。

#### 設定例
```bash
# 1. ISE Administration > System > Deployment -> Select ISE Node -> Enable [x] pxGrid
# 2. SMC Web GUI: Global Settings > Identity Services Engine
#    - Primary ISE IP: 192.168.10.50
#    - Client Name: SMC_PxGrid
#    - Import ISE Root CA and SMC Identity Certificates
# 3. ISE Administration > pxGrid Services > Live Data
#    - Select 'SMC_PxGrid' in Pending Approval list -> Click Approve
```

#### 検証方法
```bash
# SMC 画面での ISE 接続ステータス確認
# Global Settings > ISE Configuration -> Verify Connection Status is 'Connected'

# SMC CLI での PxGrid ログ確認
tail -f /lc/log/sw-engine.log | grep -i "pxgrid"
```

---

### サンプル 4: WSA から Cognitive Threat Analytics (CTA) への W3C ログ自動転送設定

#### 問題
Cisco WSA において、Web トラフィックログを Cisco Cognitive Threat Analytics (CTA) クラウドへ自動アップロードするための W3C ログカスタムフォーマットを作成・適用してください。

#### 要件
1. WSA 上で新しい Access Log Subscription 名 `CTA_Access_Log` を作成すること。
2. Log Format を W3C Custom とし、CTA 必須フィールド（`c-ip`, `cs-username`, `cs-method`, `cs-uri`, `sc-status`, `sc-bytes`, `cs-bytes`）を含めること。
3. SCP/HTTP 自動転送を有効化し、CTA コネクタポータルを指定すること。

#### 設定例
```bash
# WSA CLI
logconfig
new
1
CTA_Access_Log
3
%Y%m%d%H%M%S %c %u %m %u %s %b %B
# (Select HTTP SCP push to CTA endpoint)
commit
```

#### 検証方法
```bash
WSA# tail-log cta_client
WSA# status
```

---

### サンプル 5: Cisco Threat Response (CTR) への FMC および Secure Endpoint API Credentials 統合

#### 問題
Cisco Threat Response (CTR / SecureX) において、FMC および Secure Endpoint (AMP) の API モジュールを登録し、単一キャンバス上で脅威追跡を行えるように統合構成してください。

#### 要件
1. AMP Console から 3rd Party API Key (`API Client ID` & `API Secret`) を作成すること。
2. CTR ポータルの Modules 画面で Secure Endpoint モジュールを追加し、鍵をインポートすること。
3. FMC を Cisco SSE (Security Services Exchange) に接続し、CTR FMC Integration モジュールをアクティベートすること。

#### 設定例
```bash
# 1. Secure Endpoint Console: Accounts > API Credentials -> Create API Key (Read/Write)
# 2. CTR Console: Integrations > Add Secure Endpoint Module
#    - Enter API Client ID & Secret Key -> Save
# 3. FMC GUI: System > Integration > Cloud Services -> Enable Cisco Cloud Connection
# 4. SSE (Security Services Exchange) Portal: Devices -> Add FMC Device Token -> Save
```

#### 検証方法
```bash
# CTR Dashboard -> Integrations Status -> Verify Module Status is 'Green / Active'
# Perform Test Inspect Query for SHA-256 in CTR Threat Hunting Canvas
```

---

### サンプル 6: FTD における Security Intelligence (SI) 自動更新と C2 IP / Domain 遮断

#### 問題
FTD において Cisco TALOS から最新の C2 (Command & Control) IP および Domain ブラックリストを自動取得し、データプレーンの最前段でドロップする Security Intelligence ポリシーを構成してください。

#### 要件
1. FMC の Security Intelligence フィード更新間隔を 2 時間ごとに設定すること。
2. Access Control Policy の Security Intelligence タブで `Cisco-C2-IP` および `Cisco-C2-DNS` リストを **Block** アクションに指定すること。

#### 設定例
```bash
# 1. FMC GUI: Objects > Object Management > Security Intelligence > Feeds
#    - Edit Cisco Feeds -> Update Frequency: 2 Hours -> Save
# 2. FMC GUI: Policies > Access Control > ACP_Enterprise -> Security Intelligence Tab
#    - Networks: Add 'Cisco-C2-IP' to Block List
#    - URL / DNS: Add 'Cisco-C2-DNS' to Block List
#    - Save and Deploy to FTD
```

#### 検証方法
```bash
FTD# system support diagnostic-cli
FTD> show security-intelligence block-list
FTD> show access-list Global_Security_Intelligence_AC
```

---

### サンプル 7: Cisco ESA / WSA から Cisco SMA への Centralized Tracking & Reporting 統合

#### 問題
Cisco ESA (192.168.10.70) および WSA (192.168.10.80) のメッセージ追跡・レポート機能を Cisco SMA (192.168.10.90) へ集約・一元管理する設定を行ってください。

#### 要件
1. SMA 上で Centralized Reporting & Tracking サービスを有効化すること。
2. ESA/WSA 上で Centralized Management 宛先として SMA IP `192.168.10.90` を登録し、SSH ポート 22/2222 で認証鍵をペアリングすること。

#### 設定例
```bash
# 1. SMA Management GUI: System Administration > Centralized Services -> Enable Reporting & Tracking
# 2. ESA / WSA CLI:
smaconfig
# Add SMA IP 192.168.10.90, Port 22
# Submit and Commit Changes
```

#### 検証方法
```bash
ESA# smahealth
SMA# shmoo
```

---

### サンプル 8: Cisco Umbrella Virtual Appliance (VA) と内部 Active Directory / ISE ユーザー情報連携

#### 問題
Umbrella Virtual Appliance (192.168.10.20/21) を経由する内部 DNS クエリに対し、AD Connector を通じてユーザー名・内部 IP アドレスを EDNS0 拡張タグとして Umbrella Cloud へ送信するよう設定してください。

#### 要件
1. 内部クライアントのプライマリ DNS を Umbrella VA に指定すること。
2. Umbrella VA 上で AD Connector とのリアルタイム同期を設定すること。
3. 内部ドメイン `corp.local` のクエリは内部 DNS (`192.168.10.5`) へバイパス送出すること。

#### 設定例
```bash
# Umbrella VA Console / Setup API
# 1. Register AD Connector IP: 192.168.10.15
# 2. Configure Local Domains Bypass: corp.local -> Forward to 192.168.10.5
# 3. Enable EDNS0 Subnet Tagging [x] Enabled
```

#### 検証方法
```bash
# Internal Client Terminal
nslookup -type=txt debug.checkumbrella.com 192.168.10.20
# Verify returned TXT record contains 'device id', 'user name', and 'org id'
```

---

### サンプル 9: Threat Grid アラートに基づく Secure Endpoint の自動 Host Isolation シナリオ

#### 問題
Threat Grid が未知ファイルを解析して Threat Score 90 以上を検出した際、AMP Cloud 連携により該当端末を即座にネットワーク隔離（Host Isolation）するポリシーを作成してください。

#### 要件
1. Secure Endpoint Console で Isolation Policy を有効化し、緊急通信（Cisco Cloud 宛て 443）以外のトラフィックをブロックすること。
2. Automated Response 設定で、Threat Score >= 90 の検出時に自動隔離（Auto-Isolate Host）を発動させること。

#### 設定例
```bash
# Secure Endpoint Console GUI:
# 1. Management > Policies -> Edit 'Lab_Windows_Policy'
# 2. Host Isolation -> Enable [x] Allow Host Isolation
# 3. Automated Actions -> Enable [x] Take Action on High Risk Threat
#    - Threshold: Threat Score >= 90
#    - Action: Enable Host Isolation
# 4. Save and Publish Policy
```

#### 検証方法
```bash
# Secure Endpoint Client Terminal (Windows)
ipconfig /all
# Verify Agent Status shows 'Isolated' and network ping to gateway is Dropped.
```

---

### サンプル 10: FTD / WSA / Umbrella 跨ぎの全社レベル追跡 (Retrospective Quarantine) 演習

#### 問題
過去に社内にダウンロードされたファイルが後からマルウェア判定（Retrospective Detection）された際、CTR (Cisco Threat Response) を使用して該当ファイルを保持するすべてのエンドポイントと FTD/WSA イベントを一括検索し、隔離してください。

#### 要件
1. CTR キャンバスで該当 SHA-256 ハッシュを検索すること。
2. 検出された Victim PC に対して CTR の Pivot メニューから **Isolate Target** を実行すること。
3. 該当 C2 ドメインを Umbrella Block List へ追加すること。

#### 設定例
```bash
# CTR Dashboard (visibility.amp.cisco.com):
# 1. Enter SHA-256 in Search Bar -> Click Investigating
# 2. Graph Canvas displays Relationship: Target Host (PC-01) <-> SHA-256 <-> C2 Domain (malicious-c2.com)
# 3. Right-Click Host Node (PC-01) -> Select Secure Endpoint Action: Isolate Host
# 4. Right-Click Domain Node (malicious-c2.com) -> Select Umbrella Action: Add Domain to Block List
```

#### 検証方法
```bash
# CTR Target Response Summary -> Verify 'Host PC-01 Isolated Successfully'
# Umbrella Console -> Destination Lists -> Verify 'malicious-c2.com' in Block List
```

---


## ❓ 想定試験問題

CCIE Security v6.1 ラボ試験および筆記試験（SCOR 350-701）を想定した実践的な問題を 5 問作成しました。

### 質問 1 (コンフィグ読解・トラブルシューティング)
**問題**: Catalyst 9300 スイッチで以下のように ETA を設定し、Stealthwatch Flow Collector へ送信を試みましたが、SMC 側で暗号化トラフィックの IDP/SPLT メタデータが受信されません。コンフィグ上の欠陥を指摘し、正しい修正コマンドを答えてください。

```bash
et-analytics
 ip flow-export destination 192.168.10.100 2055
!
interface GigabitEthernet1/0/5
 description User_Port
 switchport mode access
 switchport access vlan 20
end
```

**解答・解説**:
* **欠陥**: 物理インターフェース `GigabitEthernet1/0/5` 上で `et-analytics enable` コマンドが設定されていません。全局設定 (`et-analytics`) のみではスイッチポートのフローメタデータ収集が有効になりません。
* **修正コマンド**:
```bash
interface GigabitEthernet1/0/5
 et-analytics enable
```

---

### 質問 2 (Design / アーキテクチャ)
**問題**: 組織内に FMC/FTD、WSA、Secure Endpoint (AMP)、Cisco Umbrella が配備されています。未知のランサムウェアが端末に侵入し、TLS 暗号化通信で外部 C2 と通信し始めた場合、各ソリューションが連携してどのように検知・隔離を行うか、動作原理をステップ順に説明してください。

**解答・解説**:
1. **到達時検査**: ファイルダウンロード時に FTD/WSA が SHA-256 を AMP Cloud へ照会し、未知の場合は Threat Grid へ送信。
2. **動的解析**: Threat Grid サンドボックスで実行され、Threat Score > 75（Malicious）が確定すると AMP Cloud の判定が更新される。
3. **追跡型検知 (Retrospective Detection)**: AMP Cloud から Secure Endpoint Agent へ通知が飛称され、端末上のランサムウェアプロセスが殺され、ファイルが自動隔離される。
4. **ETA & Stealthwatch 検知**: 端末が確立した暗号化 C2 トラフィックの Initial Data Packet (IDP) と SPLT を FTD/Catalyst 9000 が抽出。Stealthwatch が機械学習により「暗号化 C2 通信」として検出。
5. **CTR による統合隔離**: 管理者は CTR (Cisco Threat Response) 上で C2 ドメイン/IP を即座に Umbrella Block List へ登録し、全社の DNS/Proxy 通信をブロック。

---

### 質問 3 (トラブルシューティング・PxGrid)
**問題**: Stealthwatch SMC から ISE へ PxGrid 接続を行いましたが、SMC ログに `pxgrid connection failed: SSLException: Certificate unknown` が出力され、ユーザー・SGT 情報が同期されません。最も可能性の高い原因と確認すべきポイントを 2 つ挙げてください。

**解答・解説**:
1. **原因 1**: ISE の Root CA 証明書（または Issuing CA）が SMC の Trusted Certificate Store にインポートされていないため、SMC が ISE の PxGrid TLS 証明書を検証できない。
2. **原因 2**: SMC の Identity 証明書の CN/SAN (Subject Alternative Name) が SMC の FQDN と一致していない、あるいは ISE 側で SMC からの PxGrid 承認リクエストが「Pending」のまま承認されていない。
* **確認方法**: ISE GUI の **pxGrid Services > Live Data** でクライアントステータスを確認し、SMC 側で相互の Root/Client 証明書チェーンを再登録する。

---

### 質問 4 (実装・認証)
**問題**: Cisco Threat Response (CTR) において、AMP for Endpoints モジュールを追加しようとしましたが、`Invalid API Credentials` エラーが発生しました。原因として考えられる設定不備を答えてください。

**解答・解説**:
* **原因 1**: Secure Endpoint Console で作成した API Key の権限（Scope）が「Read-only」になっており、CTR が要求する API 操作を完了できない（または逆）。
* **原因 2**: API Credentials の作成場所が「3rd Party API Key」ではなくユーザー個人アカウント用キーになっている。
* **原因 3**: CTR 上で選択した Secure Endpoint クラウドのリージョン（North America / Europe / Asia Pacific）と実際の AMP テナントのリージョンが一致していない。

---

### 質問 5 (コンフィグ読解・WSA/CTA)
**問題**: WSA から CTA クラウドへの Access Log 自動送出において、W3C ログフォーマット設定で `%u` (User) フィールドが欠落していた場合、どのような影響が生じますか？

**解答・解説**:
* **影響**: CTA クラウド側で Web トラフィックログを受信・解析することはできますが、脅威（C2 通信やマルウェアダウンロード）を検出した際に「どのユーザー（User ID）」が該当通信を行ったかを識別できなくなります。結果として、CTA から Threat Response や Stealthwatch へ連携されるイベントにユーザーコンテキストが付与されず、特定の個別隔離が困難になります。

---

## 🔗 参考リソース

Cisco 公式ドキュメントおよびテクニカルガイド一覧：

* [Cisco Threat Response (SecureX) Integration Guides](https://www.cisco.com/c/en/us/support/security/threat-response/tsd-products-support-series-home.html)
* [Cisco Stealthwatch and ISE pxGrid Integration Guide](https://www.cisco.com/c/en/us/td/docs/security/stealthwatch/integrations/ise/sw_ise_integration.html)
* [Encrypted Traffic Analytics (ETA) Solution Deployment Guide](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/ETA-Deployment-Guide.html)
* [Cisco FMC File Policies and Threat Grid Integration Guide](https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/threat_grid.html)
* [Cisco WSA Log Configurations for Cognitive Threat Analytics (CTA)](https://www.cisco.com/c/en/us/support/docs/security/web-security-appliance/214300-wsa-cta-integration.html)
* [Cisco Umbrella Virtual Appliance Configuration Guide](https://docs.umbrella.com/umbrella-user-guide/docs/deploy-virtual-appliances)

---

## 📝 補足（Notes）

* **統合アーキテクチャ設計の鉄則**: 高度脅威防御のラボ試験および実務においては、個々の機器の設定だけでなく「データがどのプロトコル（IPFIX, PxGrid, REST API, Syslog, W3C）でどの順番で流れるか」を常に意識することが合格への鍵となります。
* **トラブルシューティング時の階層的アプローチ**: API 接続失敗時は、まず① IP ルーティング/DNS 解決、② ポート開放（443, 22, 2055, 8910 等）、③ NTP 時刻同期、④ 証明書 Trust Chain、⑤ API Key/Token 権限の順で系統的に切り分けてください。


