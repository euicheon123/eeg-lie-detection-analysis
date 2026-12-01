# 脳波・ポリグラフによる嘘検出モデルの解析コード（KAIST, 2024）

KAIST（韓国科学技術院）脳認知科学科 Decision Brain Dynamics Laboratory の研究インターン（BCIチーム）として担当した解析のコードです。比較質問法（CQT）を使った模擬犯罪実験で記録された脳波とポリグラフ信号（皮膚電気活動・脈波・呼吸）から、嘘をついた参加者と真実を話した参加者を分類するモデルを作り、評価方法（データの分け方）を比較しました。

## このリポジトリについて

- 研究室の研究のため、実験データ、学習済みモデル、結果を含むノートブックの出力は含めていません。研究室の了承を得て、出力を削除したコードだけを公開しています。
- データがないため、このままでは実行できません。ファイルパスは作業時の環境のままです。
- 作業時のリポジトリ（2024年7月〜9月、33コミット）は、出力に研究室データの情報を含むため非公開にしています。

## 担当範囲

- 実験の設計とデータ収集は研究室によるものです。
- 解析の設計と実行を担当しました。コードの大部分は生成AIに指示して書かせ、内容を私が確認・修正しています。

## 処理の流れとファイル

### 1. 前処理

| ファイル | 内容 |
| --- | --- |
| `Preprocess.ipynb` | MNE-Pythonで脳波を前処理（フィルタ、ICA、平均参照）し、行動ログをもとに質問・回答ごとの試行に切り出して参加者別に保存 |
| `PolyDataCombine.ipynb` | ポリグラフ信号の質問区間と回答区間をつなげて、1つのデータにまとめる |
| `DataTransition.ipynb` | まとめて保存したデータを、試行ごとの個別ファイルに分ける |
| `DataMix.ipynb` | 試行ファイルをランダムに選び、学習用と、別に取っておくテスト用のフォルダに分ける |
| `CheckDataLength.ipynb` | 試行ごとの長さを確認し、離散ウェーブレット変換（DWT）をかけて正規化した学習用配列を作る |

### 2. 特徴とデータ拡張

| ファイル | 内容 |
| --- | --- |
| `OSW.ipynb` | 重なりのあるスライディング窓（Overlapping Sliding Window）で試行を切り分け、学習データを増やす |
| `TryHHT.ipynb` | ヒルベルト・ファン変換（経験的モード分解）を試した探索的な解析 |

### 3. 脳波のモデル

| ファイル | 内容 |
| --- | --- |
| `SimpleModel.ipynb` | DWT特徴に対する全結合のベースラインモデル |
| `EEGNet.ipynb` | EEGNet（原著の構成）による分類 |
| `SimpleEEGNet.ipynb` | EEGNetの改変版。クラス重み付きの損失と交差検証 |
| `RevisedEEGNet.ipynb` | EEGNetの改変版。参加者ごとのデータ管理と混同行列による評価 |
| `OSW-EEGNet.ipynb`, `OSW-EEGNet-Fold .ipynb`, `OSW-EEGNet-fold_2.ipynb` | スライディング窓で増やしたデータでEEGNetを学習し、交差検証で評価（`fold_2`はFocal Lossを使用） |
| `OSW-EEGNet_fold_3.ipynb` | 同じ試行から作った窓を同じ分割にまとめる GroupKFold で評価した改良版 |
| `LSTM-NCP.ipynb` | DWT特徴に対する CNN + LSTM の分類器 |

### 4. 学習と評価方法の確認

| ファイル | 内容 |
| --- | --- |
| `AddValidationLoss.ipynb`, `AddValidationLoss2.ipynb` | 検証損失を見ながらの学習（クラス重み、学習率の自動調整、早期終了） |
| `MoreRigorousValidation.ipynb` | 交差検証と早期終了による、より厳密な検証 |
| `LieDetection.ipynb` | 参加者IDを取り出し、テストに使う参加者をランダムに選んで分割する処理 |
| `RevisedModelTest.ipynb`, `TEST_SimpleModel.ipynb`, `test_osw_eegnet.ipynb` | 保存した学習済みモデルを、別に取っておいたデータでテスト |

### 5. 脳波 + ポリグラフ

| ファイル | 内容 |
| --- | --- |
| `EEG_POLY.ipynb` | 脳波（EEGNet）とポリグラフ（PolygraphNet）を組み合わせたアンサンブルを、ファイル単位の分割（GroupKFold）で学習・評価 |
| `EEG_POLY_TEST.ipynb` | 上のアンサンブルモデルのテスト |
| `뇌파+폴리그래프 분석.ipynb` | 前処理から検証までを1つにまとめたノートブック（韓国語のコメントを含む）。脳波のEEGNetと、ポリグラフの比較質問への反応との距離（DTW）を使ったロジスティック回帰を、参加者単位の分割で評価 |

## 使用技術

Python, PyTorch, scikit-learn, MNE-Python, NumPy, pandas, PyWavelets, PyEMD, fastdtw
