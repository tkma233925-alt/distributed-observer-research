# 修士論文 本体

- 元原稿：日本語版（2026-10-19）と IEICE 英語版 `sensornetwork_update.tex`（2026-10-23）
- 体裁：`ssithesis.sty`（`../ガイドライン/thesis_format_guide.md` 参照）
- コンパイル：XeLaTeX（`latexmk -xelatex main.tex`）。Overleaf では「コンパイラ：XeLaTeX」を選ぶ
- `main.pdf` はこのソースからのビルド結果

## 構成
| ファイル | 内容 |
|---|---|
| `main.tex` | プリアンブル・表紙情報・概要・全体の順序 |
| `macros.tex` | 記号マクロ（`\bfx` など） |
| `chapters/ch1_introduction.tex` | 第1章 はじめに（背景・従来研究・キーポイント・構成・記号表） |
| `chapters/ch2_problem.tex` | 第2章 問題設定 |
| `chapters/ch3_conventional.tex` | 第3章 従来の分散オブザーバとその保守性 |
| `chapters/ch4_proposed.tex` | 第4章 提案する分散オブザーバ |
| `chapters/ch5_analysis.tex` | 第5章 安定性解析・LMI・主定理 |
| `chapters/ch6_simulation.tex` | 第6章 数値例 |
| `chapters/ch7_conclusion.tex` | 第7章 結論 |
| `chapters/acknowledgements.tex` | 謝辞（下書き） |
| `bibliography.tex` | 著者業績・参考文献 |
| `chapters/appendix.tex` | 付録A 期待値の計算の詳細 |

## 提出前に埋める TODO（ソース中で `TODO` を検索）
- 学生番号、審査委員（主査・副査）、最終提出日
- 謝辞（自分の言葉で）、小林先生のお名前
- 著者業績の IEICE 論文の状況（投稿予定／投稿中／採録）
- 数値例：カルマンゲイン設計の W_x, W_{y,i} の値、シミュレーションでのノイズの有無
- 数値例：初期推定値 N(0,3) の 3 が分散か標準偏差か
- 第4章：カルマンゲインのリッカチ解 P_i が Ā_iᵀ P_i Ā_i − P_i ≺ O を満たすか（転置の向き）
- 提出版では `main.tex` の `colorlinks` を外す
