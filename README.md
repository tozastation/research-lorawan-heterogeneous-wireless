# 高集積センサネットワークにおける異種無線（LoRaWAN / BLE）を用いた電力効率化の研究

公立はこだて未来大学 稲村浩研究室（学部卒業研究〜大学院 DICOMO 2020）で取り組んだ、**LoRaWAN と BLE を組み合わせた自律グループ化による無線センサネットワーク（WSN）の消費電力効率化・平準化**に関する研究の親リポジトリです。

4つの関連リポジトリを `git submodule` で束ね、論文 PDF・アーキテクチャ・実験結果をこのリポジトリから一望できるようにしています。

---

## 研究背景・アブストラクト（Abstract）

IoT の基盤となる無線センサネットワーク（WSN: Wireless Sensor Network）では、センサデバイスがバッテリー駆動を前提としているため、**省電力化**と**電源管理（バッテリー交換）の運用コスト削減**が重要な課題となっています。

広域カバレッジと低消費電力を両立する LPWA 規格のひとつである **LoRaWAN** は、免許不要帯域とスター型トポロジにより低コストに導入できる一方、都市部などの高密度環境でデバイス数が増加すると、**メッセージ衝突によるパケット到達率の低下**および**再送に伴う消費電力増加**というスケーラビリティの課題を抱えています。

先行研究では、センサノードをグループ化して代表ノードがデータを集約・代理送信する手法が提案されていましたが、実運用に向けて以下の課題が残っていました。

- **仕様上の制約**：LoRaWAN の仕様上、センサノード間の直接通信が困難である。
- **運用・管理コスト**：グループ編成時にネットワークサーバへ全ノードの物理的位置を手動登録する必要があり、動的な増減に対応できない。
- **負荷集中**：長距離通信（LoRaWAN）が代表ノードに集中し、代表ノードのみ早期にバッテリー切れを起こす。

そこで本研究では、**既存の通信規格（LoRaWAN / BLE）のプロトコルを変更せず**、市販モジュールでも実現可能な**異種無線の使い分け（近距離：BLE／長距離：LoRaWAN）による自律グループ構成手法**および**代表ノードの動的交代による消費電力平準化手法**を提案しました。まず実機での消費電力実測と消費電力モデル式により省電力効果の成立条件を検証し、続いて愛知県東浦町のゴミステーション配置の実データを用いた **ns-3 シミュレーション**により、スマートゴミ箱の IoT 化シナリオにおける消費電力削減効果およびバッテリー交換周期の延伸効果を評価しました。

---

## 研究の全体像

```mermaid
flowchart TB
    subgraph Problem["背景・課題"]
        P1["都市部など高密度な WSN で<br/>LoRaWAN の衝突・再送が増加"]
        P2["既存グループ化研究の課題<br/>① ノード間直接通信が未対応<br/>② 位置の手動登録が必要<br/>③ 代表ノードに電力負荷集中"]
    end

    subgraph Proposal["提案方式（既存規格を変更せず実現）"]
        A1["異種無線の使い分け<br/>近距離: BLE / 長距離: LoRaWAN"]
        A2["起動時の自律グループ構成<br/>BLE アドバタイズ/スキャン + RSSI"]
        A3["GL の動的交代による電力平準化<br/>通信回数から残バッテリーを推定"]
    end

    subgraph Eval["2段階の検証"]
        E1["① 実機電力実測 & モデル式<br/>(卒論・情報処理学会 第82回全国大会)<br/>距離 3.5 km / 1台あたり 89〜112 mW 削減見込"]
        E2["② 実環境データ ns-3 シミュレーション<br/>(DICOMO 2020 / 愛知県東浦町ゴミ箱)<br/>全体電力 47% 削減 / 交換周期 21日 → 43日"]
    end

    Problem --> Proposal --> Eval
```

### 提案ネットワーク構成

