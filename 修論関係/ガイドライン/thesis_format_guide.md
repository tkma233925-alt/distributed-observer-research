# 修士論文 体裁・スタイルガイド（ssithesis.sty / 北大 情報科学院 システム情報科学コース）

出典：`ssithesis.sty`（山下 裕先生作，2020初版・2026改修），`template_thesis_japanese` / `template_thesis_english`，`thesissample.pdf`（51頁）。
修論を書く・LaTeX を直すときはこのガイドに従う。

---

## 1. 処理系とクラスの組み合わせ（これ以外はエラー）

| 処理系 | クラス | 用途 | 備考 |
|---|---|---|---|
| **LuaLaTeX** | `ltjsbook` | 日本語（推奨環境） | 重い。**Overleaf 無料版ではタイムアウト続出** |
| **XeLaTeX** | `bxjsbook` | 日本語（Overleaf向け） | グローバルオプション `xelatex` 必須 |
| upLaTeX | `jsbook` | 日本語（dvi経由） | `uplatex` オプション必須，`jis2004` 推奨。pLaTeX は不可 |
| (pdf)LaTeX / LuaLaTeX | `book` / `scrbook` | 英語論文のみ | scrbook は `chapterprefix=on`、11pt不要 |

- `a4paper` は必須（無いと警告）。日本語は `11pt` がコース標準。
- `landscape`, `twocolumn`, `tate` は禁止。`notitlepage` は無視される。
- TeX Live 2020 以降必須（2026改修で依存）。UTF-8（BOMなし）のみ。

### 冒頭の定型（日本語・Times系・XeLaTeX ＝ Overleaf で使う場合）
```latex
%! TEX program = XeLaTeX
\documentclass[xelatex,a4paper,11pt,ja=standard,jafont=haranoaji]{bxjsbook}
\def\logofilename{HuLogo-6.pdf}%
\usepackage[colorlinks,nolmodern,hulogo]{ssithesis}
\usepackage[varg]{newtxmath}
\setmainfont[Ligatures=TeX]{TeX Gyre Termes}
\setsansfont[Ligatures=TeX]{TeX Gyre Heros}
\setmonofont{Nimbus Mono}
\usepackage{mathrsfs}
```
### 同（LuaLaTeX・ローカル）
```latex
%! TEX program = LuaLaTeX
\documentclass[11pt,a4paper]{ltjsbook}
\def\logofilename{HuLogo-6.pdf}%
\usepackage[colorlinks,nolmodern,hulogo]{ssithesis}
\usepackage[varg]{newtxmath}
\setmainfont[Ligatures=TeX]{TeX Gyre Termes}
\setsansfont[Ligatures=TeX]{TeX Gyre Heros}
\setmonofont{Nimbus Mono}
\usepackage[deluxe,haranoaji]{luatexja-preset}
\usepackage{mathrsfs}
```
（Latin Modern のままでよければ `nolmodern` と newtx/setfont 行を外す＝simple テンプレ。unicode-math を使うなら `nofontspec,noamssymb` を付け amssymb は読まない。）

## 2. ssithesis.sty が既に読み込むもの（**重複読み込みしない**）
amsmath, amssymb, graphicx, xcolor, **hyperref**, amsthm, fancyhdr, bxpapersize, (pxjahyper / fontspec / lmodern など処理系依存)。
→ プリアンブルで `\usepackage{hyperref}` や `geometry` を書かない（geometry は js 系 11pt と非互換のため，版面は sty が直接設定）。

### ローカルオプション
| オプション | 意味 |
|---|---|
| `hulogo` | 表紙に北大ロゴ（`\def\logofilename{HuLogo-6.pdf}` を ssithesis 読込**前**に） |
| `colorlinks` | リンク色付け（青/URLはオレンジ）。**提出版では外した方がよい**（目次まで青くなる） |
| `nolmodern` / `nofontspec` / `noamssymb` / `nodeluxe` | 各パッケージ読込の抑制 |
| `equalmargin` | 左右マージンを等しく（穴あけ製本向け） |
| グローバル `oneside` | 章の前の空白ページを入れない / `vartwoside` 偶奇ヘッダ同一 |

