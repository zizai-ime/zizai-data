# 字在資料更新檔

[字在（ZiZai）](https://github.com/zizai-ime/zizai-ime)是為正體中文（繁體）設計的中文輸入法。這裡發布它的資料更新檔（ `.zizaipack` ）：更新過的字根表等資料，套用後不必重新安裝字在。

最新的資料版本是 2026-11-17.1，改了哪些字與 SHA-256 見 [字在資料 2026-11-17.1](https://github.com/zizai-ime/zizai-data/releases/tag/2026-11-17.1)。

## 怎麼更新

需要字在 1.1.0 以上的電腦版（macOS、Windows、Linux）。

- **在字在裡更新**：在「字在設定」的首頁按「檢查更新」；有新的資料更新檔時，按「下載並看改了哪些字」，看過再按「套用」。
- **自己下載**：從 [Releases](https://github.com/zizai-ime/zizai-data/releases) 下載 `.zizaipack` ，在首頁按「匯入資料更新檔…」，或在 Finder、檔案總管裡按兩下這個檔。

資料更新檔只換掉它附的資料（例如字根表），沒附的照舊用字在內建的；詞庫、擴充字根表與設定都不受影響。隨時可以在首頁按「改回內建資料」。

## 每個 Release 有什麼

Release 的標籤就是資料版本，例如 `2026-11-01.1` 。

| 檔案 | 說明 |
|---|---|
| `zizai-data-<資料版本>.zizaipack` | 資料更新檔 |
| `zizai-data-stable.zizaipack` | 同一個資料更新檔，檔名固定，字在用它下載最新版 |
| `.sha256` | 上面兩個檔案各自的 SHA-256 |
| `data-catalog.bin` | 資料清單，列出經清單發布的資料檔與版本，給字在 1.3.0 起的版本檢查更新用；1.3.0 這版清單沒有附加的資料檔，字根表仍用 `zizai-data-stable.zizaipack` |

Release 說明會列出這一版改了輸入碼的字（只列字，不列碼）。

## 使用條款與資料來源

資料更新檔裡的資料只供在字在裡使用，適用字在的[使用條款](https://github.com/zizai-ime/zizai-ime/blob/main/LICENSE.md)（第 2～4 條）。未經字在開發小組同意，不得販售更新檔或檔案裡的資料，不得把它重新包裝、修改後散布，不得把它附在其他產品裡散布，也不得把它放到其他網站或服務供人下載；請分享這一頁的連結。這些限制只適用於字在開發小組自己製作的部分，不影響第三方資料原有的授權，也不限制不受著作權保護的事實資料，或你依法可以行使的權利。

每個資料更新檔裡附 `NOTICE.md` ，列出第三方資料的來源與授權：

- 拆字資料：數位發展部，「[CNS11643 中文標準交換碼全字庫](https://www.cns11643.gov.tw)」。此開放資料依政府資料開放授權條款 (Open Government Data License) 進行公眾釋出，使用者於遵守本條款各項規定之前提下，得利用之。政府資料開放授權條款： https://data.gov.tw/license
- 字頻：國家教育研究院〈民國112年語料字頻表〉（《解讀媒體字詞：新聞與社群媒體用語調查（112年）》附錄 1），只使用「字」與「字頻」兩欄，用來排候選字的順序。國家教育研究院未參與本產品，亦不代表其建議、認可或贊同。

字在怎麼處理你的資料，見[隱私權政策](https://github.com/zizai-ime/zizai-ime/blob/main/PRIVACY.md)。

## 佛學詞表

`buddhist-terms/` 是字在內建詞庫裡佛學詞彙的詞表，和上面的資料更新檔分開授權，可以依它自己的授權條款使用與散布。詞表的內容、來源與授權見 [buddhist-terms/README.md](buddhist-terms/README.md) 與 [buddhist-terms/LICENSE.md](buddhist-terms/LICENSE.md)。

詞表版本以標籤標示，例如 `buddhist-terms-2026-12-11.1` ；對應的字在版本見 [buddhist-terms/README.md](buddhist-terms/README.md)。

## 問題與建議

請到字在的 [Issues](https://github.com/zizai-ime/zizai-ime/issues) 回報。Issues 是公開的，請不要貼上字根表內容、詞庫或打字內容。

© 2026 字在開發小組