```mermaid
graph LR
    subgraph Group["スマートゴミ箱グループ (各3ノード)"]
        GM1["GM (燃えるゴミ)<br/>BLE"]
        GM2["GM (燃えないゴミ)<br/>BLE"]
        GL["GL (資源ごみ / 代表)<br/>BLE + LoRaWAN"]
        GM1 -- "BLE" --> GL
        GM2 -- "BLE" --> GL
    end

    GL -- "LoRaWAN<br/>(集約データ代理送信)" --> GW["LoRaWAN Gateway"]
    GW --> NS["Network Server"]
    NS --> AP["Application Server<br/>(グループ構成・通知)"]
    NS --> DS["Data Store"]
```

---

## 主な成果サマリー

| フェーズ | 評価手法 | 主な結果 |
|---|---|---|
| **学部卒論・第82回全国大会**（2020年2〜3月） | 実機電力実測（Arduino Uno R3 + LoRaWAN Shield / 距離 3.5 km・DR2/SF10）＋消費電力モデル式 | グループ内ノード数 $N=2$ の時点で従来方式より省電力となることを実証。1送信/分あたり **1台あたり約 89〜112 mW の削減見込み** |
| **DICOMO 2020**（2020年6月） | ns-3 シミュレーション（愛知県東浦町のゴミステーション実データ / 32ノード・10分周期） | ・**単純グループ化**：全体消費電力を **5.369 W → 2.54 W（47% 削減）**<br>・**平準化つきグループ化**：消費電力のばらつき（標準偏差）を大幅抑制し、4100 mAh バッテリー換算で全ノード稼働日数を **21日 → 43日（約2倍）** に延伸 |

> 今後の課題：GL 交代通知に伴う BLE ダウンリンク増加による衝突（BLE パケット到達率 71〜75%）を解消するための、グループ内 BLE 通信タイミング制御。

---

## 2026年 追検証：macOS 再現環境・コード査読・可視化

当時の Vagrant（Ubuntu 18.04）環境を **macOS（Apple Silicon）ネイティブ**で再構築し、単体テスト追加・関数化によるコード査読および時系列イベントログによるトポロジ・衝突可視化を行いました。

### クイックリンク（査読・テスト・再現・可視化）

