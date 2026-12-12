

<div align="center">

# 👾 Piyan

**這是我的屁演**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-5865F2?style=flat-square&logo=discord&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-30363D?style=flat-square&logo=json&logoColor=white)

[使用範例](#使用範例) · [指令一覽](#指令一覽) · [運作方式](#運作方式) · [資料與隱私](docs/PRIVACY.md)

</div>

Piyan 是我大一學程式時，以 Python 和 discord.py 開發的 Discord 機器人，無AI、無複製貼上，全手搓保證。
成員可以在頻道裡設定關鍵字和回覆，也能查出誰加了哪個梗。每個伺服器各有一本字典，同一句話可以在不同地方得到不同答案。

## 使用範例

在 Discord 輸入 `/p2yan_add-reply`，將 `key` 設為「宵夜」，`reply` 設為「老地方，五分鐘後樓下見。」

> **小徐**　宵夜
>
> **👾 Piyan**　老地方，五分鐘後樓下見。

關鍵字採用**完整比對**。只設定「宵夜」時，輸入「宵夜吃什麼」或「宵夜？」都不會觸發這則回覆。

## 指令一覽

| 關鍵字管理 | 功能 |
| --- | --- |
| `/p2yan_add-reply` | 新增回覆。若關鍵字已存在，會覆寫原設定與建立者 |
| `/p3yan_remove-reply` | 刪除指定關鍵字，限目前的建立者或 VIP 使用 |
| `/p4yan_search-author` | 查詢關鍵字的建立者 |
| `/p5yan_search-amount` | 統計指定成員設定的關鍵字數量 |
| `/p6yan_key-list` | 以 Discord 嵌入式訊息列出關鍵字 |

<details>
<summary>其他互動指令與開發狀態</summary>

| 指令 | 功能 |
| --- | --- |
| `/p0yan_function` | 功能列表尚未完成，目前只回傳提示文字 |
| `/p1yan_test` | 測試機器人是否回應 |
| `/p7yan轟炸機` | 連續五次標註指定成員並傳送文字 |
| `/p8yan_代言人` | 由 Piyan 在目前頻道代發訊息 |

</details>

## 運作方式

- **事件處理**　[main.py](main.py) 使用 discord.py 接收訊息、註冊斜線指令，並分別處理標註與一般對話。
- **資料管理**　[Piyan.py](Piyan.py) 依伺服器 ID 讀寫 JSON 字典，每筆回覆都附有建立者名稱與 ID，供查詢與刪除時核對。
- **執行環境**　啟動時從環境變數 `DISCORD_BOT_TOKEN` 讀取憑證。部分功能另需本機的成員名單與回覆設定檔。

### 環境設定

1. 在 Python 虛擬環境執行 `python -m pip install -r requirements.txt`。
2. 參照 [.env.example](.env.example)，在執行環境設定 `DISCORD_BOT_TOKEN`。程式使用 `os.getenv`，不會自動載入 `.env`。
3. 確認 `Data/` 下的名單與回覆設定已備妥，再執行 `python main.py`。

> [!IMPORTANT]
> Piyan 會在判斷是否回覆前記錄訊息，也會下載傳給機器人的私訊圖片。部署前請閱讀[資料與隱私說明](docs/PRIVACY.md)，並向成員說明紀錄範圍。
