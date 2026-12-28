# ☀️ AI 科技早報｜2026-12-28（週一）

**20 則精選**　·　閱讀約 13 分鐘

> 💡 **今日焦點**　AI 安全政策連環收緊：破密防護、晶片管制與 agent 治理成今日焦點

### 📋 今日導覽

- 🏢 **公司動態**　① 川普警告晶片出口法案恐讓攻台「無可避免」　② Google 跟進禁止 Gemini 破解主流密碼學　③ 中國 50 家支付系統遭 AI 入侵盜轉　④ 輝達收購 Hugging Face 成前沿 AI 關鍵拼圖　⑤ DeepSeek 等中國 AI 加速轉向華為晶片
- 🛠️ **新工具**　⑥ OpenPersonGS：單張照片生成 3D 人像　⑦ Codemon：macOS 選單列監控 coding agent　⑧ dardo：用說的操控 Mac，開源替代 Skydive　⑨ REVA：自架逆向工程工作台　⑩ gemini-web-bridge：把 Gemini Web 接進 CLI agent
- 🔬 **新技術**　⑪ DeepMind 四實驗：LLM 心智歸因左右道德判斷　⑫ AnchorOpt：agent harness 決策點植入小控制器　⑬ coding agent 記憶壞紀錄：last-place 規則保淨損失有界　⑭ CS-IF：揪出雙語混用時的指令遵循失敗　⑮ LLM 審稿人偏愛 LLM 改寫的論文？
- 🧪 **AI研究所**　⑯ forge-neo-remi：更快免 Gradio 的 AI 影像工作台　⑰ Scenario Blender 外掛：AI 素材直進視埠　⑱ inkos：小說劇本互動遊戲的故事 AI agent　⑲ dramaclaw：劇本到成片一條龍 AIGC 引擎　⑳ ai-job-search：自己機器上跑的 AI 求職框架

---

## 🏢 AI 科技公司新聞

### ① 川普警告晶片出口法案恐讓攻台「無可避免」

據報以川普名義發出的訊息警告國會共和黨人，新的晶片出口管制「最終可能 literally 引發第三次世界大戰」，並使攻擊台灣變得「無可避免」。該法案上週獲聯邦眾議院一致通過，被視為美國史上最嚴格的晶片出口法，對台灣半導體供應鏈與台海局勢影響深遠。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 以川普名義發出的訊息警告共和黨國會議員，晶片出口管制法案可能引發世界大戰、使攻台無可避免。 |
| **🧭 背景** | 該法案上週獲聯邦眾議院一致通過，是美國史上最嚴晶片出口新法，先前已報導過關。 |
| **🌊 影響** | 台海風險與半導體供應鏈成為焦點，晶片業者面臨更嚴出口管制的不確定性。 |
| **🔭 後續觀察** | 後續觀察法案實際生效與執行方式，以及台灣業者與盟國的因應動作。 |

🔗 [閱讀原文](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/)　·　`TechCrunch AI`

### ② Google 跟進禁止 Gemini 破解主流密碼學

Google 於週日（12/27）宣布更新《生成式AI禁止使用政策》，明文禁止旗下AI模型削弱廣泛使用的密碼學技術安全性，並已開始在最新 Gemini 模型 Carbon 及 Neon 部署專門的密碼分析防護機制。這是繼 Anthropic 及 OpenAI 之後，另一家限制AI模型密碼分析用途的主要AI業者。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | Google 12/27 宣布更新生成式AI禁止使用政策，禁止模型用於破解主流密碼學，並於 Gemini Carbon、Neon 部署密碼分析防護。 |
| **🧭 背景** | Anthropic 與 OpenAI 已先行限制AI模型密碼分析用途，業界憂心AI加速破解加密危及全球安全。 |
| **🌊 影響** | 主要AI業者集體封堵「AI破解加密」路線，密碼學社群與後量子遷移規劃獲得更多保障。 |
| **🔭 後續觀察** | 後續觀察防護機制的實際效果、其他業者是否跟進，以及安全研究如何因應評測需求。 |

