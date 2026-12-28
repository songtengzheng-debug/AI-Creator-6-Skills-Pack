# 創作者 6 大進階 AI Skill 工具箱

> 給任何創作者、任何 AI 助手用的通用手冊。內容整理自 15 個公開 GitHub 專案的說明文件，只抽取做法與技巧，沒有執行那些專案裡的程式。

這套工具箱把「找題目、寫腳本、做畫面、剪輯、配音、把教學變成手冊」六件事，各自整理成一份白話手冊。**不是每次都要全部讀完**：先看下面的目錄，做到哪一步，才打開那一份。

## 一句話看懂 6 個資料夾

| 資料夾 | 這份在幹嘛（大白話） | 什麼時候打開 |
| :--- | :--- | :--- |
| [01 找熱門題目與拆爆款影片](01-topic-radar-and-viral-breakdown/SKILL.md) | 免費去各平台看最近大家在聊什麼，再把爆紅影片拆開，學它開頭怎麼抓住人、中間怎麼排。 | 還沒決定要做什麼題目，或想知道某支影片為什麼會紅。 |
| [02 把腳本改得像真人在講話（去 AI 味）](02-humanize-script-writing/SKILL.md) | 找出稿子裡的機器人腔、翻譯腔和空話，改成朋友在講故事的口氣。 | 腳本或文案寫完，讀起來很像 AI 寫的。 |
| [03 畫面與角色生成](03-visual-and-character-generation/SKILL.md) | 三種做畫面的技巧：讓主角每一鏡都長一樣、做專業的立體解說畫面、幫畫面把關不要有廉價罐頭感。 | 要生角色、生解說畫面，或要檢查畫面好不好看。 |
| [04 剪輯與包裝方法](04-editing-and-packaging-methods/SKILL.md) | 三種剪法：原片先剪掉廢話再補免費畫面、大網紅讓人看不下去的包裝招數、用程式自動做片頭（進階選用）。 | 素材都有了，要開始剪、要讓影片更好看。 |
| [05 做出專屬配音聲音與免費配音方案](05-custom-voice-and-free-tts/SKILL.md) | 用很短的聲音樣本做出固定的旁白聲音，並列出不用花錢的做法。 | 想要頻道有自己的聲音，或不想用跟別人一樣的配音。 |
| [06 把長教學影片自動濃縮成 AI 手冊](06-video-to-skill-distiller/SKILL.md) | 把一支很長的教學、一本書或一集 Podcast，濃縮成 AI 看得懂、做得到的手冊。 | 看到很長的教學，想讓 AI 學會裡面的方法。 |

03 裡面再分成三份：

| 檔案 | 大白話 |
| :--- | :--- |
| [3A 讓主角不變臉與動作循環](03-visual-and-character-generation/3A_讓主角不變臉與動作循環.md) | 先定一張主角定妝圖，再做出走路、跑步、攻擊等動作，臉和衣服不會換來換去。 |
| [3B 知識解說與立體地圖圖表畫面](03-visual-and-character-generation/3B_知識解說與立體地圖圖表畫面.md) | 用程式做出大解說頻道那種立體地圖、圖表、產品展示畫面。 |
| [3C 幫畫面把關防醜陋罐頭感](03-visual-and-character-generation/3C_幫畫面把關防醜陋罐頭感.md) | 像美術老師在旁邊盯：先看參考圖，做完再檢查封面、字卡、圖表和配色。 |

04 裡面再分成三份：

| 檔案 | 大白話 |
| :--- | :--- |
| [4A 原片粗剪與自動配免費畫面](04-editing-and-packaging-methods/4A_原片粗剪與自動配免費畫面.md) | 把錄好的影片剪掉空白和講錯重來的地方，旁白講到什麼就補上對應的免費畫面。 |
| [4B 大網紅高留存剪輯包裝 48 招](04-editing-and-packaging-methods/4B_大網紅高留存剪輯包裝48招.md) | 整理大網紅常用的 48 種畫面包裝：大字、數字、證據卡、地圖、節奏和音效。 |
| [4C 寫程式自動做片頭與動態字卡（進階選用）](04-editing-and-packaging-methods/4C_寫程式自動做片頭與動態字卡_進階選用.md) | 讓 AI 寫程式做出電影感片頭和動態字。比較進階，平常可以不用。 |

## 誰都可以用，不綁定任何頻道

- 手冊裡只用通用的頻道類型，例如「時事／新聞頻道」「動畫／故事頻道」「知識解說頻道」「商業財經頻道」「助眠長片」。
- 每一份都開放給所有創作者。做時事的人也可以用角色動畫，做故事的人也可以用熱點雷達。**依當下要做的畫面去翻，不限制誰只能用哪一份。**

