# 學測作文講評 — 專案說明與進度

## 這是什麼
課堂用 PWA，用來講評學生的學測英文作文。每篇作文有四個分頁：
- **原文批改**：三種模式（純文字讓學生找錯 → 標出錯誤、點開逐一揭曉 → 顯示全部修正），旁邊有編號註記（類型、修正、說明）
- **評分**：學測五個評分項目（內容 5、組織 5、文法句構 4、字彙拼字 4、體例 2）、總分、等級尺
- **修改範文**：可以切換標示課本句型（黃色螢光）、新增內容（藍字）、對照原文
- **共同問題**：全班常見錯誤卡片
- **練習題**：自編學測題（`PR` 陣列），分「題目／範文／結構分析／關鍵句型」四個檢視

## 檔案
- `index.html`：整個 app，資料都在檔案裡的 `E` 陣列（每篇作文一筆）和 `COMMON` 陣列
- `manifest.webmanifest`、`sw.js`、`icon-*.png`：PWA 設定
- 網址：https://shuanmaker-web.github.io/essay-review/（GitHub Pages，main 分支 / root）

## 新增一篇作文的資料格式
```
{name:'作文三', stu:'S1', topic:'題目簡稱',   // stu：哪位學生（S1/S2…）；佔位題不填 stu，所有學生都看得到
 prompt:'<b>題目</b>：…',
 paras:[[ '一般文字', ['錯的原文','修正','類型(文法/用法/拼字/內容)','說明'], '一般文字', … ], …],
 total:數字, range:'12–13', level:'可',
 rows:[['內容',分數,5,'評語'],['組織',分數,5,'…'],['文法句構',分數,4,'…'],['字彙拼字',分數,4,'…'],['體例',分數,2,'…']],
 rev:['修改範文第一段，[[課本句型|標籤]]、{{新增內容}}', '第二段…'],
 rnote:'範文說明', src:'p.32、p.34'}   // src 選填：範文用到的課本句型頁碼，預設 p.30、p.32
```

## 修改後一定要做
把 `sw.js` 第一行的版本號往上加（目前 `essay-review-v22`），iPad 才會抓到新版。

