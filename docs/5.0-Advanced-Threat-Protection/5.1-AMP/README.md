---
layout: default
title: 5.1-AMP
nav_order: 1
parent: 5.0-Advanced-Threat-Protection
---

# 5.1 Cisco AMP for networks, Cisco AMP for endpoints, and Cisco AMP for content security (Cisco ESA, and Cisco WSA)

Cisco Advanced Malware Protection (AMP / Cisco Secure Endpoint) は、ネットワーク（FTD/FMC）、エンドポイント（AMP Connector）、およびコンテンツ セキュリティ（Cisco ESA / WSA）に跨がり、ファイル発生時から侵入後の追跡までを可視化・防御する包括的な高度脅威対策（Advanced Threat Protection）アーキテクチャです。

---

## 📘 概要

Cisco AMP は、従来のパターンファイル型アンチウイルスでは防げない未知の脅威やゼロデイ攻撃（Zero-day Attacks）に対し、静的・動的解析（Threat Grid Sandbox）、グローバル脅威インテリジェンス（Cisco Talos）、および追跡型検知（Retrospective Detection）を組み合わせてリアルタイムな防御を提供する脅威対策ソリューションです。

### 機能概要

* **File Disposition Lookup (ファイル処分照会)**: 送受信されるファイルの SHA-256 ハッシュ値を即座に計算し、Cisco AMP クラウド（Talos インテリジェンス DB）へ照会して disposition (`Clean`, `Malicious`, `Unknown`) を取得します。
* **Dynamic Analysis / Threat Grid Sandbox (動的解析・サンドボックス統合)**: `Unknown` 評価のファイル（PE、Office、PDF、ZIP等）を Threat Grid クラウドまたはオンプレミス Threat Grid Appliance へ自動送信し、サンドボックス環境で実行動作・レジストリ変更・C2 通信を動的に解析してスコアを判定します。
* **Retrospective Detection (レトロスペクティブ検知・追跡型検知)**: 初回照会時に `Unknown` と判定されてネットワーク内またはエンドポイントへ通過したファイルが、後刻 Talos または Threat Grid 解析で `Malicious` と更新された場合、発生源端末およびネットワーク内の到達範囲を特定し、自動アラート・隔離・追跡処理を発動します。
* **File & Device Trajectory (ファイル軌跡・デバイス軌跡)**: マルウェアがどの端末から流入し、どのプロセスやネットワーク接続を経て社内端末へ感染拡大（横展開 / Lateral Movement）したかをグラグラカルにマッピング・可視化します。
* **Custom Detection & Outbreak Control**: ユーザー独自のブラックリスト（Simple Custom Detection）やアプリケーション制御（Block Application）を設定し、組織固有の脅威を即座にブロックします。

### 利用目的

1. **多層防御（Defense in Depth）の確立**: ネットワーク境界（FTD/FMC）、Web ゲートウェイ（WSA）、メール ゲートウェイ（ESA）、端末（AMP for Endpoints）の全レイヤーで同一の AMP クラウド DB を共有し、一貫した脅威判定と自動ブロックを実現します。
2. **ゼロデイ攻撃および持続的標的型攻撃 (APT) の無効化**: サンドボックス動的解析と脅威スコアリングにより、未知のペイロードを自動隔離します。
3. **感染後の対応時間（MTTR）の極小化**: Retrospective 追跡機能により、侵入された端末を特定し、リモート ホスト隔離 (Host Isolation) を即座に実行します。

### どのような場面で利用するか

* **NGFW / FTD 通信におけるインライン ファイル検索**: FTD 経由の HTTP/FTP/SMB 通信でファイルをリアルタイム監視し、マルウェアのダウンロードを自動遮断する場合。
* **E メール添付ファイルの悪意判定**: ESA (Cisco Secure Email) を通過する受信メールの添付ファイルを判定し、有害ファイルを削除またはクアランティン隔離する場合。
* **Web セキュリティによるダウンロード制御**: WSA (Cisco Secure Web Appliance) を通過する Web トラフィックから、改ざんサイトや不正スクリプト化されたダウンロード ファイルを検出する場合。
* **オフライン・EDR 端末の保護**: AMP for Endpoints Connector を社外持ち出し PC やローカル端末に導入し、Tetra オフライン AV エンジンや Exploit Prevention、Behavioral Protection (MAP) で端末単体防衛を行う場合。

---

## 🔑 要点

Cisco AMP の主要コンポーネントおよび導入構成の要点を表形式で整理します。

| 項目 | 内容 |
| --- | --- |
| **特徴** | 一度の検知で全レイヤー（Network, Endpoint, ESA, WSA）へ即座に共有されるグローバル脅威インテリジェンス。 |
| **ファイル判定値 (Disposition)** | `Clean` (安全)、`Malicious` (悪意あり)、`Unknown` (不明)、`Unavailable` (照会不可)。 |
| **解析エンジン** | SHA-256 Cloud Lookup, Spero (ML 判定), ETHOS (ファジーハッシュ), Tetra (Bitdefender オフライン AV), Dynamic Analysis (Threat Grid)。 |
| **追跡機能** | Retrospective Event, Network File Trajectory, Device Trajectory, Root Cause Analysis。 |
| **対応プラットフォーム** | Cisco FTD / FMC, AMP for Endpoints Connector (Windows, macOS, Linux, iOS, Android), Cisco ESA (AsyncOS), Cisco WSA (AsyncOS)。 |
| **制限事項** | サンドボックス解析可能なファイルサイズの上限 (通常 10MB〜100MB)、暗号化アーカイブ (パスワード付き ZIP) の解凍制限、ネットワーク遅延。 |
| **設計上の注意点** | AMP クラウド接続用 FQDN / 通信ポート (TCP 443 / TCP 32137) の FW 許可。クラウド共有制限（プライバシー要件）がある場合の Threat Grid Appliance / AMP Private Cloud 導入。 |

---

## 🏗 動作原理

Cisco AMP アーキテクチャのマルチレイヤー統合および判定フローを可視化します。

