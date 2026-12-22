[回到 README](../README.md)

# 開發

## 在本機跑

需要 Node.js 22.13 以上或 24（CI 用 24）。

```bash
npm ci
npm run dev        # 開發伺服器，網址會印在終端機上（預設 http://localhost:5173/）
npm test           # Vitest：計分、題庫檢查、成就、遊戲流程和主要畫面
npm run lint       # ESLint
npm run packs      # 題庫報告：每包的句數、分數分布、最相像的句子
npm run build      # 型別檢查 + 正式版，輸出到 dist/
npm run preview    # 在本機看 dist/ 的正式版
```

GitHub Pages 的網址在 `/word-net-game/` 底下。部署的 workflow（[`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)）會從 Pages 的設定讀出這個路徑，用 `BASE_PATH` 傳給 build。想在本機模擬一樣的路徑：

```bash
BASE_PATH=/word-net-game/ npm run build
BASE_PATH=/word-net-game/ npm run preview   # 打開 http://localhost:4173/word-net-game/
```

（Windows 的 Git Bash 會把 `/word-net-game/` 改寫成 Windows 路徑，前面再加 `MSYS_NO_PATHCONV=1`。）

push 到 `master` 時，deploy workflow 會跑 lint、測試、build，再部署到 Pages。Pull request 由 [`ci.yml`](../.github/workflows/ci.yml) 跑一樣的檢查。

## 專案結構

```text
src/
  config.ts          遊戲規則：計分、模式、生命、段位、時間、里程碑
  data/packs/        題庫（JSON）和它們的 CC BY 4.0 授權；validate.ts 負責檢查，pack-stats.ts 是題庫報告
  game/              純邏輯：計分、發牌、單人一局、雙人對戰、段位、成就、成績卡的座標、分享文字
  lib/               瀏覽器相關：儲存、排行榜、成績卡存圖、音效、深淺色
  hooks/  components/  App.tsx   畫面
docs/images/         README 的圖；src/hero.html 是封面圖的原始檔
docs/2018/           2018 年原版的教學 gif
```
