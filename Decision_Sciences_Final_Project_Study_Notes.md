# 決策科學期末專案｜專有名詞、公式與觀念筆記

這份專案用 Intel 的微處理器資料回答：**讓補貨門檻隨需求資訊改變，能否比固定門檻更省成本？省下的是哪部分，服務水準又會怎麼變？**

閱讀順序是 **認識資料 → 算庫存 → 建立特徵與需求模型 → 設定補貨政策 → 校準 → 用實際訂單回測**。文中區分題目規定、整合版 Notebook 的設定及教學例子。

## 1. 資料、符號與時間順序

| 名詞 | 符號 | 在這份專案的意思 |
|:--|:--|:--|
| 庫存單位／品項（Stock Keeping Unit, SKU） | $i$ | 一種可獨立辨識、管理的商品規格。 |
| 配送中心（Distribution Center, DC） | $j$ | 商品的儲存與出貨據點。同一 SKU 在不同 DC 分成不同配對。 |
| 售價級別（Average Selling Price category, ASP category） | — | 商品的售價分類。題目用等級另行換算成本權重。 |
| Intel 原始需求預測 | $F_{ijt}$ | 資料中提供的原始預測。週初可以看當週與次週的值。 |
| 實際需求 | $D_{ijt}$ | 以當週實際客戶訂單作為需求的代理。 |
| 特徵向量（Feature vector） | $X_{ijt}$ | 下單當下可見的一組訊號，如前四週平均需求、品項年齡。 |
| 模型點預測（Point forecast） | $\widehat D_{ij,t+h\mid t}$ | 第 $t$ 週週初，對第 $t+h$ 週需求估出的一個數字。 |
| 需求走勢（Demand trajectory） | $D_{ijt}^{(m)}$ | 第 $m$ 個模擬情境的逐週需求。上標 $(m)$ 是情境編號。 |
| 基準配對集合（Benchmark portfolio） | $\mathcal{P}$ | 題目指定共同評估的 SKU–DC 配對。資料有 86 個 SKU、5 個 DC、187 週、26,114 筆原始紀錄。整合版篩出 32 組配對。 |

| 時段 | 題目要求與整合版的用法 |
|:--|:--|
| **第 1–130 週，開發期（development period）** | 題目允許按時間自行切分。整合版用第 1–100 週的可用歷史建立預測與誤差模型，再用第 101–130 週回放、驗證與校準補貨政策。 |
| **第 131–187 週，樣本外測試（out-of-sample testing）** | 六個政策都用同一份真實訂單。學到的模型與政策係數在第 131 週前定案，之後逐週更新可用資訊、門檻及庫存狀態。 |
| **兩週預測診斷** | 若要用當週與次週的實際需求來評分，且兩筆標籤都需要落在第 130 週之內，最後起算週就是第 129 週。 |

**基準配對怎麼篩？** 第 100 週以前（含當週）至少有 20 筆原始紀錄，且第 97–187 週每週都有原始紀錄。首次出現以前維持空白。首次出現後的缺漏週，依題目將預測和需求補成 0，模擬時也保持為 0。擬合誤差分配時排除人工補值列。

**資料洩漏（data leakage）** 是提早用了決策時還不知道的資訊。以第 110 週為例，前四週需求平均只能用第 106–109 週。第 110、111 週可以用 Intel 的**預測值**。如果把第 110 週的**實際訂單**放進當週特徵，等於下單前已知道這週會賣多少。標準化使用的平均與標準差也要在各模型的訓練期間擬合。