```text
+-----------------------------------------------------------------------------------+
|                            Cisco Talos Threat Intelligence                        |
+-----------------------------------------------------------------------------------+
                                         ^
                                         | (Sync Hashes & Dispositions)
                                         v
+-----------------------------------------------------------------------------------+
|                             Cisco AMP Global Cloud                                |
|  - File Disposition DB (SHA-256)                                                  |
|  - Retrospective Detection Engine                                                 |
|  - Threat Grid Cloud Sandbox Integration                                          |
+---------------------+---------------------+----------------------+----------------+
                      ^                     ^                      ^
  1. Lookup / Hash    | 2. Lookup / Hash    | 3. Lookup / Hash     | 4. Lookup / Hash
                      v                     v                      v
+---------------------+--+  +----------------+-----+  +-------------+--------+
| Cisco FTD / FMC        |  | Cisco ESA / WSA      |  | AMP for Endpoints      |
| (AMP for Networks)     |  | (Content Security)   |  | (Secure Endpoint)      |
+------------------------+  +----------------------+  +------------------------+
| - Inline File Policy   |  | - AsyncOS AMP Engine |  | - Connector Engine     |
| - SHA-256 Inspection   |  | - Mail / Web Filtering|  | - Tetra AV Engine      |
| - Threat Grid Submit   |  | - Threat Grid Submit |  | - Exploit Prevention   |
+------------------------+  +----------------------+  +------------------------+
```

### 1. SHA-256 ハッシュ計算とクラウド照会
ファイルがネットワーク（FTD）、メール（ESA）、Web（WSA）、または端末（Endpoints）を通過または生成された際、該当エンジンはファイル全体を直ちにバッファリングし、SHA-256 ハッシュ値を高速計算します。計算されたハッシュ値は、TLS/HTTPS を介して Cisco AMP クラウドへクエリとして送信されます。

### 2. 判定レスポンスとアクション処理
AMP クラウドは照会結果に応じて直ちに判定（Disposition）を応答します。
* `Clean`: ファイル処理を正常通過・実行許可します。
* `Malicious`: 設定されたポリシーに基づき、接続切断 (Block Reset / Drop)、メール隔離、または端末上のファイルを直ちにクアランティン（Quarantine）隔離します。
* `Unknown`: 許可ルール（Detect Files等）に従い通過させつつ、条件にヒットした場合はファイルを Threat Grid サンドボックスへバックグラウンド送信して詳細な動的解析を開始します。

### 3. レトロスペクティブ（追跡型検知）メカニズム
初回の動的解析で `Unknown` と判定されて一時通過したファイルが、 Threat Grid サンドボックスでの 5〜15 分間の動作解析（C2 通信、レジストリ書き換え、プロセスキール等）により後刻 `Malicious` と確定した場合、AMP クラウドは登録されたすべてのシステム（FMC, ESA, WSA, AMP Console）へ Retrospective Alert をプッシュ配信します。FMC や Connector は過去にそのファイルがどの IP アドレスや端末に配信されたかを即座に検索し、追跡イベント（Retrospective Event）を生成してアクセス遮断や端末の隔離を実行します。

---

## ⚙ 動作シーケンス

パケットおよびファイルが FTD / WSA / ESA / Endpoints で処理される詳細なシーケンスです。

```text
[ Endpoint / User ]      [ FTD / WSA / ESA ]        [ Cisco AMP Cloud ]       [ Threat Grid Sandbox ]
         |                        |                          |                           |
         | -- 1. Send File ------>|                          |                           |
         |    (HTTP/SMTP/SMB)     | -- 2. Extract SHA-256 -->|                           |
         |                        |    & Send Query          |                           |
         |                        |                          | -- 3. Lookup Hash DB ---->|
         |                        |<-- 4. Return Disposition-|                           |
         |                        |    (Unknown / Clean /    |                           |
         |                        |     Malicious)           |                           |
         |                        |                          |                           |
         | [ If Malicious ]       |                          |                           |
         |<-- 5. Drop / Quarantine|                          |                           |
         |                        |                          |                           |
         | [ If Unknown & Active ]|                          |                           |
         |=======================>| -- 6. Upload File ------>|                           |
         | (Pass traffic to user) |    for Analysis          | -- 7. Detonate File ----->|
         |                        |                          |                           | -- 8. Behavioral
         |                        |                          |                           |    Analysis & Scoring
         |                        |                          |<-- 9. Malicious Score ----|
         |                        |<-- 10. Retrospective ----|    (Update Hash DB)       |
         |                        |     Alert Push           |                           |
         |                        |                          |                           |
         |<-- 11. Host Isolation /|                          |                           |
         |    Retro Event Generated                          |                           |
```

1. **トラフィック検出 & ストリーミングバッファ**: エンドポイントからファイル送信（HTTP, SMTP, SMB, FTP 等）が発生すると、検査エンジン（FTD Snort, WSA DVS, ESA Mail Engine）がトラフィックをスヌーピングし、ストリーミング バッファに一時保持します。
2. **SHA-256 抽出とクエリ送信**: バッファリングされたデータのヘッダー・ペロードから SHA-256 ハッシュ値を計算し、AMP Cloud (TCP 443 / TCP 32137) へ非同期クエリを送信します。
3. **Dispostion レスポンスと一次処理**:
   * **Malicious**: ネットワーク装置は即座に RST パケットを送信して接続を切断、またはメールをクアランティンへ隔離します。
   * **Clean**: 検査をパスし、トラフィックを正常転送します。
   * **Unknown**: 事前設定されたポリシー（Dynamic Analysis / File Capture）に従い、バックグラウンドでファイルを AMP Cloud / Threat Grid へ自動アップロードします。
4. **Threat Grid 爆発解析 (Detonation)**: Threat Grid サンドボックス（Windows / macOS 仮想マシン）内でファイルを安全に実行し、レジストリ変更・ドロップファイル・C2 接続・DLL インジェクションなどの動作をスコアリング（0〜100）します。
5. **判定更新と Retrospective Alert**: スコアが閾値（例: 95 以上）を超えた場合、AMP Cloud はファイル判定を `Malicious` に変更し、過去にそのハッシュを照会したすべての FMC / WSA / ESA / AMP Connector へ追跡アラート（Retrospective Event）を送信します。


## 🎯 試験対策（CCIE Securityラボ試験）