🔗 [閱讀原文](https://www.ithome.com.tw/news/181686)　·　`iThome`

### ③ 中國 50 家支付系統遭 AI 入侵盜轉

中媒財新網報導，中國逾50家第三方支付機構的銀企直連結算帳戶近日遭駭客利用AI工具入侵，導致企業被盜轉人民幣數百萬元。同日 TechCrunch 報導亞太以高網路警戒結束2026年，疑似AI輔助攻擊鎖定中國支付業，多起資料外洩危及數百萬人個資。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 中國逾50家第三方支付機構銀企直連結算帳戶遭駭客以AI工具入侵，企業被盜轉數百萬人民幣。 |
| **🧭 背景** | 中媒財新網披露；亞太年底出現疑似AI輔助攻擊與多起資料外洩，資安警報升高。 |
| **🌊 影響** | 金融支付業成為AI攻擊熱區，銀企直連與結算帳戶的防護需求急升。 |
| **🔭 後續觀察** | 後續觀察中國監管與支付機構的補救措施，以及同類AI輔助攻擊是否擴散。 |

🔗 [閱讀原文](https://infosecu.technews.tw/2026/12/28/hackers-breach-chinese-payment-systems-millions-stolen/)　·　`科技新報`

### ④ 輝達收購 Hugging Face 成前沿 AI 關鍵拼圖

輝達執行長黃仁勳接受訪問時表示，輝達計劃成為前沿AI模型的開發者，布局範圍涵蓋語言模型、實體AI、機器人等領域。報導指出，收購 Hugging Face 是這塊版圖的關鍵拼圖，顯示輝達從晶片與基礎設施供應商進一步向上游模型層延伸。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | 黃仁勳受訪表示輝達計劃成為前沿AI模型開發者，收購 Hugging Face 被視為關鍵拼圖。 |
| **🧭 背景** | 輝達以GPU晶片與AI基礎設施聞名；Hugging Face 是全球最大的開源模型與資料集平台，握有模型生態社群。 |
| **🌊 影響** | 若成局將衝擊 OpenAI、Anthropic 等模型業者與雲端廠商的競合關係，開源社群也關注平台中立性。 |
| **🔭 後續觀察** | 後續觀察收購進度、輝達模型產品的具體布局，以及開源社群反應。 |

🔗 [閱讀原文](https://technews.tw/2026/12/28/nvidia-frontier-ai-models-hugging-face-acquisition/)　·　`科技新報`

### ⑤ DeepSeek 等中國 AI 加速轉向華為晶片

美國持續收緊中國取得先進晶片之際，深度求索（DeepSeek）、月之暗面（Moonshot）等中國人工智慧業者加速轉向華為晶片，以減輕對輝達的依賴。此一轉向反映中國「自主可控」供應鏈的推進速度加快。

| 面向 | 說明 |
| :-- | :-- |
| **📌 事件** | DeepSeek、Moonshot 等中國AI公司加速將運算轉向華為晶片，降低輝達依賴。 |
| **🧭 背景** | 美國持續收緊中國取得先進晶片的管制，先進GPU取得受阻。 |
| **🌊 影響** | 華為晶片需求大增，輝達在中國市場進一步流失；供應鏈重組牽動台廠角色。 |
| **🔭 後續觀察** | 後續觀察華為晶片產能與效能能否支撐前沿模型訓練，以及美國管制是否升級。 |

🔗 [閱讀原文](https://technews.tw/2026/12/28/chinas-deepseek-moonshot-ai-adopt-huawei-chips-to-cut-nvidia-reliance/)　·　`科技新報`

---

## 🛠️ AI 新工具

### ⑥ OpenPersonGS：單張照片生成 3D 人像

OpenPersonGS 是開源的單張照片轉 3D Gaussian Splatting（3DGS）人像與肖像管線，可在單張 RTX 3090/4090/5090 上運作。它產出 163 萬 splat、60fps 的 3D 人像，並附 agent skill、QA sweep 與離線 WebGL 檢視器。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 過去高品質 3D 人像重建需要多視角拍攝或高階設備，成本與門檻高。 |
| **⚙️ 方法** | 以單張照片搭配 3D Gaussian Splatting 管線，在單張消費級 GPU 完成人像重建。 |
| **🚀 用法** | 開源專案，可在 GitHub 取用，於 RTX 3090/4090/5090 執行，用離線 WebGL 檢視器預覽。 |
| **✨ 優勢** | 單張照片即可生成 60fps、163 萬 splat 的 3D 人像，硬體需求低，適合創作者與虛擬人應用。 |

🔗 [閱讀原文](https://github.com/justianbuilds/OpenPersonGS)　·　`GitHub 新興專案`

### ⑦ Codemon：macOS 選單列監控 coding agent

Codemon 是免費開源的 macOS 選單列監控工具，專為 Codex、Claude Code 與 Antigravity 等 coding agent 設計，全本機、免註冊。它提供未讀提醒、上下文警報、配額預測、Mac 狀態與 MCP 支援。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | coding agent 在背景執行時，用量、上下文與配額不易掌握，容易不知不覺超支或出錯。 |
| **⚙️ 方法** | 選單列常駐監控，本機讀取 agent 狀態並推播提醒與配額預測。 |
| **🚀 用法** | 下載開源專案於 macOS 安裝即可使用，無需註冊帳號。 |
| **✨ 優勢** | 零註冊、全本機，能預測配額避免超支，並整合 MCP 擴充工作流。 |

🔗 [閱讀原文](https://github.com/Lingfei-Li/Codemon)　·　`GitHub 新興專案`

### ⑧ dardo：用說的操控 Mac，開源替代 Skydive

dardo 是以 Rust 撰寫的開源 Mac 語音控制工具，標榜可作為 OpenAI Skydive 的開源替代品，透過自己的 Claude Code 跑在既有的 Claude 方案上。它也支援 ChatGPT 方案或自備模型，語音資料留在 Mac 上。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 想用語音控制電腦往往得依賴付費雲端服務，隱私與成本都是問題。 |
| **⚙️ 方法** | 透過自己的 Claude Code 呼叫既有 Claude 方案，Rust 撰寫，語音本機處理。 |
| **🚀 用法** | 開源專案，安裝後用自己的 Claude 或 ChatGPT 方案即可開始語音操控 Mac。 |
| **✨ 優勢** | 免新訂閱、語音不離開本機，隱私較佳，且不限 Claude 也可用 ChatGPT 方案或自備模型。 |

🔗 [閱讀原文](https://github.com/manurueda/dardo)　·　`GitHub 新興專案`

### ⑨ REVA：自架逆向工程工作台

REVA（Reverse Anything）是自架式逆向工程工作台，內建 AI 分析師、每檔沙箱與 MCP 工具鏈，讓安全研究人員在隔離環境中分析檔案。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 逆向分析惡意或陌生二進位檔有風險，且人工判讀耗時。 |
| **⚙️ 方法** | 以 AI 分析師輔助判讀，每檔獨立沙箱隔離執行，MCP 工具鏈串接自動化。 |
| **🚀 用法** | 自架部署後即可上傳檔案分析，適合資安研究與鑑識場景。 |
| **✨ 優勢** | 沙箱隔離降低風險，AI 加速判讀，MCP 可串接現有 agent 工作流。 |

🔗 [閱讀原文](https://github.com/EynaExp/reva)　·　`GitHub 新興專案`

### ⑩ gemini-web-bridge：把 Gemini Web 接進 CLI agent

gemini-web-bridge 透過本機 OpenAI 相容閘道，讓 Codex CLI、OpenCode、Pi、DeepSeek Harness 與 Hermes 等工具直接使用 Gemini Web。使用者不必依賴付費 API 額度即可在既有 agent 工具中呼叫 Gemini。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 許多 CLI agent 工具吃 OpenAI 相容 API，沒有付費 API 額度就難以使用。 |
| **⚙️ 方法** | 本機架設 OpenAI 相容閘道，把 Gemini Web 包成標準 API 端點供工具呼叫。 |
| **🚀 用法** | 安裝後將工具指向本機閘道即可開始使用 Gemini Web。 |
| **✨ 優勢** | 免 API 費用即可在既有 agent 工具用 Gemini，設定簡單且本機閘道保有隱私。 |

🔗 [閱讀原文](https://github.com/TKY-27/gemini-web-bridge)　·　`GitHub 新興專案`

---

## 🔬 ML / DL / NLP 新技術

### ⑪ DeepMind 四實驗：LLM 心智歸因左右道德判斷

人類的心智歸因（賦予意識、情緒、能動性）會塑造道德判斷；LLM 日益參與對人、動物與 AI 系統的決策，因此它們認為哪些實體「有心智」很重要。Google DeepMind 研究人員與合作者執行四項實驗，檢視 LLM 的心智歸因是否也影響其道德判斷。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | LLM 協助做涉及人、動物與 AI 系統的道德決策，但其心智歸因如何影響道德判斷尚不清楚。 |
| **💡 核心方法** | 執行四項實驗，操弄 LLM 對實體的心智歸因，觀察道德判斷是否隨之改變。 |
| **📊 成果** | 原文未提供具體數據。 |
| **🛠️ 實務意義** | 部署 LLM 於倫理敏感決策（醫療、動物福利、AI 治理）時，須留意其內隱心智模型造成的偏誤。 |

🔗 [閱讀原文](https://academy.dair.ai/papers/mind-and-moral-status-attribution-in-large-language-models-2612.19509)　·　`dair-ai 每週精選論文`

### ⑫ AnchorOpt：agent harness 決策點植入小控制器

IBM Research 與 MIT 提出 AnchorOpt，在 agent harness 的特定決策點（如工具呼叫、記憶寫入、錯誤回復步驟）學習小型控制器。它把每個殘留失敗回溯到造成失敗的決策，只用該處可得的訊號搜尋局部政策，並安裝通過的控制器。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | agent 失敗原因散佈在 harness 各決策點，難以定位與局部修復。 |
| **💡 核心方法** | 在決策點學習小控制器，回溯失敗至源頭決策，以局部訊號搜尋政策並安裝通過者。 |
| **📊 成果** | 原文未提供具體數據。 |
| **🛠️ 實務意義** | 開發者不必改動整個系統，就能在工具呼叫、記憶、錯誤回復等特定環節微調 agent 行為。 |

🔗 [閱讀原文](https://academy.dair.ai/papers/anchoropt-structured-runtime-optimization-in-agent-harnesses-2612.25069)　·　`dair-ai 每週精選論文`

### ⑬ coding agent 記憶壞紀錄：last-place 規則保淨損失有界

LLM coding agent 會取回舊 issue 紀錄作為記憶，但不合適的紀錄可能讓 agent 連原本獨力可解的任務都失敗。既有保證只在期望值或高機率下成立，並非每次執行都成立；本研究發展 last-place 記憶規則搭配預付損失帳戶，控制記憶帶來的淨損失有界。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | agent 記憶取回可能引入壞紀錄導致失敗，既有保證非逐次成立。 |
| **💡 核心方法** | 提出 last-place 記憶規則與預付損失帳戶，讓記憶的淨損失維持有界。 |
| **📊 成果** | 原文未提供具體數據。 |
| **🛠️ 實務意義** | coding agent 產品的記憶設計可引入損失有界規則，減少「記憶反而害事」的案例。 |

🔗 [閱讀原文](https://arxiv.org/abs/2612.41406v1)　·　`arXiv 自然語言處理 (cs.CL)`

### ⑭ CS-IF：揪出雙語混用時的指令遵循失敗

模型用英文下指令表現良好，但雙語使用者混用另一種語言時常失敗，單一分數看不出原因。CS-IF 評測含 5977 段對話、十種語言對，每段混語對話都有任務與約束完全相同的英文對照版，藉此診斷並修復混語下的指令遵循問題。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | 現有評測用單一語言，看不出模型在雙語混用時指令遵循為何漂移或失敗。 |
| **💡 核心方法** | 建立混語對話與英文對照版（同任務同約束）的評測組，診斷失敗根源並提出修復。 |
| **📊 成果** | 原文未提供具體數據；評測規模為 5977 段對話、十語言對。 |
| **🛠️ 實務意義** | 對多語系市場的產品與開發者，混語 UX 是剛需，評測方法可移植到其他語言組合場景。 |

🔗 [閱讀原文](https://arxiv.org/abs/2612.41238v1)　·　`arXiv 自然語言處理 (cs.CL)`

### ⑮ LLM 審稿人偏愛 LLM 改寫的論文？

LLM 同時協助論文寫作與審查，引發公平性問題：LLM 審稿人是否偏愛 LLM 改寫的稿件，甚於同一份研究的人類撰寫版本？若偏見成立，未使用 LLM 的作者即使科學內容不變也可能居劣勢；研究也關注審稿人反應是否持續偏袒。

| 面向 | 說明 |
| :-- | :-- |
| **🧩 問題** | LLM 同時用於寫稿與審稿，重疊引發公平性疑慮，不清楚 LLM 審稿人是否偏愛 LLM 改寫版本。 |
| **💡 核心方法** | 比較 LLM 審稿人對 LLM 改寫稿與同一作品人類版本的評價，測試中立與接受度極大化兩種改寫策略。 |
| **📊 成果** | 原文未提供具體數據。 |
| **🛠️ 實務意義** | 若偏見屬實，學術出版需調整審稿流程或揭露 AI 使用；審稿自動化須納入公平性驗證。 |

🔗 [閱讀原文](https://arxiv.org/abs/2612.41229v1)　·　`arXiv 自然語言處理 (cs.CL)`

---

## 🧪 AI研究所

### ⑯ forge-neo-remi：更快免 Gradio 的 AI 影像工作台

beautifulrem/forge-neo-remi（GitHub 4888 stars）是基於 Forge Neo 打造的更快 AI 影像工作台，移除 Gradio 依賴並支援更廣泛的模型。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 原有影像工作台依賴 Gradio 介面，速度與模型支援受限。 |
| **⚙️ 方法** | 以 Forge Neo 為基礎重構，去 Gradio 化並擴充模型支援。 |
| **🚀 用法** | 至 GitHub 取用專案，自架或本機執行影像生成工作流。 |
| **✨ 優勢** | 更快、模型支援更廣，介面更輕量。 |

🔗 [閱讀原文](https://github.com/beautifulrem/forge-neo-remi)　·　`AI研究所・GitHub 熱門開源`

### ⑰ Scenario Blender 外掛：AI 素材直進視埠

scenario-labs/blender-plugin（GitHub 2123 stars）讓 AI 圖片、影片、3D 與 PBR 材質直接在 Blender 視埠生成，並提供本機 MCP 伺服器供 agent 使用，適用 Blender 5.0+，採 GPL-3.0 授權。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 在 Blender 工作流中切換外部 AI 工具，來回匯出匯入耗時。 |
| **⚙️ 方法** | 以 Blender 5.0+ 擴充直接在視埠呼叫 AI 生成，並以本機 MCP 伺服器讓 agent 參與。 |
| **🚀 用法** | Blender 5.0+ 安裝擴充即可使用，開源 GPL-3.0。 |
| **✨ 優勢** | 生成結果即時進視埠，MCP 可讓 AI agent 自動化素材流程。 |

🔗 [閱讀原文](https://github.com/scenario-labs/blender-plugin)　·　`AI研究所・GitHub 熱門開源`

### ⑱ inkos：小說劇本互動遊戲的故事 AI agent

Narcooo/inkos（GitHub 11895 stars）是故事創作 AI agent，可處理小說、劇本、翻譯、互動遊戲與 IP 內容的生成。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 長篇故事、劇本與互動遊戲的連貫創作及翻譯耗時費力。 |
| **⚙️ 方法** | 以 AI agent 整合多種內容形式的工作流，從小說到互動遊戲一條龍。 |
| **🚀 用法** | 開源專案，可自架或本機執行故事創作流程。 |
| **✨ 優勢** | 涵蓋翻譯與 IP 內容擴展，適合創作者快速產出連貫長內容。 |

🔗 [閱讀原文](https://github.com/Narcooo/inkos)　·　`AI研究所・GitHub 熱門開源`

### ⑲ dramaclaw：劇本到成片一條龍 AIGC 引擎

dramaclaw/dramaclaw（GitHub 5205 stars）是通用 AIGC 影片引擎，從劇本到成片一條流水線，適用漫劇、廣告、產品影片、乙女遊戲等影片類型。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 影片製作從劇本到成片涉及多環節，傳統流程繁瑣。 |
| **⚙️ 方法** | 單一管線整合劇本到成片，支援多種影片類型。 |
| **🚀 用法** | 開源專案自架使用，或依文件跑完整流水線。 |
| **✨ 優勢** | 一條流水線降低多工具切換成本，泛用性高。 |

🔗 [閱讀原文](https://github.com/dramaclaw/dramaclaw)　·　`AI研究所・GitHub 熱門開源`

### ⑳ ai-job-search：自己機器上跑的 AI 求職框架

ai-job-search-dev/ai-job-search（GitHub 77250 stars）是「在你機器上跑的求職」AI 求職應用框架，以 Claude Code 打造：評估職缺、客製履歷、寫 cover letter、準備面試，可 fork 自用。

| 面向 | 說明 |
| :-- | :-- |
| **🎯 問題** | 求職流程繁瑣，且把個資交給第三方 AI 服務有隱私顧慮。 |
| **⚙️ 方法** | 以 Claude Code 為基礎的框架，本機執行求職自動化。 |
| **🚀 用法** | fork 專案後在自己的機器上跑，資料自管。 |
| **✨ 優勢** | 本機執行保有隱私，求職素材全自訂，stars 數顯示社群高度關注。 |

🔗 [閱讀原文](https://github.com/ai-job-search-dev/ai-job-search)　·　`AI研究所・GitHub 熱門開源`

---

*⚠️ 今日抓取失敗的來源：VentureBeat AI、Hacker News 熱門 AI 討論*

*🤖 由 openrouter:prime-intellect/intellect-4:free 整理　·　產生於 2026-12-28 10:20（台灣時間）*
