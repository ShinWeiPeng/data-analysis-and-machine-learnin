# 第 05 堂｜描述統計與 Plotly Express

[TOC]

## 學習目的

1. 能用平均數、中位數、四分位數、四分位距和標準差描述資料的中心與離散程度，解釋極端值如何影響統計量。
2. 能依問題選擇折線圖、長條圖、直方圖或箱形圖，用 Plotly Express 畫圖並標示資料範圍與單位。
3. 能從圖的日期、分組或數值區間讀出結果，用一句話交代樣本範圍與數值。

課內安排為統計 20 分鐘、折線圖與長條圖 20 分鐘、直方圖與箱形圖 15 分鐘、獨立選圖 15 分鐘、課末測驗與訂正 20 分鐘。

## 描述中心與離散程度

在 `L05` 的 [05.ipynb](../L05/05.ipynb) 中，使用 UCI 原始 [day.csv](../L03/day.csv)。每列代表一天，`cnt` 是當日租借次數。

```python
import pandas as pd

rentals = pd.read_csv("../L03/day.csv", parse_dates=["dteday"])
june = rentals.loc[
    (rentals["dteday"] >= "2012-06-01") & (rentals["dteday"] < "2012-07-01")
].copy()

daily = june["cnt"]
print(daily.describe())
print("四分位距", daily.quantile(0.75) - daily.quantile(0.25))
```

- **平均數（mean）**是總和除以筆數。**中位數（median）**位於排序後的中央，偶數筆時取中央兩筆的平均。
- **第一和第三四分位數（quartiles）**是排序後約 25% 與 75% 的位置，兩者構成中間約一半的範圍。**四分位距（interquartile range，IQR）**是 Q3 減 Q1，表示這段範圍的寬度。
- **標準差（standard deviation）**衡量數值相對於平均數的分散程度，計算時會將偏差平方，因此對偏離平均很遠的值敏感。pandas 的 `std()` 預設計算樣本標準差。

2012 年 6 月有 30 天，平均 6,761 次／天，中位數 6,988 次。依 pandas 計算，中間約一半介於 6,307.75 和 7,454 次，四分位距為 1,146.25 次。

### 五天例子

用 `pd.DataFrame({"原本": [80, 90, 100, 110, 120], "改後": [80, 90, 100, 110, 1000]})` 表示兩組資料。用 `.mean()`、`.median()`、`.std()` 和 `.quantile()` 分別計算各欄。

| 資料 | 平均 | 中位數 | 標準差 | Q1 到 Q3 | 四分位距 |
| --- | ---: | ---: | ---: | --- | ---: |
| 最後一天是 120 | 100 | 100 | 15.81 | 90 到 110 | 20 |
| 最後一天改為 1,000 | 276 | 100 | 404.88 | 90 到 110 | 20 |

在這個例子中，極端高值拉高平均與標準差，排序中央的位置和中間一半的範圍維持原值。

## 用問題決定畫什麼圖

若核心尚未安裝 Plotly，在 Notebook 執行 `%pip install plotly`，再用 `import plotly.express as px` 匯入。

| 要回答的問題 | 圖表 | 怎麼準備與解讀 |
| --- | --- | --- |
| 哪天租借量最低或最高？租借量隨日期怎麼變？ | 折線圖（line chart） | 先用 `sort_values("dteday")` 按日期排好。用 `px.line(..., x="dteday", y="cnt", markers=True)` 畫日期與次數，從點上讀日期和值。 |
| 哪個星期幾平均租借最多？ | 長條圖（bar chart） | 按星期幾分組，用 `.agg(avg_rentals=("cnt", "mean"), days=("cnt", "size"))` 算平均與天數，再用 `px.bar()` 畫平均。用 `hover_data=["days"]` 顯示各組天數。 |
| 租借量最常落在哪個區間？ | 直方圖（histogram） | 用 `px.histogram(..., x="cnt", histfunc="count")`。例如以 `update_traces(xbins=dict(start=4000, end=9000, size=1000))` 指定整千邊界，縱軸標天數。 |
| 中間一半的租借量大致在哪裡？ | 箱形圖（box plot） | 用 `px.box(..., y="cnt", points="all")`。箱底是 Q1、箱頂是 Q3，箱內線是中位數。 |

圖表標題寫明月份，數值軸寫明租借次數、平均每日租借次數或天數。長條圖的柱高是分組後的平均，直方圖的柱高是區間內的天數。箱形圖和 pandas 的四分位數演算法可能不同，引用時註明使用的工具。

### 將多週疊在同一張折線圖

保留六月全月資料。用 `.dt.day_name().str[:3]` 取得星期幾，用 `.dt.to_period("W-SUN").dt.start_time` 取得每筆資料所在曆週的週一。用 `px.line()`，將星期幾放在橫軸、週起始日放在 `color`，並用 `category_orders` 指定週一到週日的順序。月初和月底只畫出屬於六月的日期。

六月最低是 6 月 1 日的 4,127 次，最高是隔天的 8,120 次，增加 3,993 次。若只比較三個完整週，週五到週六增加最多的是 6 月 18 日到 24 日這週，從 5,823 次升到 7,458 次。六月的星期幾平均長條圖則顯示，週六平均最高，5 天平均 7,293 次／天。六月直方圖中，7,000 到未滿 8,000 次有 13 天，低於 5,000 次有 2 天。

## 獨立選圖與課末測驗

七月獨立練習分別畫每日折線、各星期幾平均長條及箱形圖。7 月 25 日最高，為 8,173 次。週三平均最高，為 7,138.25 次／天，涵蓋 4 天。按 Plotly 箱形圖，Q1 和 Q3 是 6,212 與 7,188.25，中位數為 6,685。長條圖沿用六月標題，訂正時要讓標題與七月資料一致。

課末以 2012 年 8 月的 31 天資料驗證：

| 任務 | 核對結果 |
| --- | --- |
| 計算並解讀描述統計 | pandas 平均 6,919.45 次／天，中位數 7,148 次，Q1 為 6,664 次，Q3 為 7,454.50 次。中間約一半的日期落在這兩個四分位數之間，IQR 為 790.50 次。 |
| 用折線圖找最低點 | 8 月 19 日，4,549 次。 |
| 用長條圖找平均最低的星期幾 | 週日，4 天平均 5,453 次／天。 |
| 用直方圖找最多天的區間 | 7,000 到未滿 8,000 次，共 19 天。四個區間的天數依序是 1、3、8、19，加總為 31。 |
| 讀額外繪製的箱形圖 | Plotly 顯示 Q1 為 6,604 次、Q3 為 7,494.25 次，中位數為 7,148 次。這組四分位數的 IQR 為 890.25 次。 |

## 參考資料

- [SPEC-0001｜Python 資料分析與機器學習課程](../specs/SPEC-0001-python-data-science-curriculum.md)
- [UCI Bike Sharing 資料集](https://doi.org/10.24432/C5W894)
- [pandas describe()](https://pandas.pydata.org/docs/reference/api/pandas.Series.describe.html)
- [Plotly Express](https://plotly.com/python/plotly-express/)
- [Plotly 箱形圖的四分位數演算法](https://plotly.com/python/box-plots/#choosing-the-algorithm-for-computing-quartiles)

###### tags: `Python 資料分析課程` `描述統計` `Plotly`
