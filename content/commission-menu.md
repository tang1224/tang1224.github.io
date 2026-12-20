---
# ============================================================
# 委託估價單（唯一需要手動編輯的檔案）
# 改價格、說明、開關後存檔即可；不必改 HTML 或 JavaScript。
# 每個可選項目都必須寫 open: true 或 open: false。
#   open: false → 對所有委託人都關閉。頁面仍會顯示，但呈灰色「暫不開放」，無法勾選。
#   open: true  → 項目開放。若沒有 returning_only，所有委託人都可以勾選。
#   open: true 且 returning_only: true
#     → 「首次委託」時仍呈灰色、無法勾選，並顯示「僅限曾委託過」。
#     → 選「曾委託過」後才解鎖，可以勾選並計入總價。
# 若同時寫了 open: false，無論是否曾委託過，都會維持「暫不開放」。
# 把 open: false 改成 open: true 後，該項目會立刻依上述規則變成可選。
# ============================================================

# 此檔會被 Jekyll 讀進 commission.html；請維持 layout: none，避免主題版面包住內容。
layout: none
# 估價資料頁不需要出現在網站導覽；仍會產出，方便建置時讀取 front matter 與內文。
permalink: /content/commission-menu.html

# 頁首標題與眉標（可改文案，不影響計價）
page_eyebrow: "05 / Quote"
page_title: "委託估價單"
page_note: "勾選品項後，右側會即時列出預估明細。實際金額以討論確認為準。"
# 單張試算附註：每張試算單只估一張作品。會顯示在估價頁、明細、複製文字與匯出圖片。
single_artwork_note: "每張試算單為單張作品估價；同品項多張或多組需求請直接私訊討論。"

# Discord 邀請連結。之後若要換成新邀請，只需改這一行；估價頁的 DC 按鈕會跟著更新。
discord_url: "https://discord.gg/nQNGbgzm"

# ------------------------------------------------------------
# 主品項（單選）
# price：新台幣整數
# price_max：若有價格區間，填上限；沒有區間就省略
# is_starting_price：true 時顯示「起」
# allow_people_multiplier：true 才會啟用下方「人數」乘算
# note：顯示在品項下方的短說明
# ------------------------------------------------------------
base_items:
  - id: hatch-bust
    name: 正面排線頭像
    price: 700
    open: true
    allow_people_multiplier: false
    note: 人類／寵物／動物／非人皆可，需附清楚參考圖

  - id: duo-doodle
    name: 雙人塗鴉＋簡單陰影
    price: 1100
    price_max: 1200
    open: true
    allow_people_multiplier: false
    note: 半身～大腿互動為主（約 1,100～1,200 元，視細節調整）

  - id: clear-half
    name: 彩色・半身
    price: 1100
    open: true
    allow_people_multiplier: true
    note: 單人基準價，上色方式依討論氛圍調整，可依人數計價

  - id: clear-full
    name: 彩色・全身
    price: 1600
    open: true
    allow_people_multiplier: true
    note: 單人基準價，上色方式依討論氛圍調整，可依人數計價

# ------------------------------------------------------------
# 人數（單選）
# 僅當所選主品項 allow_people_multiplier: true 時啟用。
# 否則頁面會提示該品項已含固定人數，不重複乘算。
# multiplier：乘在主品項價格上（雙人為 1.8）
# custom_count: true → 顯示人數加減器，讓委託人選擇確切人數。
#   min_count / max_count：加減器下限與上限（三人以上預設 3～10）。
#   計價為直接人數乘算：3 人 = ×3、4 人 = ×4，以此類推。
# ------------------------------------------------------------
people_items:
  - id: one
    name: 單人
    multiplier: 1
    open: true

  - id: two
    name: 雙人
    multiplier: 1.8
    open: true
    note: 主品項 × 1.8

  - id: three-plus
    name: 三人以上
    custom_count: true
    min_count: 3
    max_count: 10
    open: true
    note: 可選擇確切人數；3 人 ×3、4 人 ×4，以此類推

