# ☀️ AI 科技早報｜2026-11-29（週日）

**16 則精選**　·　閱讀約 11 分鐘

> 💡 **今日焦點**　AI 成本與產能雙緊縮：OpenAI 改計費、台積電產能吃緊

### 📋 今日導覽

- 🏢 **公司動態**　① Google 找聯發科打造 TPU 客製 HBM5 基礎晶片　② OpenAI 12 月起合併 ChatGPT 與 Codex 額度　③ OpenAI 反訴蘋果「不當施壓供應商」　④ FCC 有條件放行 SpaceX 軌道 AI 資料中心　⑤ 台積電 3 奈米、CoWoS 吃緊 AI 產能爭奪白熱化
- 🛠️ **新工具**　⑥ Stacktrace：替 AI 代理加上即時護欄　⑦ OpenCrawl 讓 coding agent 也能多人協作　⑧ Captae：本地媒體庫＋MCP 餵給 AI 助理　⑨ clipy：邊錄螢幕邊講，人與代理都看懂　⑩ garimpo：從 Google Maps 名單一路自動收款
- 🔬 **新技術**　⑪ Hugging Face 惡意 GGUF 模型 2,400 人受害
- 🧪 **AI研究所**　⑫ astrid：可攜、能力權限控管的 OS runtime　⑬ awesome-architecture：AI 時代的系統設計入門　⑭ agents-from-scratch：不用框架手刻 AI 代理　⑮ academic-humanizer：去掉論文 AI 味、保住學術語氣　⑯ AIHOT：自己找熱點、自己寫日報的網站框架

---

## 🏢 AI 科技公司新聞

### ① Google 找聯發科打造 TPU 客製 HBM5 基礎晶片

市場消息指出，Google 正推動為次世代 AI 加速器 TPU 開發客製化高頻寬記憶體（HBM5）基礎晶片，並與聯發科合作。韓國業界擔心，記憶體與 AI 晶片的主導權將因此被削弱。若消息成真，AI 加速器的記憶體供應鏈分工將出現變化。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 市場傳出 Google 正推動次世代 TPU 的客製化 HBM5 基礎晶片開發，合作對象為聯發科，消息近日曝光，雙方尚未正式確認。 |
| **🧭 背景** | Google 長期自研 TPU 以降低對外部 GPU 的依賴，HBM 供應過去多掌握在韓國記憶體廠手中；隨著 AI 算力需求暴增，客製化記憶體基礎晶片成為新戰場。 |
| **🌊 影響** | 若合作成形，台廠在 AI 加速器記憶體與基礎晶片環節的角色將提升，韓國廠商在 HBM 規格上的話語權可能被稀釋。 |
| **🔭 後續觀察** | 後續觀察 Google 與聯發科是否正式證實、HBM5 的導入時程，以及三星、SK 海力士如何回應客製化需求。 |

