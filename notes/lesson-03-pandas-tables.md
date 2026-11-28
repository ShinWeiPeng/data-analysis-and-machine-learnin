# 第 03 堂｜用 pandas 讀取與整理表格

[TOC]

## 學習目的

1. 將 CSV 讀成資料表（DataFrame），解釋一列代表什麼，檢查列數、欄數和資料型別。
2. 選出需要的欄位，依日期或數值篩選資料列，並依指定欄位排序。
3. 用 `groupby()` 計算各組的筆數與平均，解讀彙總表的一列。
4. 用 `merge()` 依共同欄位配對兩張表，檢查合併鍵是否重複、列數是否增加，以及有沒有未配對的紀錄。

課內安排為讀取與檢查 15 分鐘、篩選與排序 20 分鐘、分組彙總 15 分鐘、合併檢查 20 分鐘、測驗與訂正 20 分鐘。

## 讀取資料與檢查型別

[day.csv](../L03/day.csv) 是 UCI 的 Capital Bikeshare 每日資料，涵蓋 2011 到 2012 年。每一列代表一天，每一天有總租借次數 `cnt`、日期 `dteday` 和星期代碼 `weekday` 等欄位。在 `L03` 的 Notebook 中執行：

```python
import pandas as pd

rentals = pd.read_csv("day.csv", parse_dates=["dteday"])
print(rentals.shape)
print(rentals[["dteday", "weekday", "cnt"]].dtypes)
rentals[["dteday", "weekday", "cnt"]].head(3)
```

`shape` 顯示 731 列、16 欄。`dtypes` 顯示 `dteday` 是日期型別，`weekday` 與 `cnt` 都是整數。Jupyter 會顯示儲存格最後一個運算式的結果，因此最後一行會以表格顯示選出的三欄和前三列。`print()` 會把結果印成文字。`rentals` 是自訂變數名，代表多筆租借紀錄，改名時後面也要用相同名稱。

也可以在讀檔後執行 `rentals["dteday"] = pd.to_datetime(rentals["dteday"], format="%Y-%m-%d")`，把該欄轉成日期。

## 選欄、篩選與排序

用欄名清單選欄，用布林遮罩（Boolean mask）保留符合條件的列。查一個月時，從當月第一天起算，到下個月第一天之前。也可以用 Python 字典保存起迄日期，篩選時從字典取值。

```python
in_february = (rentals["dteday"] >= "2012-02-01") & (
    rentals["dteday"] < "2012-03-01"
)
february = rentals[in_february]
february.sort_values("cnt", ascending=False)[["dteday", "cnt"]].head(3)
```

`ascending=False` 由高到低，`ascending=True` 由低到高。先排序，`head(3)` 才能取出排序後的前三筆。2011 年 3 月的獨立練習找出 3 月 6 日 605 次、3 月 10 日 623 次、3 月 30 日 1,536 次，依租借量由低到高排列。

## 分組、彙總與索引

```python
february_summary = february.groupby("weekday", as_index=False).agg(
    days=("cnt", "size"),
    sum_rentals=("cnt", "sum"),
    avg_rentals=("cnt", "mean"),
)
```

