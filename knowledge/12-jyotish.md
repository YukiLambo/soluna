# 印度占星（Jyotish）同星座入門

來源：
- M.N. Kedar《Jyotish Praveen – Predictive Astrology Book II》（ICAS）
- M.S. Mehta 同 Rajesh Dadwal《Advanced Predictive Techniques of Ashtakvarga》
- S.S. Chatterjee《Advanced Predictive Astrology》
- 《The Complete Guide to Your Horoscope》

以下係自己整理嘅規則，唔係原文。

## 基本

- 印度占星用恆星黃道，程式用 Lahiri 歲差，2000 年大約 23.85°，每年加大約 50 角秒。所以印度星座通常比西洋早一個星座。程式喺 app 入面會講明「兩個系統各有用途，唔係計錯」，避免用戶誤會。
- 程式：`jyAyan`、`jySid`、`jyBase`。

## Vimshottari 大運

- 按出生時月亮所在嘅星宿（27 宿）決定第一個大運。次序同年數係：計都 7、金星 20、太陽 6、月亮 10、火星 7、羅睺 18、木星 16、土星 19、水星 17，加埋 120 年。
- 出生時月亮喺星宿入面行咗幾多，第一個大運就已經過咗幾多。
- 小運（Antardasha）按同一個次序，由大運主星開始，長度係大運年數乘小運年數再除 120。
- 程式：`jyDasha`；一年運勢顯示而家嘅大運同小運，十年運勢顯示之後三個大運（`jyYearMD`、`jyDecadeMD`）。

## 八分法（Ashtakavarga）

- 七粒行星（太陽至土星）各有一個 BAV。由八個貢獻者（七星加上升）數起，指定嘅宮位得 1 分。各星總分係：太陽 48、月亮 49、火星 39、水星 54、木星 56、金星 52、土星 39，全部加埋（SAV）係 337。
- SAV 每個星座平均 28 分。高過 28 係強，行星經過會順；低過 28 係弱。44 分以上非常好，14 分以下嗰個範疇好難發揮。
- 過境判斷：
  - 行星經過嘅星座，喺佢自己 BAV 有 5 至 8 分就有力，4 分中性，0 至 3 分弱。
  - 土星喺 0 至 3 分嘅星座：辛苦、壓力大、收穫少。喺 5 分以上：有領導力，亦會得到資源。
  - 再配合 SAV 睇：就算係難行嘅位置，例如由月亮數起第 4、第 8 宮或者 Sade Sati，只要嗰個星座 SAV 高過 28，影響都會輕好多。
- Kakshya：每個星座分成 8 段，每段 3°45'，依次由土星、木星、火星、太陽、金星、水星、月亮、上升管。過境行星行到嘅嗰段，如果管段嘅貢獻者喺佢嘅 BAV 俾咗分，呢段時間就順。
- 程式：`JY_BAV`、`jyBase`（BAV、SAV）、`jyTransit`，一年運勢入面會分析木星同土星過境。本命盤會講 SAV 最強同最弱嘅宮（`jyNatalMD`）。
- 書入面嘅 Shodhana（減分）、Shodhya Pinda、壽元、Indu Lagna 暫時未寫入程式。

## Sade Sati

- 土星經過本命月亮星座嘅前一個、本身同後一個星座，前後大約七年半，係壓力同責任較大、但亦打根基嘅時期。
- 本命月亮同土星同座，或者土星係月亮星座嘅三方宮主（例如天秤月亮），感受會輕好多。
- 土星經過月亮數起第 4 宮（Kantaka）或者第 8 宮（Ashtama）都要留意。
- app 嘅語氣係成長期，唔講死亡、意外呢類字眼。
- 程式：`jySadeSati`。

## 上升嘅關鍵行星

- 角宮（1、4、7、10）同三方宮（1、5、9）主吉。同時管角宮同三方宮嘅行星係 Yogakaraka：金牛同天秤上升係土星，巨蟹同獅子上升係火星，摩羯同水瓶上升係金星。
- 6、8、12 宮主（Trishadaya、Dusthana）偏凶。角宮主有 Kendradhipatya dosha，要睇埋其他條件。
- 程式：`JY_YK`（本命盤 Yogakaraka 提示）。

## 星座入門（The Complete Guide to Your Horoscope）

- 太陽、月亮、上升（Big Three）分別代表本質、情緒同第一印象。程式喺 `localChart` 已經有。
- 太陽喺星座頭尾 1.5° 以內就係「cusp」：按精確時間只會係其中一個星座，但兩邊特質都可能有。程式：`cuspNote`（本命盤「星座邊界」）。
- 其他章節（模式、元素、尊貴、逆行、宮位、交點、莉莉絲、相位、過境、小限、蝕）已經收錄喺 03、04，冇重複記錄。