| 資料・ツール | リンク | 内容 |
|---|---|---|
| **査読・改善差分レポート** | [`simulate-lorawan/docs/code_review_and_refactoring.md`](https://github.com/tozastation/simulate-lorawan/blob/master/docs/code_review_and_refactoring.md) | 査読で見つかった 11 件の課題（Before/After 差分）、単体テスト一覧、3 方式追検証結果 |
| **単体テスト（8 ケース）** | [`ns3-tarako-module/test/tarako-test-suite.cc`](https://github.com/tozastation/ns3-tarako-module/blob/master/test/tarako-test-suite.cc) | CSV パース、ペイロード直列化、電力計算、GL 集約・交代ロジックのユニットテスト |
| **CLI 対応シナリオ** | [`ns3-tarako-scratch/heterogeneous_wireless/heterogeneous_wireless.cc`](https://github.com/tozastation/ns3-tarako-scratch/blob/master/heterogeneous_wireless/heterogeneous_wireless.cc) | `--grouping` / `--equalization` / `--hours` 等を CLI 引数で切替可能＋イベントログ出力 |
| **macOS セットアップ** | [`simulate-lorawan/scripts/setup_mac.sh`](https://github.com/tozastation/simulate-lorawan/blob/master/scripts/setup_mac.sh) | ns-3.30.1 + `lorawan v0.3.0` + `tarako` + `uv` Jupyter 環境の一括構築 |
| **可視化スクリプト** | [`simulate-lorawan/scripts/animate_topology.py`](https://github.com/tozastation/simulate-lorawan/blob/master/scripts/animate_topology.py) | イベントログからインタラクティブ HTML および README 用 GIF を生成 |

### トポロジ・GL 交代・BLE 衝突の可視化（4時間・平準化あり）

修正後の追検証でも、**単純グループ化で約 68% の消費電力削減**・**平準化による標準偏差の半減（`0.0888 → 0.0390`）**という省電力・平準化効果は維持されました。一方で、イベントログの可視化により、全 GM の同時起動（`t = 60s`）と GL 交代ダウンリンク連射に伴う BLE 衝突（赤 `×`・損失率 59.0%）で稼働 GL 数が減少する様子が明確に確認できます。

![トポロジ・GL交代・BLE衝突のアニメーション](assets/topology_collision.gif)

---

## 発表論文 PDF（`papers/`）

- **情報処理学会 第82回全国大会（2020年3月）**
  - 戸澤 涼, 稲村 浩, 中村 嘉隆: 『高集積センサネットワークにおける異種無線を用いた電力効率化の検討』, 情報処理学会第82回全国大会講演論文集, 1V-08, pp.3-97–3-98 (2020)
  - PDF：[`papers/IPSJ-Z82-1V-08.pdf`](papers/IPSJ-Z82-1V-08.pdf)
- **マルチメディア、分散、協調とモバイル（DICOMO 2020）シンポジウム（2020年6月）**
  - 戸澤 涼, 稲村 浩, 中村 嘉隆: 『異種無線による電力効率化のためのノードのグループ構成手法のシミュレーション』, DICOMO 2020 シンポジウム論文集, Vol.2020, pp.221–228 (2020)
  - PDF：[`papers/IPSJ-DICOMO2020035.pdf`](papers/IPSJ-DICOMO2020035.pdf)

> **著作権に関する注記（情報処理学会著作権規程に基づく表示）**  
> 本リポジトリに掲載している上記2本の論文 PDF の著作権は情報処理学会に帰属します。本著作物は著作権者である情報処理学会の許可のもとに掲載するものです。ご利用に当たっては著作権法ならびに情報処理学会倫理綱領に従うことをお願いいたします。  
> *Notice for the use of this material: The copyright of this material is retained by the Information Processing Society of Japan (IPSJ). This material is published on this web site with the agreement of the author(s) and the IPSJ. Please be complied with Copyright Law of Japan and the Code of Ethics of the IPSJ if any users wish to reproduce, make derivative work, distribute or make available to the public any part or whole thereof.*

---

## リポジトリ構成（Submodules）

```mermaid
flowchart LR
    B4["research_lorawan_network<br/>学部卒論・実機実測・全国大会"]
    MOD["ns3-tarako-module<br/>ns-3 C++モジュール (src/tarako)"]
    SCR["ns3-tarako-scratch<br/>ns-3 実験シナリオ & CSVログ (scratch)"]
    SIM["simulate-lorawan<br/>Vagrant環境・Jupyter分析・DICOMO論文"]

    B4 -. "プロトコル設計・実測値" .-> MOD
    MOD --> SCR
    SCR -- "シミュレーションログ" --> SIM
```

| ディレクトリ | 時期 | 役割・中身 |
|---|---|---|
| [`research_lorawan_network`](./research_lorawan_network) | 2019/11 〜 2020/02 | **学部卒論・全国大会**：Arduino 実機計測、PlantUML プロトコル図、卒論本文・発表スライド |
| [`simulate-lorawan`](./simulate-lorawan) | 2020/04 〜 2026 | **DICOMO 2020 環境・分析・論文・査読**：macOS / Vagrant 実行環境、Jupyter 分析、トポロジ可視化、査読レポート |
| [`ns3-tarako-module`](./ns3-tarako-module) | 2020/04 〜 2026 | **ns-3 自作モジュール本体（C++）**：`src/tarako/` に置くグループ化・GL交代・トレーサ実装・単体テスト |
| [`ns3-tarako-scratch`](./ns3-tarako-scratch) | 2020/04 〜 2026 | **ns-3 実行シナリオ＆ログ**：`scratch/` に置く従来方式／提案方式の CLI 対応実験スクリプトと出力 CSV |

---

## クローン方法

```bash
git clone --recursive https://github.com/tozastation/research-lorawan-heterogeneous-wireless.git
```

既にクローン済みの場合は以下でサブモジュールを取得・更新できます。

```bash
git submodule update --init --recursive
```
