# 住院管家｜MRI 安心檢查小幫手

IPE 第 5 組 · 跨職類教學用手機網頁 · v1.2

## 手機掃碼試用

用手機相機掃描下方 QR Code。若正在手機上閱讀，直接點選網址即可開啟。

[https://cloud9tw.github.io/ipe-mri-companion/](https://cloud9tw.github.io/ipe-mri-companion/)

[![掃描 QR Code 開啟 MRI 安心檢查小幫手](https://cloud9tw.github.io/ipe-mri-companion/IPE5-GitHub-Pages.png?v=1)](https://cloud9tw.github.io/ipe-mri-companion/)

## 教學情境

謝先生住院期間安排腰椎 MRI，檢查臨時改到晚上。他有心律調節器、正在用止痛貼片，也擔心密閉空間。家屬能否陪伴，還要再確認。這個虛構案例讓學員練習如何核對資料、找出需要追蹤的問題，並把病人的顧慮帶進交班。

## 快速試用

1. [開啟 MRI 安心檢查小幫手](https://cloud9tw.github.io/ipe-mri-companion/)。
2. 選「注意事項」，在「教學演練」選 **C 卡**，按「帶入資料並核對」。
3. 核對主機和兩條導線的廠牌，查看跨廠牌提示及兩家原廠的查詢連結。
4. 按「篩檢摘要與 ISBAR」，將家屬陪伴設為「家屬表示無法陪伴」，目前感受選「我很怕密閉空間」。
5. 查看交班草稿如何更新，按「AI 整理交班追問」，再按「複製交班稿」。請接收者回述待辦、負責人和預計回覆時間。

沒有識別卡時，可直接選「查看篩檢摘要與 ISBAR」，練習交接尚待查證的裝置資料。

## 手機拍攝與相簿測試

在另一台裝置打開下表的卡片，使用小幫手的「拍攝識別卡」拍下整張卡，包含右側 QR Code。也可以先將 PNG 存入手機，再按「從相簿選取」。使用手機內建相機直接掃碼會開啟型號搜尋。

| 教學卡 | 主機 | 右心房導線 | 右心室導線 | 練習重點 |
| --- | --- | --- | --- | --- |
| [A](cards/IPE5-Card-A.png) | Medtronic W1DR01 | 5076，45 cm | 5076，52 cm | 同型號導線，分別核對長度 |
| [B](cards/IPE5-Card-B.png) | Medtronic W1DR01 | 未提供 | 未提供 | 向植入醫院或裝置團隊追查 |
| [C](cards/IPE5-Card-C.png) | Medtronic W1DR01 | Boston Scientific 7740 | Boston Scientific 7741 | 辨識主機與導線的廠牌差異 |
| [D](cards/IPE5-Card-D.png) | Abbott PM2272 | 2088TC，46 cm | 2088TC，52 cm | 核對英數混合型號 |
| [E](cards/IPE5-Card-E.png) | Boston Scientific L331 | 7740 | 7741 | 和 C 卡比較相同導線搭配不同主機 |
| [F](cards/IPE5-Card-F.png) | BIOTRONIK Edora 8 DR-T | Solia S 45 | Solia S 53 | 核對含空格與連字號的型號 |

辨識到 A～F 卡的 QR Code 時，網頁在本機帶入預設資料。若要測試影像文字辨識，可遮住 QR Code，保留廠牌、主機和導線欄位，再逐一比對原圖。

## 課堂演練

- **病人與家屬**　在「檢查時間」聽台語改期通知，確認收到後，用自己的話說出時間是否已確定、還有問題時要找誰。
- **病房與影像團隊**　使用「教學操作 · 模擬院方改期」更改時間，檢查新通知的確認狀態，討論貼片、焦慮、移位與陪伴需求由誰追蹤。
- **交班與回覆**　依 ISBAR 的身分、現況、背景、評估、請求與回覆逐項核對草稿。比較有卡和無卡時，需要追問哪些資訊。

## 執行環境與限制

| 功能 | 使用條件 |
| --- | --- |
| 教學情境、QR 比對、篩檢摘要、ISBAR 草稿 | 使用單一 HTML，免安裝套件或建置 |
| 改期與通知 | 僅在本機瀏覽器模擬，排程狀態使用 localStorage 儲存 |
| 語音 | 內嵌台語錄音，部分朗讀依賴裝置語音支援 |
| AI 影像辨識 | 依賴 MiniMentor 注入的 window.__AI__.vision，備援 OCR 需連網載入外部資源 |
| AI 交班追問 | 依賴 MiniMentor 的 window.__AI__.llm 從預設問題中挑選三項。服務無法使用時改用本機規則 |
| 原廠查詢 | 開啟外部查詢頁，由使用者核對型號、導線長度與所在地區適用條件 |

**僅使用教學模擬卡。** 在 MiniMentor 環境，未匹配教學 QR Code 的照片可能送至 AI 服務。請勿上傳真實病人的姓名、生日、裝置序號或病歷資料。

本工具供教學演練。通知與交班稿僅供畫面展示及複製，實際 MRI 安全條件須由醫療團隊查核。MVP 首頁與教案的年齡記載有差異，交班稿將年齡列為待核對。

## 專案檔案

[下載專案 ZIP](https://github.com/cloud9tw/ipe-mri-companion/archive/refs/heads/main.zip)，解壓縮後可用電腦瀏覽器開啟 `index.html`。

- [index.html](index.html) 包含介面、語音、教學流程、jsQR 與 Tesseract.js。
- [cards/](cards/) 收錄六張 1620 × 1020 的 PNG 教學模擬卡。
