---
name: ipad_muse_teacher_outputs
description: 以選單分流製作《用 iPad 在教學現場導入 Muse》全部實作產出：老師檔案、備課教案、教材三件套、家長通知、出口票與規準、UDL 三層任務、閱讀查證、行政減負、教學空間、安心檢查、省 Token 工作法與生活延伸。使用者說「iPad 實作產出」「教學實作選單」「照研習實作做」「做三件套／出口票／UDL 任務卡／校園探索地圖」或未指定要做哪一種教學成品時使用；先出選單確認要生成的內容，再分流製作、逐件驗收交付。
---

# iPad Muse 教學實作產出選單（選單確認 → 分流製作 → 逐件驗收）

用臺灣繁體中文（zh-TW）溝通，先給結論。來源是紅焰教學研習《iPad 上手 Muse：老師的專屬數位分身》（主 36 頁＋附錄 1 頁，https://moodlela914.github.io/ipad-muse-teacher-workshop/）的全部實作產出；進學國小範例只是預填範例，使用者換學校、年級、單元時一律以使用者資料為準，不強調移植來源。

## 第 0 步：先確認要生成什麼（選單）

- 使用者已明確指定產出（例如「做出口票」）就跳過選單，直接進第 1 步收件，並用一句話回報分流到哪一支。
- 使用者只說想做實作、沒指定內容時，呈現下面選單，請他回代號，可多選（例如 `A3a+A5`），也可回「全套教學」或「自訂組合」。一次只問這一題，不要同時追問年級單元。

```text
紅焰哥～，這次要生成哪一種？回代號即可，可多選：

【A 教學核心】
A1 老師檔案：讓 Muse 認識你的年級、科目、風格與校訂課程
A2 備課教案：拍課本／校園照片 → 40 分鐘教案＋學習單＋教師提示卡
A3 教材三件套：a 學習單（學生版＋教師版）／b 教學簡報／c 互動練習網頁，可單選或全做
A4 班級經營：家長通知完整版＋100 字短版（可改會議紀錄整理）
A5 評量：出口票 3 題＋教師判讀＋4 等級評分規準
A6 差異化：UDL 三層任務卡 A／B／C（學生版＋教師版，DOCX／PDF）
A7 閱讀與 AI 素養：典範閱讀提問＋事實查證學習單與來源卡
A8 行政減負：通知整理（老師版＋公告短訊）＋空間檢核表＋每週提醒格式

【B 建立空間】
B1 校園探索互動地圖／圖鑑：站點任務、徽章、進度，學生掃 QR 使用
B2 自訂教學空間：閱讀紀錄、班級工具等互動頁面，先確認規格再建

【C 安心與帶走】
C1 安心 7 步檢查：帳號與權限設定清單，逐項完成回報
C2 老師檢查清單＋回家任務：事實／課綱／個資／版權／發布前檢查
C3 省 Token 工作法：分聊、STATE.md、檢查點摘要

【D 生活延伸】
D1 旅行規劃比較表　D2 訂房比價表　D3 IG 年度回顧
D4 ESTA 準備清單　D5 房間／教室改裝模擬　D6 搶票準備清單

【E 全套】A1→A8＋B1 依研習順序逐件做，中場檢查點後繼續
【F 自訂組合】自己挑代號，我排順序並估每件需要的資料
```

## 第 1 步：收件（只問缺的，一次問齊）

- 先從對話、記憶與使用者上傳檔案找已給資料，不叫他重填。每支分流需要的欄位見 references，缺關鍵欄位一次列齊請他補，選填缺了就用預設並註明。
- 共用欄位：學校、年級／科目、單元或主題、學習目標、學生程度、課堂時間、來源材料（課本照片／PDF／文字／校園照片）、想要的格式（DOCX／PDF／HTML 簡報／Google 簡報／空間／純文字）。
- 使用者說「用進學範例」才預填進學國小資料（願景「健康、學力、宏觀、惜緣」、校訂課程「美麗人生」、小小森林大體驗、品味校園米其林夢饗、走 fun 進學趣）；沒說就不要把進學內容寫進他的成品。
- 日期、集合地點、校內規定、樹種樹齡、校史年份等事實，使用者沒提供或查不到就標【待確認】／【待查證】，不自行補造。

## 第 2 步：分流製作

- 依代號讀對應 reference 再動手，不要把全部 reference 一次讀完（省 Token）：A1–A8 讀 `references/teaching-outputs.md`，B1–B2 讀 `references/space-outputs.md`，C1–C3 讀 `references/safety-and-token.md`，D1–D6 讀 `references/life-outputs.md`。
- 分流到既有專門 Skill 時，先用 `muse.skill_search` 找到並讀它的 `SKILL.md` 再照做，不憑記憶重寫流程。對照：A2 教案用 ai-teacher-prep-lesson-design／hongyan-lesson-plan-coach；A3a 學習單用 ai-teacher-prep-worksheet；A3b 簡報用 redflame-teaching-html-slides（紅焰 HTML 簡報規格）或 ai-teacher-prep-presentation；A5 評量用 ai-teacher-prep-assessment／education-rubric-designer；A6 用 ai-teacher-prep-differentiation；A7 用 inquiry-fact-check-coach／hongyan-reading-comprehension-coach；C3 用 context-token-saver。找不到或不合用就照 reference 規格直接做，並說明。
- 實際建立成品，不只給大綱或建議。多件組合（A3 全套、E 全套、F 自訂）逐件做：每件完成先給開啟／下載方式與檢查結果，停下來等使用者回「繼續」才做下一件；使用者說「不須確認直接做完全部」才連續做完，最後一次交付清單。
- 文件與通知類先給大綱、使用者確認語氣與方向後再展開完整版；他已給完整資料並說直接做，就直接做完整版。
- 學生版與教師版永遠分開成檔，教師版明確標「教師版，勿發學生」；學生版不混入答案、提示或程度標籤。
- 不輸入、不蒐集學生姓名、照片、成績、健康與家庭資料；需要學生身分時只留紙本欄位，互動網頁與空間不要求登入、不儲存學生資料。會議紀錄、班級情境先去識別化再處理。
- 寄信、發布、分享、排程提醒、訂房付款前先給使用者看最終版並取得確認，不自動寄出或下訂；粉專發布另外確認。

## 第 3 步：驗收與交付

- 每件成品交付前自行檢查並回報：答案正確、對齊學習目標與年級程度、檔案或連結確實能開啟、iPad 與手機顯示不裁切不跑版、學生版無答案與個資、【待確認】／【待查證】清單列明。
- 有真實成果檔案或連結時只交付真實成果，不再附虛擬範例；做不到、打不開或需要使用者決定的地方直接說明並給替代做法，不假裝完成。
- 交付格式：先講結論，附成品開啟／下載方式、建議課堂使用時機（課前／課中／課後）、未驗證限制；多件時附清單表（名稱、開啟方式、使用時機）。
- 收尾問一句是否調整難度、題數或格式；使用者喊停或段落完成時，依 C3 寫檢查點摘要與 STATE.md，下次用摘要接續，不重講。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