CCIE Security v6.1 ラボ試験において、Cisco AMP (Networks, Endpoints, ESA, WSA) は「Advanced Threat Protection」領域のコア技術として出題されます。単体設定だけでなく、FMC Access Control Policy や ESA Mail Policy、WSA Access Policy との横断的な統合が厳格に採点されます。

### 1. Blueprintで重要なポイント

* **FMC / FTD AMP for Networks**:
  * **File Policy のアクション定義**: `Detect Files`, `Block Malware`, `Malware Cloud Lookup`, `Block Malware with Capacity` の正確な選定。
  * **AMP Cloud 接続構成**: FMC GUI (`System > Integration > AMP`) での Cloud Region (NAM / EU / APJC) の選択および Registration 状態の確立。
  * **Network File Trajectory**: ファイルがどの送信元 IP からどの宛先 IP へ何時に移動したかを FMC 上でトレースする手順。
* **AMP for Endpoints (Cisco Secure Endpoint)**:
  * **Group / Policy 構成**: Audit mode と Protect mode の違い、Exclusions (パス、プロセス、拡張子) の正確な適用。
  * **Host Isolation**: FMC や Secure Endpoint Console から感染端末をネットワーク的に孤立させる操作。
  * **Local / Private Cloud 構成**: オンプレミス AMP Private Cloud サーバーとの連携要件。
* **AMP for Content Security (ESA & WSA)**:
  * **ESA Advanced Malware Protection (AMP)**: Incoming/Outgoing Mail Policy での File Reputation / File Analysis 有効化、File Size Threshold、Threat Grid 送信条件の設定。
  * **WSA Advanced Malware Protection (AMP)**: Group Access Policy での File Reputation / File Analysis 設定、Unpack / Prescan オプション。

### 2. ラボ試験で設定させられそうな内容

* **FMC における AMP for Networks ポリシーの構成**:
  * トラフィックルール例: HTTP/HTTPS/FTP トラフィックにおける可実行ファイル (`Executables: PE/ELF`) および Office ドキュメントの分析。
  * 特定のファイル拡張子（例: `.exe`, `.pdf`）に対する `Block Malware` + `Malware Cloud Lookup` 設定および Threat Grid への動的解析自動送信。
* **ESA における AMP メール ポリシーの構成**:
  * 全インバウンド メールに対して File Reputation 判定を行い、`Malicious` と判定された添付ファイルを含むメールを `Quarantine` へ隔離、または添付ファイルを削除して警告メッセージを付加。
  * `Unknown` 評価のファイルを Threat Grid Cloud へ自動送信する閾値（例: 最大 10MB）の設定。
* **WSA における AMP Web ポリシーの構成**:
  * 特定の Identification Profile / Access Policy (例: `Sales_Policy`) に対し、Web ダウンロード時の AMP 検査を有効化し、`Block Malware` を適用。

### 3. よくある設定ミス

* **FMC File Policy を Access Control Policy (ACP) に紐付け忘れる**: File Policy を作成しただけで、ACP ルールの `Inspection > File Policy` タブに適用せず、トラフィックが AMP 検査を素通りしてしまう。
* **SSL/TLS Decryption (SSLD) 未構成による暗号化トラフィックのスキップ**: HTTPS トラフィック内のファイルを AMP 検査させるには、FMC SSL Policy または WSA HTTPS Decryption が正しく構成されている必要があります。暗号化されたままではファイルヘッダーや SHA-256 が抽出できません。
* **AMP Cloud Region の誤設定**: FMC や ESA/WSA で AMP Cloud Region をデフォルト (North America) のままにし、ヨーロッパやアジアの特定環境で証明書エラーや接続不可に陥る。
* **ファイルサイズ閾値のミスマッチ**: サンドボックス送信上限（例: 10MB）を超えるファイルを検出した際、ポリシーで `Block` なのか `Pass` なのかを明示的に指定していない。

### 4. 試験で狙われやすい制限事項・注意点

* **Block Malware vs. Block Malware with Capacity**: `Block Malware` は容量制限なしでバッファ処理を試みますが、メモリ制限に達した場合にブロック漏れが発生する可能性があります。`Block Malware with Capacity` はバッファ溢れ時に安全に即座ブロックします。
* **Spero Analysis (機械学習解析) の制約**: Spero は Windows 32/64-bit PE ファイル（可実行形式）のみに対応し、PDF や Office ファイルには適用されません。

---

## 🛠 設定方法

各種プラットフォームにおける Cisco AMP の詳細な設定手順およびコンフィグ例です。

### 1. FMC / FTD (AMP for Networks) の構成手順

#### Step 1: AMP Cloud 登録の確認
FMC GUI にて `System > Integration > AMP` を開き、Cloud Region (`North America` / `Europe` / `Asia Pacific`) が正しく選択され、`Enable AMP for Networks` が有効化されていることを確認します。

#### Step 2: File Policy の作成
`Objects > Object Management > File Policies` を開き、`Add File Policy` をクリックします。
* **Policy Name**: `AMP_Network_Policy`
* **Rules タブ**:
  * Rule 1: Application `HTTP, FTP, SMB`, Categories `Executables (PE/ELF), Office Documents`, Action `Block Malware`, Checkboxes `Malware Cloud Lookup`, `Capacity: Block Malware with Capacity`, `Spero Analysis for MSOffice: Enabled`, `Dynamic Analysis (Threat Grid): Enabled`.

#### Step 3: Access Control Policy (ACP) への適用
`Policies > Access Control > Edit Policy` を開き、インスペクション対象ルールを選択します。
* **Inspection タブ**: `File Policy` に `AMP_Network_Policy` を指定し、`Save and Deploy` を実行します。

```bash
! --- FTD CLI での AMP 動作および設定確認 ---

! 1. FMC から投入された Snort プレファイル設定の確認
show running-config snort

! 2. AMP ファイル インスペクションの統計情報確認
show dynamic-analysis status
```

### 2. Cisco ESA (AMP for Content Security) の構成手順

#### Step 1: Security Services での AMP 有効化
ESA WebUI にて `Security Services > Advanced Malware Protection` を開きます。
* **Enable File Reputation**: チェックを入れる。
* **Enable File Analysis**: チェックを入れ、Cloud / Threat Grid Appliance 名を選択。
* **File Analysis Threshold**: 最大サイズ `10MB` に設定。

