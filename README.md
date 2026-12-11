# Individual_Studies
專題測試python程式碼共享
## 目前進展
由於我們的3D輸出有問題，故目前的python程式碼只有市面上那種給基本資料和數據化菜單去推測出測試者何時會發生狀況，例如做到第幾天會開始肌肉酸痛等等，需直接進入程式碼中更改數據，看之後要不要改為一個頁面輸入資料和菜單之類的再去做出孿生ai
## 使用案例圖

## 活動圖(草稿)
```mermaid
stateDiagram-v2
    [*] --> Step0
    Step0 : 0. 使用者輸入身體資訊
    Step0 -->Step1
    Step1 : 1. 使用者與AI溝通想訓練的部位及方式
    Step1 --> Step2
    Step2 : 2. 由AI生成訓練菜單
    
    Step2 --> Step3
    Step3 : 3. 產生AI使用者孿生，並且使用AI生成的菜單預測使用者之後的身體狀態
    Step3 --> Step4
    Step4 : 4. 使用者確認是否為想要的訓練方式
    
    Step4 --> Step5 : 是
    Step4 --> Step1 : 否

    Step5 : 5. 使用者開始訓練
    Step5 --> Step6
    Step6 : 6. 使用螢幕鏡頭監測使用者姿勢是否正確
    Step6 --> Step6.1 : 錯誤
    Step6 --> Step7 : 正確
    Step6.1 : 6.1 AI及時出聲提醒
    Step6.2 : 6.2 使用者調整
    Step6.1 --> Step6.2
    Step6.2 --> Step7 
    Step7 : 7. AI繼續偵測執行
    Step7 --> Step8
    Step8 : 8. 若使用者在訓練過程中受傷
    Step8 --> Step8.1 : 受傷
    Step8 --> Step9 : 安全
    Step8.1 :8.1 可與AI討論更改訓練菜單
    Step8.1 --> Step2
    Step9 : 9. 持續訓練
    Step9 --> Step10
    Step10 : 10. 完成訓練，對比一開始的孿生是否一樣
    Step10 --> [*] 
```