## 3 條防衝突規則

1. **主流程硬規則最大。** 如果你已經有一套做影片的主流程，下面這些硬規則一律以主流程為準。這 6 份只負責把每一步做得更好，不能推翻主流程：
   - 零花費、免費優先。需要付費、買點數或付費金鑰的做法，只能標成「付費，不採用」或「選用，而且要先問過本人」。
   - 畫面只燒單一主語言硬字幕：中文頻道只燒中文，英文頻道只燒英文，不把兩種語言疊在畫面上。助眠長片不燒硬字幕。另外上傳 24 國語言的 CC 字幕與多音軌。
   - 影片優先：能用影片講的段落就不要用圖片。同一支影片裡，用過的圖片或原片片段不可以再出現一次。
   - 影片不限 5 秒：每一鏡的長度依內容決定。
   - 提前一天預製，並在平台設定排程公開，不要做好就直接公開。
   - 其他一起遵守的檢查：畫面上的字一律後製加上，生成畫面時不要出現 AI 亂寫的字；一支影片只用 1 種畫風，角色跨鏡頭要一致；人聲最大，背景音樂和環境音退後；每支影片至少 3 個自己的觀點；不要連續兩支用同一種開場；不用「免費但不能商用」的音樂，也不用真實歌手的名字當關鍵字；不放個人資料；英文提示詞後面附白話中文翻譯。
2. **6 大類各管各的步驟，不互相踩線。** 找題目歸 01，改稿歸 02，畫面歸 03，剪輯歸 04，配音歸 05，把教學變手冊歸 06。同一類裡的 3A／3B／3C、4A／4B／4C 也是不同做法，可以搭配，但不要拿 A 的規則去改 B 的做法。
3. **平常只看目錄，做到哪一步才打開哪一份。** 不要一次把全部手冊塞給 AI。這樣不會互相打架，也不會浪費額度。

## 給任何 AI 的直接複製貼上指令

### 用法一：會自己上網、能讀 GitHub 的 AI

例如 Claude Code、Cursor、Gemini CLI，或其他能打開連結的 AI 助手。把倉庫網址換成實際網址後，整段貼上：

```text
請先閱讀這個 GitHub 倉庫的 README 總目錄：<把這裡換成倉庫網址>
規則：
1. 先只看總目錄，不要一次讀完全部手冊。
2. 我接下來要做的是：<寫下你要做的事，例如：幫這篇腳本去掉 AI 味>
3. 只打開跟這一步有關的那一份手冊，照裡面的步驟、參數和檢查清單做。
4. 如果手冊內容和我原本的主流程硬規則衝突，以主流程為準，並告訴我衝突在哪裡。
5. 做完後，用該手冊最後的檢查清單逐項回報。
```

### 用法二：一般網頁版聊天 AI

例如網頁版的 ChatGPT、Claude、Gemini。它們通常不會自己打開 GitHub：

1. 在這個倉庫頁面按綠色的 **Code** 按鈕，再按 **Download ZIP**，把整個資料夾下載下來。
2. 解壓縮後，先把 `README.md` 拖進對話框，讓 AI 看目錄。
3. 再把你這一步需要的那一份 `.md` 拖進去，然後貼上：

```text
我附上的是一份做影片的手冊。請先讀完，然後照裡面的步驟幫我做：<寫下你要做的事>。
如果和我原本的規則衝突，先停下來問我。做完請用文末的檢查清單逐項確認。
```

## 來源專案

| 手冊 | 整理自 |
| :--- | :--- |
| 01 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)、[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)、[PopostAI/popost](https://github.com/PopostAI/popost) |
| 02 | [blader/humanizer](https://github.com/blader/humanizer) |
| 3A | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) |
| 3B | [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) |
| 3C | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| 4A | [matt-j-penny/rough-cut](https://github.com/matt-j-penny/rough-cut)、[matt-j-penny/free-b-roll](https://github.com/matt-j-penny/free-b-roll) |
| 4B | [316285964/tianya-digital-human-koubo](https://github.com/316285964/tianya-digital-human-koubo) |
| 4C | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)、[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)、[OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| 05 | [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) |
| 06 | [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill) |

安全提醒：網路上有冒充熱門 Skill 的假專案。要安裝任何外部 Skill 之前，先確認網址和上面的來源一致，而且不要執行來路不明的安裝指令。

授權：MIT，見 [LICENSE](LICENSE)。各來源專案的授權以原專案為準。
