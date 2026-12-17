# 曜 · Soluna 占星同預測知識庫

呢度記低 Yuki 提供嘅書同筆記入面所有「點樣分析」嘅規則，用嚟令 app 嘅占星、命理同預測更準確。

- 全部用自己嘅說話重新整理，唔係原文抄錄；app 入面唔會顯示出處。
- 每條規則旁邊註明 app 入面邊個功能用到（`程式：` 後面係 `index.html` 入面嘅函數名），方便核對同修改。
- 新增或者修改規則：先改呢度，再改程式，最後喺「更新紀錄」加一行。

## 目錄

| 檔案 | 內容 | 主要來源 |
|---|---|---|
| [01-horary.md](01-horary.md) | 卜卦占星 | John Frawley《The Horary Textbook》 |
| [02-electional.md](02-electional.md) | 擇日占星 | 擇日占星講義（Dykes、Lehman 等）、Yuki 嘅筆記 |
| [03-transits-forecast.md](03-transits-forecast.md) | 行運、宇宙生物學、月相、小限、回歸、推運 | Reinhold Ebertin 宇宙生物學行運；主流行運容許度 |
| [04-natal-western.md](04-natal-western.md) | 西洋本命：尊貴、日夜派、宇宙藍圖、事業公式 | William Lilly 古典尊貴；Tanaaz Chubb；第十宮事業框架；Sepharial |
| [05-ziwei.md](05-ziwei.md) | 紫微斗數 | 《紫微斗數全書》、令東來《紫微斗數命理學》、紫微白娘子飛星四化 |
| [06-bazi.md](06-bazi.md) | 八字 | 《子平真詮》、《三命通會》 |
| [07-scoring.md](07-scoring.md) | 每日／每月運勢點樣計分 | Yuki 嘅計分藍圖（設計，非古籍） |
| [08-oracles.md](08-oracles.md) | 塔羅、雷諾曼、梅花易數、神占、面相手相、Ifá、盧恩、解夢、身體預兆 | Golden Dawn 對應、邵雍、麻衣／柳莊／冰鑑、Benham 等 |
| [09-voice.md](09-voice.md) | 寫解讀嘅語氣同規矩 | Yuki 嘅指示 |
| [10-ziwei-zhongzhou.md](10-ziwei-zhongzhou.md) | 紫微深造：星系、輔佐、夾宮、運限喜行、疾病星系 | 中州派紫微斗數深造講義 |
| [11-ziwei-heluo.md](11-ziwei-heluo.md) | 北派河洛：來因宮、向心離心自化；全書富貴貧賤局 | 北派河洛紫微斗數止觀錄、紫微斗數全書完整版 |
| [12-jyotish.md](12-jyotish.md) | 印度占星：恆星黃道、Vimshottari 大運、八分法、Sade Sati；星座入門 | Jyotish Praveen II、Mehta/Dadwal Ashtakvarga、Chatterjee、Complete Guide to Your Horoscope |
| [13-ziwei-bazi-qizheng.md](13-ziwei-bazi-qizheng.md) | 紫微轉宮、官帶；八字快速計分；七政四餘 | 紫微斗數講義、天紀筆記、九龍道長八字教程、七政四餘論命 |
| [14-qimen.md](14-qimen.md) | 奇門遁甲：時家轉盤起局、九宮報數斷事、用神、十干克應、應期 | 九宮奇門、探秘奇門遁甲、李氏家傳奇門教材 |
| [15-mangpai.md](15-mangpai.md) | 盲派八字：體用賓主、做功、職業取象、學歷、婚姻同婚期、應期；易經數字占卜 | 崔老師盲派筆記、盲派中級命理學、命學函授基礎篇、易經塔羅進階班 |
| [16-angel-numbers.md](16-angel-numbers.md) | 天使數字：0–9、重複數 11–9999、順序／倒序數、911、生日數、兩兩組合、解碼方法；App「啟示 → 天使數字」 | Numerologist《Number Messages Handbook》、Joanne《Number Sequences》、Angel Oasis《Divine Numbers》、《The Complete Angel Numbers Guide》、Wilson《17 Sacred Signs》、《Angels》電子書 |

