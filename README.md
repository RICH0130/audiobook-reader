# 有聲書圖書館（網頁版）

匯入 EPUB、PDF 或 TXT，邊聽邊讀、畫重點、寫筆記，並用 Claude 整理每章重點。

書和筆記只存在你自己的瀏覽器裡，這個 repo 只有網頁程式。

台灣口音朗讀使用你自己的微軟 Azure 語音金鑰。金鑰只存在瀏覽器裡，朗讀的文字會傳給微軟轉成語音。`lib/speech-sdk.js` 是 Microsoft Speech SDK 1.53.0（MIT 授權）。

免費的台灣口音由手機自己產生（PrimeTTS，Apache-2.0），不需要帳號，書的內容不會離開裝置。元件來源和授權見 `lib/tw/NOTICE.md`。
