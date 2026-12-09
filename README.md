# 高集積センサネットワークにおける異種無線（LoRaWAN / BLE）を用いた電力効率化の研究

公立はこだて未来大学 稲村浩研究室（学部卒業研究〜大学院 DICOMO 2020）で取り組んだ、**LoRaWAN と BLE を組み合わせた自律グループ化による無線センサネットワーク（WSN）の消費電力効率化・平準化**に関する研究リポジトリ群を `git submodule` でまとめた親リポジトリです。

## 研究概要

バッテリー駆動の IoT センサネットワークにおいて、広域・省電力通信規格である **LoRaWAN** は都市部などの高密度環境でパケット衝突による到達率低下・再送による消費電力増加（スケーラビリティの課題）が生じます。

本研究では、既存の通信規格（LoRaWAN / BLE）のプロトコルを変更せずに以下を実現する方式を提案し、**実機による電力実測**と **ns-3 を用いた実環境シミュレーション**の両面から評価しました。

1. **異種無線の使い分け**：近距離（ノード間）は BLE、長距離（ゲートウェイ向け）は LoRaWAN を使用し、グループリーダー（GL）がメンバー（GM）のデータを集約・代理送信することで長距離通信回数を削減。
2. **自律的なグループ構成**：起動時に BLE のアドバタイズ／スキャンで周囲ノードの固有 ID・RSSI を収集し、位置情報の手動登録なしで動的にグループを編成。
3. **消費電力の平準化**：各ノードの通信回数からバッテリー残量を推定し、GL を動的に交代させることで特定ノードの早期バッテリー切れを防止。

## リポジトリ構成（Submodules）

| ディレクトリ | 時期 | 役割 |
|---|---|---|
| [`research_lorawan_network`](./research_lorawan_network) | 2019/11 〜 2020/02 | **学部卒論・情報処理学会全国大会**：Arduino 実機による消費電力実測、プロトコル設計（PlantUML）、卒論・発表スライド・全国大会原稿 |
| [`simulate-lorawan`](./simulate-lorawan) | 2020/04 〜 2020/05 | **DICOMO 2020 親環境・分析・論文**：Vagrant + ns-3 環境構築、愛知県東浦町オープンデータを用いた分析・可視化（Jupyter Notebook）、DICOMO 論文 |
| [`ns3-tarako-module`](./ns3-tarako-module) | 2020/04 〜 2020/05 | **ns-3 自作モジュール本体（C++）**：`src/tarako/` に配置するライブラリ側（グループ化ロジック、GL/GM 状態管理、電力・パケットトレーサ） |
| [`ns3-tarako-scratch`](./ns3-tarako-scratch) | 2020/04 〜 2020/05 | **ns-3 実行シナリオ＆ログ**：`scratch/` に配置する実行側（従来 LoRaWAN 単独 vs 異種無線グループ化の実験コード・出力 CSV） |

## 論文・発表実績

- **卒業論文（2020年2月・公立はこだて未来大学）**
  - 『高集積センサネットワークにおける異種無線を用いた電力効率化の研究』
  - 本文・要旨・発表スライド：`research_lorawan_network/thesis/bachelor/` および `research_lorawan_network/presentation/`
- **情報処理学会 第82回全国大会（2020年3月）**
  - 戸澤 涼, 稲村 浩, 中村 嘉隆: 『高集積センサネットワークにおける異種無線を用いた電力効率化の検討』, 情報処理学会第82回全国大会講演論文集
  - 原稿：`research_lorawan_network/thesis/bachelor/graduate/A_Study_on_Energy_Efficiency_in_Dense_Wireless_Sensor_Network/Academic_Conference/全国大会2020/`
- **マルチメディア、分散、協調とモバイル（DICOMO 2020）シンポジウム（2020年6月）**
  - 戸澤 涼, 稲村 浩, 中村 嘉隆: 『異種無線による電力効率化のためのノードのグループ構成手法のシミュレーション』, DICOMO 2020 シンポジウム論文集, Vol.2020, pp.221-228
  - 原稿：`simulate-lorawan/dicomo2020/`

## クローン方法

```bash
git clone --recursive https://github.com/tozastation/research-lorawan-heterogeneous-wireless.git
```

既にクローン済みの場合は以下でサブモジュールを取得できます。

```bash
git submodule update --init --recursive
```
