# 2026/12/06 公告違規帳號與處理方式（ZENTO 交易所「防詐聲明」洗版）

每小時例行監控發現，一個新的 LINE bot 使用者在 14 分鐘內連續送出 4 篇「ZENTO交易所平台」名義的「防詐聲明」訊息。這類以送出訊息（article）洗版的行為不在偵測機器人的範圍內（`reason` 皆為空字串），因此人工調查。

## 觀察

  - **帳號**：[敏銳的仁武李](https://cofacts.github.io/community-builder/#/editorworks?type=2&day=365&userId=j4S8C_AvXjEZc5q0srFY3UnVxuI9FI5erGcskqBGS-9TW3_X4)（userId `j4S8C_AvXjEZc5q0srFY3UnVxuI9FI5erGcskqBGS-9TW3_X4`），2026/12/06 16:03 首次使用（經 LINE bot），至今送出的 4 篇訊息、4 筆回報補充即為其全部內容，沒有查核回應，也沒有編輯過逐字稿。
  - **內容方面的觀察**：4 篇是同一份聲明的改寫版本，結構完全相同：
    1. 標題「ZENTO交易所平台（關於…／防詐聲明／防詐公告）：警惕…假冒律師…」；
    2. 一段泛論「假冒律師、追回款項」的二次詐騙手法；
    3. 都附上同一則 Cofacts 查核回應連結 [DznSO6IBEY7yIwhp5USs](https://cofacts.tw/reply/DznSO6IBEY7yIwhp5USs)（該回應為二次詐騙廣告，作者已於 [2026/12/03](https://github.com/cofacts/takedowns/blob/master/2026/1203-xTmzO6IBEY7yIwhps0Nl.md) 被封鎖）；
    4. 結尾都是 ZENTO 交易所平台的企業形象宣傳，例如「ZENTO交易所平台以投資服務、交易安全、資產管理、人工智慧技術應用及平台穩定性作為發展方向」，並以「特此聲明。ZENTO交易所平台」署名。

    |發佈時間|內容|
    |---|---|
    | 2026/12/6 16:17:38 | [ZENTO交易所平台防詐公告：留意網路假案例、冒名法律諮詢與資產追回陷阱](https://cofacts.tw/article/co9p0l6u95oy) |
    | 2026/12/6 16:15:27 | [ZENTO交易所平台防詐聲明：警惕新型網路詐騙、假冒律師及虛假追款案例](https://cofacts.tw/article/3vqnl4qelurdi) |
    | 2026/12/6 16:08:33 | [ZENTO交易所平台防詐聲明：警惕新型網路詐騙及假冒律師引流手法](https://cofacts.tw/article/p5k1kur9dd8r) |
    | 2026/12/6 16:03:31 | [ZENTO交易所平台關於網路流傳訊息及防範二次詐騙之聲明](https://cofacts.tw/article/2vi11mq4ubcx5) |

  - **投放節奏方面的觀察**：約每 2–7 分鐘一篇，`reason` 全為空字串；4 篇都沒有該帳號自己的「搭配訊息」（cooccurrence）紀錄，不是一次轉傳多則訊息的正常流程。
  - **背景**：「Zento」出現在近期二次詐騙廣告帳號列舉的詐騙平台名單中（見 [2026/12/03 公告](https://github.com/cofacts/takedowns/blob/master/2026/1203-YznXOaIBEY7yIwhpuj8I.md)）。

## 判斷

  - 一般想查證的使用者會轉傳收到的訊息一次；同一人在 14 分鐘內持續送出同一份聲明的 4 個不同改寫版本，代表送出者手上握有並持續產生這些版本，是在 Cofacts 上建立以平台名稱為標題的頁面，而非請求查證。
  - 每篇的實質內容都是 ZENTO 交易所平台的企業形象宣傳，屬於使用者條款一、6 所禁止的廣告行為，與 [2026/08/12](https://github.com/cofacts/takedowns/blob/master/2026/0812-j4S8C_vHVBzFErDmS7pbIl_b4tFg_RKu1UpKWl0R6EvRbTGsc.md) 以送出訊息洗詐騙平台 SEO 的樣態相同。
  - 此帳號近期之**所有**內容均屬上述行為，符合使用者條款三、4 的封鎖門檻。

## 處置

循[前例](https://github.com/cofacts/takedowns/blob/master/2026/0812-j4S8C_vHVBzFErDmS7pbIl_b4tFg_RKu1UpKWl0R6EvRbTGsc.md)，依照[網站使用者條款](https://github.com/cofacts/rumors-site/blob/master/LEGAL.md)一、6 與三、4，封鎖[^block]此使用者。

[^block]: 「封鎖」的定義沿用 [2021/1125-2nd-spam.md](https://github.com/cofacts/takedowns/blob/master/2021/1125-2nd-spam.md)：
    1. 於資料庫中註記此使用者為被封鎖的使用者，檢附此公告的連結。
    2. 隱藏此使用者的所有「回應」、「補充」、與「評價」。
    3. 透過被檢舉人登入過的瀏覽器，仍可在網站上看到自己的回應、補充與評價。