#### Step 2: Incoming Mail Policy での AMP 適用
`Mail Policies > Incoming Mail Policies` を開き、対象ポリシーの `Advanced Malware Protection` カラムをクリックします。
* **Advanced Malware Protection**: `Enable`
* **Action on Malicious Attachments**: `Drop Attachment` または `Quarantine to Policy Quarantine`
* **Custom Threat Notice**: `[WARNING] Malicious attachment detected and removed by Cisco AMP.` をメッセージ本文に追加。

### 3. Cisco WSA (AMP for Content Security) の構成手順

#### Step 1: Security Services での AMP 有効化
WSA WebUI にて `Security Services > Advanced Malware Protection` を開きます。
* **Enable AMP**: チェックを入れる。
* **AMP Server Settings**: Cloud Server `North America` を指定。

#### Step 2: Access Policy への適用
`Web Security Manager > Access Policies` を開き、対象ポリシー（例: `Global_Policy`）の `Security Services` を選択します。
* **Advanced Malware Protection**: `Enable`
* **File Reputation**: `Block Malicious Files`
* **File Analysis**: `Enable File Analysis for Unknown Files`

---

## 🔍 検証コマンド

Cisco AMP の動作確認およびトラブルシューティング用コマンド一覧です。

| 目的 | コマンド / 操作手順 |
| --- | --- |
| **FTD Snort AMP 統計** | <code>show dynamic-analysis status</code> |
| **FTD AMP ログ監視** | <code>expert</code> モードで <code>tail -f /ngfw/var/log/sf/sfc.log</code> |
| **FMC 事件追跡** | FMC GUI: <code>Analysis > Files > Network File Trajectory</code> |
| **ESA AMP ログ監視** | ESA CLI: <code>tail amp_logs</code> または <code>tail mail_logs</code> |
| **WSA AMP ログ監視** | WSA CLI: <code>tail amp_logs</code> または <code>tail prox_logs</code> |
| **Secure Endpoint 状態** | 端末 CLI にてサービス ステータスを確認 |

---

## 🚨 トラブルシュート

発生しやすい障害症状、原因、確認コマンド、および対処方法をまとめたトラブルシューティングガイドです。

| 症状 | 原因 | 確認コマンド | 対処方法 |
| --- | --- | --- | --- |
| **FMC から AMP Cloud へ接続できない** | FW で TCP 443 / 32137 がブロックされている、または DNS 解決失敗 | FMC CLI: <code>ping amp.cisco.com</code> | FW アウトバウンド規則で AMP Cloud への TCP 443/32137 通信を許可。 |
| **HTTPS 通信内のファイルが AMP で検知されない** | SSL Decryption Policy が未適用で、Snort が暗号化データとしてバイパスしている | FMC GUI: <code>Policies > SSL</code> | FMC で SSL Policy を構成し、対象 Web トラフィックを Decrypt-Resign させる。 |
| **ファイルが Threat Grid に送信されない** | ファイルサイズが上限（例: 10MB）を超えている、または非対応ファイル形式 | ESA/WSA CLI: <code>tail amp_logs</code> | ファイル解析設定で上限サイズを調整、または対象拡張子（.exe, .pdf, .docx等）を確認。 |
| **Retrospective Alert が FMC に届かない** | FMC と AMP Cloud 間の API ストリーミング接続の途絶 | FMC GUI: <code>System > Integration > AMP</code> | AMP Cloud の再登録（Deregister & Register）を実行し、セッションキーを更新。 |


## ⚠ 制限事項

Cisco AMP (Networks, Endpoints, Content Security) の運用における主な制限事項およびサポート範囲です。

### 1. サポートされない構成・ファイルタイプ

* **暗号化・パスワード保護ファイル**: 暗号化された ZIP アーカイブやパスワード保護された PDF/Office 文書は、復号鍵がない限り AMP Cloud および Threat Grid サンドボックスでの解凍・動的解析が不可能です（ポリシーにより `Block` または `Pass` を事前決定）。
* **非対応ファイル形式**: 動的解析 (Threat Grid) は、実行可能ファイル (`.exe`, `.dll`, `.elf`)、Office 文書 (`.doc`, `.xls`, `.ppt`, `.docx` 等)、PDF、アーカイブ (`.zip`, `.7z`, `.rar`) に制限されます。非対応の独自ファイルフォーマットはハッシュ照会のみ行われます。
* **巨大ファイルサイズ制限**: ネットワーク帯域およびバッファ制限のため、AMP インライン検査およびサンドボックスアップロードにはファイルサイズ上限（デフォルト 10MB、最大 100MB）が存在します。

### 2. バージョン依存・ライセンス依存

* **AMP for Networks ライセンス**: FMC / FTD にて `AMP for Networks` サブスクリプション ライセンスが必要です。
* **Threat Grid (Dynamic Analysis) ライセンス**: 独立した Threat Grid アプライアンス、または FMC/ESA/WSA にバンドルされた Threat Grid Cloud クライセンスが必要です。
* **AsyncOS バージョン要件**: ESA / WSA で最新の Threat Grid Cloud API および AMP 機能を使用するには、推奨 AsyncOS バージョン（ESA v13.x 以上、WSA v12.x 以上）へのアップデートが必要です。

---

## 🔄 他技術との関連

Cisco AMP と他セキュリティコンポーネントの連携および相互作用です。

* **SSL/TLS Decryption (FMC SSL Policy / WSA HTTPS Decryption)**:
  暗号化トラフィック (HTTPS) 内のマルウェアを AMP で検査するための不可欠な前提条件です。SSL ポリシーで復号（Decrypt - Resign）された平文データストリームに対してのみ、Snort / DVS エンジンは SHA-256 を抽出・照会できます。
* **Cisco ISE (Identity Services Engine) & pxGrid**:
  AMP for Endpoints または FMC で追跡型イベント（Retrospective Alert）や重大なマルウェア感染が検知された際、pxGrid または Rapid Threat Containment (RTC) を介して ISE へ通知され、対象端末の MAC/IP アドレスを自動的に Quarantine VLAN / SGT 20 へ孤立させます。
