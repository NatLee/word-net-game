[回到 README](../README.md)

# 新增句子

句子放在 [`src/data/packs/`](../src/data/packs/)，一個 JSON 檔是一個題庫。新增一個檔案，裡面的句子就會加進遊戲，首頁的「題庫」也會多一個選項，不用改程式。

```json
{
  "id": "my-pack",
  "title": "我的題庫",
  "language": "zh-TW",
  "source": "原創：為 word-net-game 撰寫的句子和參考分數。",
  "license": "CC-BY-4.0",
  "sentences": [
    {
      "id": "mine-001", "text": "今天的晚餐超好吃！", "score": 0.8, "tags": ["吃"],
      "feedback": {
        "hit": ["這頓晚餐的滿足，你嚐對了。", "好吃的那一口，你有接住。"],
        "edge": ["超好吃的讚嘆，情緒比普通吃飽更亮。"],
        "higher": ["晚餐很好吃，還沒拿到終身免費餐券。"],
        "lower": ["這份好評不是踩雷，別把晚餐讀成廚餘。"],
        "neutral": ["這不是晚餐打卡，是吃得很滿足。"]
      }
    }
  ]
}
```

| 欄位 | 規則 |
|---|---|
| `id`（題庫） | 小寫英文、數字和 `-`，不能跟別的題庫重複 |
| `source` | 句子和分數從哪裡來。用別人的資料集時，寫上出處 |
| `license` | 句子和分數的授權，用 SPDX 代碼（例如 `CC-BY-4.0`）。這個資料夾的 [LICENSE](../src/data/packs/LICENSE) 說明內建題庫都是 CC BY 4.0；加入別的授權的題庫時，記得一起更新 |
| `sentences[].id` | 小寫英文、數字和 `-`，**所有題庫加起來**不能重複。紀錄和每日挑戰靠它認句子，發佈後不要改 |
| `sentences[].text` | 1–60 個字 |
| `sentences[].score` | 參考分數，-1 到 1，兩位小數 |
| `sentences[].tags` | 顯示在句子下方的小標籤，可以是空陣列。`反諷`、`自嘲`、`幽默` 三個標籤各有一個成就（[`src/game/achievements.ts`](../src/game/achievements.ts) 的 `TAG_GOALS`） |
| `sentences[].note` | 選填，揭曉後顯示的說明，適合反諷或容易猜錯的句子 |
| `sentences[].feedback` | 必填。`hit`、`edge`、`higher`、`lower`、`neutral` 各提供至少一句針對該文本的回應；可放多句輪替，同一分支不能有重複文案。`higher`／`lower` 對應玩家猜得比參考更開心／更難過，猜反時也使用相應方向的文案 |

另外兩條規則，`npm test` 也會檢查：
- 所有題庫加起來，不能有兩句一樣的句子（只差標點或空白也算一樣）。
- 每個題庫至少要有 15% 的句子偏難過（-0.25 以下），15% 偏開心（+0.25 以上），不能全擠在中間。

改完跑 `npm test`。格式有錯時，測試會列出每個問題和位置，例如：

```text
Error: Sentence packs are invalid:
- ./packs/my-pack.json sentences[1].score: must be a number from -1 to 1
```

想看分數分布夠不夠散、有沒有寫得太像的句子，跑 `npm run packs`。它會列出每包的句數、有幾句附解說、五個情緒區間各有幾句，以及字面最相像的句子組合。

每日挑戰是從所有句子裡，用日期決定挑哪 5 句。所以加了句子之後，當天和之後的每日題目會跟著改變。