參考：[期末專案題目，第 1、5 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [Manary & Willems（2022），Intel 資料論文](https://doi.org/10.1287/msom.2020.0933) · [Forecasting: Principles and Practice，時間序列交叉驗證](https://otexts.com/fpp3/tscv.html)

## 2. 庫存系統與成本公式

### 2.1 一週內怎麼運作？

| 名詞 | 符號 | 白話定義 |
|:--|:--|:--|
| 定期盤點（Periodic review） | — | 本題每週固定檢查一次庫存，決定是否訂購。 |
| 補貨前置時間（Replenishment lead time） | $L=1$ | 本週下單，下週週初到貨。 |
| 現有庫存（On-hand inventory） | $I_t$ | 在本題的記法中，這是第 $t$ 週收貨**前**的件數。 |
| 到貨量（Arrivals） | $A_t=q_{t-1}$ | 上週下的單，這週週初到貨。 |
| 庫存位置（Inventory position） | $IP_t=I_t+A_t$ | 題目用週初收貨後的可用件數做決策。一般庫存模型可能另包含在途或欠交，這裡依本題時序定義。 |
| 再訂購點（Reorder point） | $s_t$ | 庫存位置等於或低於此值時觸發補貨。 |
| 訂購上限（Order-up-to level） | $S_t$ | 一旦觸發，就以 $S_t-IP_t$ 計算新訂單件數。 |
| 訂購量（Order quantity） | $q_t$ | 第 $t$ 週下的單，第 $t+1$ 週才能用來供貨。 |
| 失銷（Lost sales） | $U_t$ | 本週沒有庫存可滿足的需求。未滿足的件數於當週結算。 |
| 欠交／延後交貨（Backorder） | — | 欠交量留待將來交貨的另一種系統設定。本題採失銷。 |

以下省略商品與配送中心索引。依序**到貨 → 看庫存 → 下單 → 需求發生 → 結算**：

$$
q_t=
\begin{cases}
S_t-IP_t,& IP_t\le s_t\text{ 且仍可下單},\\
0,& \text{其他情況},
\end{cases}
\qquad
I_{t+1}=(IP_t-D_t)^+,\qquad U_t=(D_t-IP_t)^+.
$$

$(x)^+=\max(x,0)$。實際滿足的件數為 $\min(D_t,IP_t)=D_t-U_t$。評估期間最後一週的 $q_t=0$，仍可收到前一週的訂單，也正常計算持有與缺貨成本。

### 2.2 三種成本

$$
C_{ijt}=K\mathbf{1}(q_{ijt}>0)+h_iI_{ij,t+1}+b_iU_{ijt},\qquad
K=500,\quad h_i=v_i,\quad b_i=10v_i,\quad v_i=1.15^{ASP_i-1}.
$$

- **固定訂購成本（fixed ordering cost）**。下正數件數的訂單就收一次 500。 $\mathbf{1}(\cdot)$ 是指示函數，條件成立等於 1。
- **持有成本（holding cost）**。以週末庫存件數乘上每件成本 $h_i$。
- **缺貨成本（shortage cost）**。以當週失銷件數乘上每件成本 $b_i$。
- 每個 ASP 級別差一級，成本權重乘上 1.15。題目使用假想成本單位。 $b_i$ 是每件缺貨成本，Policy A 的共用係數 $b$ 代表另一件事。

**手算例子。** 週初原有 40 件，收到 20 件， $IP_t=60$。若 $s=70$、 $S=150$，本週下單 90 件。實際需求是 75 件時，當週滿足 60 件、失銷 15 件、週末剩 0 件。若 $ASP=3$， $v_i=1.3225$，本週成本為 $500+15\times13.225=698.375$。新下單的 90 件下週才到。

**起始庫存（initial inventory）** 取開始前四個日曆週的實際需求平均，並假設起始在途訂單為 0。正式測試第 131 週的初始庫存因此取第 127–130 週平均。所有政策使用相同起點。

參考：[期末專案題目，第 1、3、5 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [Legrain & Patrick，Bank of Canada 的每週 (s, S) 政策](https://doi.org/10.1287/inte.2021.1089)

## 3. Part I｜特徵工程與預測誤差分配

### 3.1 特徵工程（feature engineering）

把週初可用的原始資料整理成對預測或決策有用的欄位。以下是已有四週歷史時的寫法。剛出現的品項可依已上市的歷史週數計算，再保留歷史週數欄位。

$$
m_{4,t}=\frac14\sum_{k=1}^4D_{t-k},\qquad
\sigma_{4,t}=\sqrt{\frac14\sum_{k=1}^4(D_{t-k}-m_{4,t})^2},\qquad
\mathrm{Bias}^{(D-F)}_{4,t}=\frac14\sum_{k=1}^4(D_{t-k}-F_{t-k}).
$$

| 特徵類別 | 白話與整合版例子 |
|:--|:--|
| 需求水準與波動（demand level and volatility） | $m_{4,t}$ 看近期賣多少， $\sigma_{4,t}$ 看週間變化多大。相對波動還可用 $\sigma_{4,t}/(m_{4,t}+100)$。 |
| 需求成長（demand growth） | 比較最近兩週的平均和再前兩週的平均。相對成長可用兩者差額除以前一段平均加 100。 |
| Intel 預測偏誤（forecast bias） | 看歷史上 Intel 偏高估還是低估。整合版另算近期需求均值加 100，除以近期 Intel 預測均值加 100，再作數值轉換。 |
| 產品生命週期（product life cycle） | 用首次出現週當上市代理，算商品年齡、同 DC 的世代年齡。 |
| 相關與後繼品（related products and successors） | 整合版以同 DC、同系列、世代加一辨認直接後繼品。可得到上市狀態、相關品項預測量、累積需求及近期需求占比。累積實際需求只到 $t-1$。 |
| 固定與類別特徵（static and categorical features） | ASP 級別、世代、成本權重，或把 DC 轉成對應的 0/1 欄位（one-hot encoding）。 |

**數值處理。** 大量級非負值用 $\log(1+x)$；有正負號的成長與偏誤用 $\mathrm{sgn}(x)\log(1+|x|)$；標準化（standardization）用 $z=(x-\bar x_{\mathrm{train}})/\sigma_{\mathrm{train}}$。整合版的 C 再將標準化特徵截在 $[-3,3]$，控制極端輸入的影響。對數轉換用於整理特徵，情境生成仍用加法誤差。

### 3.2 加法誤差與條件分配

$$
\varepsilon_{ijt}=D_{ijt}-F_{ijt},\qquad
D_{ijt}^{(m)}=\max(F_{ijt}+\varepsilon_{ijt}^{(m)},0).
$$

誤差**為正表示 Intel 低估、為負表示高估**。例如 Intel 預測 120 件，實際訂單 90 件，誤差是 $-30$。

**條件誤差分配（conditional forecast-error distribution）** $G(\varepsilon\mid X)$ 表示「商品處在這種狀態時，預測誤差會落在哪裡、波動多大」。題目允許以下條件式作法擇一，也允許按特徵分組抽樣。

| 方法 | 怎麼抽出誤差 | 用途 |
|:--|:--|:--|
| **無條件經驗抽樣（unconditional empirical sampling）** | 從全部訓練誤差有放回地抽一筆。 | 當對照組，衡量加入特徵是否改善預測。 |
| **迴歸樹葉節點抽樣（regression-tree leaf sampling）** | 用 $X$ 與歷史誤差建立迴歸樹。新一週依 $X_t$ 走到某個葉節點，再從該葉的真實歷史誤差抽一筆。 | 樹可依歷史誤差決定分組，抽樣保留該群觀察到的分散和尾部。 |
| **異質變異數常態（heteroskedastic normal）** | 用一個迴歸估平均誤差，再用平方殘差估變異數，最後依這兩個數從常態分配抽樣。 | 讓誤差平均與波動隨特徵改變，可用來和經驗分配做情境比較。 |

整合版的樹最大深度 6、每葉至少 100 筆。若某葉的教學例子有 $-50,-20,10$ 三個誤差，模擬會抽這些原始值。迴歸樹的點預測在平方誤差設定下會給平均值 $-20$，作用是描述葉內中心。

**異質變異數**是指好估商品與難估商品的誤差波動可以不同。題目指定的概念寫成：

$$
\widehat\mu(X)=X^\top\widehat\eta,\qquad
r_k=\varepsilon_k-X_k^\top\widehat\eta,\qquad
\widehat\gamma=\arg\min_\gamma\sum_k\bigl[r_k^2-\exp(X_k^\top\gamma)\bigr]^2.
$$

這個**非線性最小平方法**（nonlinear least squares, NLS）用平方殘差 $r_k^2$ 當變異數的依據。指數使估計的變異數為正。用平方根才得到標準差：

$$
\widehat\sigma^2(X)=\exp(X^\top\widehat\gamma),\qquad
\widehat\sigma(X)=\sqrt{\widehat\sigma^2(X)},\qquad
\varepsilon^{(m)}\sim\mathcal{N}\bigl(\widehat\mu(X),\widehat\sigma^2(X)\bigr).
$$

$\mathcal{N}$ 的第二個參數在數學表示中是**變異數**。整合版另對平方殘差縮放尺度，並採用正則化和一小組變異數特徵。本題的情境採加法誤差，先抽誤差再加回 Intel 預測，並用 0 作下限。

參考：[期末專案題目，第 2 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [scikit-learn 迴歸樹](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)

## 4. Prophet、線性迴歸與預測評分

### 4.1 Prophet 是什麼？

**Prophet 是時間序列預測（time-series forecasting）模型。** Taylor 與 Letham 用可拆解的迴歸結構來處理商業時間序列。用加法規格簡寫：

$$
y_t=g(t)+s_{\mathrm{season}}(t)+h_{\mathrm{event}}(t)+\beta^\top z_t+e_t.
$$

| 成分 | 白話與例子 |
|:--|:--|
| 趨勢（trend）， $g(t)$ | 長期方向，如商品上市後成長，接著進入平穩或衰退。 |
| 轉折點（changepoint） | 趨勢可改變斜率的時點。分段線性趨勢可以描述先快速上升、再趨緩。 |
| 季節性（seasonality）， $s_{\mathrm{season}}(t)$ | 重複出現的週期，如每年年底訂單較高。此處的 $s$ 指季節成分。 |
| 節日或事件效果（holiday or event effect）， $h_{\mathrm{event}}(t)$ | 已知日期附近的短期影響，如促銷或假期。 |
| 外部迴歸變數（external regressor）， $z_t$ | 時間以外的已知輸入。這個專案可用 Intel 預測。要預測下一週，就要有下一週外部變數的可用值。 |
| 模型殘差（residual）， $e_t$ | Prophet 模型尚未解釋的差距。Part I 的 $\varepsilon$ 另外定義為相對於 Intel 原始預測的誤差。 |

### 4.2 Prophet 在 Policy B 的角色

假設週初預測本週需求 120 件、下週 150 件，兩週預測和就為 270 件，再交給 Policy B 算門檻。

$$
\widehat\mu_{ijt}=\widehat D_{ij,t\mid t}+\widehat D_{ij,t+1\mid t}.
$$

| 規格 | 實際用法 |
|:--|:--|
| **老師偏好的選項，Prophet** | 整合版可切換成平坦趨勢（flat trend）、關閉季節項、加入 Intel 預測。平坦只指趨勢成分為常數，Intel 的輸入有變化時，需求點預測仍會變化。 |
| **整合版主表的已執行設定，flat_linear** | 每組配對以普通最小平方法（ordinary least squares, OLS）配適截距與 Intel 預測斜率，估出 $\max(0,\widehat a_{ij}+\widehat b_{ij}F_{t+h})$，再加總兩週。它和上述 Prophet 設定有相近的點預測形式，估計程序各自獨立。 |
| **整合版延伸比較，B-Ridge** | 讓多個配對一起學習，把近期需求和偏誤等特徵也納入，分別估計當週與次週，截為非負後加總。最後仍用 B 的門檻公式。 |

**口頭報告怎麼說？** 若使用整合版既有主表，就說「Policy B 採平坦趨勢線性模型」。原生 Prophet 是可切換的選項，本筆記引用的主表為 flat_linear 的執行結果。模型先預測需求，再由庫存回放決定補貨係數，兩步各有自己的評估目標。

### 4.3 Ridge、LASSO 與正則化（regularization）

若 $\hat y_k=\beta_0+x_k^\top\beta$，普通最小平方法最小化 $\sum_k(y_k-\hat y_k)^2$。**脊迴歸**（Ridge regression，L2）在誤差平方和加上 $\lambda\sum_j\beta_j^2$，抑制係數過大。**LASSO**（L1 正則化）則加上 $\lambda\sum_j|\beta_j|$，部分係數可能縮到 0。題目允許在誤差模型使用正則化，整合版另用 Ridge 做 B 的預測引擎對照。

### 4.4 預測要怎麼評分？

令 $e_k=\widehat y_k-y_k$， $n$ 為驗證筆數。這裡偏差的方向為「模型預測減實際」，和前面 Intel 的誤差定義方向相反。

$$
\mathrm{MAE}=\frac1n\sum_k|e_k|,\qquad
\mathrm{RMSE}=\sqrt{\frac1n\sum_ke_k^2},\qquad
\mathrm{Bias}=\frac1n\sum_ke_k.
$$

| 指標 | 怎麼讀 |
|:--|:--|
| 平均絕對誤差（Mean Absolute Error, MAE） | 平均差幾件，越低越好。 |
| 均方根誤差（Root Mean Squared Error, RMSE） | 因為先平方，對大誤差特別敏感，越低越好。 |
| 平均偏差（mean bias） | 看是否系統性高估或低估。正負相消後可能接近 0，所以搭配 MAE。 |
| 區間涵蓋率（prediction interval coverage） | 比如名目 90% 的區間，實際有幾成需求落在裡面。和區間寬度一起看，因為放寬區間可提高涵蓋率。 |
| 連續排名機率分數（Continuous Ranked Probability Score, CRPS） | 用整個預測分配和當時的實際觀測比較，越低越好。單週 CRPS 良好，仍要另外驗證逐週模擬的需求量與波動。 |

若針對一筆真實需求 $y$ 抽出 $M$ 個預測值 $Y_1,\ldots,Y_M$，Notebook 使用的抽樣版 CRPS 為：

$$
\widehat{\mathrm{CRPS}}=
\frac1M\sum_{m=1}^M|Y_m-y|
-\frac1{2M^2}\sum_{m=1}^M\sum_{n=1}^M|Y_m-Y_n|.
$$

第一項看模擬值與真實值的距離，第二項扣除模擬值彼此的離散量。當所有抽樣值都一樣時，第二項為 0，單筆 CRPS 等於該點預測的絕對誤差。

參考：[Taylor & Letham（2018），Forecasting at Scale](https://doi.org/10.1080/00031305.2017.1380080) · [Prophet 官方文件，平坦趨勢](https://meta.github.io/prophet/docs/additional_topics.html#flat-trend) · [scikit-learn Ridge 說明](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html) · [Forecasting: Principles and Practice，機率預測評估](https://otexts.com/fpp3/distaccuracy.html)

## 5. Part II｜三種補貨政策與係數

三種政策共用第 2 節的下單規則。差別在於各週的 $s$、 $S$ 如何產生。

| 政策 | 門檻依據 | 要學的補貨係數 |
|:--|:--|:--|
| **A 靜態政策**（static policy） | 配對的歷史平均週需求 | $a,b$，兩個共用倍率。 |
| **B 預測式自適應政策**（forecast-based adaptive policy） | 週初得出的當週與下週預測和 | $c,d$，分別控制再訂購點和補貨間距。 |
| **C 特徵式自適應政策**（feature-based parametric adaptive policy） | 週初已知的特徵，例如近期需求、波動與商品年齡 | $\alpha,\beta$，分別控制各特徵對再訂購點與補貨間距的影響。 |

### 5.1 A 的「固定」是什麼意思？

$$
s_{ij}=aM_{ij},\qquad S_{ij}=bM_{ij},\qquad 0\le a\le b.
$$

$M_{ij}$ 是回放開始前該配對的歷史平均週需求。

每個配對可以有自己的 $M_{ij}$ 和門檻。例如兩組 SKU 的平均週需求分別是 100 和 200 件，共用 $a=1.5,b=3$ 時，門檻分別是 $(150,300)$ 與 $(300,600)$。同一組在同一評估期間的門檻維持固定。整合版在校準計算 $M_{ij}$ 時用第 1–100 週的可用歷史，最後測試用第 1–130 週的可用歷史。兩種校準法學出的 $a,b$ 在測試期間各自凍結。

### 5.2 B 的「預測驅動」是什麼意思？

$$
s_{ijt}=e^c\widehat\mu_{ijt},\qquad
S_{ijt}=s_{ijt}+e^d\widehat\mu_{ijt}.
$$

$\widehat\mu_{ijt}$ 是當週與下週預測和。 $e^c$ 控制再訂購點的倍率， $e^d$ 控制間距 $S-s$ 的倍率。

如果兩週預測和是 270 件、 $e^c=0.8$、 $e^d=0.5$，則 $s=216$、 $S=351$。下一週得到不同的預測量時，門檻會變動，倍率仍一樣。兩週視野呼應**一週前置時間加上每週一次的檢查頻率**。政策會在庫存等於或低於門檻時下單，當週需求仍受現有庫存限制。

### 5.3 C 的「直接用特徵」是什麼意思？

$$
s_{ijt}=\exp(X_{ijt}^{\top}\alpha),\qquad
S_{ijt}=s_{ijt}+\exp(X_{ijt}^{\top}\beta).
$$

式中的 $X_{ijt}$ 是所選特徵，包含截距。

同一組近期需求訊號，可以對 $s$ 和 $S-s$ 有不同影響。例如需求開始轉強時，模型可以學到提高下單觸發點；在需求更不穩定時，也可能學到改變一筆訂單要補的間距。係數要靠回放中的總成本學習，符號及大小本身只描述這組已配適規則的反應。

整合版 C 主規格直接使用 **兩週 Intel 預測、近期需求、需求／預測比、相對波動、近期成長、產品年齡、成本權重**七種特徵。比較時還做了**特徵消融（feature ablation）**：保留兩個需求尺度特徵形成簡版，再加入偏誤、波動與成長，最後加入年齡與成本類別。每個簡化版再用相同設計校準一次。結果看的是**整組特徵**的額外幫助。

### 5.4 共用係數（pooling）與門檻保證

整合版讓各商品與 DC 共用一組門檻係數，讓樣本少的配對也能和其他產品一起學習。題目也允許按配送中心各學一組，但每組仍跨多個商品，EMP 和 MC 的共用方式一致。B 的需求預測模型可以逐配對估計，隨後用於門檻的 $c,d$ 仍共用。

在 A 可用 $a=\exp(\theta_1)$、 $b=a+\exp(\theta_2)$ 確保門檻次序。B 的非負預測與正倍率保證 $0\le s_t\le S_t$，兩週預測為零時門檻可相同。C 用指數保證 $s_t>0$，並以正值加出 $S_t-s_t$。

參考：[期末專案題目，第 3 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [整合版 Notebook，Part II 與 Part IV 特徵比較](https://chatgpt.com/library?file_id=libfile_a8bd3b6603448191986851eb64fb3577&account_id=personal)

## 6. Part III｜EMP、MC、逐週模擬與最佳化

### 6.1 兩種校準方式

**校準**（calibration）在這一部分指用庫存成本找政策的係數。整合版的目標在開發期第 101–130 週計算。設 $\mathcal{T}$ 是這段回放週次， $\theta$ 代表某政策的共用係數， $\mathcal{P}$ 是基準配對。

| 名稱 | 白話 | 目標 |
|:--|:--|:--|
| **EMP = Empirical**，直接經驗最佳化（direct empirical optimization） | 用過去真實發生的那條需求走勢回放，試哪組參數在這段最省。 | 實際歷史路徑的總成本。 |
| **MC = Monte Carlo**，蒙地卡羅模擬最佳化（Monte Carlo simulation optimization） | 用誤差分配模擬多種需求走勢。每種情境都從相同初始條件開始。 | 多個情境的平均總成本。 |

$$
\widehat\theta_{\mathrm{EMP}}
=\arg\min_\theta \sum_{t\in\mathcal{T}}\sum_{(i,j)\in\mathcal{P}} C_{ijt}(\theta;D),
$$

$$
\widehat\theta_{\mathrm{MC}}
=\arg\min_\theta \frac1M\sum_{m=1}^{M}
\sum_{t\in\mathcal{T}}\sum_{(i,j)\in\mathcal{P}} C_{ijt}(\theta;D^{(m)}).
$$

$\arg\min$ 問的是「哪一組參數得到最低值」。兩邊的資料來源不同，校準成本的絕對值不適合直接互相比高低。最後把各自選出的 $\widehat\theta$ 放在同一段實際需求上，才是可比較的測試績效。

### 6.2 為什麼要逐週模擬？

1. **進入回放前**，用真實歷史初始化四週需求、累計需求等特徵。
2. **第 $t$ 週開始時**，每條情境各自用已有的歷史算自己的 $X_t^{(m)}$，例如前四週移動平均。
3. 根據這組特徵抽誤差，加回當週固定的 Intel 預測，得到該條情境的 $D_t^{(m)}$。
4. 把這筆模擬需求寫回**這一條情境**的歷史。下一週據此更新特徵。人工補零週仍維持零。

**直覺例子。** 模擬第 101 週之前，兩條路徑都用第 97–100 週實際訂單來初始化。若兩條路徑第 101 週分別抽到 30 和 100 件，那麼第 102 週的四週均值自然不同。同一份 Intel 預測可以產生不同的 $X_{102}^{(m)}$ 和之後的需求走勢。

**共同亂數**（common random numbers, CRN）是先產生固定情境，再讓不同候選係數用同一批路徑比較。如此可把成本差異比較集中在政策本身。整合版主規格用 100 條樹模型路徑，另以 100 條異質變異數常態路徑做敏感度分析。

### 6.3 為何採無導數搜尋？

**無導數搜尋**（derivative-free search）直接比較候選參數的模擬成本。庫存位置一跨過 $s_t$，下單狀態就可能改變。固定訂購成本與跨週庫存狀態也會造成不平滑的目標，因此可採用題目列出的 Hooke–Jeeves、Nelder–Mead、網格搜尋（grid search）等方法。

整合版先用 **128 個 Sobol 候選**涵蓋搜尋空間，再從較佳候選做**圖樣搜尋（pattern search）**，以座標方向試走。這份實作每次校準固定評估 **1,024 次目標函數**。有限預算能交代比較條件，找到的是本次搜尋到的較佳係數，最終仍看樣本外表現。

**兩種不確定性。** 增加模擬條數可降低估計「該模型平均成本」的隨機波動。當誤差模型系統性高估或低估需求時，模型偏誤仍需要驗證和處理。整合版的條件樹情境在開發期比實際需求平均低 **24.3%**，正好示範「單週分配分數」與「多週路徑」要分開看。

參考：[期末專案題目，第 4 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [Zhang 等人，Kroger 的模擬最佳化](https://doi.org/10.1287/inte.2013.0724) · [整合版 Notebook，Part III](https://chatgpt.com/library?file_id=libfile_a8bd3b6603448191986851eb64fb3577&account_id=personal)

## 7. Part IV｜績效指標與成果解讀

六個版本是 **A–EMP、A–MC、B–EMP、B–MC、C–EMP、C–MC**，都用第 131–187 週實際需求測試。下面的求和涵蓋所有基準配對與測試週， $T=57$。週末庫存指需求發生後剩下的量。

| 績效指標 | 定義與用途 |
|:--|:--|
| 總成本（total cost） | 固定訂購成本、持有成本與缺貨成本的全期加總。先比較總成本，再看差異是哪一項造成的。 |
| 平均庫存（average inventory） | 每個配對每週的週末庫存取平均，分母為 $57\times32$。 |
| 需求滿足率（fill rate） | 全期**被滿足的需求件數**除以**全部需求件數**。需求量較大的商品對總體指標影響較大。 |
| 訂購頻率（order frequency） | 有下正數訂單的配對週比例。整合版分母用 **56 個可下單週 × 32 組**。比較其他版本時要先確認是否納入必定不下單的末週。 |
| 期末庫存（ending inventory） | 只加總第 187 週結算後各配對的剩貨，與跨週平均庫存回答不同問題。 |
| 成本節省率（cost savings） | B 或 C 的成本要和**同一種校準方式**的 A 比。例如 C–MC 跟 A–MC 比。 |

$$
\mathrm{Fill\ rate}=1-\frac{\sum_{(i,j)\in\mathcal{P},t}U_{ijt}}{\sum_{(i,j)\in\mathcal{P},t}D_{ijt}},
\qquad
\mathrm{Saving}(p,k)=\frac{C_{A,k}-C_{p,k}}{C_{A,k}}\times100\%,
\quad k\in\{\mathrm{EMP},\mathrm{MC}\}.
$$

**滿足率的例子。** 一週需求 100 件、失銷 20 件，另一週需求 10 件且全部滿足。兩週合計滿足率是 $(80+10)/(100+10)=81.82\%$。單週滿足率的簡單平均則是 $(80\%+100\%)/2=90\%$，它給兩週相同權重。整合版主表採總件數加權值。**週期服務水準**（cycle service level）通常是補貨週期內完全未缺貨的機率。需求滿足率則計算件數比例。

### 怎麼讀整合版現有結果？

下表引用整合版 Notebook 已執行的 flat_linear 主表。成本為百萬題設單位。

| 政策 | 總成本 | 需求滿足率 | 比同法 A 節省 |
|:--|--:|--:|--:|
| A–EMP | 1,181.94 | 99.70% | 0% |
| A–MC | 970.97 | 99.55% | 0% |
| B–EMP | 984.70 | 99.77% | 16.69% |
| B–MC | 770.41 | 99.74% | 20.66% |
| C–EMP | 411.83 | 95.80% | 65.16% |
| C–MC | 375.63 | 90.97% | 61.31% |

- **想回答哪個總成本最低**，直接比成本欄。C–MC 的 375.63 最低。
- **想回答為什麼 C–EMP 的節省率較高**，先看分母。C–EMP 和較昂貴的 A–EMP 比，C–MC 則和 A–MC 比。兩者節省率的基準成本不同。
- **想回答有沒有全面改善服務**，要查成本拆解與滿足率。C–MC 的主要節省來自較少持有成本，同時增加了缺貨成本。這個決策的取捨可以寫成「成本下降，服務指標也下降」。
- **想回答該報告哪些特徵**，看 C 的消融表。在 MC 中，兩個尺度特徵的簡版成本為 378.16，完整 C 為 375.63 百萬。額外改善約 0.67%。這個數值是整組新增特徵的效果，範圍限於此次回測設定。

### 報童模型的臨界分位數為什麼容易搞混？

**單期報童模型**（single-period newsvendor model）在只做一次訂購的設定下，平衡少訂一件的成本 $C_u$ 和多訂一件的成本 $C_o$。典型公式為：

$$
F_D(Q^*)=\frac{C_u}{C_u+C_o}.
$$

這是在需求分配上找一個**分位數（quantile）**。假設一個單期例子中成本比是 10 比 1，分位數為 $10/11=90.91\%$。本期末專案的**實際需求滿足率**則由 57 週累計滿足件數計算，並受到訂購固定成本、交期、庫存延續與失銷影響。即使 C–MC 的滿足率恰巧接近 90.91%，也要依主表的成本與服務取捨解讀。

參考：[期末專案題目，第 5 頁](https://chatgpt.com/library?file_id=libfile_7c4846ddf0208191823c7cc8b72ec2c4&account_id=personal) · [整合版 Notebook，Part IV](https://chatgpt.com/library?file_id=libfile_a8bd3b6603448191986851eb64fb3577&account_id=personal) · [MIT OpenCourseWare，Newsvendor Inventory Problem](https://ocw.mit.edu/courses/15-772j-d-lab-supply-chains-fall-2014/resources/mit15_772jf14_newsboy/)

## 8. 組員對稿前的七個自我檢查題

| 問題 | 一句話答案 |
|:--|:--|
| **1. 有庫存 60，為何下單 90 之後還會缺貨？** | 新訂單下週才到，當週用得到的還是那 60 件。 |
| **2. Prophet 與 Policy B 各自做什麼？** | Prophet 提供兩週需求點預測，Policy B 把它換算成下單門檻與補貨上限。 |
| **3. 為什麼葉節點內要抽真實歷史誤差？** | 模擬需要保留誤差的波動和尾部；葉內平均值只能描述中心。 |
| **4. 為什麼 MC 的下一週特徵要用模擬需求？** | 每條情境都要根據自己已發生的需求往前推，庫存與特徵才會對應同一條走勢。 |
| **5. EMP／MC 的最終測試資料不同嗎？** | 兩種方法在校準時用的需求來源不同。最終一律用第 131–187 週實際訂單。 |
| **6. 預測 MAE 最低是否就會讓補貨成本最低？** | MAE 量的是平均差幾件。庫存成本還包括何時下單、剩多少貨、少出幾件，以及不同 SKU 的成本權重。 |
| **7. 報告可以只說 C–MC 最好嗎？** | 可以具體說它是主表中成本最低的版本，再補上和 A–MC 相比的滿足率及成本構成。 |

**速記** $F$ 是 Intel 原始預測， $D$ 是實際訂單， $X$ 是下單前可知資訊。 $s$ 決定**何時訂**， $S$ 決定**觸發後補到哪**。Prophet 是 B 的可用預測引擎；EMP 和 MC 是校準方式。第 131–187 週則用同一份實際需求比較成本和服務。
