# 第 04 堂｜資料品質與清理

[TOC]

## 學習目的

- 能依觀察單位與欄位規則，找出缺值、重複列、無效日期、超出範圍的數值與值得查證的異常值。
- 能用同列的欄位關係或可信原表，決定要修正、保留、標記或移除哪些紀錄。
- 能在副本上清理，重跑原本的檢查，並記錄每個處置的理由與前後列數。

課內安排為缺值 15 分鐘、重複與日期 20 分鐘、範圍與異常值 20 分鐘、清理與複查 15 分鐘、測驗與訂正 20 分鐘。

## 練習資料與欄位規則

[六月練習資料](../L04/day-practice.csv)與[七月測驗資料](../L04/day-quiz.csv)由 UCI 自行車每日資料擷取，並人工加入問題。每列代表一天。`instant` 是原表的紀錄編號，可以用來核對同一筆資料。

| 欄位 | 資料規則 |
| --- | --- |
| `dteday` | 日期須有效，每天應只有一筆。 |
| `cnt` | 每日租借總次數，應有值且為非負整數。 |
| `casual`、`registered` | 未註冊與已註冊使用者的租借次數，兩者相加應等於 `cnt`。 |
| `hum` | 濕度比例，應在 0 到 1 之間。 |

## 檢查方法與處置依據

| 問題 | 如何定位 | 如何判斷處置 |
| --- | --- | --- |
| 缺值 | 用 `isna().sum()` 計算各欄缺值，並用 `.loc` 顯示問題列。 | 零次租借和資料缺失的意義不同。若兩個分項可信，可加總補回 `cnt`。 |
| 完全重複 | 用 `duplicated(keep=False)` 標出整組重複列。 | 確認所有欄都相同後，用 `drop_duplicates(keep="first")` 保留一份。 |
| 無效日期 | 用 `pd.to_datetime(..., format="%Y-%m-%d", errors="coerce")`，找原欄有填值但轉換後為 `NaT` 的列。 | 用 `instant` 查 UCI 原表。實際日期須有來源佐證。 |
| 超出欄位範圍 | 用 `cnt < 0` 或 `(hum < 0) \| (hum > 1)`。 | 檢查欄位定義，回查同一筆原始紀錄後修正。 |
| 異常值（outlier） | 用 `sort_values("cnt", ascending=False)` 找出值得查證的高值。 | 比較附近紀錄可提出疑問。先檢查分項加總，再與同一筆來源紀錄比對。 |

六月資料是 31 列、7 欄。`cnt` 有一筆空白，讀入時 pandas 用 `float64` 表示包含 `NaN` 的欄位。6 月 12 日的分項 477 與 4,495 可補回總次數 4,972。紀錄 `524` 有兩列完全相同，去重後少一列。無效日期 `2012-06-31` 經原表查證應修為 `2012-06-18`。6 月 21 日的負租借次數、6 月 24 日的濕度 1.25 也都依原表修正。紀錄 `543` 的 45,000 次雖然等於兩個分項的總和，三欄仍與原表不同，應一起恢復為 7,442、1,077、6,365。

## 清理與複查

在 `L04` 的 Notebook 執行以下程式。這裡用七月測驗資料示範完整流程。

```python
import pandas as pd

quiz_raw = pd.read_csv("day-quiz.csv")
source = pd.read_csv("../L03/day.csv")
reference = source.set_index("instant", verify_integrity=True)
quiz_clean = quiz_raw.drop_duplicates(keep="first").copy()

missing_cnt = quiz_clean["cnt"].isna()
quiz_clean.loc[missing_cnt, "cnt"] = (
    quiz_clean.loc[missing_cnt, "casual"]
    + quiz_clean.loc[missing_cnt, "registered"]
)

parsed_dates = pd.to_datetime(
    quiz_clean["dteday"], format="%Y-%m-%d", errors="coerce"
)
invalid_date = quiz_clean["dteday"].notna() & parsed_dates.isna()
negative_cnt = quiz_clean["cnt"] < 0
invalid_hum = (quiz_clean["hum"] < 0) | (quiz_clean["hum"] > 1)

quiz_clean.loc[invalid_date, "dteday"] = (
    quiz_clean.loc[invalid_date, "instant"].map(reference["dteday"])
)
quiz_clean.loc[negative_cnt, "cnt"] = (
    quiz_clean.loc[negative_cnt, "instant"].map(reference["cnt"])
)
quiz_clean.loc[invalid_hum, "hum"] = (
    quiz_clean.loc[invalid_hum, "instant"].map(reference["hum"])
)

record_id = 556
rentals = ["cnt", "casual", "registered"]
same_record = quiz_clean["instant"] == record_id
assert same_record.sum() == 1
quiz_clean.loc[same_record, rentals] = (
    reference.loc[record_id, rentals].to_numpy()
)
```

在 `.loc[條件, 欄名]` 中，等號左側選出要改的格子，右側提供要寫入的值。`reference` 以 `instant` 為索引，`map()` 可以按各列的紀錄編號取出原表的值。若篩選結果是空表，用 `same_record.sum()` 檢查整個遮罩有多少筆符合。`head(3)` 的輸出只代表前三列。六月的異常紀錄是 `543`，七月則是 `556`。用同一個 `record_id` 同時控制選列與來源查詢，可以避免兩邊編號不一致。

完成修正後，用 `quiz_clean` 重算缺值、日期唯一性、日期解析、欄位範圍和租借分項加總。對被改動的異常值，再確認同一筆紀錄與原表相符。分項加總檢查即使原值彼此一致也會通過，因此它和來源比對回答的是兩個不同問題。

## 課末測驗與訂正

| 測驗項目 | 核對結果 |
| --- | --- |
| 找缺值及重複列 | 7 月 5 日缺少 `cnt`，由 1,405 與 4,836 補為 6,241。紀錄 `549` 標出兩列，移除一列。 |
| 找無效日期與超範圍值 | 紀錄 `550` 日期無效，`554` 的濕度是負值，`555` 的租借次數是負值。依各編號查原表後修正。 |
| 判斷如何處理高值 | 紀錄 `556` 的 20,000 次與分項相符，但回查原表後，三欄應為 6,569、998、5,571。 |
| 清理後複查與列數 | 測驗資料由 11 列降為 10 列，只有去重減少列數。重跑缺值、日期、欄位範圍和租借加總檢查，問題筆數皆為 0。保留的紀錄值也已與 UCI 原表核對。 |

## 參考資料

- [SPEC-0001｜Python 資料分析與機器學習課程](../specs/SPEC-0001-python-data-science-curriculum.md)
- [UCI Bike Sharing 資料集](https://doi.org/10.24432/C5W894)
- [pandas to_datetime()](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
- [Google Machine Learning Crash Course 練習](https://developers.google.com/machine-learning/crash-course/exercises)
- [Kaggle Data Cleaning](https://www.kaggle.com/learn/data-cleaning)

###### tags: `Python 資料分析課程` `pandas` `資料品質`
