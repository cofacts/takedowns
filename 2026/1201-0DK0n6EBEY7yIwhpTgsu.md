# 2026/12/01 封鎖保健食品導流 SEO 帳號

人工巡檢（每小時監控）發現一個帳號在 1 小時內連續發出 5 則附外部連結的查核回應，內容皆為保健食品介紹並導向同一批商業網站。

## 觀察

  - **帳號**：[i miss her](https://cofacts.github.io/community-builder/#/editorworks?type=0&day=365&userId=0DK0n6EBEY7yIwhpTgsu)（userId `0DK0n6EBEY7yIwhpTgsu`），2026/11/03 12:39（台灣時間）建立。
  - **全部內容都是導流**：該帳號至今共 8 則查核回應，無任何回報補充或送出的訊息；每一則都附上保健食品相關網站連結（suppranker.com、nutrientpedia.org、bupinlab.com、品牌官網），沒有任何一則不含這類連結。
  - **建立後 16 分鐘即首次投放**：第一則回應內容推薦特定品牌產品，並導向 suppranker.com 的「保健品排行榜」頁面。
  - **替品牌背書**：[第二則回應](https://cofacts.tw/reply/EDLboKEBEY7yIwhptg6Z)宣稱特定品牌「不是假冒、不是詐騙」，並附品牌官網連結。
  - **批次投放**：12/01 17:01–17:07 的 6 分鐘內連續發出 5 則，主題皆為保健食品成分，且多數掛在與成分關聯薄弱的訊息下；回應句型相近：先簡短附和或提醒就醫，再以「這篇整理得比較清楚，可以參考」導向外部連結。
  - **連結網域集中**：外部連結集中在 suppranker.com、nutrientpedia.org、bupinlab.com 與同一品牌官網，屬同一批商業內容網站。

| 發佈時間（UTC+8） | 回應 | 內容 |
| :--- | :--- | :--- |
| 2026/11/03 12:55 | [9DLDn6EBEY7yIwhpbQsq](https://cofacts.tw/reply/9DLDn6EBEY7yIwhpbQsq) | 推薦特定保健品品牌，並導向 suppranker.com 排行榜頁面 |
| 2026/11/03 18:01 | [EDLboKEBEY7yIwhptg6Z](https://cofacts.tw/reply/EDLboKEBEY7yIwhptg6Z) | 替同一品牌背書「不是假冒、不是詐騙」，附品牌官網連結 |
| 2026/11/10 11:01 | [aTJnw6EBEY7yIwhprkYU](https://cofacts.tw/reply/aTJnw6EBEY7yIwhprkYU) | 苦瓜胜肽補充品介紹，附 nutrientpedia.org 連結 |
| 2026/12/01 17:01 | [HDjWMKIBEY7yIwhpKkzN](https://cofacts.tw/reply/HDjWMKIBEY7yIwhpKkzN) | 葉黃素，附 nutrientpedia.org 連結 |
| 2026/12/01 17:03 | [JzjYMKIBEY7yIwhpQUyf](https://cofacts.tw/reply/JzjYMKIBEY7yIwhpQUyf) | 保健食品吃法，附 bupinlab.com 連結 |
| 2026/12/01 17:04 | [KzjYMKIBEY7yIwhp80wQ](https://cofacts.tw/reply/KzjYMKIBEY7yIwhp80wQ) | 葉黃素，附 nutrientpedia.org 連結 |
| 2026/12/01 17:06 | [LzjaMKIBEY7yIwhp-kzU](https://cofacts.tw/reply/LzjaMKIBEY7yIwhp-kzU) | 葉黃素，附 suppranker.com 連結 |
| 2026/12/01 17:07 | [NDjcMKIBEY7yIwhpNEw-](https://cofacts.tw/reply/NDjcMKIBEY7yIwhpNEw-) | 瑪卡，附 nutrientpedia.org 連結 |

## 判斷

依 [LEGAL.md](https://github.com/cofacts/rumors-site/blob/master/LEGAL.md) 一、6 與三、4：該帳號近期**所有**內容都不是針對訊息的實質查核，而是借查核回應的外殼，為特定保健食品品牌與商業網站導流、衝高 SEO，屬於垃圾訊息／商業推廣，違反使用者條款。回應中雖夾帶部分一般性健康常識，但每則的目的都是附上外部連結，且投放節奏（建立後即投放、短時間批次）顯示為系統性行為，而非一般的查核貢獻。

## 處置

封鎖該使用者[^block]。比照 [2021/1125-2nd-spam](../2021/1125-2nd-spam.md) 與近期同類 SEO／導流帳號的處置。檢查後該帳號未改動任何逐字稿，無須復原。

[^block]: 「封鎖」的定義沿用 [2021/1125-2nd-spam](../2021/1125-2nd-spam.md)：
    1. 於資料庫中註記此使用者為被封鎖的使用者，檢附此公告的連結。
    2. 隱藏此使用者的所有「回應」、「補充」、與「評價」。
    3. 透過被檢舉人登入過的瀏覽器，仍可在網站上看到自己的回應、補充與評價。
