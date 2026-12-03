# 你家水管卡在哪？排水健檢測驗

八個問題，判斷 9 種常見的排水堵塞類型，附急迫度、自救步驟、師傅處理方式與參考行情。

網址：https://fooicebo-wq.github.io/drain-check-quiz/

## 要改師傅資料

打開 `index.html`，改最上面 `CONFIG` 區塊：

- `brand`：店名
- `phone`：電話（留空就不顯示）
- `lineOA`：LINE 官方帳號 ID（`@` 寫成 `%40`；留空時按鈕會讓客人自己選好友傳）
- `formUrl` / `formFields`：選用，接 Google 表單收名單

## 網址參數

- `?src=fb`：來源標籤（有接 Google 表單時會記錄）
- `?nolead=1`：不顯示留資料表單