* **Cisco Threat Response (CTR / SecureX) / Cisco XDR**:
  FMC、ESA、WSA、および AMP for Endpoints のログと脅威インテリジェンスを一元化し、単一のダッシュボードでグローバルな調査（Investigate）およびダイレクト応答（Block Hash, Isolate Host）を可能にします。
* **Snort 3 / Firepower NGFW Access Control Policy**:
  AMP for Networks (File Policy) は Access Control Policy のレイヤー 7 ディープ パケット インスペクションとして動作し、Snort IPS ルールセットと並行してファイル ストリームを解析します。

---

## 🧩 比較表

Cisco AMP の各コンポーネントおよび解析手法の比較表です。

### 1. AMP 展開レイヤーの比較 (Networks vs. Endpoints vs. Content Security)

| 比較項目 | AMP for Networks (FTD/FMC) | AMP for Endpoints (Secure Endpoint) | AMP for Content Security (ESA/WSA) |
| --- | --- | --- | --- |
| **設置場所** | ネットワーク境界（NGFW/FTD） | エンドポイント OS（Windows/macOS/Linux） | メール/Web ゲートウェイ (ESA/WSA) |
| **主な機能** | インライン ファイル検出・遮断 | 端末内プロセスキール・隔離・オフライン AV | メッセージ/Web レスポンスの添付・DL 遮断 |
| **オフライン保護** | 不可 (インライン通信時のみ) | 可能 (Tetra AV / Cached Hashes) | 不可 (ゲートウェイ通過時のみ) |
| **プロセス軌跡** | ネットワーク間の伝播軌跡のみ | 端末内のプロセス/レジストリ軌跡 (Device Trajectory) | 伝送経路（Sender/Recipient/URL） |
| **分離機能** | ネットワーク通信の Drop | 端末の Complete Host Isolation | メールの隔離 (Policy Quarantine) |

### 2. 解析手法の比較 (Static Cloud Lookup vs. Spero vs. Dynamic Analysis)

| 解析手法 | 処理方式 | 対応ファイル形式 | 特徴・役割 |
| --- | --- | --- | --- |
| **SHA-256 Cloud Lookup** | クラウド DB 参照 | 全ファイル形式 | 1 秒未満の超高速判定。既知マルウェアの即座ブロック。 |
| **Spero Analysis** | 機械学習・構造解析 | Windows PE (.exe / .dll) | 実行形式ファイルの構造から未知の悪意パターンを判定。 |
| **Dynamic Analysis (Threat Grid)** | サンドボックス爆発解析 | PE, Office, PDF, ZIP 等 | 仮想マシンで実際に実行し、動作スコアで未知脅威を判定。 |

---

## 💡 ベストプラクティス

Cisco 推奨の設計・運用ベストプラクティスです。

1. **インライン ブロック アクションの最適化**:
   FMC File Policy において、`Block Malware` ではなく `Capacity: Block Malware with Capacity` を選択し、高負荷時でも未検査ファイルの通過を防止します。
2. **適切な除外設定（Exclusion Rules）の適用**:
   AMP for Endpoints の運用において、データベース サーバーやウイルス対策ソフトのフォルダ、バックアップ ツールに対するファイル/プロセス除外を正しく設定し、パフォーマンス低下や誤検知（False Positive）を防ぎます。
3. **SSL 復号の併用**:
   Web ダウンロードや E メールの約 80% 以上が TLS 暗号化されている現代の環境では、WSA や FTD の SSL 復号機能を併用して AMP インスペクションを確実に適用します。
4. **Threat Grid サンドボックス連携の最適化**:
   機密文書の社外送信を懸念する組織では、On-Premise Threat Grid Appliance を導入し、ファイルデータ本体を外部クラウドへ送信せずにオンプレミス内で動的解析を完了させます。


## 📝 ラボ学習・設定サンプル例

CCIE Security v6.1 ラボ試験レベルの実践的な設定演習サンプルを 10 個作成しました。各問題について問題背景・要件・省略のない設定例・検証方法を詳細に記載しています。

---

### サンプル 1: FMC における可実行ファイルおよび Office 文書向け AMP File Policy の構成

#### 問題
社内ネットワークからインターネット宛ての Web 通信 (HTTP) において、ダウンロー ドされる可実行ファイル (`Executables: PE/ELF`) および MS Office 文書を検査し、悪意のあるファイルをインラインで遮断し、未知のファイルを動的解析 (Threat Grid) へ送信する FMC File Policy を構築しなさい。

#### 要件
* Policy 名: `FMC_AMP_File_Policy`
* 可実行ファイルおよび Office 文書に対し、アクション `Block Malware` を設定すること。
* バッファ容量制限到達時にも未検査ファイルを通過させないため `Block Malware with Capacity` を有効化すること。
* 未知ファイルに対し `Malware Cloud Lookup` および `Dynamic Analysis (Threat Grid)` を有効化すること。

#### 設定例 (FMC GUI 設定手順)

1. **File Policy の作成**:
   * `Objects > Object Management > File Policies > Add File Policy`
   * Policy Name: `FMC_AMP_File_Policy`
2. **ルール 1 の追加 (Executables)**:
   * Click `Add Rule`
   * Application: `HTTP`
   * File Categories: `Executables (PE/ELF)`
   * Action: `Block Malware`
   * Checkboxes: `Malware Cloud Lookup` (Checked), `Capacity: Block Malware with Capacity` (Checked), `Dynamic Analysis` (Checked).
3. **ルール 2 の追加 (Office Documents)**:
   * Click `Add Rule`
   * Application: `HTTP`
   * File Categories: `Office Documents`
   * Action: `Block Malware`
   * Checkboxes: `Malware Cloud Lookup` (Checked), `Capacity: Block Malware with Capacity` (Checked), `Spero Analysis for MSOffice` (Checked), `Dynamic Analysis` (Checked).
4. `Save` をクリック。

#### 検証方法
1. クライアント PC からテスト用 EICAR 悪意ファイル (`.exe`) の HTTP ダウンロードを試行。
2. FTD 側で接続がリセット (RST) され、ダウンロードが遮断されることを確認。
3. FMC GUI にて `Analysis > Files > Malware Events` を開き、対象ファイル名、SHA-256、送信元/宛先 IP、判定 `Malicious` およびアクション `Block Malware` が記録されていることを確認。

