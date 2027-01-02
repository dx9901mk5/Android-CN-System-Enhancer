# Android-CN-System-Enhancer（Android 補強整合 CN / Android_Enhancer_CN）

[繁體中文](#繁體中文說明) | [English](#english)

> **⚠️ 重要運行需求 / Important Requirement**：  
> 本 App **必須搭配 [Shizuku](https://shizuku.rikka.app/)** 運行（透過無線偵錯或 ADB 啟動），才能自動授予系統權限並啟用相簿守護、語音攔截與環境隱身等功能。  
> This app **requires [Shizuku](https://shizuku.rikka.app/)** (started via Wireless Debugging or ADB) to grant system permissions and power Photo Sync Guard, Voice Intercept, and Environment Stealth.

---

## 📦 下載與發布管道 / Download & Release Channel

| 管道 / Channel | 連結 / URL | 說明 / Notes |
| :--- | :--- | :--- |
| **GitHub Releases** | https://github.com/dx9901mk5/Android-CN-System-Enhancer/releases | 最新穩定版與完整發行說明 / Latest stable releases & release notes |
| **YouTube 實機示範 / Demo Video** | https://youtube.com/shorts/1QtWvg_pKqc | CN陸版啟用仿捲動翻譯(Google驅動) / Enable Google-Powered Scroll Translate on CN ROM |

---

## 繁體中文說明

**Android 補強整合 CN（`Android_Enhancer_CN`）** 是一款專為陸版 Android 手機／平板（OriginOS、ColorOS、HyperOS 等）打造的**六分頁系統補強整合工具**。採用頂部文件資料夾樣式分頁與左右滑動切換，支援**繁中、簡中、英、日、韓、德、法、西、葡（巴西）、俄、印地、印尼、越南、泰、義、土耳其、阿拉伯** 17 種語言即時切換，並支援 App 內自動檢測更新與進度條直接下載安裝。

### ✨ 六大核心功能分頁

1. **Tab 1 — CallMusicGuard 輔助（搭配 Google Play 版「CallMusicGuard 來電暫停音樂」，免費）**
   - **來電自動暫停音樂改由 Google Play 版《CallMusicGuard》負責**（`v3.9.0` 起本 App 不再自己偵測來電）。本頁用 Shizuku 補上 Play 版自己做不到的事，免費提供，與方案無關。
   - **一鍵替 Play 版授權**：透過 Shizuku 替 Play 版開啟通知存取並加入省電白名單，避免在背景被系統停掉；頁面會顯示目前的授權狀態。
   - **強制恢復播放**：通話結束後 Play 版叫不醒播放器時，可請本 App 透過 Shizuku 送出播放指令（需 Play 版支援此連動的版本，之後的 Play 版更新提供）。
   - **取得 Play 版（已正式上架 Google Play）**：直接到 Play 商店安裝 https://play.google.com/store/apps/details?id=com.dx9901mk5.callmusicguard
   - **先前為了 Tab 1 來電音樂購買方案的用戶**：請由 App 內 Tab 1「寄信給我索取 Play 版序號」來信並附上購買 Email，確認後免費贈送 Play 版兌換序號。
   - **通訊 App 通話錄音（測試中，預設關閉）**：可勾選要自動錄音的 App（預設 LINE 和 Google Meet，只列出已安裝的，也可自行加入），另有手動錄音懸浮按鈕；裝有支援版本的 DxVoice 時，可交給它整理成逐字稿、重點和行程。LINE 和 Google Meet 已在實機測試，其他 App 尚未實測。需要 Shizuku 與 Android 14 以上，不限廠牌，小米、OPPO 等也可以使用；各機型結果可能不同，請先試錄一通。**vivo 陸版一定要先設定：內建「錄音機」App →「設定」→ 開啟「應用程式通話錄音」和「自動啟用錄音」**，否則錄不到對方。台版 vivo X300 Ultra 實測錄得到對方聲音，可能與台版系統版本有關，其他機型待確認。錄音前請先取得對方同意。

2. **Tab 2 — 相簿守護（PhotoSyncGuard）**
   - 開啟相機拍照或錄影期間，自動暫時限制 Google 相簿背景網路連線（支援 30–180 秒延遲恢復），避免相簿搶傳或傳送未算圖完成的照片。
   - 支援查看近期攔截紀錄與一鍵手動立即恢復網路。

3. **Tab 3 — 語音攔截（CnVoiceIntercept）**
   - 透過 Shizuku 底層 `events` 兩段式精準偵測陸版語音助理喚醒（如 vivo 藍心小V、OPPO 小布、小米小愛），瞬間終止原廠助理並直接喚起 **Google Gemini** 或自訂 AI App。

4. **Tab 4 — 環境隱身（ADB 與無障礙反偵測）**
   - **開機 Shizuku 檢測與通知**：開機後每 30 秒自動檢查 Shizuku 授權狀態，未就緒時顯示提示通知，確認取得 Shizuku 授權後立即自動移除通知（可設為偵測到 Shizuku 後自動啟動隱身）。
   - **反偵測 ADB 與無障礙隱藏**：進入一般 App 時自動隱藏 `adb_enabled`、`adb_wifi_enabled` 與 `development_settings_enabled`（預設自動排除本身需使用 Shizuku 的 App）；亦可自訂勾選需同時隱藏「開發者模式與無障礙」的目標 App（如行動支付／銀行／會員 App），切換 App 不會還原（避免銀行類 App 要求重登），關閉螢幕後自動還原。
   - **自動消除 vivo 開發模式通知**：自動清除系統因切換開發者模式所彈出的風險提醒通知。

5. **Tab 5 — 穿透譯輔助（搭配 Google Play 版「穿透譯 ClearScroll」，免費）**
   - **捲動翻譯改由 Google Play 版《穿透譯 ClearScroll》提供**（`v3.8.0` 起本 App 不再內建翻譯，APK 由約 21 MB 縮為約 4 MB）。Play 版已購買或試用中，即可使用下列輔助，不需另外付費。
   - **免詢問螢幕錄製**：透過 Shizuku 讓 Play 版啟動翻譯時不再每次跳出螢幕錄製授權。
   - **極速畫圈連動圓鈕**：使用 Tab 3 極速畫圈時浮出圓鈕並跟著畫圈搜尋操作列移動，短按即叫出 Play 版開始翻譯，長按可拖曳調整位置。
   - **取得 Play 版（已正式上架 Google Play）**：直接到 Play 商店安裝 https://play.google.com/store/apps/details?id=com.clearscroll.translate
   - **先前購買含 Tab 5 方案（例如頂級 Premium）的用戶**：請由 App 內 Tab 5「與我聯絡」來信並附上購買 Email，確認後提供 Play 版兌換序號；Tab 1–4 權益不變。Tab 5 單獨購買方案已取消。

6. **Tab 6 — 免費工具箱（永久免費・專為 Vivo / iQOO 陸版 ROM 設計）＋ 推薦友情連結**
   - **雙擊電源鍵啟動相機（Vivo 陸版修復）**：透過 Shizuku 監聽電源鍵雙擊，支援任何時候／僅鎖屏息屏／僅解鎖後觸發，提供息屏雙擊音量下鍵與直呼安全相機雙模式。
   - **Vivo / iQOO 陸版導航語音修復（Google TTS）**：免接電腦，直接透過 Shizuku 一鍵修復 Vivo CN ROM 導航語音識別（標準直接修復／深度突破修復）。
   - **Shizuku 靜默安裝 APK**：選取手機內任意 `.apk` 安裝檔，透過 Shizuku 權限免點擊確認視窗直接靜默安裝（支援覆蓋、測試版、選配降級 `-d` 與**宣告安裝來源為 Google Play 商店 `-i com.android.vending`，適用 Android Auto**）。
   - **開發者／USB 通知檢測與 Gmail 寄出 Log**：透過 Shizuku 讀取系統目前通知並產生診斷 `.txt` Log，可一鍵啟動 Gmail 並附上 Log 自選收件人寄出。
   - **陸版開啟 Google 地圖時間軸（640 dp 解法）**：透過 Shizuku 記憶原本 DPI 後切換為 `640 dp`、支援一鍵重開機、開啟時間軸後精準還原原本 DPI（含解除 GMS／地圖定位與省電限制）。
   - **Vivo 小螢幕模式自動關閉／恢復無障礙** ＆ **自動移除 Android 系統警示通知**（收到通知與每次點亮螢幕時 0s／1s／2s 三次連環清除）。
   - **精選陸版補強友情連結**：
     1. **Vivo 陸版 CN ROM 雙開通知修復**（飛雪連天／冷大）：https://github.com/Reeky-ux/VIVO_Notification_Fix
     2. **MiCTS（觸發 Google 翻譯／畫圈搜尋）**：https://github.com/parallelcc/MiCTS — 推薦安裝 `MiCTS.apk`（觸發畫圈搜尋翻譯）與 `VISTrigger.apk`（手動觸發 Gemini 圈選語音呼喚介面）
     3. **Bada（陸版手機 CN ROM 可接入國際版快速分享渠道）**：https://github.com/kyujin-cho/Bada — 讓陸版 CN ROM 選擇接入國際版 Android 鄰近分享傳輸（快速分享 Quick Share），雖尚無法接通 AirDrop，但可讓國際版與陸版 Android 手機互找、互傳。

### 💳 授權與方案（現行）

- 首次安裝享 **7 天全功能試用**（Tab 1–6 全開）。試用期滿後，Tab 2–4 可永久免費三選一持續使用。
- Tab 1、Tab 5 的輔助功能與 Tab 6「免費工具箱」，所有方案（含免費版）皆可使用。

| 方案 | 價格 | 內容 |
| :--- | :--- | :--- |
| 免費版 Free | NT\$0 | Tab 2–4 三選一 |
| 進階 Plus | NT\$120 | Tab 2–4 任選 2 個同時啟用（最多 10 台裝置） |
| 頂級 Premium | NT\$260 | Tab 2–4 全部同時啟用（最多 10 台裝置） |
| 終極永久版 Ultimate | NT\$500 | 內容同 Premium，永久買斷、不限裝置（需 `v3.9.3` 以上） |
| 加購 +1 分頁 | NT\$140 | 在現有方案上多開 1 個分頁 |

- 購買：https://dxdarkness.gumroad.com/l/waepag （實際價格以購買頁面為準）
- 手機已安裝並購買 Google Play 版《CallMusicGuard 來電暫停音樂》者，自動視同進階 Plus。

### 🔄 近期版本更新摘要（`v0.1.0` → `v3.8.0`）

- **`v3.18.0`**：通話錄音可選擇錄完自動交給 DxVoice 做摘要（預設關閉，需 DxVoice 3.6.1 以上）；每段錄音各有一則通知；修正清除快取會留下卡住的指令，沒有 root 時不再顯示該選項。
- **`v3.17.0`**：一般電話的錄音交給 DxVoice 時，附上對方號碼、來電或撥出，以及是否為聯絡人或已封鎖。
- **`v3.16.3`**：環境隱身勾選的 App 自動重開更快，不再等 Shizuku 回報完成。
- **`v3.16.2`**：修正環境隱身勾選的 App 有時要開到第三次才能正常使用。
- **`v3.16.1`**：更新後第一次開啟會自動顯示更新項目，每一版一次；可勾選「以後更新不再顯示」，也可在設定開回；更新項目支援 17 種語言。
- **`v3.16.0`**：錄音檔名加上裝置名稱，預設用型號，可在 Tab 1「檔名裝置名稱」自訂。
- **`v3.15.2`**：修正關閉螢幕後無障礙有時沒有全部自動開回；修正更新到 v3.14.1 後，嚴格清單的無障礙與偵錯隱藏可能停用卻沒有提醒；隱身關著時，打開 App 會詢問是否開啟，開啟清單裡的 App 也會通知一次。
- **`v3.15.1`**：通話錄音的說明收進「教學」按鈕並改成短條列，字體可放大縮小。
- **`v3.15.0`**：通話錄音新增「預設電話」，勾選後一般電話也會錄音，可交給 DxVoice 產生摘要；預設不勾選，部分手機可能不允許，請先試錄。
- **`v3.14.1`**：修正關閉「環境隱身」後，打開嚴格清單裡的 App 仍會觸發隱藏；現在關掉開關，兩份清單都不會動作。
- **`v3.14.0`**：新增俄、印地、印尼、越南、泰、義、土耳其、阿拉伯文，共 17 種語言（新語言為機器翻譯）；「App 語言」按鈕直接顯示目前語言，點開才列出全部；阿拉伯文介面由右到左。
- **`v3.13.2`**：修正 vivo／iQOO 平板長按底部時，Google 畫圈和小V 的圈選畫面疊在一起；回報 bug 的信件內文也附上紀錄重點。
- **`v3.13.1`**：Tab 1「自動錄音的 App」清單預設收起，只顯示已勾選的 App，點一下再展開。
- **`v3.13.0`**：通話錄音可勾選多個通訊 App，預設 LINE 和 Google Meet；新增手動錄音懸浮按鈕；可把錄音交給支援版本的 DxVoice 整理。已開啟自動錄音的人，更新後 Google Meet 也會自動錄音，不需要請取消勾選。LINE 和 Google Meet 已在實機測試，其他 App 尚未實測。錄音前請先取得對方同意。
- **`v3.12.6`**：更正台版 vivo 的 LINE 錄音說明：台版 X300 Ultra 用聽筒實測錄得到對方聲音，可能與台版系統版本有關，其他機型待確認。
- **`v3.12.5`**：修正 Tab 1「開啟錄音資料夾」打不開，現在會直接進到 Recordings/LINE Calls。
- **`v3.12.4`**：修正 LINE 通話錄音掛斷後可能沒有停止、沒有存檔；寫明錄音檔位置（Recordings/LINE Calls）、小米與 OPPO 等也可使用，以及 vivo 內建錄音機的設定步驟。
- **`v3.12.3`**：修正部分 vivo 手機開啟 LINE 通話「自動啟動錄音」後顯示「無法啟動錄音」；啟動失敗時狀態會附上出錯位置。
- **`v3.12.2`**：Tab 3「長按底部首頁位置」附上借鑒來源：hanhuifate 的 [PowerFix](https://github.com/hanhuifate/PowerFix)（只借鑒做法，程式為自行撰寫）。
- **`v3.12.1`**：「長按底部首頁位置」可選擇開啟 Google 畫圈搜尋或 Gemini；「極速畫圈」卡片移到 Tab 3「語音攔截」最下方，仍然免費、不佔方案額度；開啟時會提醒檢查系統的「長按導航列喚醒」。
- **`v3.12.0`**：Tab 6「極速畫圈」新增「長按底部首頁位置開啟畫圈」，手勢橫條隱藏時也能用；長按時間可選 0.35、0.5、0.8 秒。預設關閉，需要 Shizuku 與 Google 數位助理。陸版的「導航列喚醒」叫出的原廠助理會改成開啟畫圈（需開啟 Tab 3 語音攔截）。
- **`v3.11.3`**：優化。
- **`v3.11.2`**：優化。
- **`v3.11.1`**：陸版 vivo 開啟自動錄音時，提示先開啟內建錄音機的「App 通話錄音」，並可直接打開錄音機設定。
- **`v3.11.0`**：Tab 1 分成「LINE 來電」與「LINE 通話錄音」；新增 LINE 通話自動錄音（測試中，預設關閉，需要 Shizuku 與 Android 14 以上）。錄音前請先取得對方同意。vivo 限制的資料來源：[CallVault](https://github.com/madkongo/CallVault)（GPL-3.0，未使用其程式碼）。
- **`v3.10.24`**：Tab 1、Tab 5 偵測到 Play 版 App 已安裝時隱藏商店連結、直接開啟；移除「DX-Car 免詢問分享螢幕」功能。
- **`v3.10.23`**：各頁說明縮短，詳細內容移到右上角「教學」（文字可放大縮小）；Tab 6 改為點標題展開；環境隱身新增「暫時關閉浮動視窗」與下拉快捷鍵「一鍵隱身」，關閉螢幕全部開回。
- **`v3.10.22`**：優化。
- **`v3.10.21`**：Tab 5 新增「DX-Car 免詢問分享螢幕」開關，DX-Car Launcher 用 Wi-Fi 傳音樂時自動確認系統詢問（預設關閉）。
- **`v3.10.20`**：修正相簿守護在 Android 13 與部分 Android 14 手機上無法暫停或恢復 Google 相簿網路。
- **`v3.10.19`**：開機後預設助理仍是 Google 卻叫不出 Gemini 時，會自動切離再切回你選的 AI（語音攔截開啟才執行，Tab 3 看得到結果，失敗會通知）；原廠瀏覽器不能停用時改為封鎖開啟。
- **`v3.10.18`**：「停用陸版系統 App」清單改成勾選框，預設都不勾，勾選才停用、取消勾選就恢復。
- **`v3.10.17`**：Tab 6 可停用陸版系統 App（陸廠輸入法、瀏覽器，展開後有語音助理、手機管家等，隨時可恢復，停用前請先看風險警告）；更新後開啟 App 會顯示更新內容，⚙ 設定可看最近 10 版紀錄。
- **`v3.10.16`**：隱藏清單不再重複；聊天 App（例如 LINE）放進嚴格清單時會提醒 Shizuku 可能斷線；其他 App 一直打開無障礙時放慢重試並記錄名稱。
- **`v3.10.15`**：無障礙被系統（例如小米）關閉、或顯示開啟但沒在執行時會自動恢復；自己在系統設定關閉的不會打開，可在 ⚙ 設定關掉此功能。
- **`v3.10.14`**：環境隱身等待 Shizuku 回應時加上時間上限，避免一直卡住；使用改版 Shizuku 時會記錄每個隱藏步驟的結果。
- **`v3.10.13`**：環境隱身相容官方 Shizuku 與有「看門狗」的 thedjchi 改版（Tab 4 設定權杖後可自動停止與啟動）；裝有 CallVault 等通話錄音 App 時，通話中不隱藏、來電時提早還原。
- **`v3.10.12`**：加強 Tab 4 嚴格清單：連無線偵錯一起關閉，使用期間偵錯又被打開會再次關閉並留下紀錄。期間 Shizuku 可能斷線，還原後若沒恢復請重新啟動 Shizuku。
- **`v3.10.11`**：「CallMusicGuard 來電暫停音樂」已正式上架 Google Play，Tab 1 改為直接前往商店安裝。
- **`v3.10.10`**：修正環境隱身在螢幕關閉又解鎖後，還在同一個已隱藏的 App（例如銀行 App）可能沒自動補回隱藏的問題；解鎖後會立即查一次目前在用的 App，是的話馬上重新隱藏。
- **`v3.10.9`**：修正更新安裝完成後可能立刻閃退一次的問題；讀取前景 App 改在背景執行，減少卡住。
- **`v3.10.8`**：Tab 2 新增兩個桌面捷徑：「G 相簿斷網」與「立即恢復 G 相簿連線」，點一下就執行、不用開 App。手動斷網會維持到你按恢復或重開機。
- **`v3.10.7`**：修正畫面卡住、被系統關閉的問題（「免詢問螢幕錄製」在部分手機上會讓 App 沒有回應）。建議使用 3.10.5／3.10.6 的使用者更新。
- **`v3.10.6`**：修正 App 內靜默更新一直失敗、退回系統安裝畫面的問題（系統讀不到原本的 APK 位置）。從 3.10.6 更新到之後的版本才會生效。
- **`v3.10.5`**：支援 Android 17（目標版本 SDK 37）。Android 17 可能忽略背景調整音量，語音攔截後的「還原媒體音量」沒生效時改由 Shizuku 設定。建置工具更新，安裝檔變小，並移除殘留的舊捲動輔助元件。
- **`v3.10.4`**：六個分頁最下方新增「回報問題」卡片，按下後收集本 App 的 log 並開啟 Gmail 寄給開發者（按「傳送」才會寄出）。只用於抓 bug，不涉及隱私：信箱、兌換碼與檔名會先遮蔽，不含訊息、聯絡人、照片、位置或帳號。閃退堆疊會保留在手機內，下次回報一併附上。
- **`v3.10.3`**：App 更新可用 Shizuku 靜默安裝：偵測到新版並下載後，Shizuku 可用時不再跳系統安裝畫面，直接安裝並自動重新開啟（只接受同套件名稱且版本較新的 APK，簽章不同系統會拒絕；Shizuku 沒啟動或安裝失敗時仍改開系統安裝畫面）。⚙ 設定視窗新增開關「用 Shizuku 靜默安裝更新」，預設開啟。Tab 5 的「穿透譯 ClearScroll」已正式上架 Google Play，移除封閉測試的加入群組與測試計畫步驟，只留 Play 商店連結。
- **`v3.10.2`**：「環境隱身」勾選 App 隱藏期間，若別的 App（自動化工具、桌面等）把自己的無障礙服務重新開啟，會再暫停一次，避免銀行類 App 看到。新增選用開關「隱藏後重啟該 App 時順便清除快取」（只清快取，不登出、不刪資料，預設關閉；需要 Shizuku）與「立即清除勾選 App 的快取」按鈕。紀錄文字不再誤寫「無線=0」（無線偵錯本來就刻意保留，避免 Shizuku 被中斷）。
- **`v3.10.1`**：「環境隱身」勾選 App 的隱藏改為維持到關閉螢幕才恢復。切換 App 或回桌面不再恢復又重新套用（嚴格清單原本會因此重啟目標 App，銀行類 App 要求重新登入）。期間依賴無障礙的功能暫停。
- **`v3.10.0`**：介面語言新增韓文、西班牙文、葡萄牙文（巴西）、德文、法文（連同原有的繁中、簡中、英、日共 9 種）；原本寫死在程式裡的文字全部改為可翻譯。
- **`v3.9.8`**：無邊框顯示（Edge-to-Edge）補齊到所有畫面（含透明跳轉畫面），並清掉用不到的混淆規則。功能沒有變更。
- **`v3.9.7`**：修正重開機後語音攔截等需要 Shizuku 的功能不會自動恢復、要手動開一次本 App 才生效的問題：開機後會主動向 Shizuku 取得連線，仍拿不到時在回到桌面的瞬間自動補救。
- **`v3.9.6`**：修正極速畫圈的穿透譯連動圓鈕只有第一次會出現、第二次起不出現的問題。
- **`v3.9.5`**：Tab 5「免詢問螢幕錄製」新增備援：部分手機（實測 vivo OriginOS 7／Android 17）不接受 Shizuku 的許可設定，改由本 App 的無障礙服務自動按下系統詢問畫面的「分享螢幕畫面」（詢問畫面會閃一下）。需開啟本 App 的無障礙服務；Tab 5「目前狀態」會顯示實際用的是哪一種。
- **`v3.9.4`**：Tab 5「免詢問螢幕錄製」補強：每次從極速畫圈叫出 Play 版穿透譯之前，以及 Shizuku 連上時，都會再設定一次螢幕擷取許可（原本只在開啟本 App 主畫面時設定）。Tab 5 新增一行「目前狀態」，顯示系統上實際查到的結果。
- **`v3.9.3`**：新增 **終極永久版 Ultimate（NT\$500）**：內容同頂級 Premium（Tab 2–4 全開），永久買斷且不限裝置數。請更新到本版後再輸入 Ultimate 授權碼，舊版仍會套用 10 台上限。
- **`v3.9.2`**：加購 +1 分頁由 NT\$150 調整為 **NT\$140**，與 Plus（NT\$120）升級到 Premium（NT\$260）的價差一致。
- **`v3.9.1`**：**方案精簡（與 Gumroad 同步）**：NT\$380 的頂級 Premium（4 模組）停售，原「專業 Pro（NT\$260）」改名為「頂級 Premium」。目前方案為 Plus NT\$120（Tab 2–4 任選 2 個）／Premium NT\$260（Tab 2–4 全開）／加購 +1 分頁 NT\$150。已購買 Pro 或 Premium 者權益不變，App 內一律顯示為頂級 Premium。Tab 1 的強制恢復播放輔助需 Play 版《CallMusicGuard》1.6.15 以上。
- **`v3.9.0`**：**Tab 1 改為 Google Play 版《CallMusicGuard 來電暫停音樂》的輔助頁**：本 App 不再自己偵測來電與暫停音樂，改由 Play 版負責；Tab 1 提供 Shizuku 一鍵替 Play 版開通知存取與省電白名單、強制恢復播放輔助、取得 Play 版的三個連結，以及寄信索取 Play 版序號的按鈕（先前為了 Tab 1 購買方案的用戶免費贈送）。付費模組改為 Tab 2–4 三個：免費版三選一、Plus 任選 2 個、Pro 全開；Premium 的可用範圍與 Pro 相同。**更新後本 App 內建的來電暫停音樂會停止運作，請安裝 Play 版。**
- **`v3.8.2`**：**來電音樂 Play 版連動取消 12 小時等待**：手機已安裝並購買 Google Play 版《CallMusicGuard 來電暫停音樂》時，本 App 偵測到即給予「進階 Plus」資格（2 模組＋來電音樂無上限），不必再等 12 小時；退款後自動取消。Play 版的來電偵測若仍開著，App 會建議關閉它的服務開關、改用本 App 的 Tab 1（Play 版請保留勿移除）。
- **`v3.8.1`**：**方案調整（與 Gumroad 同步）**：原「專業進階 Pro Plus（4 模組，NT\$380）」改名為「頂級 Premium（4 模組）」，價格與內容不變；「Tab 5 單獨購買（NT\$400）」與舊版「頂級 Premium（NT\$760）」停售。目前方案為 Plus NT\$120／Pro NT\$260／Premium NT\$380／加購 +1 分頁 NT\$150，Tab 5 穿透譯輔助所有方案（含免費版）皆可用。先前購買 NT\$760 舊版 Premium 者授權不變，並可由 Tab 5「與我聯絡」來信換取 Play 版《穿透譯 ClearScroll》兌換序號。
- **`v3.8.0`**：**Tab 5 改為「穿透譯輔助」，捲動翻譯改由 Google Play 版《穿透譯 ClearScroll》提供**：移除內建翻譯本體與 Tab 5 單獨購買方案；新增「免詢問螢幕錄製」（Shizuku）與極速畫圈連動 Play 版；Play 版已購買或試用中即可使用，無等待時間。先前購買含 Tab 5 方案者請由 Tab 5 與我聯絡換取 Play 版兌換序號。

- **`v3.7.5`**：**語音攔截可連續喚醒**：改為收起原廠助理面板、保留其行程（原本強制結束會讓原廠喚醒引擎約 10 秒不偵測）；面板 1.5 秒內沒收起才退回強制結束。

- **`v3.7.4`**：**修正關閉再開啟語音攔截後不會動**：開啟時若 Shizuku 服務已連線，喚醒監聽不會重新啟動；現在會重新啟動。

- **`v3.7.3`**：**修正 vivo 助理 7.7 更新後語音攔截失效**：助理更新後改用自己的 WakeupService 承接喚醒，原本的偵測條件不再成立；現在同時認得新舊訊號。

- **`v3.7.2`**：**修正語音攔截後 Gemini 提示音與回應無聲**：攔截後 12 秒內媒體仍被陸版助理靜音時，立刻解除並回到攔截前音量（原本要等 Gemini 結束才還原）。

- **`v3.7.1`**：**修正無障礙暫停後不會自動開回來**：守護服務改在暫停無障礙「之前」啟動（原本會被系統拒絕背景啟動）；並修正還原後重開同一個 App 有時不會再次隱藏。建議 `v3.7.0` 使用者更新。

- **`v3.7.0`**：**環境隱身暫停無障礙後的保底自動還原**：每 30 秒檢查一次，連續兩次沒有偵測到勾選的 App 就把原本的無障礙服務開回來；還原失敗會自動重試，期間重複隱藏不再覆蓋掉原本的備份清單。

- **`v3.6.9`**：**修正開機 Shizuku 提示通知未自動消失**：App 內（含設定頁）偵測到 Shizuku 就緒時立即移除通知；Shizuku 較晚啟動也會自動補偵測，並避免通知在偵測服務結束後又被貼回。

- **`v3.6.8`**：**語音攔截後自動回復媒體音量**：攔截時記住原本的媒體音量，語音助理使用完畢後自動設回該數值，解決媒體被靜音或音量被改掉的問題。

- **`v3.6.7`**：**修復語音攔截使用幾次後，原廠語音助理喊不醒、無法再觸發攔截**：攔截強制結束助理後，自動解除系統的「已停止」狀態；服務啟動時也會一併復原先前卡住的狀態。另含兌換碼格式更新（舊碼仍可使用）與內部程式整理。

- **`v3.6.6`**：**修復語音攔截喚起 Gemini 後只能觸發一次**：改用不衝突的喚起旗標 `35`（失敗依序退回 `33`、`7`），保留螢幕截圖與語音回覆，不再卡住系統語音喚醒偵測。

- **`v3.6.5`**：**修復語音攔截後媒體音量卡在靜音與 Gemini 無法畫圈**：攔截前記錄媒體音量，必要時自動解除靜音並還原；調整喚起旗標讓 Gemini 可同時畫圈搜尋與接收語音。

- **`v3.6.4`**：**修復重開機後首次雙擊電源鍵無法喚醒相機**：預先解析安全相機 Intent、修正啟動成功判定，並加入 450ms 前景驗證與雙向備援。

- **`v3.6.3`**：**修復雙擊電源鍵喚醒相機重開機後偶發失效**：`getevent` 監聽與 Shizuku 綁定加入自動重連／重試，開機與服務就緒時自動恢復。

- **`v3.6.2`**：**支援 Android 16 原生 Live Updates（Vivo OriginOS 6+ 台／陸版原子島即時更新上島）**：
  - 宣告 `android.permission.POST_PROMOTED_NOTIFICATIONS` 權限，並新增 `LiveUpdateNotificationHelper`（於 Android 16+ 使用 `Notification.Builder` 搭配 `setOngoing(true)`、`setRequestPromotedOngoing(true)` 與 `setShortCriticalText` 短膠囊文字，嚴格遵守無 `RemoteViews`、無 `setColorized(true)` 與非 `IMPORTANCE_MIN` 規範）。
  - 讓「相簿守護暫停同步」、「環境隱身保護中」、「無障礙守衛運作中」與「開機 Shizuku 檢測」持續通知自動支援上島顯示，並於 ⚙ 設定頁「通知權限」狀態整合 `canPostPromotedNotifications()` 檢查與 `ACTION_APP_NOTIFICATION_PROMOTION_SETTINGS` 一鍵跳轉。

- **`v3.5.9`**：**修復 Shizuku 已啟動後「尚未偵測到 Shizuku 啟動」通知未自動消失問題**：
  - `ShizukuBootMonitorService` 新增 `ACTION_USER_PRESENT`／`ACTION_SCREEN_ON` 螢幕喚醒即時重檢（不再受休眠 30 秒計時器延遲影響），並區分「尚未啟動」與「已啟動、等待授權」通知文案＋新增「關閉提醒」按鈕。
  - 於 `FanRecentApp` 註冊全域 `addBinderReceivedListenerSticky` 與 `RecentTrackerAccessibilityService` 離開 Shizuku App 時主動呼叫 `dismissIfShizukuReady()`，確保 Shizuku 一就緒即刻自動移除通知。

- **`v3.5.8`**：**Tab 4 環境隱身新增「Shizuku 異常診斷 Log 擷取與 Gmail 轉寄」按鈕**：
  - 於 Tab 4 頁面下方新增「擷取 Shizuku Log」與「透過 Gmail 寄出」按鈕，即使在部分機型發生 Shizuku 斷線／UserService 異常時仍可完整記錄裝置型號、Binder／權限／系統設定／環境隱身紀錄與 Process Logcat 並打包成 `.txt` 附件，預設呼叫 Gmail 並預填／一鍵複製開發者信箱（`dx9901mk5@gmail.com`）。

- **`v3.5.7`**：**修復 Tab 3 語音攔截「直接進入 Gemini Live（即時語音對話）」改為啟動預設浮層＋自動點擊 Live 按鈕**：
  - 改用啟動「預設：Gemini 系統浮層視窗」後，由 `GeminiLiveAutoClickHelper` 透過無障礙服務自動偵測浮層上的 **Live** 按鈕並執行點擊（含手勢點擊備援），解決原本直接 Deep Link／Intent 喚起 Live 無反應的問題。

- **`v3.5.6`**：**Tab 6 整合 Vivo 小螢幕「本頁不支持」一鍵修復與長截圖旗標自動守護**：
  - 依 `vivo X Fold6` 與 `MinScreen.apk` 反組譯實測結論，於 Tab 6 小螢幕卡片新增即時診斷（顯示 `scroll_shot_running_state` 與 `ScrollshotAccessibilityService` 全域批註衝突狀態）與「一鍵修復小螢幕」按鈕，透過 Shizuku 自動自我授權 `WRITE_SECURE_SETTINGS` 並將卡死的長截圖旗標歸零、停用衝突的全域批註無障礙服務（保留其餘全部無障礙服務）。
  - 新增「自動守護長截圖旗標」開關，透過前景服務 `ContentObserver` 監聽 `scroll_shot_running_state`，若卡在 `1` 超過 5 秒且未在進行長截圖即自動歸零，徹底解決單手模式跳「本頁不支持」問題（同步更新四語系操作說明）。

- **`v3.5.5`**：**穿透式翻譯懸浮條維持 1X 緊湊外觀、取消膠囊縮放鈕，改於 ⚙ 設定內調整懸浮條字體大小**：
  - 取消底部懸浮條上的 `1x` 縮放切換按鈕與整條等比膨脹，膠囊容器永遠維持輕巧 1X 尺寸。
  - 預設將懸浮條內文字體放大為 **`1.2x`** 提升易讀性，並於 **⚙ 設定 → 外觀與語言** 新增「捲動翻譯懸浮條字體大小」選項（`1.0x`／`1.2x`／`1.35x`／`1.5x`），調整後即時生效（同步更新四語系操作說明）。

- **`v3.5.4`**：**穿透式翻譯懸浮控制條新增 `1x`／`1.5x`／`2x`／`2.5x` 放大縮放選項**：
  - 於 Tab 5 穿透式捲動翻譯底部懸浮條新增倍率切換鈕（`1x` → `1.5x` → `2x` → `2.5x` 循環記憶），放大時維持高解析向量排版並於窄螢幕自動雙排折行避免裁切。

- **`v3.5.3`**：**支援 Google Play 獨立版跨 App 連動認證（ClearScroll 穿透譯／CallMusicGuard 來電音樂）**：
  - **跨 App 自動認證**：若手機已安裝並購買 Google Play 版《ClearScroll 穿透譯》（`com.clearscroll.translate`）或《CallMusicGuard 來電暫停音樂》（`com.dx9901mk5.callmusicguard`），且購買時間超過 **12 小時（防退款保護＋可信 UTC 網路校時＋簽章驗證）**，CN 本體將分別自動授予 **Tab 5 穿透式捲動翻譯（含極速畫圈連動）** 或 **進階 Plus（2 模組＋來電音樂無上限）** 資格。
  - **防衝突提示**：偵測 Play 版功能仍在啟用時，彈窗建議**停用 Play 版功能／捷徑（保留 App 安裝勿移除）**，改以 CN 本體的極速畫圈連動與 Tab 1 來電音樂統一接手（同步更新四語系操作說明）。

- **`v3.5.2`**：**修正陸版語音攔截 Gemini 誤出穿透式翻譯圓鈕 ＋ 7 天全功能試用與新版 6 方案對齊**：
  - **嚴格區隔「極速畫圈」與「Tab 3 陸版語音攔截 Gemini」**：`FastCircleHandoffOverlay.onAssistOverlayWindowShown()` 改為嚴格要求由極速畫圈主動發起的工作階段（`circleSessionActive == true`）才進行置頂與補觸發，並於 `TriggerActivity`／`InterceptCoordinator` 喚起 Gemini／AI 前主動清除殘留工作階段，徹底解決陸版語音攔截喚起 Gemini 介面時誤彈出穿透式翻譯圓鈕的問題（同步更新四語系操作說明）。
  - **7 天全功能試用（Tab 1–6 全開）與新版 6 方案定價（與 Gumroad 同步）**：正式分級為 Plus（NT\$120，2 模組）／Pro（NT\$260，3 模組）／Pro Plus（NT\$380，4 模組）／Tab 5 單獨購買（NT\$400）／頂級 Premium（NT\$760，Tab 1–5 全開）／加購 +1 分頁（NT\$150），既有 Pro／頂級 Premium 用戶平滑遷移保留完整功能。

- **`v3.5.1`**：**對比 Google 原廠捲動翻譯全面修復穿透式翻譯閃爍、板位字級排版、圖片文字翻譯，並新增極速畫圈連動開關**：
  - **零閃爍視窗直截與輪播廣告過濾**：Android 14+ 改採 `takeScreenshotOfWindow` 僅擷取底層 App 視窗（無須隱藏譯文畫布與底部控制條，實現 `0ms` 零閃爍並根除半中半英殘影）；同時攔截非觸控期間的背景橫幅廣告自動輪播事件，靜止閱讀不再跳掉重刷。
  - **對應頁面板位字級與段落排版**：依原文「單行像素字高」1:1 對應字級（支援 `6.5sp` 圖片微縮字至 `34sp` 粗體大標題，解決內文過大、標題過小及標副標誤黏問題），多行段落貼齊原文左上邊界。
  - **強化圖片與內嵌螢幕截圖翻譯**：提升 OCR 原生解析度至 `2460px`、調優微小文字門檻並加入 ML Kit Latin 雙引擎補盲，單頁上限提升至 `90` 筆，完整翻譯縮圖與內嵌手機截圖小字。
  - **新增極速畫圈「連動捲動翻譯」開關與穩定度修復**：於 Tab 6 極速畫圈卡片底部新增連動開關，並加入 Google 畫圈掛載自動置頂 Z-order 與雙保險偵測，解決冷啟動時圓鈕偶發未跳出的問題（同步更新四語系操作說明）。

- **`v3.5.0`**：**⚙ 設定頁新增「功能與操作說明」按鈕與四語系內建說明**：
  - 於右上角 **⚙ 設定** 視窗新增「功能與操作說明」按鈕（點擊後才展開完整可捲動視窗），涵蓋 Tab 1–6 各分頁操作重點、Tab 5 穿透式捲動翻譯用法，以及 Tab 5 × Tab 6 極速畫圈搜尋連動與長壓拖動／跟隨 Google Bar／摺疊機雙螢幕記憶說明。
  - 完整支援繁體中文、簡體中文、英文、日文四語系即時切換顯示。

- **`v3.4.9`**：**修復極速畫圈啟動變慢、穿透式小按鈕無法正常點擊／跳出太慢，以及退出畫圈後按鈕殘留問題**：
  - **恢復極速秒開且不回首頁**：保留無頭 `FastCircleTriggerProvider`（零雙跳、無 `singleInstance` 與空 `taskAffinity`），同時讓單一透明視窗維持短暫存活（`260ms` 或偵測畫圈取得焦點後 `45ms` 即收尾，`circlestub` 升級 `v1.2.0`），徹底消除 `AssistStructure` 3 秒逾時卡頓。
  - **徹底解除主執行緒阻塞與修復按鈕點按**：將 Google 畫圈視窗與介面 Bar 偵測全部移至背景執行緒（`a11yInspectExecutor`），並將長壓拖曳門檻調至 `420ms`、放寬短按點擊容許範圍且偵測畫圈視窗一就緒即於最上層彈出，恢復秒跳出與高靈敏單點。
  - **退出極速畫圈按鈕自動立即消失**：背景監控同步偵測 Google 畫圈視窗／焦點是否存在，一旦使用者未點擊按鈕而退出畫圈搜尋，於 ~`0.25 秒` 內自動清除按鈕不再殘留於畫面。

- **`v3.4.8`**：**徹底修復極速畫圈截圖後強制回到首頁的問題**：
  - 根因修復：移除 `FastCircleSearchActivity` 與獨立捷徑 `circlestub` 的 `launchMode="singleInstance"`、`taskAffinity=""` 以及截圖後 220ms 才 `finish()` 的延遲（該延遲會導致任務在截圖完成瞬間銷毀並把系統切回桌面首頁）；全面對齊 MiCTS 生命週期於 `onCreate()` 同步即時結束。
  - 消除雙重 Activity 跳轉：新增無頭 `FastCircleTriggerProvider`，獨立捷徑「極速畫圈」（升級至 `v1.1.0`）改以同步呼叫主程式直接喚起畫圈搜尋、完全不建立第二個透明視窗與任務，並支援於開啟主程式／更新後透過 Shizuku 自動靜默升級舊版「極速畫圈」捷徑。

- **`v3.4.7`**：**極速畫圈穿透式翻譯啟動鈕支援長壓微調拖動、跟隨 Google 畫圈介面 Bar 上下挪動、摺疊機內外螢幕各自記憶位置**：
  - **長壓微調位置**：極速畫圈叫出穿透式翻譯圓形啟動鈕後，短按照常切入穿透式翻譯，**長按約 0.3 秒**（震動回饋＋橘框放大提示）即可自由拖動微調按鈕位置並記憶；
  - **跟隨 Google 畫圈介面 Bar 上下挪動**：按鈕顯示期間即時偵測 Google 畫圈搜尋介面 Bar 的垂直高度變化（如圈選下方物件、展開翻譯列或上下拉動結果列），自動平滑同步上下移動維持相對對齊；
  - **摺疊機內／外螢幕獨立記憶位置**：依據即時顯示器寬度自動區分摺疊機內螢幕（展開）與外螢幕（折疊）以及直／橫向，分別獨立保存並於切換螢幕時即時套用穿透式啟動鈕與穿透式翻譯控制條的位置設定。

- **`v3.4.6`**：**設定備份支援直接選擇「本地」或「Google 雲端硬碟」指定路徑並自動記憶下次位置**：
  - 匯出備份視窗直接提供 **「本地備份」** 與 **「Google 雲端硬碟備份」**（皆附「變更路徑」按鈕，並保留雲端硬碟 App 分享備援）；
  - **本地備份**首次透過系統資料夾授權（`ACTION_OPEN_DOCUMENT_TREE`）指定並記憶資料夾後，下次點擊即可一鍵直接存入該資料夾；
  - **Google 雲端硬碟備份**透過 SAF 指定雲端硬碟路徑並採背景串流寫入（防 0 位元組空檔），自動記住雲端硬碟位置供下次備份與還原直接開啟同一資料夾；設定對話框與還原選單亦會同步顯示已記憶路徑。

- **`v3.4.5`**：**關螢幕時自動取消極速畫圈搜尋**：偵測到 `ACTION_SCREEN_OFF`（鎖屏／關閉螢幕）時立即移除右下角接手圓鈕，並自動關閉進行中的 Google 畫圈搜尋浮層（優先透過 `hideSessionFromSession(null)`／`hideCurrentSession()` 關閉語音互動工作階段，並具備無障礙返回／Shizuku 備援，且未開啟無障礙服務時亦能透過獨立廣播監聽觸發），避免重新解鎖後仍殘留畫圈搜尋畫面。

- **`v3.4.4`**：**穿透式翻譯靜止 2.5 秒最終補驗＋休眠等待下次觸控滑動**：無觸控／滑動滿 `2.5 秒` 時自動再判斷翻譯最後一次，隨後進入靜默鎖定（不再受背景廣告或計時器干擾重翻），直到下次手指觸控或滑動再立即喚醒翻譯。

- **`v3.4.3`**：**穿透式翻譯永不自行暫停（僅於手動關閉或鎖屏時停止）**：移除原本進入本體 App 或橫向／大螢幕重繪時自動切換回「待命」暫停的限制，並強化橫向旋轉後的自動重譯排程，確保無論在任何 App、直向或橫向大螢幕皆全程保持「啟動」持續翻譯，直到使用者手動點擊 `✕` 關閉。

- **`v3.4.2`**：**徹底修復穿透式翻譯「譯文閃一下又消失變待命」與「慣性滑動停穩後不翻譯」問題**：① 過濾本體 `TYPE_ACCESSIBILITY_OVERLAY` 懸浮窗觸發的 `TYPE_WINDOW_STATE_CHANGED` 自殺式清空事件，並改以 `TYPE_APPLICATION` 視窗判斷是否進入本體 App，解決譯文顯示 1 秒後被自身懸浮窗誤判清空退回「待命」的問題；② 升級觸控與慣性滑動定點補驗機制（`finalSettleVerifyRunnable`＋過濾 `1..2px` 微幅減速雜訊），避免手指提前離開過早判定，確保畫面完全停穩後必定完成翻譯。

- **`v3.4.1`**：① **關閉螢幕自動關閉穿透式翻譯**：鎖屏／關閉螢幕時自動停止穿透式捲動翻譯並移除浮動視窗，省電且避免解鎖誤觸；② **極速畫圈觸發瞬間鎖定原 App／啟動器狀態並交接給穿透式翻譯**：於極速畫圈啟動當下立即快照記錄原所在 App 或啟動器，切換穿透式翻譯時精準依該狀態決定進多工切回原 App 或維持首頁。

- **`v3.4.0`**：**強化穿透式翻譯「進多工選最近 App」返回機制**：若非於啟動器首頁觸發且啟動後掉回桌面，自動喚起系統多工畫面並點擊最近使用的 App 卡片回到原頁面；若啟動時原本就在啟動器首頁，則維持於首頁不進入多工程序。

- **`v3.3.9`**：① **穿透式翻譯改用多工任務切換回到剛使用的 App**：於啟動器狀態啟動時維持在啟動器；若啟動前在一般 App 內而啟動後誤掉回桌面，改以 Shizuku `moveTaskToFront`（或無障礙多工切換備援）直接切回原 App 的既有任務與畫面，不再重新開啟 App 首頁；② **穿透式翻譯控制條支援全條任意位置拖曳**：按住控制條任一處拖動即可移動並記憶位置，單點各按鈕仍維持原本功能。

- **`v3.3.8`**：① **穿透式翻譯啟動首頁防護**：啟動時立即記錄原本所在 App 與是否已在首頁；若啟動後誤掉回桌面首頁，立即自動跳回原 App 頁面繼續翻譯（若啟動前原本就在首頁則維持首頁狀態）；② **左右滑動與觸控暫停／放手即譯**：新增全螢幕無干擾觸控監測與 `scrollX` 水平捲動偵測，觸控或滑動期間暫停翻譯，停止觸控後立即進入翻譯，支援上下與左右滑動換頁。

- **`v3.3.7`**：① **防誤觸底部系統手勢回首頁**：`FastCircleHandoffOverlay` 與穿透式捲動翻譯控制條自動避開底部手勢導覽區並加上 `systemGestureExclusionRects` 防誤觸保護，避免在底部切換或操作時誤觸系統「回到首頁」；② **穿透式翻譯取消白框・改為沉浸式背景融合**：移除譯文框外圍邊框線條，並強化截圖週邊主色取樣與快取，讓譯文背景與原本畫面無縫融合、維持一致排版。

- **`v3.3.6`**：**Tab 6 新增「輸入法系統顯示／隱藏與預設管理」**：列出手機所有已安裝輸入法（含圖示與狀態），支援透過 Shizuku 切換各輸入法在系統中的顯示（啟用）／隱藏（停用），並提供一鍵設定預設輸入法按鈕。

- **`v3.3.5`**：**大螢幕／橫向自適應雙欄並排排版**：於手機橫向、摺疊機內螢幕展開、8 吋／10 吋平板橫向與 Pixelbook 狀態下，各分頁功能卡片自動改為左右雙欄並排顯示（直向手機維持單欄直排）。

- **`v3.3.4`**：① **極速畫圈浮動接手按鈕改為右下角小圓形捲動翻譯圖示鈕**（對齊 Google 原廠捲動翻譯圖示樣式，固定於右下角不遮擋畫面）；② **Tab 5 穿透式捲動翻譯控制條預設改至螢幕底部置中**（比照 Google 原廠畫圈翻譯底部膠囊位置，仍支援自由拖曳記憶）。

- **`v3.3.3`**：**修復極速畫圈啟動時退出到首頁的問題**：移除會切換前景 Task 並自動結束回桌面的 `AssistantHandoffActivity` 跳轉，改由透明隔離視窗（`taskAffinity=""`＋`singleInstance`）直接於當前 App 畫面上觸發 `VisTrigger.triggerCircleToSearch`，完整保留當下頁面供畫圈搜尋與穿透式翻譯接手（註：若已安裝獨立捷徑「極速畫圈」建議重新安裝一次以套用 `singleInstance` 清單更新）。
- **`v3.3.2`**：**極速畫圈啟動後新增「🌐 切換穿透式翻譯」浮動接手按鈕**（僅於本體 App 已開通穿透式翻譯付費權限時顯示）：點擊按鈕將自動關閉 Google 畫圈搜尋並立即由穿透式捲動翻譯接手現有畫面，無須回到桌面切換。
- **`v3.3.1`**：① 移除 Tab 6「Google 畫圈搜尋 / MiCTS 防凍結加速」卡片；② 修正 Tab 6 方案 B「極速畫圈搜尋」改用 `VisTrigger.triggerCircleToSearch`（對齊 MiCTS 的 `omni.entry_point = 1`、`invocation_time_ms`、`micts_trigger` 參數），觸發後直接進入 Google 畫圈搜尋／翻譯介面而非一般語音助理浮層。
- **`v3.3.0`**：**Tab 6「Shizuku 靜默安裝 APK」新增「宣告安裝來源為 Google Play 商店 (`-i com.android.vending`)」開關**：開啟後透過 Shizuku 靜默安裝 `.apk` 時將一併傳入 `-i com.android.vending`，讓系統與 Android Auto 判定為 Google Play 商店安裝來源（例如安裝 `AATube-Caster` 等車機相關 App）。
- **`v3.2.9`**：① **Tab 6 新增方案 B「極速畫圈搜尋（預熱防延遲版）」捷徑／磁貼／獨立啟動器 App「極速畫圈」**：先於背景 90ms 預熱 `AssistantHandoffActivity` 再呼叫 `VisTrigger`，徹底繞過 Vivo OriginOS 3 秒冷交接卡頓；可一鍵產生獨立啟動器 App「極速畫圈」供各家手勢「指定應用程式啟動」選取，本體動態偵測安裝狀態且移除本體時一併自動移除（覆蓋更新不影響）；② **修復 GitHub API 403 限流導致 App 無法檢查更新**：新增 `github.com/.../releases/latest` 網頁跳轉直連備援；③ **APK 體積瘦身**：鎖定 `arm64-v8a` 大幅縮減下載時間。
- **`v3.2.8`**：**Tab 5 新增「預載加速語言包」勾選下載與最新版本檢查**：可自由勾選預先下載常用語系（中、英、日、韓、泰、越、法、德、西、俄等 15 語）本機 ML Kit 神經翻譯包與 GMS 視覺 OCR 模組；已下載的語系組合於捲動翻譯時優先走本機 ~20ms 極速翻譯（免等網路延遲），並支援一鍵向 Google 檢查更新至最新版。
- **`v3.2.7`**：**App 覆蓋更新與啟動時全量自動回傳試算表登記**：無論是 `CN2M-` / `CN3M-` / `CNPRO-` 或 `CNFAM-` / `CNVIP` 等所有已兌換序號，於 App 覆蓋更新（`MY_PACKAGE_REPLACED`）或啟動時皆自動將「兌換碼、已登記 Google 帳號與裝置硬體 ID」回傳至雲端試算表完成登記與累計。
- **`v3.2.6`**：**補齊既有已兌換裝置自動結合 Google 帳號登記雲端**：針對先前已輸入過 10 台版兌換碼（`CN2M-` / `CN3M-` / `CNPRO-`）的裝置，啟動 App 或於「透過 Google 帳號還原授權」輸入 Email 時，自動將該裝置硬體指紋與 Google 帳號同步登記至雲端授權表單（納入 10 台裝置累計與去重）。
- **`v3.2.5`**：**10 台裝置版兌換碼（`CN2M-` / `CN3M-` / `CNPRO-`）新增雲端裝置數累計與去重**：兌換時自動向雲端授權表單登記 Widevine 硬體指紋並嚴格限制最多 10 台不同裝置（同機重裝不重複計算；`CNFAM-`／`CNVIP` 系列維持不限裝置）。
- **`v3.2.4`**：**Tab 3 陸版語音攔截新增「攔截後啟動目標 AI 選單」**：支援四種啟動模式切換——① **預設：Gemini 系統浮層視窗**；② **直接進入 Gemini Live（即時語音對話）**；③ **直接啟動客製化 AI 語音接收模式**（內建熱門 AI 清單含 ChatGPT 語音對話、Google Gemini 語音、Perplexity、Microsoft Copilot、Grok、豆包 Doubao、Claude、Kimi、DeepSeek，自動偵測本機安裝狀態）；④ **僅啟動目標 App**（可搜尋所有已安裝 App 含圖示選取）。
- **`v3.2.3`**：① **Tab 5 懸浮工作列全面重設計**：左側精簡為「待命／啟動」兩段明確狀態提示；右側改為「`來源語系` ⇄ `目標語言`」雙向獨立選單與一鍵左右互換按鈕（移除 App 內多餘的來源語系對話框選項）；② **Tab 6 新增「Google 畫圈搜尋 / MiCTS 防凍結加速」（預設開啟）**：透過 Shizuku 自動將 Google App 加入 Doze 省電與背景執行白名單，改善 OriginOS／陸版系統凍結導致的 3 秒延遲；③ **設定備份匯出支援自訂本機裝置名稱前綴**：於匯出設定上方可直接輸入裝置名稱並自動冠於 `.json` 備份檔名前方。
- **`v3.2.2`**：① 修復「穿透式捲動翻譯」於網頁（Chrome／WebView）含有行內超連結（`<a href>`）或置頂／置底懸浮廣告時出現段落斷裂漏翻、單詞誤譯與遮擋鬼影的問題——改採**截圖視覺 OCR 優先＋兩階段視覺段落重組引擎**（先橫向合併同行內超連結片段、再依單行字高跨區塊重組完整段落），並依畫面語系智慧選擇辨識器與對比度／最小字高過濾（消除微縮圖亂碼與暗角廣告誤翻），翻譯完整度對齊 Google 畫圈搜尋；② 修復動態廣告頻繁觸發 `WINDOW_CONTENT_CHANGED` 中斷翻譯或退回節點模式的問題，並為短按鈕（如 `Like` → `喜歡`）加入橫向膠囊自適應展寬避免直排擠壓；③ 排除 `MiCTS`／`VISTrigger` 與畫圈搜尋懸浮層於無障礙截圖與環境隱身的競爭，降低觸發干擾。
- **`v3.2.1`**：① 徹底修復「穿透式捲動翻譯」點擊螢幕時因外部觸控偵測／截圖冷卻與同 App 彈窗事件導致翻譯臨時消失、需再點一下才恢復的問題——改為全程鎖定持續翻譯，**唯一關閉入口僅限懸浮膠囊右側「✕」按鈕與 App 本體開關**；② 預設語系升級為**全球語言自動偵測（同 Google 翻譯自動判斷全球 130+ 種可用語言與簡繁轉換）**，並補充說明**國際版／台版無內建捲動翻譯之手機亦可直接使用**；③ 設定內新增 **「橘色灰黑底主題（Orange Dark）」**；④ 強化設定備份與還原，確保 **Tab 1～6 所有頁面參數、外觀主題（含橘色灰黑底）與介面語言** 100% 完整備份並於還原時即時重載生效。
- **`v3.2.0`**：新增獨立 **Tab 5「穿透式捲動翻譯（仿 Google 捲動翻譯）」**（Pro／Premium 專屬，Google 翻譯＋ML Kit 雙引擎免 Root 觸控穿透原位翻譯，支援產生獨立啟動器捷徑 App **「仿G 捲動」** 供各家邊緣手勢與系統側邊欄選取，可單獨移除、移除本體亦自動一併移除）；原免費工具箱移至 **Tab 6** 並於底部補上三大精選陸版補強友情連結（`VIVO_Notification_Fix`、`MiCTS`、`Bada`）；同步調整方案價格（Plus 維持 NT\$120、Pro NT\$260、Premium NT\$380、加購升級 NT\$150，**既有已購買 Pro／Premium 用戶不受影響直接開通**），並完整校對繁體中文、簡體中文、英文、日文全介面語系一致性。

- **`v3.1.6`**：Tab 5「免費工具箱」新增兩項實用工具——① **Vivo 小螢幕模式自動關閉／恢復無障礙**（自動處理 `com.vivo.minscreen`「功能衝突」彈窗點擊關閉、進入小螢幕清空無障礙、退出 `minscreen_state_switch=0` 自動全數恢復）；② **自動移除 Android 系統警示通知**（仿照 MacroDroid 連環清除腳本，提供可打勾選擇的 App 清單如 FanRecentGesture／Edge 等，於收到通知與每次點亮螢幕時執行 0s／1s／2s 三次清除）。另移除 Tab 5 各卡片標題多餘的「（永久免費）」後綴，僅保留頁頂永久免費橫幅。
- **`v3.1.5`**：Tab 4 介面極簡化，將多餘子開關收斂為清楚說明內文（上方預設 `ADB=2`＋暫停無障礙、下方預設完整嚴格歸零＋關閉開發者與無障礙）；移除原本隱藏的「Vivo 雙開通知修復」區塊；更新「針對全家 APP」實測操作提示並將「立即手動還原 ADB 與開發者選項」移至 Tab 4 最下方。
- **`v3.1.4`**：修正 `isA11yStealthActive` 旗標殘留導致指定嚴格 App 未觸發隱藏的 Bug，並針對全家等於啟動 15ms 內檢查的嚴格 App 加入「套用隱藏後自動重啟一次」機制；補齊設定備份／還原涵蓋全部 5 個分頁（含 Tab 5 免費工具箱與無障礙守護），另為所有 App 選擇清單加上轉圈過度動畫與背景快取加速。
- **`v3.1.3`**：Tab 4 改為清晰的兩層式設計——上方「一般隱藏」支援隱藏 `ADB=2` ＋選配關閉無障礙（不動開發者選項與無線偵錯）；下方「嚴格／激進指定 App」整合關閉開發者選項與「激進歸零（`ADB=0`／`無線=0`）」選項，並修復同時啟用一般隱藏時進指定 App 跳過關閉開發者選項的 Bug。
- **`v3.1.2`**：Tab 4「一般隱藏」補回客製化目標 App 選擇選單（僅隱藏 ADB／開發者，不關閉無障礙）；下方「攔截指定 App 偵測開發者模式與無障礙」新增「若上方無效再使用」說明，並於選好後自動檢查上方清單移除重複 App、保留於下方。
- **`v3.1.1`**：Tab 4「針對指定 App 隱藏」新增獨立開關「進入指定 App 時一併關閉開發者選項（離開自動還原）」，並附上「建議全家／麥當勞等極嚴格 App 使用、原本方法無法通過再開啟」說明；另新增開機殘留狀態自動還原保護，確保重開機後開發者選項與無障礙不會卡在關閉狀態。
- **`v3.1.0`**：移除 Tab 4「嚴格 ADB 歸零（`adb_wifi_enabled = 0`）」選項並強制永久停用（統一採 `adb_enabled = 2` 偽裝，確保 Shizuku 與無線偵錯不失效）；「隱藏開發者選項」改為重安裝與每次重開機後預設關閉（且指定 App 隱藏亦遵循此開關）。
- **`v3.0.9`**：徹底修正「環境隱身」導致無法開啟無線偵錯及使 Shizuku 失效的問題：將「偵測 Shizuku 自動開啟環境隱身」與「嚴格 ADB 歸零（`adb_wifi_enabled = 0`）」改為預設關閉（改用 `adb_enabled = 2` 不砍無線偵錯）；在「設定」與「Shizuku」之間切換或經過桌面時提供 15 秒保護期且不於桌面重套隱身，確保正常配對與保持 Shizuku 連線。
- **`v3.0.8`**：修正 Tab 4「環境隱身」在各廠牌機型（全家／一般手機相容性）反覆觸發開發者模式開開關關提示的問題（修正鎖屏不再重複還原切換一般隱身、原始關閉狀態如實備份不再誤開、過濾系統暫時性視窗與 IME、新增系統反彈 60 秒冷卻保護）。
- **`v3.0.7`**：Tab 5「免費工具箱」新增 **陸版開啟 Google 地圖時間軸（640 dp 解法）**，支援自動記憶原本 DPI 後套用 `640 dp`、確認重開機、一鍵精準還原原本 DPI，以及解除 GMS／地圖背景定位與省電限制。
- **`v3.0.6`**：Tab 5「免費工具箱」新增 **開發者／USB 通知檢測與 Gmail 寄出 Log** 功能，透過 Shizuku 擷取不同品牌手機的系統通知資訊產生 Log 檔，並支援一鍵啟動 Gmail 附上 Log 自選收件人寄出。
- **`v3.0.5`**：Tab 5「免費工具箱」新增 **Shizuku 靜默安裝 APK** 功能，支援直接選取 `.apk` 串流靜默安裝（含允許降級 `-d` 開關）。
- **`v3.0.4`**：修正開機檢測通知在取得 Shizuku 授權後未移除的問題（輪詢每 30 秒主動呼叫 `ShizukuProvider.requestBinderForNonProviderProcess` 重新取得 Binder 並監聽授權結果，確認授權即自動撤除通知）。
- **`v3.0.3`**：Bug 修復與精簡更新檢查（移除雲端資料夾檢查，僅保留 GitHub Releases 更新）。
- **`v3.0.2`**：Tab 5 頂部橫幅改為固定顯示「永久免費（不佔用方案額度）」並隱藏付費按鈕；暫時隱藏「Vivo 雙開通知修復」選項，聚焦雙擊電源鍵相機與導航語音修復。
- **`v3.0.1`**：新增 **Tab 5「免費工具」分頁（永久免費）**，整合兩項專為 **Vivo / iQOO CN ROM** 打造的 Shizuku 免電腦修復功能。
- **`v2.3.5`**：設定備份的「匯出」與「匯入」新增 **Google 雲端硬碟 App** 選項，可直接呼叫手機 Google 雲端硬碟 App 選擇上傳位置或選取雲端 JSON 備份檔（保留本地檔案選項與系統 Fallback）。
- **`v2.3.4`**：Tab 3（語音攔截）最上方新增「預設數位語音助理」設定卡片與「選擇預設助理」按鈕，可一鍵跳轉系統預設數位助理應用程式設定（含四語系翻譯與設定頁 Fallback）。
- **`v2.3.3`**：移除測試版更新通道常數與本地測試資料夾，僅保留 GitHub 與正式版更新通道，並清理正式發布目錄僅保留最新正式版 APK。
- **`v2.3.2`**：修正已取得 Shizuku 授權後待機通知未移除的問題，改為每 30 秒定期檢查並於 `onDestroy` 確保撤除通知；設定內「無障礙／通知讀取／使用情況」授權按鈕點擊後自動高亮捲動至本 App 名稱附近；補齊中英文 `README` 與各發布頁面摘要。
- **`v2.3.1`**：於 `UnifiedNotificationListenerService` 加入自動偵測並消除 vivo／系統「開發模式風險提示」通知。
- **`v2.3.0`**：Tab 4 底部新增「針對全家 APP」設定與還原操作引導。
- **`v2.2.4`～`v2.2.7`**：補齊 `WRITE_SECURE_SETTINGS` 宣告與依序歸零（`adb_wifi_enabled` → `adb_enabled` → `development_settings_enabled`）；加入 `DeviceHardwareId` 記憶體快取與背景預熱，大幅縮短啟動耗時。
- **`v2.2.0`～`v2.2.3`**：完成繁中／簡中／英／日四語系全介面與動態文字翻譯、Google 帳號免序號查單還原、Gumroad 分級方案與 `+1` 分頁疊加授權。
- **`v2.0.0`～`v2.1.2`**：整合「環境隱身」至頂部文件資料夾分頁（支援左右滑動切換）、App 內底部進度條下載安裝、設定備份匯出／匯入與 Widevine 硬體指紋綁定。

---

## English

**Android CN System Enhancer (`Android_Enhancer_CN`)** is a **6-tab Android system enhancement suite** built for Chinese-ROM smartphones and tablets (OriginOS, ColorOS, HyperOS, etc.). It features top document-folder-style tabs with horizontal swipe navigation, 17-language live switching, and in-app update downloading with a bottom progress bar.

### ✨ Six Feature Tabs

1. **Tab 1 — CallMusicGuard Helper (works with the Google Play app CallMusicGuard, free)**
   - **Pausing music during calls is now handled by the Google Play app CallMusicGuard** (from `v3.9.0` this app no longer detects calls itself). This page uses Shizuku to add what the Play app cannot do on its own. It is free and does not depend on your plan.
   - **Grant permissions to the Play app**: uses Shizuku to turn on notification access for the Play app and add it to the battery optimization whitelist; the page shows the current state.
   - **Force resume playback**: when the Play app cannot wake the music player after a call, it can ask this app to send a play command through Shizuku (needs a Play app version that supports the link, coming in a later Play update).
   - **Get the Play app (now live on Google Play)**: install from the store at https://play.google.com/store/apps/details?id=com.dx9901mk5.callmusicguard
   - **If you bought a plan here for Tab 1 call music**: use the email button on Tab 1 and include your purchase email; once confirmed you will receive a Play redeem code for free.
   - **Call recording for messaging apps (in testing, off by default)**: choose which apps to record automatically (LINE and Google Meet by default; only installed apps are listed, and you can add others), or use the floating button to record by hand. With a DxVoice version that supports it, recordings can be turned into a transcript, key points and events. LINE and Google Meet have been tested on a real phone; other apps have not been tested yet. Needs Shizuku and Android 14 or newer. Not tied to a brand, so Xiaomi, OPPO and others can use it; results can differ by model, so make a test call first. **vivo phones sold in China need this first: built-in Recorder app → Settings → turn on in-app call recording and auto-start recording**, or the other side stays silent. On a Taiwan vivo X300 Ultra the other person's voice was recorded; this may depend on the Taiwan system version, and other models are not confirmed yet. Get consent before recording.

2. **Tab 2 — Photo Sync Guard (`PhotoSyncGuard`)**
   - Temporarily suspends Google Photos network access while the camera is active (configurable 30–180s delay) so raw/unprocessed photos are not uploaded prematurely.

3. **Tab 3 — Voice Intercept (`CnVoiceIntercept`)**
   - Uses two-stage Shizuku event correlation to intercept built-in Chinese voice assistants (vivo XiaoV, OPPO Breeno, Xiaomi XiaoAI) and launch **Google Gemini** or a custom AI app instead.

4. **Tab 4 — Environment Stealth (`ADB & Accessibility Stealth`)**
   - **Boot Shizuku Watchdog**: Checks Shizuku authorization every 30 seconds after boot, displays a reminder notification while waiting, and automatically dismisses it once Shizuku is ready (with optional auto-enable).
   - **Anti-ADB & Accessibility Hiding**: Hides `adb_enabled`, `adb_wifi_enabled`, and `development_settings_enabled` for regular apps while excluding Shizuku-dependent apps by default. Supports a custom app list to hide both Developer Options/ADB and Accessibility Services, restoring them automatically on exit or screen off.
   - **Auto-Dismiss System Dev Warnings**: Automatically clears repetitive vivo/system "Developer Mode active" warning notifications.

5. **Tab 5 — Translate Helper (works with the Google Play app ClearScroll Translate, free)**
   - **Scroll translation is now provided by the Google Play app ClearScroll Translate** (from `v3.8.0` this app no longer bundles a translator; the APK shrank from about 21 MB to about 4 MB). The helpers below work whenever the Play app is purchased or in its free trial, at no extra cost.
   - **Skip the screen capture prompt**: uses Shizuku so Android no longer asks for screen capture permission each time the Play app starts translating.
   - **Fast Circle handoff button**: a round button appears during Tab 3 Fast Circle and follows the Circle to Search bar; tap to start translating in the Play app, long-press and drag to move it.
   - **Get the Play app (now live on Google Play)**: install it from the store https://play.google.com/store/apps/details?id=com.clearscroll.translate
   - **If your earlier plan included Tab 5 (for example Premium)**: use Contact me in Tab 5 and include your purchase email; you will receive a Play redeem code once confirmed. Tabs 1–4 entitlement is unchanged. The Tab 5 standalone plan has been removed.

6. **Tab 6 — Free Tools (`Permanently Free・Tailored for Vivo / iQOO CN ROM`) & Recommended Links**
   - **Double-Tap Power Key Camera (Vivo CN ROM Fix)**, **Vivo / iQOO CN Navigation Voice Fix (Google TTS)**, **Shizuku Silent APK Installer**, **Developer / USB Notification Diagnostics & Gmail Export**, **CN ROM Google Maps Timeline Unlock (640 dp Workaround)**, **Vivo Mini-Screen Mode Accessibility Guard**, and **Auto-Dismiss Android System Warning Notifications**.
   - **Recommended Companion Projects (Friend Links)**:
     1. **Vivo CN ROM Dual-App Notification Fix** (by Reeky-ux / 飛雪連天 冷大): https://github.com/Reeky-ux/VIVO_Notification_Fix
     2. **MiCTS (Trigger Circle to Search / Translate)**: https://github.com/parallelcc/MiCTS — Recommended APKs: `MiCTS.apk` (triggers Circle to Search translation) & `VISTrigger.apk` (manually triggers the Gemini voice/circle overlay)
     3. **Bada (Global Quick Share Channel for CN ROMs)**: https://github.com/kyujin-cho/Bada — Connects CN ROM Android phones to global Android Nearby Share / Quick Share channels (does not connect to AirDrop yet, but enables mutual discovery and file transfer between Global and CN Android phones).

### 💳 Licensing & Plans (current)

- **7-day full trial** on first install (Tabs 1–6). After it ends, you can keep any one of Tabs 2–4 for free, permanently.
- The Tab 1 and Tab 5 helpers and the Tab 6 Free Tools work on every plan, including Free.

| Plan | Price | Includes |
| :--- | :--- | :--- |
| Free | NT\$0 | One of Tabs 2–4 |
| Plus | NT\$120 | Any two of Tabs 2–4 (up to 10 devices) |
| Premium | NT\$260 | All of Tabs 2–4 (up to 10 devices) |
| Ultimate | NT\$500 | Same as Premium, one-time purchase, no device limit (needs `v3.9.3` or later) |
| +1 Tab Add-on | NT\$140 | One more tab on top of your current plan |

- Buy: https://dxdarkness.gumroad.com/l/waepag (the checkout page has the final price)
- If the Google Play app CallMusicGuard is installed and purchased, this app grants Plus automatically.

### 🔄 Recent Changelog Summary (`v0.1.0` → `v3.8.0`)

- **`v3.18.0`**: Optional automatic hand-off of call recordings to DxVoice (off by default, needs DxVoice 3.6.1 or newer); one notification per recording; fixed cache clearing leaving stuck commands, and hid the option without root.
- **`v3.17.0`**: Regular call recordings handed to DxVoice now include the phone number, call direction, and whether it is a contact or blocked.
- **`v3.16.3`**: Apps on the stealth list reopen sooner, without waiting for Shizuku to report back.
- **`v3.16.2`**: Fixed apps on the stealth list sometimes only working on the third try.
- **`v3.16.1`**: What's new is shown the first time you open the app after an update, once per version. You can turn it off in the window and back on in Settings. Update notes are available in 17 languages.
- **`v3.16.0`**: Recording file names now include the device name. The model is used by default; change it under “Device name in files” on Tab 1.
- **`v3.15.2`**: Fixed accessibility services sometimes not all coming back after the screen turned off. Fixed hiding for the strict list stopping without notice after updating to v3.14.1. When stealth is off, the app asks whether to turn it on and notifies you once when a listed app is opened.
- **`v3.15.1`**: Call recording notes moved behind the guide button and shortened; the text size can be changed.
- **`v3.15.0`**: Call recording can now include the default phone app, so regular phone calls are recorded too and can be summarized in DxVoice. Off by default; some phones may block it, so make a test call first.
- **`v3.14.1`**: Fixed apps on the strict list still triggering hiding after ADB Stealth was turned off. The switch now controls both lists.
- **`v3.14.0`**: Added Russian, Hindi, Indonesian, Vietnamese, Thai, Italian, Turkish and Arabic (17 UI languages; the new ones are machine translated). The App language button shows the current language and opens the list when tapped; Arabic runs right to left.
- **`v3.13.2`**: Fixed Google Circle to Search and the vivo assistant's circle screen overlapping when holding the bottom edge on vivo/iQOO tablets; bug report emails also include a log summary in the body.
- **`v3.13.1`**: The “Apps to record automatically” list on Tab 1 is collapsed by default and shows only the checked apps; tap to expand.
- **`v3.13.0`**: Call recording can cover several messaging apps, with LINE and Google Meet checked by default; new floating button for manual recording; recordings can be handed to a DxVoice version that supports it. If automatic recording is already on, Google Meet calls are recorded too after this update; uncheck it if not wanted. LINE and Google Meet have been tested on a real phone; other apps have not been tested yet. Get consent before recording.
- **`v3.12.6`**: Corrected the LINE recording note for Taiwan vivo phones: on a Taiwan X300 Ultra with the earpiece, the other person's voice was recorded. This may depend on the Taiwan system version; other models are not confirmed yet.
- **`v3.12.5`**: Fixed “Open the recordings folder” on Tab 1; it now goes straight to Recordings/LINE Calls.
- **`v3.12.4`**: Fixed LINE call recording that could keep running after hang-up and never finish the file; added where files are saved (Recordings/LINE Calls), a note that Xiaomi, OPPO and others can use it, and the vivo Recorder steps.
- **`v3.12.3`**: Fixed “Cannot start recording” for LINE call recording on some vivo phones; if it fails, the status now includes where.
- **`v3.12.2`**: “Hold the home area” in Tab 3 credits its inspiration, [PowerFix](https://github.com/hanhuifate/PowerFix) by hanhuifate (idea only; the code was written independently).
- **`v3.12.1`**: “Hold the home area” can open Google Circle to Search or Gemini; the Fast Circle card moved to the bottom of Tab 3 (still free, no plan slot); turning it on reminds you to check the system’s long-press navigation bar wake-up.
- **`v3.12.0`**: Tab 6 can open Google Circle to Search when you hold the very bottom center of the screen, even with the gesture bar hidden (hold time 0.35, 0.5 or 0.8 s). Off by default; needs Shizuku and Google as the digital assistant. An assistant opened by the phone’s own navigation bar wake-up is replaced with Circle to Search (needs Tab 3 voice intercept).
- **`v3.11.3`**: Improvements.
- **`v3.11.2`**: Improvements.
- **`v3.11.1`**: On vivo phones sold in China, automatic recording now explains the required setting in vivo’s Recorder app and can open it.
- **`v3.11.0`**: Tab 1 is split into LINE calls and LINE call recording; new automatic LINE call recording (in testing, off by default, needs Shizuku and Android 14 or newer). Get consent before recording. Source for the vivo limits: [CallVault](https://github.com/madkongo/CallVault) (GPL-3.0; none of its code is used).
- **`v3.10.24`**: Tabs 1 and 5 hide the store link and open the Play app directly when it is installed; removed the DX-Car screen sharing prompt helper.
- **`v3.10.23`**: Shorter pages with details moved to a zoomable Guide; Tab 6 tools expand on tap; new “Pause floating windows” switch and “Stealth now” Quick Settings tile in Env Stealth, all restored when the screen turns off.
- **`v3.10.22`**: Improvements.
- **`v3.10.21`**: New Tab 5 switch that confirms the screen sharing prompt when DX-Car Launcher sends music over Wi-Fi (off by default).
- **`v3.10.20`**: Fixed Photo Guard not being able to pause or restore the Google Photos network on Android 13 and some Android 14 phones.
- **`v3.10.19`**: When Gemini does not open after a restart although Google is the default assistant, the default is switched away and back automatically (only with Voice Intercept on; the result is shown on Tab 3 and failures are notified). A vendor browser that cannot be disabled is blocked from opening instead.
- **`v3.10.18`**: The list for disabling system apps now uses checkboxes: nothing is ticked by default, tick to disable and untick to restore.
- **`v3.10.17`**: Tab 6 can disable China-ROM system apps (vendor keyboards and browsers; expand for voice assistants, phone managers and more; restorable at any time, read the risk warning first). After an update the app shows what changed, and the settings dialog lists the last 10 versions.
- **`v3.10.16`**: Apps are no longer on both hiding lists; adding a chat app such as LINE to the strict list warns that Shizuku may disconnect; when another app keeps turning accessibility back on, retries slow down and the log names it.
- **`v3.10.15`**: Accessibility is restored automatically when the system (for example Xiaomi) turns it off or shows it as on while it is not running. If you turn it off yourself it stays off; the feature can be disabled in settings.
- **`v3.10.14`**: Environment Stealth now has a time limit when waiting for Shizuku, so it no longer gets stuck; with a modified Shizuku the log records the result of each hiding step.
- **`v3.10.13`**: Environment Stealth works with both the official Shizuku and the thedjchi version with a Watchdog (set its token on Tab 4 for automatic stop and start). With a call recorder such as CallVault installed, nothing is hidden during a call and an incoming call restores debugging early.
- **`v3.10.12`**: Stronger Tab 4 strict list: wireless debugging is turned off too, and debugging that comes back on during use is turned off again and logged. Shizuku may disconnect meanwhile; start it again if it does not come back after restore.
- **`v3.10.11`**: CallMusicGuard is now live on Google Play; Tab 1 links straight to the store.
- **`v3.10.10`**: Fixed Environment Stealth sometimes not re-hiding ADB/developer options after the screen turns off and back on while still in the same hidden app (e.g. a banking app); on unlock it now immediately rechecks the current foreground app and re-hides right away if needed.
- **`v3.10.9`**: Fixed a crash that could happen right after an update was installed; the foreground app check now runs off the main thread.
- **`v3.10.8`**: Tab 2 can add two home screen shortcuts: cut the Google Photos network, and restore it. One tap, without opening the app. A manual cut stays until you restore it or reboot.
- **`v3.10.7`**: Fixed the app freezing and being closed by the system (the "skip screen capture prompt" helper could hang the app on some phones). Recommended for anyone on 3.10.5/3.10.6.
- **`v3.10.6`**: Fixed silent in-app updates always failing and falling back to the system installer (the system could not read the staged APK). Takes effect when updating from 3.10.6 to later versions.
- **`v3.10.5`**: Android 17 support (targets SDK 37). Android 17 can ignore background volume changes, so when restoring media volume after a voice intercept has no effect it is now set through Shizuku. Updated build tools give a smaller APK, and a leftover stub was removed.
- **`v3.10.4`**: Every tab now ends with a "Report a bug" card that collects this app's log and opens Gmail to the developer (nothing is sent until you tap Send). For bug fixing only, no private content: e-mail addresses, codes and file names are masked; no messages, contacts, photos, location or accounts. Crash stack traces are kept on the phone and attached to the next report.
- **`v3.10.3`**: App updates can now be installed silently through Shizuku: once a new version is downloaded and Shizuku is available, the system installer is skipped and the app installs itself and reopens (only an APK of the same package with a higher version is accepted, and the system rejects a different signature; if Shizuku is not running or the install fails, the system installer opens as before). New switch in the settings dialog, on by default. In Tab 5, ClearScroll Translate is now live on Google Play, so the closed-testing steps (tester group, test enrollment) are gone and only the Play Store link remains.
- **`v3.10.2`**: While stealth is held for a checked app, an accessibility service that another app (an automation tool, the launcher) turns back on is now paused again so banking apps cannot see it. Added an optional switch to clear the app's cache when it is relaunched (cache only: no sign-out, no data loss, off by default, needs Shizuku) and a button to clear the checked apps' caches right now. The log no longer claims "wireless=0" (wireless debugging is deliberately left on so Shizuku is not cut off).
- **`v3.10.1`**: Stealth for checked apps now stays on until the screen turns off. Switching apps no longer restores and re-applies it (the strict list used to restart the target app, which signed banking apps out). Accessibility-based features pause meanwhile.
- **`v3.10.0`**: Added Korean, Spanish, Brazilian Portuguese, German and French (9 UI languages in total), and moved all hardcoded UI text into translatable resources.
- **`v3.9.8`**: Edge-to-edge applied to every screen, including the transparent helper screens, and unused ProGuard rules removed. No feature changes.
- **`v3.9.7`**: Fixed Shizuku-based features such as voice intercept not resuming after a reboot until the app was opened once: the app now asks Shizuku for its connection after boot and recovers automatically when you return to the home screen.
- **`v3.9.6`**: Fixed the Fast Circle handoff button for ClearScroll Translate showing only the first time and not on later launches.
- **`v3.9.5`**: Tab 5 "Skip the screen capture prompt" has a fallback: some phones (seen on vivo OriginOS 7 / Android 17) ignore the permission set through Shizuku, so the app's accessibility service now taps "Share screen" on the system prompt for you (the prompt flashes briefly). The accessibility service must be on; the state line in Tab 5 shows which method is in use.
- **`v3.9.4`**: Tab 5 "Skip the screen capture prompt" is more reliable: the permission is set again right before Fast Circle hands off to ClearScroll Translate and whenever Shizuku connects (previously only when the main screen was opened). Tab 5 now shows the actual state read from the system.
- **`v3.9.3`**: New **Ultimate plan (NT\$500)**: same as Premium (all of Tabs 2–4) with no device limit. Update to this version before entering an Ultimate license key; older versions still apply the 10-device limit.
- **`v3.9.2`**: The +1 tab add-on is now **NT\$140** (was NT\$150), matching the difference between Plus (NT\$120) and Premium (NT\$260).
- **`v3.9.1`**: **Plans simplified (synced with Gumroad)**: the NT\$380 Premium (4 modules) is no longer sold, and Pro (NT\$260) is renamed Premium. Plans are now Plus NT\$120 (2 of Tabs 2–4), Premium NT\$260 (all of Tabs 2–4) and the +1 tab add-on NT\$150. Existing Pro and Premium buyers keep the same access and now show as Premium. The Tab 1 forced resume helper needs Play app CallMusicGuard 1.6.15 or later.
- **`v3.9.0`**: **Tab 1 is now a helper page for the Google Play app CallMusicGuard**: this app no longer detects calls or pauses music itself; the Play app does. Tab 1 offers a Shizuku one-tap grant (notification access and battery whitelist for the Play app), a forced resume helper, the three links to get the Play app, and an email button to request a free Play redeem code if you bought a plan here for Tab 1. Paid modules are now Tabs 2–4: Free runs 1, Plus runs 2, Pro runs all 3; Premium now unlocks the same as Pro. **After updating, the built-in call music feature stops working; install the Play app.**
- **`v3.8.2`**: **No more 12-hour wait for the CallMusicGuard Play link**: when the Google Play app CallMusicGuard is installed and purchased, this app grants Plus (2 modules + unlimited call/music app selection) as soon as it is detected; a refund revokes it. If the Play app is still detecting calls, this app suggests turning off its service switch and using Tab 1 here (keep the Play app installed).
- **`v3.8.1`**: **Plan update (in sync with Gumroad)**: the former Pro Plus (4 modules, NT\$380) is renamed Premium (4 Modules) with the same price and content; Tab 5 Standalone (NT\$400) and the former Premium (NT\$760) are no longer sold. Current plans: Plus NT\$120 / Pro NT\$260 / Premium NT\$380 / +1 Tab Add-on NT\$150; the Tab 5 Translate Helper is available on every plan including Free. Buyers of the former NT\$760 Premium keep their license and can use Contact me in Tab 5 to get a Play redeem code for ClearScroll Translate.
- **`v3.8.0`**: **Tab 5 is now a Translate Helper; scroll translation moved to the Google Play app ClearScroll Translate**: removed the built-in translator and the Tab 5 standalone plan; added Skip the screen capture prompt (Shizuku) and Fast Circle handoff to the Play app, available whenever the Play app is purchased or in trial, with no waiting period. If your earlier plan included Tab 5, contact me from Tab 5 for a Play redeem code.

- **`v3.7.5`**: **Voice intercept can be triggered back to back**: the stock assistant panel is now dismissed instead of force-stopping the assistant (which paused the stock wake engine for about 10 seconds); force-stop remains as a fallback if the panel is still there after 1.5 seconds.

- **`v3.7.4`**: **Fixed voice intercept staying dead after toggling it off and on**: the wake listener was not restarted when Shizuku was already connected; it is now.

- **`v3.7.3`**: **Fixed voice intercept stopping after the vivo assistant 7.7 update**: the assistant now wakes through its own WakeupService, which the old detection did not recognise; both old and new signals are handled.

- **`v3.7.2`**: **Fixed silent Gemini chime and replies after voice intercept**: if media is still muted within 12 seconds of an intercept it is unmuted right away and set back to the previous level (before, this only happened after Gemini finished).

- **`v3.7.1`**: **Fixed accessibility services not coming back after stealth mode**: the guard service now starts before accessibility is paused (Android was refusing the background start afterwards), and re-opening a selected app right after a restore hides it again. Recommended for `v3.7.0` users.

- **`v3.7.0`**: **Safety net for restoring accessibility after stealth mode**: checked every 30 seconds, and after two checks without a selected app in front your original accessibility services are turned back on; failed restores are retried, and hiding again no longer overwrites the saved list.

- **`v3.6.9`**: **Fixed the boot-time Shizuku reminder staying in the notification shade**: it is removed as soon as the app (including its settings dialog) detects a ready Shizuku, late-starting Shizuku is picked up automatically, and the reminder can no longer be re-posted after the watcher stops.

- **`v3.6.8`**: **Media volume is restored after voice intercept**: your volume is recorded when intercepting and set back after the assistant closes, fixing media left muted or at a changed level.

- **`v3.6.7`**: **Fixed the stock voice assistant no longer waking after a few voice intercepts**: the assistant's "stopped" state is now cleared right after it is force-stopped, and any stuck state is restored when the service starts. Also includes a new redemption code format (old codes still work) and internal refactoring.

- **`v3.6.6`**: **Fixed voice intercept waking Gemini only once**: switched to non-conflicting show flags `35` (falls back to `33`, then `7`), keeping screenshot capability and spoken replies without blocking later voice wake-ups.

- **`v3.6.5`**: **Fixed media volume stuck on mute after voice intercept, and Circle to Search not working**: the previous media volume is recorded and restored, and show flags were adjusted so Gemini accepts both circling and voice.

- **`v3.6.4`**: **Fixed the first double-press of Power after reboot not opening the camera**: pre-resolves the secure camera intent, checks launch output correctly, and adds a 450 ms foreground check with two-way fallback.

- **`v3.6.3`**: **Fixed double-press Power camera occasionally failing after reboot**: automatic reconnect for the `getevent` monitor and retry for Shizuku binding.

- **`v3.6.2`**: **Added Android 16 native Live Updates support** (Vivo OriginOS 6+ Atomic Island) for the app's ongoing notifications.

- **`v3.6.1`**: **Fixed Gemini replying with text only after voice intercept**: uses the voice invocation type and auto-taps "Listen" if no audio starts.

- **`v3.6.0`**: **Improved Gemini voice response reliability**: longer microphone release delay, window-focus triggering and a Shizuku launch fallback.

- **`v3.5.9`**: **Fixed the "Shizuku not detected" notification not dismissing** once Shizuku is running.

- **`v3.5.8`**: **Added Shizuku diagnostic log capture and Gmail sharing** on Tab 4.

- **`v3.5.7`**: **Fixed "Open Gemini Live directly"**: opens the Gemini overlay, then taps Live through the accessibility service.

- **`v3.5.6`**: **Integrated Vivo Mini-Screen "Not Supported" One-Tap Fix & Auto-Reset Guard in Tab 6**: Added real-time diagnostics (`scroll_shot_running_state` and `ScrollshotAccessibilityService` Global Annotate conflict detection), a one-tap fix button (auto-grants `WRITE_SECURE_SETTINGS` via Shizuku, resets the stuck scroll-shot flag to `0`, and disables only the conflicting Global Annotate service), plus a `ContentObserver` auto-guard switch that resets `scroll_shot_running_state` if stuck at `1` for >5 seconds (4-language User Guide updated).

- **`v3.5.5`**: **Kept Scroll Translate Capsule at 1x, Removed Capsule Scale Button, Enlarged Bar Font & Added Settings Font Size Picker**: Removed the inline scale toggle button and oversized container scaling so the floating control bar stays compact at 1x, enlarged bar label typography by default (`1.2x`), and added a "Scroll Translate Bar Font Size" option (`1.0x` / `1.2x` / `1.35x` / `1.5x`) inside **⚙ Settings** with instant live apply (4-language User Guide updated).

- **`v3.5.4`**: **Added `1x` / `1.5x` / `2x` / `2.5x` Scale Toggle on Scroll Translate Bar**: Added an inline scale pill on the Tab 5 floating capsule bar.

- **`v3.5.3`**: **Added Cross-App Google Play Entitlement Verification (ClearScroll / CallMusicGuard)**: Automatically grants CN Tab 5 (Scroll Translate) or Plus (2 modules) when the corresponding Google Play standalone app has been purchased for over 12 hours (trusted UTC + signature check) and advises disabling the Play version to avoid conflicts.

- **`v3.5.2`**: **Fixed Tab 3 Voice Intercept Gemini falsely showing the Pass-Through Translate handoff button + 7-day Full Trial & 6-Tier Pricing Alignment**:
  - **Strictly Scoped Handoff Button**: `FastCircleHandoffOverlay.onAssistOverlayWindowShown()` now requires an active Fast Circle session (`circleSessionActive == true`), and Tab 3 `TriggerActivity` / `InterceptCoordinator` explicitly clears any residual Fast Circle session before launching Gemini/AI — ensuring the round Pass-Through Translate button appears only for Fast Circle to Search (4-language User Guide updated).
  - **7-Day Full Trial (Tabs 1–6) & New 6-Tier Licensing (Synced with Gumroad)**: Plus (NT\$120) / Pro (NT\$260) / Pro Plus (NT\$380) / Tab 5 Standalone (NT\$400) / Premium (NT\$760) / +1 Tab Add-on (NT\$150), with seamless migration preserving full benefits for legacy Pro & Premium buyers.

- **`v3.5.1`**: **Zero-Flicker Window Capture, Matched Typography/Layout, Embedded Image OCR & Fast Circle Handoff Toggle**:
  - **Zero-Flicker & Ad-Carousel Immunity**: Uses `takeScreenshotOfWindow` on Android 14+ so overlays and the control bar never blink or capture ghost text, and ignores background auto-scrolling ad carousels while reading.
  - **Matched Font Scale & Layout**: Scales translated text to the original single-line height (`6.5sp` micro-labels up to `34sp` bold headings), left/top-aligns paragraphs, and prevents headings from merging into subtitles.
  - **Image & UI Screenshot Translation**: Boosted native OCR resolution (`2460px`), added dual Chinese+Latin OCR supplement in Auto mode, and raised per-screen capacity to `90` blocks.
  - **Fast Circle Handoff Toggle & Z-Order Fix**: Added a "Link Pass-Through Scroll Translate" switch on Tab 6, auto-raises Z-order above Google Circle to Search on cold starts, and updated the 4-language User Guide.

- **`v3.5.0`**: **Added "User Guide & Feature Overview" button in Settings (4 languages)**: Added a dedicated button inside the top-right **⚙ Settings** dialog that opens a scrollable, selectable guide covering all 6 tabs, Tab 5 Pass-Through Scroll Translate usage, and Tab 5 × Tab 6 Fast Circle handoff / long-press drag / bar tracking / foldable dual-screen position memory, fully localized in English, Traditional Chinese, Simplified Chinese, and Japanese.

- **`v3.4.9`**: **Fixed Fast Circle slow trigger, sluggish/unclickable handoff button, and lingering button after closing Circle to Search**: Kept the zero-hop no-`singleInstance` architecture while keeping the translucent trigger alive briefly (~260ms / until focus loss, `circlestub` `v1.2.0`) to eliminate the 3-second `AssistStructure` timeout; moved all Google Circle window/bar inspection off the main thread (`a11yInspectExecutor`) so the button appears fast and taps reliably (`420ms` long-press threshold, generous tap slop); added active Google overlay presence monitoring so the button auto-dismisses within ~0.25s whenever you exit Circle to Search without tapping it.

- **`v3.4.8`**: **Fixed Fast Circle to Search forcing a drop back to the Home screen right after taking the screenshot**: Removed `singleInstance`, empty `taskAffinity`, and the 220ms post-trigger `finish()` delay in `FastCircleSearchActivity` & `circlestub` (aligning with MiCTS's immediate `finish()` in `onCreate()`), introduced headless `FastCircleTriggerProvider` so the standalone "Fast Circle" stub triggers Circle to Search with zero second-Activity/Task hop, and added automatic Shizuku upgrade for existing `circlestub` v1 installs.

- **`v3.4.7`**: **Long-Press Draggable Fast-Circle Handoff Button, Google Circle Bar Vertical Tracking & Foldable Inner/Outer Position Memory**: Long-press (~0.3s) the circular Pass-Through Translate handoff button over Fast Circle to Search to drag and fine-tune its position; automatically glides vertically in lockstep when Google Circle to Search's interface bar moves up or down; remembers independent saved positions for foldable inner vs. outer screens (and portrait/landscape) for both the handoff button and Scroll Translate bar.

- **`v3.4.6`**: **Direct Local / Google Drive Backup with Remembered Paths**: Export dialog now lets you pick **Local Backup** or **Google Drive Backup** directly with inline **Change Path** buttons. Local backup remembers a persisted folder (`ACTION_OPEN_DOCUMENT_TREE`) for instant 1-tap exports next time; Google Drive backup remembers the chosen Drive SAF location (`EXTRA_INITIAL_URI`) for subsequent exports & restores (with background stream writes and Drive App share fallback).

- **`v3.4.5`**: **Auto-cancel Fast Circle to Search on Screen Off**: Automatically dismisses both the bottom-right handoff button and any active Google Circle to Search overlay when the screen turns off (`ACTION_SCREEN_OFF`).

- **`v3.4.4`**: **2.5-second idle final check & sleep until next touch/scroll**: After 2.5 seconds without touch or scrolling, Pass-Through Translate performs one final check/translation and then locks idle (ignoring background mutations) until the next user touch or scroll.

- **`v3.4.3`**: **Never auto-pause Pass-Through Translate (stops only on explicit close or screen-off)**: Removed all automatic standby/pause triggers (including inside the host app and across orientation/foldable configuration changes), ensuring continuous active translation in both portrait and landscape until the user taps `✕`.

- **`v3.4.2`**: **Fixed Pass-Through Translate "flashing on then disappearing back to Standby" and missing translations after momentum scroll**: (1) Ignored self-emitted `TYPE_WINDOW_STATE_CHANGED` events from our own `TYPE_ACCESSIBILITY_OVERLAY` windows and restricted host-app checks to `TYPE_APPLICATION` windows; (2) Added a post-momentum final-settle verification pass (`finalSettleVerifyRunnable`) and micro-deceleration filter so screens always translate reliably once scrolling comes to a complete stop.

- **`v3.4.1`**: (1) **Auto-stop Pass-Through Translate on Screen Off**: Automatically stops Scroll Translate and clears overlays when the screen turns off; (2) **Pre-Circle App/Launcher State Handoff**: Captures the active App or Launcher package at the exact moment Fast Circle launches and passes it into Scroll Translate so Recents restoration reliably returns to the original App (or stays on Home if started from Home).

- **`v3.4.0`**: **Improved Recents card tap restoration for Pass-Through Translate**: Automatically opens system Recents and taps the most recently used app card if a transient Home drop occurs after launch (while skipping Recents completely when started directly on the Launcher/Home screen).

- **`v3.3.9`**: (1) **Recents-based task restoration for Pass-Through Translate**: Stays on the launcher when started from Home; when started from an app and transiently dropped to Home, restores the exact previous task via Shizuku `moveTaskToFront` (with Accessibility Recents fallback) without resetting the app screen; (2) **Full-bar dragging on the Translate bar**: Drag anywhere on the floating capsule bar to reposition and save its location.

- **`v3.3.8`**: (1) **Startup Home-screen guard for Pass-Through Translate**: Captures the active app before launch and automatically returns to that app if a transient Home drop occurs right after startup (while staying on Home if launched from Home); (2) **Horizontal swipe & touch-pause / release-to-translate**: Added non-blocking screen touch detection and `scrollX` tracking so any vertical or horizontal swipe pauses active translation on touch and immediately translates once touch stops.

- **`v3.3.7`**: (1) **Prevented accidental Home gesture triggers on bottom controls**: Added `systemGestureExclusionRects` and safe bottom gesture inset margins to both the Fast Circle handoff button and the Scroll Translate bottom bar; (2) **Immersive borderless translation overlay**: Removed the visible white box borders in `ScrollTranslateCanvasView` and improved surrounding dominant background sampling + color caching so translated text blends seamlessly into the original page.

- **`v3.3.6`**: **Added Input Method (IME) Visibility & Default Manager in Tab 6**: Lists all installed keyboards with icons and status, lets you toggle whether each IME is shown (enabled) or hidden (disabled) in the system via Shizuku, and includes a one-tap Set Default button.

- **`v3.3.5`**: **Responsive 2-column side-by-side card layout**: Automatically arranges each tab's feature cards into left/right columns on phone landscape, unfolded foldable inner screens, 8"/10" tablet landscape, and Pixelbook windows (while preserving single-column portrait on phones).

- **`v3.3.4`**: (1) **Redesigned Fast Circle handoff pill into a compact circular scroll-translate icon button pinned at the bottom-right corner** (matching Google's scroll-translate icon); (2) **Moved the default Pass-Through Scroll Translate bar position to bottom-center** (matching Google's official Circle to Search bar placement, still draggable).
- **`v3.3.3`**: **Fixed Fast Circle exiting to the Home screen upon launch**: Removed the `AssistantHandoffActivity` task-switching launch and added `singleInstance` + empty `taskAffinity` on `:circlestub`, triggering `VisTrigger.triggerCircleToSearch` directly over the current app page so both Circle to Search and Scroll Translate handoff stay on your active screen.
- **`v3.3.2`**: **Added floating "🌐 Scroll Translate" handoff pill after Fast Circle launches** (shown only when Pass-Through Scroll Translate is unlocked via paid tier): tapping it automatically dismisses Circle to Search and hands the current screen directly over to Pass-Through Scroll Translate.
- **`v3.3.1`**: (1) Removed the "Google Circle to Search / MiCTS Anti-Freeze Accelerator" card from Tab 6; (2) Fixed Option B "Fast Circle to Search" (`VisTrigger.triggerCircleToSearch`) to pass MiCTS-aligned bundle extras (`omni.entry_point = 1`, `invocation_time_ms`, `micts_trigger = true`) so it opens Circle to Search / Translate directly instead of the generic assistant sheet.
- **`v3.3.0`**: **Added "Declare Installer as Google Play Store (`-i com.android.vending`)" toggle in Tab 6 Shizuku Silent APK Installer**: Allows installing APKs (such as Android Auto companion apps like `AATube-Caster`) via Shizuku while declaring `com.android.vending` as the installer package.
- **`v3.2.9`**: (1) **Added Option B "Fast Circle to Search" Shortcut, Quick Tile & Standalone Launcher App (`Fast Circle` / `極速畫圈`) in Tab 6**: Pre-warms `AssistantHandoffActivity` (~90ms) before triggering `VisTrigger` to eliminate the ~3s Vivo OriginOS cold-handoff lag; supports generating a standalone launcher app for gesture apps ("Launch Application"), dynamically detected by the main app and auto-removed together upon uninstall (unaffected by updates); (2) **Fixed GitHub API 403 Rate-Limit Update Failures**: Added web-redirect fallback (`releases/latest`) in `UpdateChecker`; (3) **Slimmed APK ABI to `arm64-v8a`** for much faster in-app downloads.
- **`v3.2.8`**: **Added User-Selectable Preload Language Packs & Update Checker in Tab 5**: Users can select and pre-download on-device ML Kit translation packs (15 languages including ZH, EN, JA, KO, TH, VI, FR, DE, ES, RU, etc.) plus GMS OCR modules to accelerate Scroll Translate (~20ms on-device inference without network wait), and check/update all packs & OCR modules to the latest Google version.
- **`v3.2.7`**: **Auto-Report All Redeemed Codes, Google Account & Device ID on App Update**: Automatically syncs every active redeemed code (`CN2M-`/`CN3M-`/`CNPRO-`/`CNFAM-`/`CNVIP*`/Gumroad), bound Google account, and Widevine hardware ID to the cloud sheet upon app update (`MY_PACKAGE_REPLACED`) or launch.

- **`v3.2.6`**: **Auto-Sync Existing 10-Device Redemptions with Google Account**: Devices that already redeemed a 10-device code (`CN2M-` / `CN3M-` / `CNPRO-`) automatically sync their hardware ID and Google account email to the cloud license sheet on launch or when verifying via Google Account Restore.
- **`v3.2.5`**: **Added Cloud Device Counting & Deduplication for 10-Device Redemption Codes (`CN2M-` / `CN3M-` / `CNPRO-`)**: Registers Widevine hardware IDs in the cloud license sheet (`usage / 10`) while keeping `CNFAM-` / `CNVIP` codes unlimited.
- **`v3.2.4`**: **Added Target AI Selector to Tab 3 (Voice Intercept)**: Choose between 4 launch modes after intercepting CN voice assistants — (1) **Default: Gemini System Overlay**; (2) **Direct Launch: Gemini Live**; (3) **Custom AI Voice Mode** (curated popular AI list with auto-detected install status: ChatGPT Voice, Google Gemini Voice, Perplexity, Microsoft Copilot, Grok, Doubao, Claude, Kimi, DeepSeek); (4) **Launch Target App Only** (searchable picker with app icons).
- **`v3.2.3`**: (1) **Redesigned Tab 5 Floating Capsule**: Simplified the left badge to clean `Standby` / `Active` (`待命` / `啟動`) states, and replaced the right controls with symmetric **`Source` ⇄ `Target Lang` (`來源語系` ⇄ `目標語言`)** pickers and one-tap language swapping (removed the redundant in-app source language button); (2) **Added "Google Circle to Search / MiCTS Anti-Freeze Accelerator" in Tab 6 (ON by default)**: Uses Shizuku to keep `com.google.android.googlequicksearchbox` in Doze & AppOps background whitelists; (3) **Added Custom Device Name Prefix to Settings Backup**: Export dialog now includes an optional device name field prepended to exported `.json` filenames.
- **`v3.2.2`**: (1) Fixed Pass-Through Scroll Translate partial/fragmented paragraph translations and occluded ghost boxes on Chrome/WebView pages containing inline `<a href>` links or sticky headers/ads—upgraded to a **Visual Screenshot OCR-primary + 2-Stage Layout Reconstructor** (merging same-row inline link spans and clustering paragraphs by single-line height across TextBlocks, matching Google Circle to Search layout quality), plus script-aware OCR selection and contrast/micro-text filtering to eliminate diagram/dim-ad hallucinations; (2) Blocked background animated-ad `WINDOW_CONTENT_CHANGED` storms from aborting active screenshot passes or falling back to fragmented node mode, and added horizontal pill expansion so short buttons (`Like` → `喜歡`) stay single-line; (3) Excluded `MiCTS` / `VISTrigger` and Circle to Search overlays from Accessibility thumbnail screenshots and Stealth checks to eliminate trigger contention.
- **`v3.2.1`**: (1) Fixed Pass-Through Scroll Translate temporarily hiding/cancelling on screen taps due to outside-touch screenshot cooldown & same-app popup events—translation now stays continuously locked on until explicitly closed via the capsule's `✕` button or the App's Tab 5 switch; (2) Upgraded default detection to **Global Language Auto-Detect (all 130+ Google Translate languages)** and documented support for **Global/International Android phones without built-in Scroll Translate**; (3) Added **Orange on Dark Gray (`橘色灰黑底`)** theme in Settings; (4) Verified and enhanced **full 6-Tab + Theme/Language Settings Backup & Restore** with automatic state materialization and instant UI reload on restore.
- **`v3.2.0`**: Introduced dedicated **Tab 5 "Pass-Through Scroll Translate (Google-Style Live Translate)"** (exclusive to Pro & Premium users; Google-powered dual-engine in-place touch-pass-through translation + one-click generator for standalone **`G-Scroll` / `仿G 捲動`** launcher shortcut app for edge gestures & smart sidebars, individually removable and auto-removed with the host app); moved Free Tools to **Tab 6** and added three recommended CN ROM companion project links (`VIVO_Notification_Fix`, `MiCTS`, `Bada`); updated pricing (Plus unchanged at NT\$120, Pro NT\$260, Premium NT\$380, +1 Tier Add-on NT\$150 — **existing Pro & Premium buyers retain full access without re-judging**), with complete UI localization across Traditional Chinese, Simplified Chinese, English, and Japanese.

- **`v3.1.6`**: Added two new tools to Tab 5 (Free Tools): (1) **Vivo Mini-Screen Mode Accessibility Guard** (auto-snapshots Accessibility Services, clicks "關閉" on the `com.vivo.minscreen` conflict dialog, clears remaining services on `minscreen_state_switch=1`, and restores all on exit `0`), and (2) **Auto-Dismiss Android System Warning Notifications** (multi-select app picker with auto-selected FanRecent/Edge apps; clears matching system alerts on notification arrival and every screen-on event at 0s/1s/2s). Also removed redundant "(Permanently Free)" suffixes from individual Tab 5 card titles while keeping the top banner.
- **`v3.1.5`**: Simplified Tab 4 UI by consolidating sub-switches into clear inline descriptions (upper tier: `ADB=2` + pause Accessibility; lower tier: turn off Developer Options + zero ADB + pause Accessibility), removed the hidden Vivo Dual-App notification repair section, updated the FamilyMart tip (1st/odd launch detected -> swipe away & 2nd/even launch passes; add to lower strict list), and moved "Restore ADB & Dev Options Now" to the bottom of Tab 4.
- **`v3.1.4`**: Fixed stale `isA11yStealthActive` flag skipping strict per-app stealth, added one-shot auto-relaunch when hiding flags for apps that check `adb_enabled` within 15ms of launch (e.g., FamilyMart), expanded Settings Backup/Restore to cover all 5 tabs (including Tab 5 Free Tools & A11y Guard), and added a loading spinner + background cache for all app picker dialogs.
- **`v3.1.3`**: Reorganized Tab 4 into a clear two-tier stealth design: upper General Stealth supports `ADB=2` + optional per-app Accessibility pause (keeping Developer Options & Wireless Debugging intact), while the lower Strict/Aggressive section consolidates "Turn off Developer Options" and "Aggressive Mode (`ADB=0` / `Wireless=0`)" and fixes the condition bug when General Stealth was active.
- **`v3.1.2`**: Added a custom target app picker to Tab 4's upper General Stealth section (hides ADB/Dev only without turning off Accessibility), clarified the lower section is for apps where the upper stealth is ineffective, and automatically removes overlapping apps from the upper list when saved in the lower list.
- **`v3.1.1`**: Added an independent "Also turn off Developer Options when entering selected apps" toggle under Tab 4's per-app stealth section (with guidance for strict apps like FamilyMart & McDonald's when the default ADB=2 + Accessibility hide isn't enough), plus automatic boot-time state restoration if the device reboots while inside a hidden app.
- **`v3.1.0`**: Removed the user-facing "Strict ADB=0" toggle and permanently disabled `adb_wifi_enabled = 0` zeroing (always uses `adb_enabled = 2` so Shizuku stays alive); "Hide Developer Options" now defaults to OFF on fresh install, update, and every reboot (and per-app stealth also respects this flag).
- **`v3.0.9`**: Fixed Environment Stealth blocking Wireless Debugging setup and killing Shizuku: `auto_start_on_shizuku` and `strict_adb_zero` (`adb_wifi_enabled = 0`) now default to `false` (using `adb_enabled = 2` so Shizuku stays alive), and added Launcher skip + 15-second grace window when switching between Settings and Shizuku.
- **`v3.0.8`**: Fixed repeated "Developer Mode enabled/disabled" notification loops across OEM ROMs in Tab 4 (Environment Stealth): screen-off no longer toggles General Stealth off/on, original `0` developer state is backed up accurately without forcing `1`, transient system/IME windows are ignored, and a 60s bounce cooldown prevents retry loops.
- **`v3.0.7`**: Added **CN ROM Google Maps Timeline Unlock (640 dp Workaround)** to Tab 5 (Free Tools), saving the user's original DPI before applying `640 dp`, offering reboot & exact DPI restoration, plus GMS/Maps location & battery-whitelist helpers.
- **`v3.0.6`**: Added **Developer / USB Notification Diagnostics & Gmail Log Export** to Tab 5 (Free Tools), using Shizuku to capture brand-specific system notification packages/channels into a `.txt` log and launch Gmail with the log attached.
- **`v3.0.5`**: Added **Shizuku Silent APK Installer** to Tab 5 (Free Tools), streaming selected `.apk` files directly to `pm install` via Shizuku with optional downgrade (`-d`) support.
- **`v3.0.4`**: Fixed Shizuku boot-watch notification not clearing after authorization (polls every 30s and actively refreshes Shizuku binder via `ShizukuProvider.requestBinderForNonProviderProcess`).
- **`v3.0.3`**: Bug fixes and streamlined update checker (GitHub Releases only).
- **`v3.0.2`**: Tab 5 top banner now displays "Permanently Free" with no paid prompt, and hides the Vivo Dual-App notification repair option.
- **`v3.0.1`**: Added **Tab 5 "Free Tools" (permanently free)**, integrating two Shizuku-powered fixes tailored for **Vivo / iQOO CN ROM**.
- **`v2.3.5`**: Added **Google Drive App** integration to Settings Backup Export & Import, allowing users to pick an upload folder or select a JSON backup directly via the Google Drive app (alongside Local storage and system fallbacks).
- **`v2.3.4`**: Added a "Default Digital Assistant" card and "Select Default Assistant" shortcut at the top of Tab 3 (Voice Intercept) to open the system default assistant settings directly (with 4-language translations and settings fallbacks).
- **`v2.3.3`**: Removed beta update channel references and local testing folder; streamlined releases to keep only the latest official APK alongside GitHub updates.
- **`v2.3.2`**: Fixed Shizuku boot notification remaining after authorization (polls every 30s and clears foreground notification in `onDestroy`); system permission buttons in Settings now highlight & auto-scroll directly to this app; added bilingual EN/ZH documentation and release summaries.
- **`v2.3.1`**: Added automatic dismissal/snoozing of vivo/system "Developer Mode risk warning" notifications in `UnifiedNotificationListenerService`.
- **`v2.3.0`**: Added FamilyMart app stealth setup guide at the bottom of Tab 4.
- **`v2.2.4`–`v2.2.7`**: Declared `WRITE_SECURE_SETTINGS` in `AndroidManifest.xml`, implemented strict zeroing (`adb_wifi_enabled` → `adb_enabled` → `development_settings_enabled`), and cached Widevine `MediaDrm` IDs asynchronously to eliminate startup lag.
- **`v2.2.0`–`v2.2.3`**: Full 4-language localization (`zh-TW` / `zh-CN` / `EN` / `JA`), Google account order lookup & license restore, and Gumroad tiered licensing with `+1` tab slot stacking.
- **`v2.0.0`–`v2.1.2`**: Top folder-style swipeable tabs, in-app APK download progress bar, JSON settings backup/restore, and Widevine hardware fingerprint binding.
