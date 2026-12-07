# GeoSweeper 隱私權政策

**生效日期：** 2026年12月7日

**最後更新：** 2026年12月8日

## 重點摘要

GeoSweeper 不會蒐集、傳輸、販售或分享任何個人資訊。你玩過的每一個盤面、選擇的每一項設定，以及完成的每一個國家，都只儲存在你的裝置上。沒有任何內容會傳送給我們，而且本來就沒有需要建立的帳號。GeoSweeper 只會在三種情況下連線：你購買或回復購買時，StoreKit 與 Apple 之間的通訊；每天一次到 App Store 檢查 GeoSweeper 是否有較新的版本；以及你從 App 內的連結主動開啟的網頁（本網站、App Store 或 Apple 本身的法律網頁）。這三種情況都會在下方說明，而且都不會帶有你的進度或任何能識別你的識別碼。GeoSweeper 可能傳送的兩則提醒是在你的裝置上排定的，從不經過任何伺服器。

## 我們是誰

GeoSweeper 由 Ivan Cayabyab 開發。若對本政策或本 App 有任何疑問，請寄信至 ivnsjdev@gmail.com。

## App 儲存哪些資料，存放在哪裡

以下所有內容都只存在你的裝置上，存放於下列三處之一：`UserDefaults`（少量的設定值）、App 本身 Application Support 資料夾中的 JSON 檔案，或本機的 SQLite 資料庫。

| 內容 | 主要儲存位置 | 是否會自動傳送給我們？ |
|---|---|---|
| 顯示設定：盤面主題、霓虹顏色、爆炸效果、爆炸音效、地圖投影方式（地球儀或平面）、地圖難度（Normal 或 Expert）、Infinite Tower 難度（Normal 或 Expert）、音效與觸覺回饋的開關 | `UserDefaults` | 否 |
| 你在 App 內選擇的語言 | `UserDefaults` | 否 |
| 你上次玩的模式，以及你已看過哪些歡迎畫面和玩法說明畫面 | `UserDefaults` | 否 |
| 你在每張地圖上最後開始的國家，讓 **Continue** 捷徑能帶你回到那裡 | `UserDefaults` | 否 |
| 你在 Classic 模式中最後選擇的盤面大小與難度 | `UserDefaults` | 否 |
| Reverse Minesweeper 進度：你開啟過哪些謎題、解開了哪些，以及最後開啟的是哪一題 | `UserDefaults` | 否 |
| 評分提示紀錄：GeoSweeper 請 iOS 顯示原生評分視窗的日期，以及上一次是由哪個里程碑觸發 | `UserDefaults` | 否 |
| 更新檢查紀錄：GeoSweeper 上次檢查 App Store 的時間、在那裡看到的最新版本號碼，以及你已看過或隱藏的更新通知 | `UserDefaults` | 否 |
| 免費試用計數：5 個免費地圖國家與 5 場免費 Classic 遊戲中，你已用掉多少 | `UserDefaults` | 否 |
| 各國紀錄：你玩過的每個國家的勝場、敗場、最佳時間，以及解鎖時間，每張地圖分開保存 | App 的 Application Support 資料夾中的兩個 JSON 檔案：Expert 使用 `progress.json`，Normal 使用 `progress-normal.json` | 否 |
| Classic 模式歷史紀錄：每場已結束的 Classic 遊戲的盤面大小、難度、地雷數、時間，以及勝負 | App 的 Application Support 資料夾中的一個 JSON 檔案（`Classic/history.json`） | 否 |
| Infinite Tower 進度：你到達的列、儲存的檢視位置，以及已通過的列，每座塔分開保存 | 兩個本機 SQLite 資料庫：Expert 使用 `Tower/world.sqlite`，Normal 使用 `Tower/world-normal.sqlite` | 否 |
| 你允許的提醒：下方所述的兩則排定通知 | iOS 本身的通知排程器，位於你的裝置上 | 否 |

上述資料都不會傳輸、販售或分享給任何人，包括我們。StoreKit 本身的通訊、更新檢查，以及你點選的外部連結（皆於下方說明）都不會帶有其中任何資料。iOS 裝置備份可能會在備份整個 App 時一併包含這些檔案；這份備份是由你或 iOS 啟動的，絕不是由 GeoSweeper 啟動，而且它會留在你傳送到的地方（iCloud 或你的電腦），不會到我們這裡。

## 沒有帳號、不用登入、沒有雲端

GeoSweeper 從不要求提供姓名、電子郵件地址、電話號碼、出生日期或任何其他可識別身分的資訊；因為沒有帳號，所以也沒有東西需要登入。你的進度不會透過 iCloud、CloudKit 或任何其他服務同步：它只存在你正在玩的那台裝置上。在第二台裝置上玩同一個國家，會從頭開始，因為任何地方都沒有可供同步的伺服器副本。

## 刻意不保存的內容