# ------------------------------------------------------------
# 委託性質／授權用途（單選）
# 對應 content/02-rights-and-use.md「七、權利範圍」第 7 點。
# multiplier：乘在整張圖小計上（主品項 × 人數 ＋ 背景 ＋ 固定金額加購）。
#   非商業用途 ×1；二創同人 ×2；其他商業用途 ×3；商品販售 ×4。
#   百分比加購（不公開、急單）再套用在授權後的小計上。
# open: true / false 與其他區塊相同。
# ------------------------------------------------------------
usage_items:
  - id: personal
    name: 非商業用途
    multiplier: 1
    open: true
    note: 個人收藏、社群展示、頭像／桌布等非營利使用

  - id: doujin
    name: 二創同人小說、漫畫販售、小型同好茶會周邊
    multiplier: 2
    open: true
    note: 整張圖小計 × 2

  - id: commercial-promo
    name: 其他商業用途（宣傳、頭像、橫幅）
    multiplier: 3
    open: true
    note: 整張圖小計 × 3

  - id: commercial-merch
    name: 非二創商品販售／同人紙片與立體周邊販售
    multiplier: 4
    open: true
    note: 整張圖小計 × 4

# ------------------------------------------------------------
# 背景（單選）
# price: 0 表示不加價
# returning_only: true 代表僅「曾委託過」可選；首次委託會看到灰色與「僅限曾委託過」
# ------------------------------------------------------------
background_items:
  - id: none
    name: 無背景／純色底
    price: 0
    open: true

  - id: simple
    name: 簡單背景／裝飾元素
    price: 300
    open: true
    note: 色塊、漸層、簡易小物或幾何裝飾

  - id: full-scene
    name: 完整場景背景
    price: 800
    is_starting_price: true
    # open: false 會對所有人關閉；這裡改為 open: true，並用 returning_only 限制首次委託。
    open: true
    returning_only: true
    note: 完整環境與光影場景（800 起，僅限曾委託過）

# ------------------------------------------------------------
# 加購項目（複選）
# percentage：依授權後的整張圖小計（主品項＋人數乘算＋背景＋固定加購，再乘委託性質）加收百分比
# percentage_max：若百分比有區間，填上限；與 percentage 一起會顯示成 +30%～50%
# ------------------------------------------------------------
addon_items:
  - id: large-prop
    name: 大型物件／道具
    price: 300
    open: true
    note: 如泳圈、武器、大型配件等

  - id: complex-outfit
    name: 複雜服設／配件
    price: 300
    open: true
    note: 視細節複雜度微調

  - id: private
    name: 不公開委託
    percentage: 50
    open: true
    note: 不公開於作品集與社群（總價 +50%）

  - id: rush
    name: 急單／急件
    percentage: 30
    percentage_max: 50
    open: false
    note: 草稿討論階段提出急件，依排程斟酌加收總價 30%～50%（付款後急件另計 50%～70%）
---

### 估價說明

此頁金額為**預估報價**，實際金額、尺寸與交期以討論確認為準。

每張試算單為單張作品估價；同品項多張或多組需求請直接私訊討論。

### 付款方式

1. 台幣轉帳：提供郵局帳號
2. 美金轉帳：提供鏈上錢包地址
3. 美金刷信用卡：委託人需有 RedotPay 帳戶

草稿確認後請於三日內完成全額付款；付款完成後才正式進入繪製。

### 其他提醒

- 彩色半身／全身可依人數計價：單人、雙人，或三人以上並選擇確切人數。
- 「正面排線頭像」依本頁所列開放；人類、寵物、動物與非人均可，請附清楚參考圖。
- 「完整場景背景」開放給曾委託過的委託人（曾委託過）；首次委託暫不開放此項。
- 委託性質／授權用途依「作品權利與使用規範」計價；商業授權倍數套用於整張圖小計（主品項 × 人數 ＋ 背景 ＋ 固定金額加購）。
- 不公開委託為總價加收 50%，完成後不展示於作品集與社群。
- 「急單／急件」目前暫不開放；開放後依排程加收總價 30%～50%。
- 每張試算單為單張作品估價；同品項多張或多組需求請直接私訊討論。
