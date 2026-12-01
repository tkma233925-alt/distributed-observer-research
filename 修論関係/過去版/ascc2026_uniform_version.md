# ASCC 2026 版（通信確率が一様な版）の記録

論文：K. Imamura, Y. Yamashita, K. Kobayashi, "Weighted Lyapunov-Based Distributed Observer Design on Sensor Networks with Random Communication," *Proc. 2026 15th Asian Control Conference (ASCC)*, Bali, Indonesia, June 17–21, 2026, pp.1694–1700. doi:10.1109/ASCC70886.2026.11701862
（修論・IEICE版の文献リストのページ「1710–1716」は誤り → **1694–1700** が正しい）

## 1. 位置づけ
- 研究の第1段階。**全エッジで通信確率が一様**（$\E[\delta_{i,j}]=p$）。
- IEICE 版・修論はこれを **2領域（$p_1,p_2$）に拡張**したもの。一様版は $p_1=p_2=p$ の特別な場合。
- ASCC 版では **双方向通信（TCP/IP 的，$\delta_{i,j}=\delta_{j,i}$）と単方向通信（UDP/IP 的，$\delta_{i,j}$ と $\delta_{j,i}$ が無相関）を別々に解析**していた。IEICE 版以降は「$p_{i,j}=p_{j,i}$ の下で両者は一致する」として統一。

## 2. 構成（全8節）
1. Introduction　2. Problem Formulation　3. Proposed Distributed Observer　4. Weighted Lyapunov Function
5. Stability Analysis for Bidirectional Communication　6. … for Unidirectional Communication
7. Numerical Example（A. 設定／B. 双方向／C. 単方向／D. Discussion）　8. Conclusion

## 3. 理論の要点（一様確率）
- オブザーバ，誤差系，カルマンゲイン，重み $\sum\beta_i^{-1}=N$，$\bfP=\diag(\beta_i\bfP_i)$，$\bfD_i=\beta_i^{-1}\bfP_i^{-1}\bar{\bfA}_i^{-\T}$ は現行版と同じ。
- 一次項：$J_2(=S_2)=-2p\,\hat{\bfxi}^\T\hat{\bfT}^\T\hat{\bfL}_0\hat{\bfT}\hat{\bfxi}$（双方向・単方向で同一）。
- 二次項
  - 双方向（式(19)–(23)）：$J_3=\hat{\bfxi}^\T(\sum_i\beta_i^{-1}\hat{\bfLambda}_i)\hat{\bfxi}$，$\hat{\bfLambda}_i=p^2\bfLambda_i+(p-p^2)\tilde{\bfLambda}_i$。分散項は $(i,j)\in\mathcal{E},i<j$ の和で核 $(\bfe_i-\bfe_j)(\bfe_i-\bfe_j)^\T\otimes(\bfR_i+\bfR_j)$。
  - 単方向（式(29)–(31)）：$\bfLambda_i^*=p^2\bfLambda_i+(p-p^2)\mathring{\bfLambda}_i$，$\mathring{\bfLambda}_i=\hat{\bfT}^\T[\sum_{j}(\bfe_i-\bfe_j)(\bfe_i-\bfe_j)^\T\otimes\bar{\bfR}_i]\hat{\bfT}$。
- LMI：$-2p\sigma\hat{\bfT}^\T\hat{\bfL}_0\hat{\bfT}+\sum_i\beta_i^{-1}\bfLambda_i^{(*)}\preceq\bfO$，$\sigma$ 最小化，$\sum\beta_i^{-1}=N$，$\beta_i^{-1}\geq c$，$\epsilon=1/(2\sigma)$。
- 現行版の一般式で $p_1=p_2=p$ とおくと $\hat{\bfL}_P=p\hat{\bfL}_0$ となり，上の単方向の式と一致する。

## 4. 数値例（ASCC 版）
- システム・センサ（Type 1/2）・$\bfK_i$・$\bfx(0)=[1,1,1]^\T$・初期推定 $\Normal(0,3)$・250 ステップは現行版と同じ。
- ネットワーク：BA モデル（$m=3$），**$N=50$**，領域分けなし。
- ケース：Case 1 通信なし（$p=0$）／Case 2 ランダム通信（$p=0.5$）／Case 3 毎時刻通信（$p=1$）。
- 評価：最終時刻 $k=250$ の **MAE と MSE**。

### 最適化結果（重み付きの $\sigma$）
| | $p=0.5$ | $p=1.0$ |
|---|---|---|
| 双方向 | 14.64 | 27.79 |
| 単方向 | 15.35（双方向より約5%大） | 27.79（双方向と同じ） |

重みなし手法の $\sigma$ は論文に記載なし（「重み付きの方が全確率で $\sigma$ が小さい」とのみ）。