🔗 [閱讀原文](https://finance.technews.tw/2026/11/28/google-partners-with-mediatek-to-advance-new-tpu-custom-hbm5-base-die/)　·　`科技新報`

### ② OpenAI 12 月起合併 ChatGPT 與 Codex 額度

OpenAI 宣布 12 月起把 ChatGPT 的 Chat 與 Work（含 Codex）使用額度合併，改以 Token 計算，並推出整合兩者的新介面。部分用戶擔憂，在相同訂閱費用下實際可用額度可能變少。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | OpenAI 將針對付費方案合併 ChatGPT 與 Codex 的使用額度，自 12 月起改以 Token 計算，並同步推出整合 Chat 與 Work 的新介面。 |
| **🧭 背景** | OpenAI 近期把 Codex 等代理式工作功能併入 ChatGPT 付費方案，原本分開計算的額度在整併後需要統一的計價方式。 |
| **🌊 影響** | 同一訂閱費用下，重度使用代理與長輸出的用戶實際可用量可能縮水，企業客戶也可能重新評估方案成本。 |
| **🔭 後續觀察** | 觀察 12 月正式上線後的實際 Token 換算比例、是否引發退訂，以及 Anthropic、Google 是否跟進調整計價方式。 |

🔗 [閱讀原文](https://www.inside.com.tw/article/43037-openai-says-heavy-chatgpt-users-may-hit-limits-sooner-as-it-merges-chat-and-work)　·　`INSIDE`

### ③ OpenAI 反訴蘋果「不當施壓供應商」

在蘋果今夏對 OpenAI 提起訴訟之後，OpenAI 提出反訴，指控蘋果「不當施壓供應商」。雙方從合作關係走向法律戰，也讓供應鏈在兩大客戶之間的選邊壓力浮上檯面。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | OpenAI 對蘋果提出反訴，指控蘋果「不當施壓供應商」；這是蘋果今夏起訴 OpenAI 之後，OpenAI 的正面回擊。 |
| **🧭 背景** | 蘋果今夏率先對 OpenAI 提訴，雙方進入法律程序；本次反訴把爭點延伸到蘋果對供應商的影響力。 |
| **🌊 影響** | 訴訟可能影響兩者在裝置端 AI 的合作節奏，供應商在兩大客戶之間的表態壓力也會增加。 |
| **🔭 後續觀察** | 觀察法院是否受理、蘋果的回應內容，以及後續是否波及 iPhone 上第三方 AI 服務的上架條件。 |

🔗 [閱讀原文](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)　·　`TechCrunch AI`

### ④ FCC 有條件放行 SpaceX 軌道 AI 資料中心

美國 FCC 有條件核准 SpaceX 部署軌道資料中心，以滿足 AI 運算需求，授權上限達 100 萬顆 Starmind 衛星。核准附帶部署時程、頻率使用與衛星退役處置等要求，技術與商業可行性仍待驗證。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 美國 FCC 有條件批准 SpaceX 的太空 AI 資料中心計畫，最多可部署 100 萬顆 Starmind 衛星。 |
| **🧭 背景** | AI 算力需求推升地面資料中心的電力與土地壓力，SpaceX 想把算力搬到軌道，因此向 FCC 申請頻率與部署許可。 |
| **🌊 影響** | 若成形，將開啟「太空算力」這條新賽道，但也會加劇軌道擁擠與天文觀測的爭議。 |
| **🔭 後續觀察** | 觀察 SpaceX 首波實際部署數量、單位算力成本，以及其它業者與監管機構是否跟進設下類似門檻。 |

🔗 [閱讀原文](https://www.inside.com.tw/article/43036-fcc-approves-spacex-plan-to-put-ai-data-centers-in-space)　·　`INSIDE`

### ⑤ 台積電 3 奈米、CoWoS 吃緊 AI 產能爭奪白熱化

隨著生成式 AI、雲端運算與資料中心需求快速成長，台積電 3 奈米先進製程與 CoWoS 先進封裝同時傳出產能吃緊，全球半導體業進入新一輪產能爭奪戰。AI 晶片從製造到封裝，任何一段卡住都會拖慢出貨。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 在生成式 AI 與資料中心需求帶動下，台積電 3 奈米製程與 CoWoS 先進封裝雙雙傳出產能吃緊，AI 產能爭奪戰升溫。 |
| **🧭 背景** | AI 晶片不只需要先進製程，還得靠 CoWoS 封裝把 GPU 與 HBM 整合在一起，兩段產能任一不足都會限制出貨速度。 |
| **🌊 影響** | 雲端業者與晶片設計公司必須提前搶產能，二線客戶可能被排到後面，交期與成本壓力層層往上疊。 |
| **🔭 後續觀察** | 觀察台積電 CoWoS 擴產進度、3 奈米客戶分配，以及需求是否加速外溢到三星或英特爾。 |

🔗 [閱讀原文](https://finance.technews.tw/2026/11/28/the-battle-for-ai-production-capacity-intensifies/)　·　`科技新報`

---

## 🛠️ AI 新工具

### ⑥ Stacktrace：替 AI 代理加上即時護欄

Stacktrace 在 Product Hunt 上主打「AI 代理的即時轉向與護欄」，針對代理執行任務時容易偏離目標的問題，提供過程中的監控與修正機制。對想把代理放進正式流程的團隊來說，這類護欄是能否上線的關鍵。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | AI 代理執行任務時容易偏離目標或做出高風險動作，缺乏即時介入的機制。 |
| **⚙️ 方法** | 以即時轉向（steering）與護欄（guardrails）在代理執行過程中監控並修正行為。 |
| **🚀 用法** | 從 Product Hunt 頁面了解產品並申請試用，再接到自家的代理工作流程中。 |
| **✨ 優勢** | 可在代理出錯前先踩煞車，降低自動化流程的風險與人工回查成本。 |

🔗 [閱讀原文](https://www.producthunt.com/products/stacktrace)　·　`Product Hunt`

### ⑦ OpenCrawl 讓 coding agent 也能多人協作

OpenCrawl 在 Product Hunt 上以「給 coding agent 的多人模式」為訴求，解決多個代理同時開發時各做各的、缺乏共享上下文的問題。對平行處理多檔案、多任務的開發流程特別有感。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 多個 coding agent 同時作業時缺乏共享上下文與協作機制，容易重工或互相衝突。 |
| **⚙️ 方法** | 主打「coding agent 的多人模式」，讓多個代理在同一專案上協作。 |
| **🚀 用法** | 從 Product Hunt 連結了解並申請使用，把現有的 coding agent 接上這層協作機制。 |
| **✨ 優勢** | 把單打獨鬥的代理變成團隊，適合平行處理多檔案、多任務的開發場景。 |

🔗 [閱讀原文](https://www.producthunt.com/products/opencrawl)　·　`Product Hunt`

### ⑧ Captae：本地媒體庫＋MCP 餵給 AI 助理

Captae 是支援 macOS、Windows 與 Linux 的本地媒體下載器與媒體庫，另附瀏覽器擴充與 MCP 伺服器，讓 AI 助理能直接取用這些素材。對需要大量整理影音素材的創作者與開發者來說，省下不少手動搬檔的功夫。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 影音素材散落在各平台，下載、整理與讓 AI 助理取用都得另外串接。 |
| **⚙️ 方法** | 提供跨平台的本地媒體下載器與媒體庫，並附瀏覽器擴充與 MCP 伺服器供 AI 助理存取。 |
| **🚀 用法** | 安裝桌面版與瀏覽器擴充，再把 MCP 伺服器接到支援的 AI 助理。 |
| **✨ 優勢** | 素材留在本地、由 AI 助理直接取用，省去手動搬檔與上傳雲端的步驟。 |

🔗 [閱讀原文](https://github.com/sol1560/Captae)　·　`GitHub 新興專案`

### ⑨ clipy：邊錄螢幕邊講，人與代理都看懂

clipy 主打「AI 原生的螢幕錄影」：錄製螢幕的同時把口述內容一併收進去，讓分享對象與 AI 代理都能理解影片重點。這解決了錄影完還要另外補說明的老問題。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 螢幕錄影完還要另外寫說明，分享給同事與 AI 代理時常缺少上下文。 |
| **⚙️ 方法** | 錄影同時收音，把口述內容轉成可讀的說明，讓人和 AI 代理都能掌握影片重點。 |
| **🚀 用法** | 安裝 clipy 桌面版，錄製螢幕並同步講解，再把連結分享給人或代理。 |
| **✨ 優勢** | 一段錄影同時服務人類觀眾與 AI 代理，減少重複說明的時間。 |

🔗 [閱讀原文](https://github.com/clipy-recorder/clipy)　·　`GitHub 新興專案`

### ⑩ garimpo：從 Google Maps 名單一路自動收款

garimpo 把小型商家開發流程整條自動化：從 Google Maps 找出商家、為每家生成預覽網站、用 WhatsApp 聯繫，再透過 Pix、Mercado Pago 或 Stripe 收款，付款後自動成交。可跑在自己的電腦、VPS 或 Vercel，並提供 API 給代理使用。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 小型商家開發流程繁瑣，找名單、做網站、聯繫、收款全靠人工。 |
| **⚙️ 方法** | 從 Google Maps 抓出名單，自動生成預覽網站，用 WhatsApp 聯繫並以 Pix、Mercado Pago 或 Stripe 收款，付款後自動成交。 |
| **🚀 用法** | 部署在自己的電腦、VPS 或 Vercel，並可透過 API 接給 Claude Code、Codex、n8n 等代理。 |
| **✨ 優勢** | 把獲客到收款整條流程自動化，適合個人或小團隊以低成本做業務開發。 |

🔗 [閱讀原文](https://github.com/matheusmongarde/garimpo)　·　`GitHub 新興專案`

---

## 🔬 ML / DL / NLP 新技術

### ⑪ Hugging Face 惡意 GGUF 模型 2,400 人受害

報導指出，Hugging Face 上出現夾帶惡意內容的 GGUF 模型檔，累計約 2,400 名受害者。對習慣直接下載社群模型的開發者而言，這是模型供應鏈安全的一記警鐘。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | 社群模型平台上的檔案缺乏嚴格審查，開發者下載 GGUF 模型後可能在本地執行到惡意內容。 |
| **💡 核心方法** | 攻擊者把惡意內容包進看似正常的 GGUF 模型檔，透過平台散布；具體攻擊鏈與載入方式原文未詳述。 |
| **📊 成果** | 報導稱累計約 2,400 名受害者；其它量化比較原文未提供具體數據。 |
| **🛠️ 實務意義** | 下載社群模型前應檢查來源與檔案雜湊，並在隔離環境載入；平台端也需要更嚴格的掃描機制。 |

🔗 [閱讀原文](https://malspark.com/blog/malicious-gguf-models-hugging-face/)　·　`Hacker News 熱門 AI 討論`

---

## 🧪 AI研究所

### ⑫ astrid：可攜、能力權限控管的 OS runtime

astrid 是一個可攜、具備能力安全（capability-secure）的作業系統，目標是讓組合式軟體在受控權限下運行。GitHub 上已累積超過一萬顆星，反映開發者對「元件可組合、權限卻不失控」的需求。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 組合式軟體缺乏可攜且具備能力權限控管的執行環境，安全邊界模糊。 |
| **⚙️ 方法** | 打造可攜式、以能力（capability）為基礎的作業系統 runtime，讓各元件在受控權限下組合運行。 |
| **🚀 用法** | 從 GitHub 取得 astrid-runtime/astrid 原始碼，依文件建置並在自家環境試跑。 |
| **✨ 優勢** | 把權限最小化落實在 OS 層，降低元件互相牽連帶來的安全風險。 |

🔗 [閱讀原文](https://github.com/astrid-runtime/astrid)　·　`AI研究所・GitHub 熱門開源`

### ⑬ awesome-architecture：AI 時代的系統設計入門

awesome-architecture 把自己定位為「AI 時代的系統設計入門」，整理 40 篇中英雙語教學、31 張真實系統架構圖（含 Claude Code、Codex、RAG、Agents）與 6 個端到端案例。對想看懂主流 AI 系統怎麼搭的人來說，是一份可直接對照的教材。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | AI 時代的系統設計資料零散，開發者難以一次看懂 Claude Code、Codex、RAG、Agent 等真實架構。 |
| **⚙️ 方法** | 整理 40 篇中英雙語教學、31 張真實系統架構圖與 6 個端到端案例。 |
| **🚀 用法** | 直接到 GitHub 閱讀，依需求挑選對應章節與架構圖。 |
| **✨ 優勢** | 用真實系統對照學習，比抽象教材更快掌握 AI 應用的設計取捨。 |

🔗 [閱讀原文](https://github.com/study8677/awesome-architecture)　·　`AI研究所・GitHub 熱門開源`

### ⑭ agents-from-scratch：不用框架手刻 AI 代理

agents-from-scratch 主張用本地 LLM、從第一原理手刻 AI 代理，不用框架、不用雲端 API，也不隱藏推理過程。對想弄懂代理內部到底怎麼運作、而不是只會串框架的人特別有用。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 多數人靠框架與雲端 API 拼代理，卻不清楚代理內部實際怎麼運作。 |
| **⚙️ 方法** | 用本地 LLM 從第一原理手刻代理，不用框架、不用雲端 API，也不藏推理過程。 |
| **🚀 用法** | clone 專案後依教學在自己的機器上跑本地模型，逐步跟著實作。 |
| **✨ 優勢** | 拆開黑箱後，除錯與客製化都更容易，也適合教學與面試準備。 |

🔗 [閱讀原文](https://github.com/pguso/agents-from-scratch)　·　`AI研究所・GitHub 熱門開源`

### ⑮ academic-humanizer：去掉論文 AI 味、保住學術語氣

academic-humanizer 針對論文與 NSF／NIH 計畫書，移除 AI 寫作的特徵，同時保留學術語氣並把主張綁回證據。它以 Claude Code、Codex、MorphMind 的技能形式提供，GitHub 星數已近 6,600。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | AI 代寫痕跡明顯的論文與計畫書容易被審查盯上，但直接改寫又怕破壞學術語氣與證據連結。 |
| **⚙️ 方法** | 以 Claude Code、Codex、MorphMind 的技能形式，移除 AI 寫作特徵，同時保留學術語氣並把主張綁回證據。 |
| **🚀 用法** | 在支援的代理工具中載入這個 skill，對論文或 NSF／NIH 計畫書執行改寫。 |
| **✨ 優勢** | 在維持論述嚴謹度的前提下降低 AI 味，省下反覆人工潤稿的時間。 |

🔗 [閱讀原文](https://github.com/AIScientists-Dev/academic-humanizer)　·　`AI研究所・GitHub 熱門開源`

### ⑯ AIHOT：自己找熱點、自己寫日報的網站框架

AIHOT 是一套「自己找熱點、自己寫日報」的網站框架，只要把信源與精選標準換成自己的，就能變成垂直領域的熱點站。GitHub 星數已破萬，顯示不少人想自建每日更新的情報入口。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 想做產業熱點站或日報，得自己搞定抓取、篩選與每日產出，門檻很高。 |
| **⚙️ 方法** | 提供一套會自己找熱點、自己寫日報的網站框架，只要替換信源與精選標準即可。 |
| **🚀 用法** | 從 GitHub 取得專案，換上自己產業的信源與挑選規則後部署。 |
| **✨ 優勢** | 快速把垂直領域的資訊聚合做成每日更新的內容站。 |

🔗 [閱讀原文](https://github.com/KKKKhazix/AIHOT)　·　`AI研究所・GitHub 熱門開源`

---

*⚠️ 今日抓取失敗的來源：VentureBeat AI*

*🤖 由 openrouter:particle-ai/particle-1:free 整理　·　產生於 2026-11-29 06:53（台灣時間）*
