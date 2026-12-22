<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <img src="docs/images/hero-light.png" alt="Word Net：讀一句話（例如「這部電影好看到我睡著了兩次。」），把網子撒在難過到開心的刻度上，揭曉參考分數 -0.50，猜 -0.45 拿到「完美！」+125 分（100 × 1.25 連擊）。五種玩法：經典、限時、生存、每日挑戰、雙人對戰" width="960">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/word-net-game/actions/workflows/deploy.yml"><img src="https://github.com/NatLee/word-net-game/actions/workflows/deploy.yml/badge.svg" alt="Deploy to GitHub Pages"></a>
  <a href="https://github.com/NatLee/word-net-game/actions/workflows/ci.yml"><img src="https://github.com/NatLee/word-net-game/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://natlee.github.io/word-net-game/"><img src="https://img.shields.io/badge/play-natlee.github.io%2Fword--net--game-8b5cf6" alt="Play on GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-MIT-22c55e" alt="Code: MIT"></a>
  <a href="src/data/packs/LICENSE"><img src="https://img.shields.io/badge/sentences-CC_BY_4.0-f59e0b" alt="Sentences: CC BY 4.0"></a>
  <img src="https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
</p>

**Word Net** 是一個猜情緒的網頁小遊戲。讀一句話，把網子拖到「難過 ↔ 開心」之間你覺得的位置，看看離參考分數有多近。反諷、自嘲和幽默最考驗人，因為分數照「說話的人真正的感受」給，不照字面。

不用安裝，打開就能玩：**<https://natlee.github.io/word-net-game/>**

*A small mood-guessing game in Traditional Chinese: read a sentence, cast your net on the sad ↔ happy scale, and see how close you got to the reference score. Five modes, ranks, achievements, a shareable result card, and a two-player mode for one device.*

## 畫面

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/reveal.gif" alt="揭曉動畫：「我沒事，真的。」網子撒在 -0.45，參考分數 -0.40 掉進網裡，「完美！」彈出，分數翻牌成 +125" width="100%">
      <br><b>揭曉的瞬間</b><br>網子落下，參考分數掉進網裡
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/result-card.webp"><img src="docs/images/gallery/result-card-square.webp" alt="成績卡：經典模式 1201 分、Lv.2 捕語學徒，情緒地圖上 10 個點大多落在斜線的完美帶上" width="100%"></a>
      <br><b>成績卡和情緒地圖</b><br>點越靠近斜線，你猜得越準
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/play-desktop-dark.webp"><img src="docs/images/play-desktop-light.webp" alt="桌面版遊戲畫面：經典模式第 2 句「捷運又誤點，這禮拜第三次遲到。」，差距 0.05，顯示「完美！」+125" width="100%"></picture>
      <br><b>一句一句猜</b><br>拖動網子，按「撒網！」鎖定答案
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/duo-desktop-dark.webp"><img src="docs/images/duo-desktop-light.webp" alt="雙人對戰的揭曉畫面：「今天的下午茶是部門經理請的。」小明完美 +100，阿華差一點 +65，這句小明贏" width="100%"></picture>
      <br><b>雙人對戰</b><br>同一台裝置輪流撒網，答案一起揭曉
    </td>
  </tr>
</table>

## 怎麼玩

選一個題庫，再選一種玩法。猜得越近分數越高，連續猜準還有連擊加成，最多 2 倍。

| 玩法 | 規則 |
|---|---|
| **經典** | 10 句，沒有時間限制 |
| **限時** | 60 秒內答越多越好 |
| **生存** | 3 顆心，失手扣一顆，心扣完就結束 |
| **每日挑戰** | 每天同一組 5 句，大家拿到的題目一樣 |
| **雙人對戰** | 兩個人用同一台裝置輪流猜，6 句定勝負 |

- **600 句原創題目**，分成日常短句、話中有話、反諷、自嘲、幽默、職場、戀愛和網路用語八個題庫，每一句都有專屬的回應。
- **段位和成就**：7 個段位、26 個成就，進度會一直累積。
- **成績卡**可以存成圖片，或複製成不會洩漏答案的文字。
- **全程可以用鍵盤**，螢幕閱讀器會念出位置和結果；手機上用手指拖就好。

計分公式、成就條件和快速鍵都在[玩法說明](docs/gameplay.md)。

## 你的資料存在哪裡

名字、每一句的答案、經驗值、成就、排行榜、每日挑戰紀錄和設定，都只存在你的瀏覽器裡（localStorage），遊戲不會把任何東西傳到別的地方。清除這個網站的資料就會消失，排行榜也只是這台裝置上的排行。

## 在本機跑

需要 Node.js 22.13 以上或 24。

```bash
git clone https://github.com/NatLee/word-net-game.git
cd word-net-game
npm ci
npm run dev        # 預設 http://localhost:5173/
```

想加自己的句子，在 [`src/data/packs/`](src/data/packs/) 放一個 JSON 檔就好，不用改程式，做法見[新增句子](docs/sentence-packs.md)。

## 文件

| 文件 | 內容 |
|---|---|
| [玩法說明](docs/gameplay.md) | 計分、段位、成就、成績卡怎麼看、雙人對戰、鍵盤操作、遊戲流程圖 |
| [新增句子](docs/sentence-packs.md) | 題庫的格式、每個欄位的規則、怎麼檢查 |
| [開發](docs/development.md) | 測試、題庫報告、部署路徑、專案結構 |
| [2018 年的原版](docs/2018/README.md) | 這個遊戲以前的樣子，和現在差在哪裡 |

## 題庫和授權

- 八個內建題庫（日常短句 64 句、話中有話 110 句、反諷 81 句、自嘲 81 句、幽默 81 句、職場 110 句、戀愛 37 句、網路用語 36 句，共 600 句）的句子、參考分數及逐句回應，都是為這個專案原創的，沒有取自任何資料集或網站。參考分數是一種看法，不是標準答案；猜得跟它不一樣，不代表你錯了。
- **程式碼**用 [MIT 授權](LICENSE)（Copyright NatLee）。
- **句子、參考分數和逐句回應**（[`src/data/packs/`](src/data/packs/) 裡的 JSON）用 [CC BY 4.0](src/data/packs/LICENSE)：可以複製、改寫、商用，只要註明出處，例如「“Word Net sentence packs” by NatLee（https://github.com/NatLee/word-net-game），CC BY 4.0」。每個題庫的 `license` 欄位也寫著它的授權。
- 字型 [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) 用 SIL Open Font License 1.1；圖示 [Lucide](https://lucide.dev/) 用 ISC 授權。音效是程式即時合成的，沒有音檔。
