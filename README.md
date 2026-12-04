# Stella Lu｜AI 應用 × 企業 IT

**English summary** — I turn vague requirements into tools people can actually use, review, and trace. Background: M.S. in Anatomy and Cell Biology (National Taiwan University), now an IT engineer supporting enterprise networks, servers, Microsoft 365, and security, while building with AI agents (Claude Code) under a human-in-the-loop workflow.

- **Law firm case-management prototype** — turned meeting notes into a clickable prototype so the client could try every spec before development (private; demo available in interviews)
- **Paper library** — organizes research PDFs into a searchable database where every field links back to its source page ([live demo, fictional data](https://stellalu-1309.github.io/paper-library-demo/))
- **Work-log bookshelf** — turns operation logs into a browsable site, with automatic de-identification that blocks publishing if anything leaks ([live demo](https://stellalu-1309.github.io/bookshelf-demo/))

---

我把模糊的需求，做成**可以操作、可以審核、可以追溯**的工具。
背景是神經科學研究（台大解剖所碩士），現在做企業 IT 維運，也用 AI agent（Claude Code）做開發。

> 這一頁是作品集。每個作品都寫了：解決什麼痛點、系統架構、使用的技術、怎麼使用，以及遇到的困難與解法。

---

## 作品

| 作品 | 一句話 | 線上示範 | 原始碼 |
|---|---|---|---|
| 1. 律所案件歸檔示範站 | 開發前就讓客戶實際操作每一項規格 | 不公開，面試現場展示 | — |
| 2. 文獻書房 | 論文整理工具，每個欄位都能一鍵回查原文頁碼 | [打開網頁](https://stellalu-1309.github.io/paper-library-demo/)（虛構資料） | 不公開 |
| 3. 紀錄書架 | 工作紀錄做成書架網站，上傳前自動去識別化、漏遮就停止 | [打開網頁](https://stellalu-1309.github.io/bookshelf-demo/) | [bookshelf-demo](https://github.com/stellalu-1309/bookshelf-demo) |

---

### 1. 律所案件歸檔示範站

**解決什麼痛點**
- 法律事務所的案件資料散在紙本卷宗、個人電腦、行事曆裡，結案後很難再找到
- 需求是在會議中口頭討論的，客戶很難想像系統做出來的樣子，開發後才發現不是自己要的
- 案件資料敏感：誰能看哪個案件、當事人姓名要不要遮，都要先想清楚

**做法**：把規格做成可以實際點按的網頁，客戶在開發前就能試用每一項功能，有意見當場改。我負責需求訪談、整理規格、決定功能和畫面，用 AI 協作開發，逐版實測，共 15 版。示範站是為實際客戶專案做的，所以不公開，面試時可以現場操作展示。

**系統架構**
```mermaid
flowchart LR
  U["使用者瀏覽器"] --> H["index.html<br/>畫面＋程式（單一檔案）"]
  H --> V["工作台／案件／行事曆／帳務<br/>知識庫／結案資料庫／回收桶"]
  H --> P["權限判斷<br/>案件成員、角色、臨時開放"]
  H --> M["姓名遮蔽模式"]
  H <--> L[("localStorage<br/>資料只存在這台電腦")]
  C["concept.html<br/>構想頁：資料放哪裡的取捨"]
```
資料流：所有資料存在使用者自己的瀏覽器，不會傳到任何伺服器。每次畫面更新前，先依「目前登入的身分」判斷能看哪些案件、姓名要不要遮。
> 這是示範用的架構。正式系統的權限一定要由伺服器判斷，資料要放在有備份、有稽核紀錄的資料庫。

**技術**：HTML／CSS／JavaScript（單一檔案，沒有使用框架）、localStorage、Claude（AI 協作開發）

**遇到的困難與解法**

| 困難 | 原因 | 解法 |
|---|---|---|
| 依人員篩選行事曆，某個人一筆都沒有 | 範例資料沒有安排這個人參加任何行程 | 範例資料改成每個功能都測得到；之後每加一個功能就檢查範例資料有沒有涵蓋 |
| 新增案件時，自動帶入的待辦只有 2 項（應該 5 項） | **測試方法錯了，不是程式錯**：本機測試檔少了網頁編碼宣告，中文變亂碼，比對不到案件類型 | 先確認測試環境和正式環境一致，再判斷程式有沒有問題 |
| 彈出視窗關掉後，畫面一直蒙著深色 | 少了一條「隱藏的元素不要顯示」的樣式規則。一開始誤判成截圖延遲 | 補上規則，並把「猜錯」寫進修改紀錄 |
| 切換登入身分後，案件範圍沿用上一個人的「全所」設定 | 切換身分時，畫面狀態沒有重置 | 切換身分時一併重置篩選狀態，再依新身分重新判斷權限 |
| 回收桶寫「還有 29 天可復原」，使用者以為過期就救不回來 | 文字跟實際規則不一致 | 改成「隨時可以復原；N 天後主持律師才能永久刪除」 |

---

### 2. 文獻書房：論文整理工具

**解決什麼痛點**
- 讀了很多論文，最後忘記讀過什麼、想不起某個資訊出自哪一篇
- 寫論文或討論時要引用，又要翻半天
- 最危險的是：分不清某個論點是論文寫的，還是自己推論的

**做法**：把論文 PDF 整理成可以搜尋、比較、回查原文的資料庫。線上示範用的是 5 份**虛構**論文（期刊、作者、數字都是編的），由同一條處理流程產生：程式擷取 → 原文核對 → 組成網頁。每一筆擷取都要附原文逐字引文，核對不過的直接丟掉。
- 三條設計原則：只處理使用者上傳的 PDF；原文沒寫就留空，不讓 AI 補；查 PubMed 要交代來源
- 最重要的設計：每個欄位都標上原文頁碼。自動擷取一定會出錯，但每一格都能一鍵回查原文
- 筆記分成「論文說的」（必填頁碼）和「我的推論」（另外用顏色標示）

**系統架構**
```mermaid
flowchart LR
  PDF["論文 PDF<br/>只在本機"] --> S1["step1 純程式擷取<br/>每頁文字、參考文獻、圖說"]
  NCBI["NCBI E-utilities<br/>PubMed 書目"] -->|擷取時查詢一次| S1
  S1 --> C["填寫者（AI 或人）<br/>每筆附頁碼＋原文"]
  C --> S2["step2 驗證器<br/>原文對不上就丟掉"]
  S2 --> S3["step3 組成單一網頁"]
  S3 --> B["瀏覽器：書架、實驗卡、比較表、關聯圖"]
  B <--> N[("localStorage<br/>我的筆記")]
```
資料流：PDF 只在本機處理，不會上傳（也有版權考量）。系統本身不含 AI 呼叫，AI 只是「填寫者」之一，交出的每一筆都要經過驗證器核對。整理好的資料寫進單一網頁裡，打開網頁時不會對外連線。

**技術**：Python 3（命令列工具）、pdftotext（poppler／xpdf）、NCBI E-utilities API、HTML／CSS／JavaScript（單一檔案）、localStorage

**怎麼使用**：直接打開[線上示範](https://stellalu-1309.github.io/paper-library-demo/)（虛構資料，點兩下就能看，不需要安裝）

**遇到的困難與解法**

| 困難 | 原因 | 解法 |
|---|---|---|
| `0.57 Hz` 被讀成「引用第 57 條」 | 上標式引用轉成純文字後，跟統計數字混在一起 | 規則收緊成「小寫字母後面緊接數字」才算引用，**寧可漏抓也不錯抓**；正確解法是讀 PDF 的字型大小與基線（規劃中） |
| 跨頁的參考文獻整段掉 | 作者名被切在欄位邊緣 | 讀到多少留多少，**不補、不猜**，並在畫面上標示 |
| Windows 上 pdftotext 打不開檔案 | 檔案路徑有中文 | 先複製到純英數的暫存路徑再處理 |
| 關鍵實驗條件在正文找不到 | 很多條件只寫在圖說或補充資料 | 擷取範圍涵蓋正文、Methods、圖說、補充資料 |

---

### 3. 紀錄書架

**解決什麼痛點**
- 工作紀錄散在各個對話和檔案裡，需要時找不到，同類問題下次又要重查
- 想把經驗整理出來分享，又怕不小心把客戶名稱、人名、內網 IP 放出去

**做法**：紀錄依客戶和主題排成「書架上的書」。同一份原稿產生兩個版本：本機完整版保留真名；上傳版自動去識別化，產生後再自動檢查有沒有漏遮，**有漏就刪掉上傳版、停止**，不靠人眼檢查。我實際使用的版本有 23 份紀錄，另外把技術內容改寫成 10 本書、147 篇的 MIS 技術手冊，並用 AI agent 對照原廠官方文件查證、修正了 82 篇。這兩份都不公開，公開的是用虛構資料做的[示範版](https://github.com/stellalu-1309/bookshelf-demo)。詳細說明：[專案說明：紀錄書架](專案-紀錄書架.md)

**系統架構**
```mermaid
flowchart LR
  A["新紀錄 .md"] --> B["收件匣"]
  B -->|"build.py 匯入"| C["原稿＋書目.json"]
  C --> D["build.py"]
  M["對照表.json<br/>只在本機"] --> D
  T["template.html"] --> D
  D --> E["本機完整版.html<br/>真名，只在本機"]
  D --> F{"漏遮檢查"}
  F -->|有漏| X["刪掉上傳版、停止"]
  F -->|通過| G["上傳版 index.html"]
  G --> H["GitHub"]
```
資料流：build.py 讀每份紀錄開頭的四行（客戶／主題／日期／標題）自動分類，接著照對照表換名字、用規則遮內網 IP，最後掃描「上傳前必須消失的字」和格式。對照表永遠不離開本機。

**技術**：Python 3（只用標準函式庫）、正規表示式、HTML／CSS／JavaScript（單一檔案模板）、marked（Markdown 轉網頁）、DOMPurify（清除危險內容）、Claude Code（AI 協作開發）

**怎麼使用**：直接打開[線上示範](https://stellalu-1309.github.io/bookshelf-demo/)；在本機重新產生網頁：`python build.py`（只需要 Python 3）

**遇到的困難與解法**

| 困難 | 原因 | 解法 |
|---|---|---|
| IP 緊貼著中文字時沒有被遮 | 第一版規則用「字的邊界」判斷，中文字也被當成字的一部分 | 改成「前後不是數字或點」才算一個 IP |
| 技術名詞被誤判成英文人名（名詞裡剛好包含某個英文名字） | 用「包含」比對 | 英文名字改成整個字比對 |
| 對照表沒列到的人名，檢查抓不到 | 檢查只認得已知的字 | 加做一輪姓氏掃描，又找出 4 個名字補進對照表 |
| 技術手冊有些內容已經過時 | 原始資料是幾年前寫的 | 用 AI agent 分工，每篇對照原廠官方文件，修正 82 篇；查不到就標「未查證」 |
| 手機上文章要左右滑才能讀 | 版面欄寬被最長的那行指令撐開 | 欄寬限制在螢幕寬度內，長指令在自己的框框裡捲動；之後每次修改都自動檢查所有頁面在 3 種螢幕寬度下有沒有超出（共 678 個畫面） |

---

## 我怎麼跟 AI 協作

三個作品共用同一套原則：

| 原則 | 實際做法 |
|---|---|
| 先看、再規劃、最後才改 | 修改正式環境前，AI 只能讀；規劃好、有退回方案，人工審核後才動手 |
| 不確定的不要講成事實 | 原文沒寫就留空；查不到就標「未查證」 |
| 每一步都留紀錄 | 操作紀錄寫下實際執行的指令和檢查結果，猜錯、沒驗證到的也照實寫 |
| 資料保護交給程式檢查 | 上傳前自動掃客戶名稱、內網 IP、email，有一筆就不產生 |

---

## IT 實務案例

三個真實處理過的問題。已去除客戶資訊，只留技術過程。

1. [中毒電腦處理：隔離、追 C2、複查殘留](案例/01-中毒電腦處理.md)：發現木馬放了一份專門擋防毒的 WDAC 政策
2. [新增 DC 失敗（錯誤 1908）](案例/02-新增DC失敗.md)：常見原因全部排除後，用清理殘留物件解決，並寫清楚真正原因還沒證實
3. [NAS 權限重新設計](案例/03-NAS權限重新設計.md)：先存基準、找出矛盾設定，再規劃「先加新的、測過再刪舊的」

技術範圍：FortiGate、UniFi、Synology NAS、Active Directory、Microsoft 365／Intune、Yeastar 電話系統、VMware ESXi／Proxmox VE、Linux、Python

---

## 聯絡

Email：stellalu1309@gmail.com