## 3. 版面・ページスタイル
- 本文幅 **150 mm**，本文高 ≈ 0.75×紙面高。両面印刷前提：奇数ページ左余白 25 mm（綴じ側が狭い），**章は必ず奇数ページから**。
- 寸法指定は `truemm`, `truept`, `truecm` を使う（js 系は 10pt 版を拡大するため，`mm` だとずれる）。図幅も `width=0.8\textwidth` など相対指定か true 単位で。
- ヘッダ（両面時）：**偶数ページ** 左＝論文題目・右＝著者名，**奇数ページ** 左＝「第○章 章題」・右＝「節番号 節題」。下線付き。長いタイトルは `\def\titleshort{...}`，章・節ヘッダは `\chaptermark{}`/`\sectionmark{}` で差し替え。
- フッタ：中央に **`— n —`**。前付けはローマ数字（i, ii, …），本文から算用数字。
- 段落字下げ：日本語 1 字（`1\zw`），英語 15pt。

## 4. 文書構成（この順序を守る）
```latex
\begin{document}
\frontmatter
\maketitle          % 表紙→見返し→和文概要→英文Abstract を自動生成
\tableofcontents
\listoffigures      % 図が無ければ削除
\listoftables       % 表が無ければ削除
\mainmatter
\chapter{はじめに} ... \chapter{結論}
\acknowledgements   % 謝辞（番号なし章扱い・目次に載る）
% 著者業績 → 参考文献
\appendix           % 付録は参考文献・謝辞の「後」
\chapter{...}
\end{document}
```
- 目次は `\setcounter{tocdepth}{2}` で subsection まで（テンプレ既定）。
- テンプレの推奨章立て：はじめに（社会的要請／これまでの研究と問題点／本研究の提案のキーポイント／章の構成の概要／本論文で用いる記号一覧）→ 問題設定 → 一般的に用いられる方法の review → 提案法 → 実験による検証 → 結論。

## 5. \maketitle が作る前付け4ページ
1. **表紙**：右上 Paper ID `SSI-MT<学籍番号>`，「修士論文」，題目，氏名，北大ロゴ，`YYYY年M月`，「北海道大学 大学院情報科学院／システム情報科学コース」
2. **見返し**：「本論文は北海道大学大学院情報科学院に修士(情報科学)授与の要件として提出した修士論文である．」＋氏名＋審査委員（主査・副査）＋著作権表示
3. **和文概要**（p. i）：題目（脚注に 所属・修士論文・Paper ID・提出日），氏名，「概要」，本文，「キーワード:」
4. **英文 Abstract**（p. ii）：同構成の英語版

### 設定コマンド（プリアンブル）
```latex
\setcounter{tocdepth}{2}
\thesistype{\mastersthesis}
\title{日本語題目}            \etitle{English Title}
\author{今村 耕太}            \eauthor{Kota Imamura}
\jabstract{和文概要．\par 段落可}
\eabstract{English abstract.\par Multiple paragraphs OK.}
\jkeyword{分散オブザーバ, センサネットワーク, ...}
\ekeyword{distributed observer, sensor network, ...}
\studentno{xxxxxxx}            % Paper ID 生成に必須
\committeemember{山下 裕 教授}{1}   % 1=主査
\committeemember{○○ 教授}{2}       % 2=副査
\committeemember{○○ 准教授}{}      % 空=記号なし
\writtenyear{2027}\writtenmonth{2}\writtenday{x}   % 最終提出日
\thesiscopyright{Copyright © 2027 by Kota Imamura. All rights reserved.}  % 任意
```
- 見返しの句点を「．」にするなら `\thesistype` の直前に `\makeatletter\def\my@touten{．}\makeatother`。
- 学位名変更：`\def\typeofdegree{工学}`（英語は `\def\etypeofdegree{Engineering}`）。既定は 修士(情報科学)／Master of Information Science and Technology。
- 注意：jsbook 系では `abstract` 環境は**各章冒頭の章概要用**（論文概要は `\jabstract`）。
- 注意：sty 内の互換マクロ `\committe` は内部で未定義の `\comitteemember` を呼ぶので**使わない**。`\committeemember` を1人ずつ書く。