---

### サンプル 2: FMC Access Control Policy (ACP) への File Policy および SSL 復号ポリシーの結合

#### 問題
FMC において、HTTPS トラフィック内に潜むマルウェアを AMP で正しく検出できるよう、SSL Decryption Policy を構成して Access Control Policy (ACP) に File Policy を適用しなさい。

#### 要件
* SSL Policy 名: `Decrypt_Web_SSL_Policy`
* ACP ルール名: `Inspect_Web_Traffic` (Any から Any への HTTP/HTTPS トラフィック)
* Inspection タブにて `FMC_AMP_File_Policy` を指定し、FTD デバイスへ Deploy すること。

#### 設定例

```bash
! --- FTD CLI での Snort プレファイル設定および SSL/File インスペクション確認 ---

! 1. FMC からデプロイされた Snort 構成の確認
show running-config snort

! 2. AMP ファイル インスペクションのリアルタイム統計
show dynamic-analysis status
```

* **FMC GUI 手順**:
  1. `Policies > SSL > Add SSL Policy` -> Name: `Decrypt_Web_SSL_Policy`
     * Rule 1: Action `Decrypt - Resign`, Category `Any`, Internal CA 証明書を指定。
  2. `Policies > Access Control > Corp_ACP`:
     * Advanced タブ -> `SSL Policy` に `Decrypt_Web_SSL_Policy` を指定。
     * ルール `Inspect_Web_Traffic` を編集 -> `Inspection` タブ -> `File Policy` に `FMC_AMP_File_Policy` を選択。
  3. `Save and Deploy` を実行。

#### 検証方法
1. クライアント PC より HTTPS 経由でテスト用悪意ファイルのダウンロードを試行。
2. FTD によって HTTPS トラフィックが復号され、AMP で SHA-256 が照会されてダウンロードがブロックされることを確認。

---

### サンプル 3: Cisco ESA インバウンド メール ポリシーにおける AMP & Policy Quarantine 構成

#### 問題
Cisco ESA において、インバウンド メールに含まれる添付ファイルに対し AMP File Reputation 判定を行い、悪意のある添付ファイルを含むメッセージを `Policy Quarantine` へ自動隔離するメール ポリシーを構成しなさい。

#### 要件
* Security Services にて `Advanced Malware Protection` を有効化すること。
* Incoming Mail Policy `Default Policy` の AMP 設定を有効にすること。
* マルウェア検知時のアクション: `Quarantine to Policy Quarantine` (Quarantine 名: `Malware_Quarantine`)。
* 未知の添付ファイル (最大 10MB) を Threat Grid Cloud へ自動送信すること。

#### 設定例 (ESA WebUI 手順)

1. **Security Services 設定**:
   * `Security Services > Advanced Malware Protection` -> `Edit Global Settings`
   * Enable File Reputation: `Checked`
   * Enable File Analysis: `Checked` (Cloud: `North America`)
   * File Analysis Upper Limit: `10M`
   * `Submit and Commit Changes`
2. **Incoming Mail Policy 設定**:
   * `Mail Policies > Incoming Mail Policies` -> `Default Policy` の `Advanced Malware Protection` カラムをクリック。
   * Select `Enable Advanced Malware Protection`
   * Action on Malicious Attachments: `Quarantine to Policy Quarantine` -> `Malware_Quarantine`
   * `Submit and Commit Changes`

#### 検証方法
1. 外部からテスト用悪意添付ファイルを含むメールを送信。
2. ESA CLI にて `tail mail_logs` を実行し、`AMP reputation check: Malicious` および `Quarantined to Malware_Quarantine` の出力ログを確認。

---

### サンプル 4: Cisco WSA Web アクセス ポリシーにおける AMP Malware Blocking 設定

#### 問題
Cisco WSA において、Web 経由でダウンロードされるファイルに対し AMP File Reputation 判定を実施し、悪意のあるファイルを即座にブロックするアクセス ポリシーを構成しなさい。

#### 要件
* Security Services にて `Advanced Malware Protection` を有効化すること。
* Access Policy `Global_Access_Policy` の Security Services で AMP を有効にすること。
* アクション: `Block Malicious Files`。

#### 設定例 (WSA CLI / WebUI 手順)

```bash
! --- WSA CLI での AMP ログ監視 ---
tail amp_logs
```

* **WSA WebUI 手順**:
  1. `Security Services > Advanced Malware Protection`:
     * Enable AMP: `Checked`
     * Submit and Commit.
  2. `Web Security Manager > Access Policies > Global_Access_Policy`:
     * `Security Services` カラムをクリック。
     * Advanced Malware Protection: `Enable`
     * File Reputation: `Block Malicious Files`
     * File Analysis: `Enable File Analysis for Unknown Files`
     * `Submit and Commit Changes`.

#### 検証方法
1. クライアント PC から WSA プロキシ経由で悪意のあるファイルのダウンロードを試行。
2. WSA により「Block - Advanced Malware Protection」の遮断画面が表示されることを確認。
3. WSA CLI `tail amp_logs` にて判定ログを検証。

---

### サンプル 5: Cisco Secure Endpoint (AMP for Endpoints) Custom Detection List (Blacklist) の適用

#### 問題
Cisco Secure Endpoint Console において、特定の悪意のあるハッシュ値 (`SHA-256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`) を登録した Custom Detection List を作成し、全 Windows 端末グループへ即座にブロックを適用しなさい。

#### 要件
* List 名: `Global_Block_List`
* Type: `Simple Custom Detection`
* 対象 Group: `Windows_Production_Group`

#### 設定例 (Secure Endpoint Console 手順)

