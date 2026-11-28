# 第 02 堂｜用 Python 重做租借量分析

[TOC]

## 學習目的

學完能在 Jupyter Notebook 建立文字與程式碼儲存格，從上到下執行並重現結果。能用 Python 的變數、清單和字典表示資料，用函式封裝計算，並用迴圈和條件判斷輸出各組摘要。

本堂沿用[第一堂的五天租借資料](lesson-01-data-analysis.md)。輸出裡的「假日」指星期六與星期日。

## Jupyter Notebook

Jupyter Notebook 在瀏覽器裡顯示同一份筆記的文字、程式和輸出。**文字儲存格（Markdown cell）**可寫下問題和結論，**程式碼儲存格（code cell）**可執行 Python，按 **Shift + Enter** 會執行當前儲存格。輸出會顯示在程式下方，整份筆記儲存為 `.ipynb` 檔。

本機有可執行的 Python 3.13.7。PowerShell 的 `python` 會先找到舊版，所以課堂用完整路徑指定 Python 3.13。在課程資料夾執行以下指令，建立**虛擬環境（virtual environment）**，再安裝和啟動 Notebook。

```powershell
& 'C:\Users\hugo_peng\AppData\Local\Programs\Python\Python313\python.exe' -m venv .venv
.\.venv\Scripts\python.exe -m pip install notebook
.\.venv\Scripts\python.exe -m notebook
```

瀏覽器開啟後，新增 Python 3 筆記本 `lesson-02-bike-rentals.ipynb`。執行期間保持啟動 Notebook 的 PowerShell 視窗開啟。

## 變數、清單和平均

- **變數（variable）**可以用名稱存放資料，例如 `weekday_rentals`。
- **清單（list）**用方括號保存多筆資料。平日是 `[80, 100, 120]`，週末是 `[140, 0]`。
- `sum()` 加總清單裡的數字，`len()` 計算清單有幾筆。兩者相除得到平均值。
- `print()` 可以用逗號接收多個值，並預設用空格隔開。引號內的文字是**字串（string）**，可和數字一起輸出。

練習時曾把五筆數字都放進名為 `weekday_rentals` 的清單，得到總次數 440、天數 5、平均 $440 \div 5 = 88.0$ 次／天。程式依清單的內容計算，所以這個結果涵蓋五天。要比較平日和週末，必須各自放入對應的清單。

## 函式、字典和分組摘要

**函式（function）**讓兩組資料共用計算步驟。**參數（parameter）** `rentals` 接收呼叫時傳入的清單，`return` 把結果傳回呼叫處。

**字典（dictionary）** `groups` 將每個組名對應到一份租借清單。`for` **迴圈（loop）**從 `groups.items()` 每次取出一組，使用同一段程式輸出結果。`max()` 找出單日最高次數，`count(0)` 計算登記為零的天數，`if` **條件判斷（conditional）**只在零值天數大於零時顯示提示。

```python
weekday_rentals = [80, 100, 120]
weekend_rentals = [140, 0]

def get_zero_days(rentals):
    return rentals.count(0)

def average_rentals(rentals):
    return sum(rentals) / len(rentals)

groups = {
    "平日": weekday_rentals,
    "假日": weekend_rentals,
}

for day_type, rentals in groups.items():
    print(day_type, "平均", average_rentals(rentals), "次／天")
    print(day_type, "單日最高", max(rentals), "次")

    zero_days = get_zero_days(rentals)
    if zero_days > 0:
        print("提示：", day_type, "有", zero_days, "天登記為 0 次，請確認原始紀錄。")
```

從上到下執行後，得到以下結果。

```text
平日 平均 100.0 次／天
平日 單日最高 120 次
假日 平均 70.0 次／天
假日 單日最高 140 次
提示： 假日 有 1 天登記為 0 次，請確認原始紀錄。
```

### 提示的輸出順序

練習中曾在 `average_rentals()` 裡呼叫會印提示的 `get_zero_days()`。Python 要先算完 `print()` 裡的函式呼叫，因此提示會先於該組平均印出。最後的版本由 `get_zero_days()` 回傳天數，在迴圈中依序印出平均、最高值和提示。

假日平均 70 次／天沿用原表的 `0`。提示中的「登記為 0」只說明程式讀到的值。要判定當天確實零租借或紀錄缺失，仍須查證原始紀錄。

## 補充實作與時間分配

首次上課已完成兩組摘要和零值提示。以下補練與課末測驗預留約 75 分鐘，包含獨立作答和訂正。

| 時間 | 任務 |
| --- | --- |
| 15 分鐘 | 手動追蹤假日那一輪。寫出迴圈取到的組名和清單、平均函式收到的參數及回傳值，並解釋零值提示在哪個條件下執行。 |
| 20 分鐘 | 新增 Notebook 儲存格，獨立修改兩組摘要，讓每組多印出「有幾筆紀錄」和「租借總次數」。先用原資料手算，再用程式核對。 |
| 20 分鐘 | 測試條件判斷。先把資料改為平日 `[90, 0, 0]`、假日 `[130, 150]`，再把平日改成 `[90, 100, 110]`。每次先預測哪些組會顯示提示及提示中的天數，再執行確認。 |
| 20 分鐘 | 獨立完成下方課末測驗。重啟核心後從頭執行，檢查每個變數和函式是否在使用前已經定義。 |

## 課末測驗

在 Notebook 裡把平日清單改成 `[90, 100, 110]`，假日清單改成 `[0, 160]`。

1. 新增一個文字儲存格，寫下兩組預期的平均和單日最高值，並指出哪一組會印出零值提示。用程式碼儲存格保存接下來要執行的程式。
2. 重新啟動 Python 核心（kernel）後，從上到下執行筆記本。用同一個平均函式和同一個迴圈輸出兩組摘要，核對結果及提示是否和預期一致。
3. 說明 `rentals` 在迴圈每次執行時接收哪份清單，以及平均函式的 `return` 把什麼交回呼叫處。

## 參考資料

- [SPEC-0001｜Python 資料分析與機器學習課程](../specs/SPEC-0001-python-data-science-curriculum.md)
- [Jupyter 官方安裝說明](https://jupyter.org/install)

###### tags: `Python 資料分析課程` `Jupyter Notebook` `Python 基礎`