你正在進行中的盤面（你翻開的每一格、插上的每一面旗子）只會在你遊玩時保存在記憶體中。在地圖（Normal 或 Expert）上、在 Classic 模式中，以及在 Reverse Minesweeper 中都是如此；在 Reverse Minesweeper 中，你在尚未解開的謎題上放置的地雷不會被儲存。如果在遊戲進行到一半時關閉 App，那個盤面就會消失；它從不會寫入儲存空間，也沒有自動存檔可讓你接續未完成的盤面。只有*已結束*的遊戲（勝利或失敗）才會更新各國紀錄或 Classic 歷史紀錄，也只有解開的謎題才會讓 Reverse Minesweeper 謎題標示為已解開。Infinite Tower 是唯一的例外，這是刻意的設計：如上所述，你所在的列會在每一步之後儲存。

## 唯一看起來不像在本機的東西

第一次啟動 App 時，地圖會在你自己的國家附近開啟：就在你的國家上，或在附近的一個小國家上，讓第一個盤面能很快完成。這來自你裝置的**地區設定**（與你的語言和地區設定相關聯的國家，也就是 iOS 用來選擇鍵盤和日曆的那一個），而不是來自 GPS、Wi-Fi 或任何其他形式的位置追蹤。GeoSweeper 不會要求取用位置，就算想讀取你的座標也做不到。

## 提醒

你第一次打開 GeoSweeper 時，iOS 會在歡迎畫面上詢問是否允許本 App 傳送通知給你。這是 GeoSweeper 唯一一次詢問，你可以拒絕；無論你怎麼選，App 的運作方式都完全相同。如果你允許，GeoSweeper 最多會排定兩則提醒：一則在你上次打開 App 的三天後，另一則在七天後，都在你當地時間晚上 7 點送達。每次你打開 App，這兩則提醒都會往後延，所以持續在玩的人永遠不會看到任何一則；第二則之後就不會再有其他提醒。

這些提醒是本機通知：它們由 iOS 本身在你的裝置上排定，而不是從伺服器傳送；GeoSweeper 沒有推播通知服務、沒有裝置權杖，也沒有任何方式能從 App 外部傳送任何東西給你。提醒的文字是固定的（一句邀請你回到地圖的簡短訊息），不含任何進度數字，也沒有任何促銷內容。你隨時可以在裝置上的 **Settings → Notifications → GeoSweeper** 關閉它們；App 不會再次詢問。

## 檢查更新

每天最多一次，在你打開 GeoSweeper 時，它會向 Apple 公開的 App Store 查詢服務（`itunes.apple.com/lookup`）詢問 App Store 上目前的 GeoSweeper 是哪個版本。這項請求只帶有 GeoSweeper 本身的 App Store ID，而這個 ID 對每個人都一樣；不含帳號、不含裝置識別碼、不含進度，也不含任何關於你怎麼玩的資訊。回應內容是一個版本號碼。如果它比你正在使用的版本新，Settings 按鈕上會出現一個圓點，Settings 中的通知會提供前往 App Store 產品頁面的連結。版本號碼會保存在你的裝置上，讓通知在你更新後可以自動消失。