1. **Custom Detection List の作成**:
   * `Management > Simple Custom Detections` -> `Add Collection`
   * Name: `Global_Block_List`
   * SHA-256: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`
   * `Save` をクリック。
2. **Policy への紐付け**:
   * `Management > Policies` -> Edit `Windows_Protect_Policy`
   * `Custom Detections` タブ -> `Simple Custom Detections` に `Global_Block_List` を追加。
   * `Save` し、対象 Group `Windows_Production_Group` にポリシーが適用されていることを確認。

#### 検証方法
1. 対象 Windows 端末上で、該当 SHA-256 を持つファイルを作成/コピー試行。
2. Secure Endpoint Connector が直ちにファイルを検知し、クアランティン隔離（Quarantine）を完了する通知ポップアップを表示することを確認。

---

### サンプル 6: FMC pxGrid 連携による AMP 感染端末の動的 Host Isolation 設定

#### 問題
AMP for Endpoints で重大なマルウェア（Critical Severity）が検出された際、ISE pxGrid 連携を介して該当端末の IP アドレスをネットワークから動的に隔離（Host Isolation）する構成を作成しなさい。

#### 要件
* FMC と ISE 間で pxGrid 連携が有効であること。
* FMC Correlation Policy `Block_Infected_Host` を作成し、Malware Event 発生時に ISE ANC (Adaptive Network Control) ポリシー `Quarantine` を適用すること。

#### 設定例 (FMC GUI 手順)

1. **Correlation Rule の作成**:
   * `Policies > Correlation > Rule Management > Create Rule`
   * Rule Name: `Critical_Malware_Detected`
   * Event: `a malware event occurs` -> `Severity is Critical`.
2. **Correlation Policy の構成と Remediation 割り当て**:
   * `Policies > Correlation > Policy Management > Add Policy`
   * Policy Name: `Block_Infected_Host`
   * Add Rule: `Critical_Malware_Detected`
   * Assign Response: `ISE ANC Policy: Quarantine`
   * Policy を `Active` に切り替えて Save。

#### 検証方法
1. エンドポイントでテスト用マルウェアを検出発生させる。
2. FMC が Correlation Event を生成し、ISE へ ANC Quarantine コマンドを発行。
3. ISE が RADIUS CoA をスイッへ送信し、該当端末のポートが Quarantine VLAN / SGT 20 へ移行することを確認。

---

### サンプル 7: FMC Network File Trajectory を用いた感染経路の分析と特定

#### 問題
FMC 管理画面を用いて、マルウェアファイル (`SHA-256: a1b2c3d4...`) がネットワーク内のどの送信元 IP からどの端末 IP へ拡散したかをトレースし、該当ファイルを追跡リストへ追加しなさい。

#### 要件
* `Analysis > Files > Network File Trajectory` 画面を使用すること。
* 該当ファイルを `Block List` (Custom Detection) へ直ちに追加すること。

#### 設定例 (FMC GUI 手順)

1. `Analysis > Files > Network File Trajectory` を開く。
2. 検索窓に SHA-256 ハッシュ値 `a1b2c3d4...` を入力して検索。
3. グラフィカル マップ上でファイルが `10.1.1.50` (Outside) から `192.168.10.105` (Inside) へ伝播した経路を確認。
4. ファイル ノードを右クリックし、`Add SHA256 to Block List` を選択して全 FTD へ自動適用。

#### 検証方法
1. `Objects > Object Management > Custom Security Intelligence > Custom List` にハッシュが登録されていることを確認。

---

### サンプル 8: オンプレミス Threat Grid Appliance と Cisco ESA / WSA の統合構成

#### 問題
インターネット非接続の保護環境において、Cisco ESA および WSA から抽出された未知のファイルを、オンプレミスで稼働する Threat Grid Appliance (`10.10.10.50`) へ送信して動的解析を実行させる設定を構成しなさい。

#### 要件
* Threat Grid Appliance IP: `10.10.10.50`
* API Key を作成し、ESA および WSA の File Analysis 設定に登録すること。

#### 設定例 (ESA / WSA WebUI 設定)

1. **Threat Grid Appliance 側**:
   * Threat Grid UI にて API Account を作成し、`API Key` を生成。
2. **ESA 側設定**:
   * `Security Services > Advanced Malware Protection` -> `Edit Global Settings`
   * File Analysis: `On-Premise Threat Grid Appliance` を選択。
   * Server IP: `10.10.10.50`, API Key: `tg_api_key_12345`
   * `Submit and Commit Changes`.
3. **WSA 側設定**:
   * `Security Services > Advanced Malware Protection` -> `Server Settings`
   * Analysis Server: `10.10.10.50`, API Key: `tg_api_key_12345`
   * `Submit and Commit Changes`.

#### 検証方法
1. ESA/WSA から未知の添付ファイルを送信。
2. Threat Grid Appliance UI (`10.10.10.50`) の `Analysis Runs` 画面にて、ESA/WSA からアップロードされたファイルが正常に爆発解析 (Detonation) されていることを確認。

---

### サンプル 9: FTD における Block Malware with Capacity およびメモリ制限チューニング

#### 問題
大量のファイル転送が発生する FTD 境界環境において、AMP インスペクション バッファが超過した場合でも未知のマルウェアが通過しないよう、`Block Malware with Capacity` を強制適用しなさい。

#### 要件
* File Policy 名: `High_Capacity_AMP_Policy`
* 全ルールのバッファ処理モードを `Block Malware with Capacity` に統一すること。

#### 設定例 (FMC GUI 手順)

1. `Objects > Object Management > File Policies > Edit High_Capacity_AMP_Policy`
2. 各ルールを編集:
   * Action: `Block Malware`
   * Checkbox: `Capacity: Block Malware with Capacity` に必ずチェックを入れる。
3. ACP を保存し、FTD へ Deploy。

#### 検証方法
1. FTD CLI エキスパートモードにて `tail -f /ngfw/var/log/sf/sfc.log` を監視。
2. 高負荷ファイル転送時に `Buffer full - Action taken: Block with Capacity` のログが出力され、通信が安全に遮断されることを確認。

---

### サンプル 10: マルチプラットフォーム（FTD + ESA + WSA + AMP Endpoint）クロス検索トラブルシューティング

#### 問題
ユーザーから「メール添付で受信したファイルが ESA を通過し、端末上で実行されたが、WSA 経由で C2 サーバーへ通信を試みている」との報告を受けた。全プラットフォームの AMP ログを系統的に分析し、初回の検知漏れ原因を特定して完全隔離を実施しなさい。

#### 要件
* ESA `mail_logs` / `amp_logs`、WSA `amp_logs`、FMC `Malware Events`、および Secure Endpoint Console を網羅的に調査すること。

#### 設定例 / トラブルシューティング手順

1. **Step 1 (ESA 調査)**:
   * ESA CLI `grep "malware_hash" mail_logs` を実行。初回照会時に `Disposition: Unknown` で通過したことを確認。
2. **Step 2 (Secure Endpoint 調査)**:
   * Secure Endpoint Console で `Device Trajectory` を開き、該当端末でファイルが実行され、子プロセスが `cmd.exe` を生成したことを特定。
3. **Step 3 (Threat Grid 解析結果の確認)**:
   * Threat Grid Console でハッシュを検索し、爆発解析完了後に `Score: 100 (Malicious)` へ更新されたことを確認。
4. **Step 4 (Retrospective アラートおよび隔離の実行)**:
   * Secure Endpoint Console から対象端末に対し `Start Host Isolation` を実行し、端末を隔離。
   * FMC Custom Detection List にハッシュを追加し、全 FTD で即座にブロック。

#### 検証方法
1. Secure Endpoint Console で対象端末が `Isolated` ステータスとなり、FTD/WSA で該当ハッシュの通信が完全に Block されることを確認。

---

## ❓ 想定試験問題

CCIE Security ラボ試験を想定した理解度確認問題です。

### 問題 1 (コンフィグ読解)
FMC の File Policy において、`Block Malware` と `Block Malware with Capacity` の動作の違いについて説明し、高負荷環境において後者を選択すべき技術的理由を述べよ。

* **解答・解説**: `Block Malware` はファイルストリームのバッファリングを行い、判定結果が `Malicious` であればブロックしますが、高負荷によりバッファ容量（メモリ制限）を超過した場合は安全のため未検査のままファイルを通過させる動作（Pass）になります。一方、`Block Malware with Capacity` はバッファ超過時にもファイルを通過させず即座にブロック（Block）します。高いセキュリティレベルが要求される環境では後者の適用が必須です。

### 問題 2 (トラブルシューティング)
FMC にて AMP for Networks File Policy を構成し Deploy したが、FTD を通過する HTTP ファイルダウンロードに対して一切 Malware Event が記録されない。考えられる原因を 3 つ挙げよ。

* **解答・解説**:
  1. Access Control Policy (ACP) の該当ルール内 `Inspection > File Policy` タブに File Policy が適用されていない。
  2. 通信が HTTPS (暗号化) であり、FMC 上で SSL Decryption Policy が構成されていないため、Snort がファイルヘッダーや SHA-256 を抽出できない。
  3. FMC と Cisco AMP Cloud 間の接続 (TCP 443/32137) がファイアウォール等で拒否されている。

### 問題 3 (Design)
インフラ内のインター ネット非接続（エアギャップ）環境において、Cisco ESA / WSA および FTD から未知ファイルの動的解析を実施したい。どのようなコンポーネント構成をとるべきか述べよ。

* **解答・解説**: オンプレミス版の Threat Grid Appliance をデータセンター内に配置します。ESA、WSA、および FMC の File Analysis 設定において、クラウド（North America等）ではなくオンプレミス Threat Grid Appliance の IP アドレスと API Key を登録することで、外部インターネットへファイルデータを送信することなく、ローカルサンドボックス内で安全に動的爆発解析を完了できます。

### 問題 4 (実装)
Cisco Secure Endpoint (AMP for Endpoints) において、特定の業務用社内ツールが誤ってマルウェアとして隔離されてしまった。影響を即座に制限しつつ、再発を防止するための構成手順を述べよ。

* **解答・解説**:
  1. Secure Endpoint Console の `Management > Exclusions` にて、該当アプリケーションのパスまたは SHA-256 ハッシュを `Process Exclusion` または `Custom Detection Exclusion` として登録します。
  2. ポリシーを更新して対象グループへ即座に適用します。
  3. 既にクアランティン（隔離）されたファイルについては、Console の `Events` 画面から `Restore Quarantined File` を実行して元の端末パスへ復元します。

### 問題 5 (コンフィグ読解)
Cisco ESA において、添付ファイルの AMP 処理順序と、ウイルス対策（Sophos/McAfee）処理順序の関係について説明せよ。

* **解答・解説**: ESA のメールパイプラインにおいて、従来のアンチウイルス（Sophos/McAfee）スキャンが AMP (Advanced Malware Protection) より先に実行されます。既知のウイルスがアンチウイルスエンジンで検知・ドロップされた場合、不要な AMP Cloud 照会や Threat Grid 送信が発生しないため、処理リソースと帯域が最適化されます。

---

## 🔗 参考リソース

Cisco 公式のドキュメントおよび技術資料一覧です。

* [Cisco Secure Endpoint (AMP for Endpoints) User Guide](https://www.cisco.com/c/en/us/support/security/amp-endpoints/products-installation-and-configuration-guides-list.html)
* [Cisco Secure Firewall Management Center Configuration Guide - File Policies and AMP](https://www.cisco.com/c/en/us/td/docs/security/firepower/700/configuration/guide/fpmc-config-guide-v70.html)
* [Cisco Secure Email Gateway (ESA) User Guide - Advanced Malware Protection](https://www.cisco.com/c/en/us/support/security/email-security-appliance/products-user-guide-list.html)
* [Cisco Secure Web Appliance (WSA) User Guide - Advanced Malware Protection](https://www.cisco.com/c/en/us/support/security/web-security-appliance/products-user-guide-list.html)
* [Cisco Live - BRKSEC-2030: Advanced Malware Protection (AMP) Deep Dive](https://www.ciscolive.com/)
* [Cisco Live - BRKSEC-3008: Malware Analysis with Threat Grid](https://www.ciscolive.com/)

---

## 📝 **補足（Notes）**

* **ハッシュ計算の最適化**: SHA-256 はストリーミング処理でリアルタイム計算されるため、ネットワーク転送への影響は軽微ですが、巨大ファイルの場合はメモリ制限に注意してください。
* **Retrospective Alert のログ同期**: FMC と Secure Endpoint Console 間で Retrospective Alert が連動するよう、eStreamer や SecureX/CTR のインテグレーションを事前完了させておくことが推奨されます。