## 進度
- 2026-11-24：完成兩篇（作文一 Gap Year、作文二 晚自習／假日輔導），課本出處為 p.31、p.33
- 待辦：GitHub Pages 要在 repo 的 Settings → Pages 開啟（main / root）
- 2026-11-24：新增「練習題」分頁：練習一 志工服務時數（寫作一）、練習二 用 AI 工具寫作業（寫作二），含範文、逐句結構分析、關鍵句型與詞彙；同內容的 PDF 練習卷另外給學生寫
- 2026-11-30：加入作文三（壞習慣／線上遊戲，課本 p.35 寫作(三) 試題演練，12–14 可）；練習題新增練習三（寫作(三) 介紹校園活動，p.34 句型）、練習四（寫作(四) 畢業活動二選一，p.36 句型）；PR 陣列也支援 src；sw 版本 v3
- 2026-11-30：先放作文四（寫作(四) p.37 分組報告：領導者或組員）佔位，pending:true，只有題目＋p.36 句型（hints、tip）。收到學生作文後：補 paras、total、range、level、rows、rev、rnote，並刪掉 pending、hints、tip、type
- 2026-11-30：新增「寫作範本」分頁（T 陣列），寫作(一)～(四) 各一份兩段式填空範本：範本／逐句對照／範例三種模式，`__提示__` 會顯示成藍色虛線空格；範例分別以作文一～四的題目為題。sw 版本 v5
- 2026-12-04：加入另一位同學的兩篇：作文五 Gap Year（二）（9 分，差～可交界）、作文六 晚自習（二）（10 分，可下緣）；照片只轉錄黑筆原文，紅筆為老師批改僅供參考。COMMON 新增「Because／But／And 開頭的半句話」。sw 版本 v6
- 2026-12-06：作文四（分組報告：領導者或組員）補上學生作文，取代原本的佔位（12 分，11–13 可），範文用 p.36 句型；照片右側被切掉的字直接補全。COMMON 新增「動詞後面接 to V 還是 V-ing」。sw 版本 v7
- 2026-12-06：加入課本寫作(五) p.38–39（記敘與抒情並重文）、寫作(六) p.40–41（看圖寫作）：E 陣列新增作文七（挫折經驗，p.39 試題演練）、作文八（圖書館，p.41 試題演練，課本附圖以文字描述）兩個佔位（pending:true，hints 為課本實用句型）；PR 新增練習五（一次難忘的幫助）、練習六（下課時間的兩種樣子，兩張圖以文字描述）；T 新增寫作(五)、寫作(六) 範本，範例分別以作文七、八為題。課本 p.39、p.41 的歷屆寫作範例（106 指考寂寞、114 學測颱風假）沒有放進 app。sw 版本 v8
- 2026-12-11：作文依學生分開：上方 S1／S2 切換鈕，每位學生只列自己的作文（E 每筆加 stu）。S1＝作文一～四；原「作文五 Gap Year（二）」「作文六 晚自習（二）」改為 S2 的作文一、作文二；寫作(五)(六) 佔位題改名作文五、作文六（不填 stu，兩位學生都看得到）。sw 版本 v9
- 2026-12-11：分頁依課本 Grand Slam〈寫作〉單元順序重排：寫作範本（實用句型）→ 練習題 →〔試題演練｜學生作文〕原文批改、評分、修改範文、共同問題。學生作文＝各單元「試題演練」，放最後；第一次開啟預設寫作範本。課本的「學測重點」「歷屆寫作範例」目前沒有獨立分頁。sw 版本 v10
- 2026-12-11：新增「學測重點」（KEY 陣列）和「歷屆寫作範例」（EX 陣列）分頁，寫作(一)～(六) 各一筆，順序跟 T 一樣，用同一排單元按鈕切換。分頁順序：學測重點 → 實用句型｜範本 → 歷屆寫作範例 → 練習題 →〔試題演練｜學生作文〕。歷屆範例因為網站公開，不放課本範文全文，只放考題提示、逐句功能＋課本句型＋中文重點，並註明「全文看課本 p.xx」。也修好共同問題分頁的 bug（v7 時 COMMON 少一個逗號，最後兩張卡片壞掉）。sw 版本 v11
- 2026-12-11：歷屆寫作範例分頁加「範文全文（自編）」（EXM 陣列，每單元兩段）：Shuan 要課堂用全文，但課本範文有版權、網站公開，所以依同一題歷屆考題另寫原創範文（套課本句型、約 155–195 words），課本原文仍請看課本；另一個檢視是原本的課本範文逐句分析。sw 版本 v12
- 2026-12-11：練習題新增練習七「讓人笑 vs. 讓人生氣的網路內容」（改編自 Enjoy English 05/14 Posting Ennui、rage bait、05/21 Memes）：第一段用寫作(五) p.38 描述經驗句型，第二段用寫作(一) p.30 表態＋實行計畫句型；範文約 210 words，融入雜誌 Key Words（come across、be flooded with、exposure、genuine、amusing、relatable）。sw 版本 v13
- 2026-12-11：導覽改成「單元優先」：最上排是寫作(一)～(六) 單元按鈕（標題下方顯示「目前單元」），下面分頁都只顯示該單元的內容。內容區上方有單元列：練習題列出該單元的練習（依 type 的第一個「寫作(X)」歸類，練習七歸寫作(五)）；原文批改／評分／修改範文有 S1／S2 切換＋該單元作文（E 依題目「課本 p.31/33/35/37/39/41」自動對應單元）；共同問題全單元共用。sw 版本 v14
- 2026-12-11：單元分兩類：「Grand Slam」寫作(一)～(六)、「Enjoy English 延伸」延伸(一)（T 每筆可加 ext:true；ext 單元畫面上的「課本 p.xx」改顯示來源，「歷屆寫作範例」分頁名稱改「範例文章」）。新增完整單元 延伸(一)｜現象分析：趨勢＋原因＋回應（素材：Enjoy English 05/14 Posting Ennui、English Highlights 分數用法、rage bait、05/21 Memes），刻意用 Grand Slam 沒用過的句型：Have you ever noticed that…? / According to… / Half of…, compared with only… / Part of this shift comes from… / On top of that…, which explains why… / It is not that…; rather… / The biggest advantage of… is that… / That said… / After all, what matters is not… but…。內容：KEY、T（範例以作文七為題）、EX（雜誌原文三段逐句分析）＋EXM（posting ennui 自編範文）、練習七改寫（u:6，另用 refer to、whereas、turn A into B、The more…the more…、Only when… can we…、It is high time we + 過去式）、E 新增作文七 佔位（u:6，圖表題：300 位學生分享方式 1/2、1/3、1/6，自編數據）。E／PR 可用 u 欄位直接指定單元。sw 版本 v15
- 2026-12-11：延伸(一) 練習七與作文七對調：作文七（試題演練，pending）改為 meme vs. rage bait（hints 用 refer to／whereas／turn A into B／Only when… can we…／It is high time we + 過去式；原練習七範文存在 E 的 ref 欄位（之後改名 model 並顯示））；練習七改為圖表題（300 位學生分享方式 1/2、1/3、1/6），重寫範文、結構分析、關鍵句型；T 範例題目標籤改為練習七。另有兩份 PDF：練習七圖表題練習卷、作文七試題卷。sw 版本 v16
- 2026-12-11：作文七加上範文給學生照著寫：E 新增 model 欄位（flow＋paras），viewPending 有 model 時在提示下面顯示「範文：照著這個架構寫」（全文＋標示句型＋逐句架構）。作文七試題卷 PDF 加第三頁範文與逐句架構。sw 版本 v17
- 2026-12-11：延伸(一) 的「實用句型｜範本」改成作文七（meme vs. rage bait）的填空範本，跟 Grand Slam 一樣以試題演練為題：範本／逐句對照／範例都對應作文七範文（refer to、be designed to、whereas、turn A into B、The more…、It is not that…; rather、The next time you…、Rather than…、Only when… can we…、It is high time we…）。練習七（圖表題）的句型仍在練習題分頁。sw 版本 v18
- 2026-12-11：延伸(一) 範本加繁中翻譯：T 的 paras 每列可加第 4 欄（範本中文，含 __空格__）和第 5 欄（範例句中文）。範本檢視顯示範本中文；逐句對照顯示英文範例＋中文；範例檢視在範文下方加「中文翻譯」。Grand Slam 單元沒有這兩欄，畫面不變。sw 版本 v19
- 2026-12-13：加入 S1 作文五（寫作(五) p.39 挫折經驗：籃球冠軍賽輸球，14 分，13–15 可），範文用 p.38 句型。共用佔位題（不填 stu 的 pending）不刪，因為 S2 還沒交；eIn 改成：某位學生在該單元已有自己的作文時，就不再列出共用佔位題。sw 版本 v20
- 2026-12-16：延伸(一)「實用句型｜範本」加第二份作文七範本（meme vs. rage bait）：T 每筆可加 `vlabel`（範本名稱）和 `alts`（其他範本陣列，每份有 vlabel、vnote、flow、paras，其餘欄位沿用主範本），畫面上方出現「範本一／範本二」切換。範本二結構：第一段 問句開場→經驗一（meme）→經驗二（rage bait）→歸納差別→分析原因；第二段 表態→引用事實（According to，牛津 2025 年度代表字）→做法一→做法二→讓步（That said）→結尾（After all, what matters is not… but…），範例約 265 words，含中文翻譯。sw 版本 v21
- 2026-12-18：新增第三類單元「學測模考」（T 每筆可加 `mock:true`，同時保留 ext:true；上排出現「學測模考」群組，範例文章的逐句分析改成分析自編範文）。第一個模考單元「第7回｜看圖寫作：兩種旅遊地點」（u:7，題目出自第7回學測模考 第參部分 二；兩張圖以文字描述：A 山頂歡呼的登山客、B 海邊躺椅放鬆）。內容：KEY 重點五條；T 範本一（圖 A → 圖 B → 歸納；選山）＋範本二（共同點開場 → In sharp contrast；選海），都有繁中翻譯；EX＋EXM 範文（第二段選第三種類型「古鎮老街／鹿港」）與逐句分析；PR 練習八（跟團 vs. 自助旅行，看圖）；E 作文八 佔位（pending，不填 stu）。句型刻意跟 Grand Slam 寫作(六)、延伸(一) 不同：In Picture A, we can see… / With + O + p.p. / Picture B, on the other hand, presents… / While A…, B… / If I had to pick…, I would go for… / What I love most about… is… / It was… that… / Not only does…, but it also… / leave sb with… / There is nothing like V-ing。sw 版本 v22