命名彙總（named aggregation）的左邊是自訂的輸出欄名，右邊依序指定原始欄名與 pandas 支援的彙總方法。`cnt` 是原表欄名，可以用 `rentals.columns.tolist()` 查看其他欄。`int64` 是欄位型別。選方法時依照要回答的問題決定。`size` 算組內列數，即使某列的值缺失也會計入。`count` 算指定欄位有值的列數。`mean` 算平均，`sum` 算總和，`max` 找最大值。可查 [pandas 內建彙總方法表](https://pandas.pydata.org/docs/user_guide/groupby.html#built-in-aggregation-methods)。

`groupby()` 預設把分組鍵放到列索引（index），因此文字輸出中的 `weekday` 會跟一般欄名分開顯示。用 `as_index=False` 可在彙總時把它保留為欄，也可以對現有結果呼叫 `reset_index()`。

用 `.dt.year` 和 `.dt.month` 從日期欄取出年與月。按 `month` 分組會把不同年份的同一月份一起計算，按 `["year", "month"]` 分組會保留每個年月各自的結果。

## 依日期合併與檢查

租借表提供 `cnt`，日曆表提供 `day_name`。共同的日期欄 `dteday` 是合併鍵（join key）。

```python
february_calendar = pd.DataFrame({
    "dteday": pd.date_range("2012-02-01", "2012-02-29")
})
february_calendar["day_name"] = february_calendar["dteday"].dt.day_name()
calendar_incomplete = february_calendar[
    february_calendar["dteday"] != "2012-02-15"
]

february_joined = february[["dteday", "cnt"]].merge(
    calendar_incomplete,
    on="dteday",
    how="left",
    validate="one_to_one",
    indicator=True,
)

print(len(february), len(february_joined))
print(february_joined["_merge"].value_counts())
unmatched = february_joined["_merge"] == "left_only"
february_joined.loc[unmatched, ["dteday", "cnt", "day_name"]]
```

`validate="one_to_one"` 檢查兩張表是否各自有重複的日期鍵。`indicator=True` 加入 `_merge`，用 `both` 標記成功配對，用 `left_only` 標記僅左表有該日期。左合併保留左表的資料列和 `cnt`；右表缺少對應日期時，`day_name` 顯示 `NaN`。教學先用完整的一月日曆驗證 31 天皆配對，再刪除 1 月 15 日，觀察到列數仍是 31，但有 1 列未配對。

### 逐列篩選與單一判斷

比較整欄的結果是一個布林序列。直接用它篩列，例如 `table.loc[mask, ["dteday", "cnt"]]`。要用 `if` 判斷是否至少有一筆符合，寫 `if mask.any():`。逐列組合兩條條件時，各自加括號，再用 `&` 表示且、`|` 表示或。排除兩天時，保留的日期要同時不等於這兩天。

## 互動查詢練習

開啟[互動查詢 Notebook](../L03/03-rental-query.ipynb)，從上到下執行。如核心缺少套件，在一格執行 `%pip install ipywidgets`。介面可輸入單月（`2011-01`）、年份範圍（`2011-2012`）或月份範圍（`201105-201106`），再選星期、年月或日期分組。依平均每日租借量、單日最高或合計排序，可選由高到低或由低到高，並指定列數。

## 課末測驗與訂正

| 學習目的 | 測驗 | 核對結果 |
| --- | --- | --- |
| 讀取與檢查 | 讀取 CSV，解讀每列意義、表格大小與指定欄位型別。 | 731 列、16 欄，每列一天。日期欄是日期型別，租借次數是整數。 |
| 選欄、篩選與排序 | 找出 2012 年 2 月租借量最高的三天。 | 2 月 23 日 5,062 次、2 月 22 日 4,773 次、2 月 1 日 4,579 次。 |
| 分組與彙總 | 將該月按星期分組，計算天數和平均，解讀 `weekday=6`。 | 各組合計 29 天。代碼 6 是星期六，4 天共 12,051 次，平均每個星期六 3,012.75 次。 |
| 合併與檢查 | 用缺少 2 月 15 日的日曆做左合併，檢查日期鍵與配對結果。 | 日期鍵皆唯一。合併前後各 29 列，28 列配對成功。2 月 15 日未配對，`cnt` 是 4,169，`day_name` 是 `NaN`。 |

## 參考資料

- [SPEC-0001｜Python 資料分析與機器學習課程](../specs/SPEC-0001-python-data-science-curriculum.md)
- [UCI Bike Sharing 資料集](https://doi.org/10.24432/C5W894)
- [pandas 命名彙總](https://pandas.pydata.org/docs/user_guide/groupby.html#named-aggregation)
- [pandas merge()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html)

###### tags: `Python 資料分析課程` `pandas` `表格操作`