### 表 I：双方向
| 状態 | 指標 | $p=0.5$ 重みなし | $p=0.5$ 重み付き | $p=1$ 重みなし | $p=1$ 重み付き |
|---|---|---|---|---|---|
| $x_1$ | MAE | 0.0144 | 0.0125 | 0.0145 | 0.0123 |
| | MSE | 0.00033 | 0.00024 | 0.00034 | 0.00023 |
| $x_2$ | MAE | 0.0251 | 0.0191 | 0.0250 | 0.0191 |
| | MSE | 0.00117 | 0.00065 | 0.00119 | 0.00067 |
| $x_3$ | MAE | 0.0170 | 0.0139 | 0.0173 | 0.0145 |
| | MSE | 0.00048 | 0.00033 | 0.00049 | 0.00035 |

### 表 II：単方向
| 状態 | 指標 | $p=0.5$ 重みなし | $p=0.5$ 重み付き | $p=1$ 重みなし | $p=1$ 重み付き |
|---|---|---|---|---|---|
| $x_1$ | MAE | 0.0177 | 0.0144 | 0.0145 | 0.0123 |
| | MSE | 0.00053 | 0.00042 | 0.00034 | 0.00023 |
| $x_2$ | MAE | 0.0274 | 0.0259 | 0.0250 | 0.0191 |
| | MSE | 0.00139 | 0.00129 | 0.00119 | 0.00067 |
| $x_3$ | MAE | 0.0195 | 0.0166 | 0.0173 | 0.0145 |
| | MSE | 0.00064 | 0.00049 | 0.00049 | 0.00035 |

### 本文の主な主張
- 双方向 $p=0.5$：$x_2$ で MAE 23.7%，MSE 44.4% 改善（MSE 改善は 29〜44%）。
- **重みとセンサ種別**：$p=0.5$ で $\beta_i^{-1}$ の平均は Type 1（位置のみ）0.781，Type 2（位置＋速度）1.219（約1.5倍）。$p=1$ でも 0.779 / 1.221。→「観測情報の多いセンサに大きい重み」。
  （IEICE 版・修論では次数・通信品質との関係を主に論じており，センサ種別の話は入っていない）
- 単方向 $p=0.5$：$x_1$ で MAE 18.6%，MSE 20.3%，$x_2$ は MAE 5.48%，MSE 6.97% にとどまる。
- 重み付き＋ランダム通信（$p=0.5$）が，重みなし＋毎時刻通信（$p=1$）と同程度の性能になる指標がある → 通信量削減の可能性。

## 5. 現行版（IEICE・修論）から見た注意点
1. **双方向・単方向の差は，後に見つかったカーネルの誤りによる可能性が高い。**
   ASCC の双方向の式(22)(23)は，PDF から読み取れる範囲では，平均項に $(\bfe_i-\bfe_j)(\bfe_i-\bfe_j)^\T$ 型の核，分散項に $(\bfe_i-\bfe_j)\bfe_i^\T$ 型の核が入り，どちらにも $\hat{\bfL}_0$ が掛かっている。現行版（平均項は $(\bfe_i-\bfe_j)\bfe_i^\T\otimes\bar{\bfR}_i$ に $\hat{\bfL}_P$，分散項は $(\bfe_i-\bfe_j)(\bfe_i-\bfe_j)^\T\otimes\bar{\bfR}_i$ のみ）とは核の形が異なり，研究メモにある「双方向コードのカーネルの誤り（$\bfe_i\bfe_i^\T$ と $(\bfe_i-\bfe_j)(\bfe_i-\bfe_j)^\T$ の取り違え）」に当たると考えられる（PDF の数式は2段組で崩れているので，元の .tex で要確認）。
   研究メモでは「この修正で $\sigma$ が約半減し $\epsilon$ が倍増」，および「$p_{i,j}=p_{j,i}$ の下では双方向と単方向の理論式は一致する（103ケースで数値検証済み）」と記録されている。
   したがって **σ（14.64 / 15.35 / 27.79）と表 I・II の数値は修正前のコードによるもの**で，そのまま修論に載せるなら再計算が必要。
2. $\delta_{i,j}$ について「$0\leq p\leq1$」としているが，零空間の一致には $p>0$ が必要。
3. スペクトル半径を $\sigma[\cdot]$ と書いており，LMI 変数 $\sigma$ と重複（現行版は $\rho(\cdot)$）。
4. Case 3 ($p=1$) では $p-p^2=0$ なので分散項が消え，双方向と単方向が一致するのは当然。
5. 文献：Jalakamali → Jalalkamali，Sumuta → Sumita（IEICE 版は Sumita）。