## AI 解讀點樣用呢啲規則

DeepSeek 解讀嘅提示（`prompt()`）會按任務自動加入相關規則：卜卦同擇日用 `HZ_RULES`，運勢同計劃用 `EB_RULES`，事業同天賦用 `CAREER_RULES`，紫微用 `ZW_RULES`，奇門用 `QM_RULES`，八字事業感情題目再加 `MP_RULES`（盲派）。改咗呢度嘅規則，記得同步改呢幾段文字。

## 星曆同計算原則

- 行星位置用 astronomy-engine（MIT 授權），喺瀏覽器計，唔用 Swiss Ephemeris（AGPL 同收費 app 有衝突）。
- 本命盤預設 Placidus（設定可轉整宮制）；卜卦同擇日一律 Regiomontanus。
- 黃道係回歸黃道（tropical）。

## 原書

Yuki 上載嘅原書只留喺專案私人上載區，唔放入呢個公開 repo；呢度只存歸納咗嘅規則。

## 更新紀錄

- 2026-11-28：建立知識庫，收錄 Frawley 卜卦、擇日、Ebertin 宇宙生物學、Tanaaz Chubb、第十宮事業框架，同埋之前已經用緊嘅古典占星、紫微、八字、計分、占卜規則。
- 2026-11-28：加入令東來《紫微斗數命理學》推算原則、紫微白娘子飛星四化（生年祿忌、命祿忌、祿轉忌、三宮交祿、忌沖、相應）、擇日講義（消散月、錯失月亮相位、恆星上軸、行星時用法、起點同地點原則）。
- 2026-11-29：加入中州派深造講義（百官朝拱、在野孤君、夾宮、輔佐他力自力、運限喜行、疾病星系），同埋身體預兆十二時辰表。
- 2026-11-29：加入北派河洛（來因宮、向心／離心自化、大限行來因宮）同全書定富局、定貴局、定貧賤局 18 個格局。
- 2026-11-29：加入印度占星（Vimshottari 大運、八分法 BAV/SAV 同 Kakshya、Sade Sati、Yogakaraka）同星座邊界提示。
- 2026-11-29：加入雷諾曼（36 張、組合讀法、三張／五張／九宮格）同塔羅補充。
- 2026-11-29：加入紫微轉宮（財庫、股東位、藏福）、天紀官帶分類、八字快速計分，同七政四餘簡介。
- 2026-11-29：加入奇門遁甲（時家轉盤起局、九宮報數紅吉綠凶計分、用神、十干克應 81 格、應期、方位），App 占卜頁新增「奇門遁甲」。
- 2026-11-29：加入盲派八字（做功、取財層次、職業取象、夫妻宮星、婚期同祿年）同易經數字占卜（梅花易數「號碼起卦」）。
- 2026-11-29：七政四餘二十八宿宿度寫入程式（距星實際位置加歲差，命度、身度、命主身主、入垣）。
- 2026-12-09：加入天使數字（四本書嘅講法、異同同取捨）。占卜「天使數字」專欄未做，等 Yuki 上載埋其他書先起。
- 2026-12-10：天使數字加入《17 Sacred Signs》（17 種宇宙訊號、分辨方法）同《Angels》電子書（按位置讀：核心、原因、出路、整體）。Tim Sheets 禱文書係宗教內容，冇數字方法，唔採用。
- 2026-12-10：App 加入「天使數字」（`anRead` 等，見 16 號檔）。底部「商店」改為「啟示」（所有占卜功能），「我的」入面「占卜」改為「商店」；每個功能開獨立頁（`#oracle/<功能>`）。
- 2026-12-17：日運計分改為 v2（全年基準、三套方法投票、否決只計當日觸發並加化解），每個範疇改為按主題融合各方法嘅寫法；詳見 07-scoring.md。
