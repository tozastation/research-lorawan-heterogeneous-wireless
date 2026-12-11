# research-lorawan-heterogeneous-wireless

公立はこだて未来大学 稲村浩研究室（学部卒論・情報処理学会第82回全国大会・DICOMO 2020）で取り組んだ、**LoRaWAN と BLE の異種無線を用いた自律グループ化・消費電力平準化**に関する研究の親リポジトリ。4 つのサブモジュールと発表論文 PDF・可視化アセットを束ねる。

## リポジトリ構成

| パス | 役割 |
|---|---|
| `research_lorawan_network/` | 学部卒論・第82回全国大会：Arduino 実機計測、PlantUML プロトコル図、卒論 TeX/PDF、発表スライド、ns-3.30.1 アーカイブ |
| `ns3-tarako-module/` | ns-3 自作 C++ モジュール本体（`src/tarako/` にリンク）。ノード状態管理、ペイロード直列化、GL 交代・集約ロジック、トレーサ、単体テスト |
| `ns3-tarako-scratch/` | ns-3 実行シナリオ（`scratch/` にリンク）。`only_lorawan`（従来方式）、`heterogeneous_wireless`（提案方式・CLI 対応）、東浦町 CSV |
| `simulate-lorawan/` | macOS ネイティブ実行環境・Vagrant・`uv` Python/Jupyter 分析・トポロジ/衝突可視化・DICOMO 2020 論文・コード査読レポート |
| `papers/` | 情報処理学会（IPSJ）発表論文 PDF（全国大会・DICOMO 2020） |
| `assets/` | 親 README 用の可視化アセット（`topology_collision.gif`） |

データの流れ：`research_lorawan_network`（設計・実測値）→ `ns3-tarako-module`（C++ 実装）→ `ns3-tarako-scratch`（シミュレーション実行）→ `simulate-lorawan`（集計・可視化・レポート）。

## ビルド・テスト・実行（macOS ネイティブ環境）

### 1. 初期セットアップ

```bash
./simulate-lorawan/scripts/setup_mac.sh
```

以下を一括で構築する：
- `research_lorawan_network/simulator/ns-allinone-3.30.1.tar.bz2` を `simulate-lorawan/ns-3.30.1/` へ展開
- `signetlabdei/lorawan` (`v0.3.0`) を `src/lorawan` へ clone
- `ns3-tarako-module` → `src/tarako`、`ns3-tarako-scratch` → `scratch` へシンボリックリンク
- macOS の `VERSION` / `<version>` 衝突回避、`waf configure` / `waf build`、`uv sync`

### 2. ビルドと単体テスト

`simulate-lorawan/ns-3.30.1/` 配下で実行する。

```bash
# ビルド
python3 ./waf build -j"$(sysctl -n hw.ncpu)"

# 単体テスト（TestSuite tarako：8 ケース）
python3 ./test.py -s tarako
```

### 3. シミュレーション実行

`simulate-lorawan/ns-3.30.1/` 配下で実行する。`heterogeneous_wireless` は `ns3::CommandLine` で条件を切り替えられる（リコンパイル不要）。

```bash
# 提案方式（平準化つきグループ化・4時間）
python3 ./waf --run "scratch/heterogeneous_wireless/heterogeneous_wireless \
  --grouping=true --equalization=true --hours=4 --outputDir=/tmp/tarako_out"

# 単純グループ化（GL 固定）
python3 ./waf --run "scratch/heterogeneous_wireless/heterogeneous_wireless \
  --grouping=true --equalization=false --hours=4 --outputDir=/tmp/tarako_out"

# 従来方式（LoRaWAN 単独）
python3 ./waf --run "scratch/heterogeneous_wireless/heterogeneous_wireless \
  --grouping=false --hours=4 --outputDir=/tmp/tarako_out"
# または
python3 ./waf --run "scratch/only_lorawan/only_lorawan"
```

主な CLI 引数：`--grouping`, `--pairing`, `--equalization`, `--hours`, `--mapFile`, `--pairFile`, `--outputDir`。

### 4. トポロジ・衝突アニメーション生成

`simulate-lorawan/` 配下で実行する。

```bash
uv run python scripts/animate_topology.py \
  --dir <シミュレーションCSV出力ディレクトリ> \
  --out <出力HTMLパス> \
  --gif <出力GIFパス> \
  --fps 2
```

GIF を更新した場合は、`simulate-lorawan/img/topology_collision.gif` と親リポジトリ `assets/topology_collision.gif` の整合を保つこと。

## 設計・実装上の制約と注意点

- **BLE の代用モデルと電力係数**：ns-3.30.1 に標準 BLE モジュールがないため、近距離無線は IEEE 802.15.4（`LrWpanNetDevice`）で代用している。BLE 消費電力の計算は `TarakoConst::BLE_TX_ENERGY_PER_PACKET` / `BLE_RX_ENERGY_PER_PACKET` および `CalcBleEnergy` / `CalcTotalNodeEnergy` に統一すること（数値を各所へ直書きしない）。
- **非 POD 構造体の直列化**：`TarakoGroupLeaderPayload` 等は `std::vector` を含むため `memcpy` によるパケット化・復元は禁止（二重解放でクラッシュする）。必ず `ns3-tarako-module/model/group_node.cc` の明示的シリアライズ／デシリアライズ関数を使う。
- **macOS ビルド固有の回避策**：大文字小文字を区別しない APFS では ns-3 の `VERSION` ファイルが C++ 標準 `<version>` ヘッダと衝突するため、`NS3_VERSION` / `LORAWAN_VERSION` へリネームして運用している。`waf configure` を再実行する場合は `CXXFLAGS="-isystem $(xcrun --show-sdk-path)/usr/include/c++/v1"` と `--disable-werror --disable-python` を付けること。
- **CSV パース**：東浦町データ（`test_copy.csv`, `grouping.csv`）はヘッダなし・LF/CRLF 混在があり得る。先頭行（`GS002` および `GS003,GS025`）が欠落しないよう、`Csv::getCsv` / `GetGarbageBox` / `GetPairGarbageBox` の仕様を維持する。
- **既知の残存課題**：全 GM の `t = 60.0s` 同時起動および GL 交代ダウンリンクの同時連射による BLE 衝突（GL 不在）が未解消。プロトコル改善を行う際は `simulate-lorawan/docs/code_review_and_refactoring.md` のベースライン結果と比較検証する。

## 作業・Git 運用ルール

- **テスト必須**：`ns3-tarako-module` のロジックを変更したら、`ns3-tarako-module/test/tarako-test-suite.cc` に単体テストを追加・更新し、`python3 ./test.py -s tarako` の全 PASS を確認する。
- **サブモジュール更新手順**：サブモジュール内を変更した場合は、先に各サブモジュールでコミット（・必要に応じプッシュ）を行い、その後に親リポジトリでサブモジュールポインタを更新する。
- **成果物・生成物の扱い**：`simulate-lorawan/ns-3.30.1/`、`.venv/`、一時 CSV/HTML 出力はコミットしない。
- **論文結果と追検証結果の区別**：学部卒論・第82回全国大会・DICOMO 2020 の当時数値は歴史的記録として保持し、2026 年以降のバグ修正・追検証の数値と混同しない。
- **著作権表示の保護**：`papers/` 配下の PDF は情報処理学会（IPSJ）に著作権が帰属する。`README.md` 内の著作権注記を削除・改変しない。
- **記述スタイル**：ドキュメント・解説は日本語、コミットメッセージは既存の履歴に合わせて英語の Conventional Commits 形式（`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`）を使う。
