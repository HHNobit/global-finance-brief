# 環球財經快報：更新規格

## 檔案
- index.html：版面。更新內容時不要動。
- issues/index.json：日期陣列，最新在最前。issues/YYYY-MM-DD.json：每天一份新聞。
- reports/index.json、reports/<id>.json：產業分析。
- stocks.json：台股供應鏈價量。
- media/weekly.json：{video, poster, label, updated}。
- tools/video-scene.html、tools/video-render.txt：短片版型與輸出程式（存成 .py 執行；路徑要改成當次工作資料夾）。

## 共通文字規則
- 繁體中文、台灣用語、短句。«關鍵字» 顯示重點色，‹風險或下跌› 顯示警示色，每句最多一兩個。
- 時間一律台北時間。made / date / updated 欄位寫 "YYYY/MM/DD HH:MM"，用實際完成時間。

## issues/<日期>.json
沿用前一期的欄位：date, wd, made, lead, sum, items, market, profit, cal, hot_min(3), gaps。
- items 每則：id, cat(政策|資源|總經|產業|企業), reg(美洲|中俄|歐盟|中東|日韓), star(1-3), when, title, fact, src[{n,u}], dir(走勢一到兩字：升溫、降溫、轉折、持續、分化、僵持、震盪), trend(走勢分析), ind[受影響產業，開頭 + 受惠、- 承壓、~ 留意], tags[熱門主題]。
- 只有 profit 圖表對應的新聞才加 chart:1。沒有這張圖就不要加。
- tags 用固定名稱：AI、低軌衛星、機器人；出現新的大主題可以新增。同一期滿 3 則，網頁自動顯示成熱門分類。
- cal：[月/日, 星期, 時間或空字串, 事件, 1=重要]，未來兩週，照時間排序。

## reports/<id>.json
欄位：id, name, heat, date, title, verdict, stats, chart, trends, leaders, rising, chain(lv 1 寬鬆 2 偏緊 3 嚴重缺), watch。照現有檔案的形狀更新。

## stocks.json
{dates, asof, updated, stocks[]}。dates、close、vol 長度必須一致，取最近 18 至 22 個交易日；vol 單位是張（股數除以 1000）。mhigh / mlow 是這段期間的最高與最低。
- 官方價量：證交所 STOCK_DAY（用雲端瀏覽器開 https://www.twse.com.tw/rwd/zh/afterTrading/STOCK_DAY?date=YYYYMM01&stockNo=代號&response=json）。
- 均線、RSI、KD：https://rsi.pttstock.tw/stock/代號/ 。估值區間、法人、營收：https://finlab.finance/stocks/代號 。
- 收盤價以證交所為準。用 5 日均線核對技術指標網站的日期。指標日期較舊時，把日期寫進 ma_date。
- evidence：公開確認、市場報導、題材。沒有公司證實的供貨關係不能寫成公開確認。
- 只寫客觀位置。不寫進場價、目標價、買進賣出或加減碼建議。