和網際網路上的任何請求一樣，Apple 的伺服器在回應時會看到你裝置的 IP 位址。這是由 Apple 依照 [Apple 的隱私權政策](https://www.apple.com/legal/privacy/)處理，而不是由我們處理：GeoSweeper 從不會收到你的 IP 位址，我們也沒有任何伺服器可讓這項請求送達。如果檢查失敗，例如因為你處於離線狀態，就什麼事都不會發生，App 會稍後再試。

## 權限

GeoSweeper 唯一會要求的權限是傳送通知，用於上方所述的兩則提醒。它從不要求取用相機、照片圖庫、麥克風、位置、聯絡人、行事曆、健康資料或動作資料。這與 App 的 `Info.plist` 相符：其中沒有任何一筆用途說明項目，因為通知權限不需要用途說明。

## 購買項目

GeoSweeper 可免費下載，四種模式各有自己的免費試用。你的前 5 個國家（在任一張地圖上、任何等級，包括 Beginner）都可免費遊玩，而且只要玩過某個國家，即使試用額度已用完，它在兩張地圖上都會永久保持可重玩。Classic 模式同樣提供 5 場免費遊戲。Infinite Tower 到第 5 列為止都免費，Normal 塔和 Expert 塔都一樣。Reverse Minesweeper 讓你免費開啟 2 個不同的謎題，任何你開啟過的謎題都會永久保持可重玩。超過這些範圍之後，有四項各自獨立的購買項目和一個組合包，全部都是一次性、非消耗性的購買，透過 Apple 的 StoreKit 提供，並完全由 Apple 處理：

- **All Countries**：在 Normal 和 Expert 兩張地圖上永久解鎖全部 204 個國家。
- **Classic Lifetime**：在你的 5 場免費遊戲用完後，永久解鎖無限場 Classic 遊戲。
- **Infinite Tower Lifetime**：在兩座塔上永久解鎖第 5 列以上的攀爬。
- **Unlock Reverse**：為每個國家永久解鎖一題 Reverse Minesweeper 謎題。
- **Unlock Everything**：單次購買即可一次取得上述全部四項。僅在你四項都尚未擁有時提供。

以上項目都不會續訂，GeoSweeper 也不提供任何形式的訂閱。

處理每一筆付款的是 Apple，而不是 GeoSweeper。我們永遠看不到任何卡號、帳單地址或 Apple 帳號憑證；StoreKit 只會告訴 App 顯示購買畫面和授予存取權所需的資訊：要顯示的價格，以及你目前是否擁有每個項目。這些回應只會留在你的裝置上；GeoSweeper 沒有自己的購買伺服器，也沒有地方可以傳送這些資訊。回復購買會請 Apple 重新確認你的 Apple 帳號擁有哪些項目，並在本機套用結果；它不會建立或傳輸任何新的紀錄。

另請參閱 Apple 的 [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/)、[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) 和 [Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)，這些文件規範購買行為本身。

## 客服往來信件

如果你寄信到 ivnsjdev@gmail.com，我們會收到你的電子郵件地址、你寫的內容，以及你選擇加入的任何附件。我們只會用這些資料來回覆你，並修正你來信提到的問題；我們的法律依據是回應聯絡我們的人的正當利益。這個信箱是一般的 Gmail 帳號，由 Google LLC 依照 [Google 的隱私權政策](https://policies.google.com/privacy)處理，並託管在可能位於你所在國家以外的基礎設施上，因此我們在此揭露這項傳輸。客服信件最多保留 24 個月，之後即予刪除；你隨時都可以寫信到同一個地址，要求我們提前刪除某封特定信件。

## 外部連結

GeoSweeper 的購買畫面會連結到本網站自己的隱私權政策，以及 Apple 的 Standard EULA。Settings 可以連結到 App Store 的撰寫評論頁面，並在有可用更新時連結到 GeoSweeper 的 App Store 產品頁面。這些連結都不會附加任何使用者資料或 App 專屬識別碼；它們都是一般的網址，對每個人都一樣。

## 沒有任何可下注的東西

GeoSweeper 沒有 App 內貨幣、沒有戰利品、沒有抽獎，也沒有任何以結果作為押注或賭注的功能。每一筆購買都是以固定且公開標示的價格，換取內容的永久使用權；沒有任何東西可以贏得、輸掉或拿來賭博。

## 我們不做的事

- 沒有任何形式的分析、當機報告或遙測
- 沒有廣告、沒有廣告聯播網，也沒有廣告識別碼
- 沒有跨 App 或跨網站追蹤，也沒有資料仲介
- 沒有帳號、不用登入、沒有密碼
- 沒有推播通知伺服器：兩則提醒都是在你的裝置上排定
- 沒有相機、照片圖庫、麥克風、聯絡人、精確或大概位置，也沒有健康資料
- 不會用你的資料訓練機器學習模型
- 沒有任何第三方 SDK：本 App 中的程式碼全部由我們自己撰寫

這與 GeoSweeper 在 App Store 上標示的 **Data Not Collected（未收集資料）** 標籤相符。

## 保留與刪除

刪除 App 會刪除它在你裝置上儲存的每一個檔案（設定、你在兩張地圖上的各國紀錄、Classic 歷史紀錄、Reverse Minesweeper 進度，以及兩座塔的 Infinite Tower 攀爬進度），並取消任何仍在排定中的提醒，而且這一切都是立即且完整地進行，因為我們這邊從來沒有伺服器副本可以保留或刪除。在刪除前製作的 iCloud 裝置備份可能仍含有一份副本；這份備份完全由你透過裝置上的 **Settings → your name → iCloud → Manage Account Storage** 掌控。客服信件則如上所述，另行保留與刪除。

## 你的權利

由於 GeoSweeper 不保留你 App 內資料的任何副本，GDPR、英國 GDPR 以及 CCPA/CPRA 所述的查閱、更正、匯出和刪除權利，你其實已經直接在自己的裝置上行使；這裡沒有任何紀錄需要我們代你提供或刪除。我們唯一確實持有的，是你寄給我們的客服信件，你隨時可以寫信到 ivnsjdev@gmail.com，要求查看、更正或刪除該信件。我們不會為了跨情境行為廣告而販售或分享個人資訊，過去也從未這麼做。如果你認為我們不當處理了你的資料，你有權向當地的資料保護主管機關提出申訴。

## 兒童

GeoSweeper 的年齡分級適合一般大眾，並非特別以兒童為對象。我們不會在知情的情況下向任何人（包括 13 歲以下的兒童）蒐集個人資訊，而且 App 中也沒有任何可能做到這件事的東西：沒有聊天、沒有分享、沒有社群功能、沒有廣告，也沒有可讓第三方藉此接觸兒童的帳號。

## 本政策的變更

如果本政策有所變更，頁面頂端的日期也會隨之更新；若 GeoSweeper 處理資料的方式有重大變更，也會在該次更新的版本資訊中註明。

2026年12月7日的更新新增了兩則可選擇的提醒和每天一次的更新檢查，並涵蓋 Reverse Minesweeper、Normal 塔和 Expert 塔，以及 Unlock Everything 組合包。

## 聯絡方式

ivnsjdev@gmail.com