## 6. 見出し・書体
- 日本語：章「第 n 章」＋改行して大きな章題（ゴシック/サンセリフ），節・定理見出しもゴシック（`\sffamily\gtfamily`）。
- 名称：目次「目 次」，図目次「図 目 次」，表目次「表 目 次」，参考文献「参考文献」，付録「付 録」，謝辞「謝辞」，著者業績「著者業績」。キャプションは「図 4.1」「表 2.1」（章番号付き）。
- 英語：Chapter n. / Contents / References / Acknowledgements / Self Publications / Figure / Table。book.cls は見出しボールドセリフ，scrbook はサンセリフ。
- 見出しに数式を入れるときは `\texorpdfstring{$\mathcal{H}_\infty$}{H-inf}`（特に book 系）。

## 7. 定理環境（sty で定義済み・番号は通し）
| 環境 | 日本語 | 英語 |
|---|---|---|
| `thm` | 定理 | Theorem |
| `lem` | **補助定理** | Lemma |
| `prop` | **補題** | Proposition |
| `cor` | 系 | Corollary |
| `defi` | 定義 | Definition |
| `assum` | 仮定 | Assumption |
| `rem` | 注意 | Remark |
| `exam` / `axiom` / `conj` | 例題 / 公理 / 予想 | |

`*` 付きは番号なし。日本語では斜体にならず見出しゴシック，`proof` は「証明」。
※ 和名の対応（Lemma=補助定理, Proposition=補題）に注意。自前で `\newtheorem` を再定義しない。

## 8. 数式
- AMS 環境を使い分ける：`align`（各行番号），`align*`，`equation`+`aligned`（1番号），`align`+`split`。式番号は (章.番号)。
- 非 unicode-math では太字ベクトル・行列は `\boldsymbol`（斜体太字）/ `\mathbf`（立体太字），花文字 `\mathscr`（mathrsfs）。unicode-math 時は `\symbfit` など `\sym***` を使う。

## 9. 図
- graphicx で PDF 図を読み込む（EPS より PDF）。余白は事前に切る（pdfcrop は見えないページ枠に注意）。
- 長さは true 単位（§3）。

## 10. 参考文献
- 既定タイトル「参考文献」/ "References"。変更は `\setbibname{...}`。References は本文で引用したもののみ（主査に確認）。
- 方式は `thebibliography` 直書き か **biblatex+biber**（`style=numeric,backend=biber,defernumbers=true` が既定で渡される）。
- biblatex で日本語文献は `.bib` に `langid={japanese}` → 「姓 名」順。
- **著者業績と参考文献を分割**可能（業績は [S1], [S2]…）：
  - 直書き：`theselfbibliography` を `thebibliography` の前に置く。
  - biblatex：`\selfpublist{key1,key2}` → `\printselfpub` → `\printbibliography`。
- 体裁例：`F. Mittelbach, ..., \textit{Book}, 2nd ed., Publisher, 2004.` / `A. B, ``Title,'' \textit{Journal}, \textbf{14}(4), pp.843--939, 2001.` ＋ doi リンク。
- `.bib` 内の欧文アクセントは `\"{e}` 形式が安全。

## 11. 文章上の細かい規約（サンプルから）
- サンプル本文は句読点「、。」，概要例も「、。」。見返しの定型文は既定で「。」。→ 自分の論文は **どちらかに統一**（ASCC 原稿系と合わせるなら「，．」→ 見返しも `\my@touten{．}` に）。
- 合字コード（U+FB00–FB04）をソースに入れない（PDF からのコピペ注意）。
- 英文中の引用符・ダッシュは LaTeX 記法（`` '' , --, ---, \ldots）を使う。
