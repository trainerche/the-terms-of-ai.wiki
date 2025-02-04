# Temperature

Temperature 的主要用途是控制 LLM 在產生回應過程時，選擇 token 的隨機程度。

## 範例說明
以 Vertex AI Studio 為例，在 Chat 功能裡，將模型設定為「gemini-2.0-flash-exp」，用戶可自行調整 temperature 參數（數值範圍是 0~2，系統預設值為 1）。

![Screenshot of the temperature in Vertex AI Studio](https://github.com/trainerche/the-terms-of-ai/blob/748e9a7469e58f109362f82eebeafe27fff0ed49/Screenshot-ForBlog-VertexAIStudio-Temperature.png)

當 temperature 參數設定為「0」，表示模型每次挑選 token 機率值最高的選項，這也代表著模型回傳的內容「幾乎」是固定的。實際上，就算 temperature 設定值為 0，當用戶每次送給模型都是一樣的 prompt，模型回傳的內容還是有可能會有些許差異，並不會 100% 都產生相同內容。相反的，如果你覺得模型回傳的內容過於籠統或是簡短時，可以試著將 temperature 數值調高一些。

簡單來說，數值較低的 temperature 設定適合運用在提供用戶一種正確回應的情境；反之，temperature 偏高的情況，則適合產生多元或出乎用戶預期之外的結果。