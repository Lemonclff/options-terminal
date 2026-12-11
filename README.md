# POC v3.5 期權交易前風控與實盤選股終端（GitHub Pages 部署包）

## 內含檔案
- `index.html`：完整單頁 Web App（已內建 Short Put / Covered Call 10 關合規引擎、實盤雷達、富途年化計算機、實時期權鏈、`window.POC_API` 與 URL 深層連結）
- `data/market_snapshot.json`：AI（Muse）自動更新的實盤行情數據檔

## 快速部署至 GitHub Pages
1. 將 `index.html` 與 `data/market_snapshot.json` 推送到你的 GitHub Pages Repository 根目錄。
2. 開啟網址後，系統會自動讀取 `./data/market_snapshot.json` 並顯示更新時間與數據新鮮度。

## Muse 互動方式
- **自動更新行情**：請 Muse 查詢最新 `VIX`、`10Y 美債`、`SPY`、`QQQ`、`QQQM`、`NVDA`、`AAPL`、`MSFT` 實時價，覆寫更新 `data/market_snapshot.json`。
- **一鍵合約連結**：`https://你的網址/?ticker=QQQM&strategy=short_put&spot=260.51&strike=235&credit=3.10&dte=35&iv=22&contracts=1&autosign=1`
- **瀏覽器 API**：`window.POC_API.evaluateContract({...})`、`window.POC_API.injectSnapshot({...})`、`window.POC_API.getState()`
