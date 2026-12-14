# 執行紀錄

最新的在最上面。每次執行在這裡加一筆：日期、模型、數量、自我審查改了什麼、待改進。

## 2026-12-15　排程執行（雲端，無內建瀏覽器，品牌官網大多讀不到）

- 模型：claude-opus-5-5
- 月份 2026-12；未來 3 個月 1–3 月（高雄常見 1 月 15–23°C、2 月 16–24°C、3 月 20–27°C）。
- 結果：候選 102、入選 91、剔除 11（剔除名單與上期相同）。
- 前三名不變：GOOPi P1-S 黑褲 Size 2（NT$2,780）、JERSCY 長袖超級重磅 TEE L（NT$882）、JERSCY 厚磅紋理長袖 Polo L（NT$850）。
- 新增 2 件（PROJEXT 11 月新品）：絨感亨利領長袖 Tee（羊毛 38%＋駱駝毛 16%，NT$2,230，#28）、防潑水機能大學 Tee（NT$1,960，#33）；兩件官網都沒有尺寸表。
- 價格更新 9 件（JERSCY 4、PROJEXT 5，來自新品列表）；其餘 91 件價格與庫存沿用 11/30，每件寫 stock_note。
- 購買紀錄：Gmail 11/30 後沒有新的服飾訂單（只有非服飾的蝦皮訂單）；orders.json 只改日期。清單 Issue：無。
- 折扣：新增蝦皮年末券滿 800 折 100（12/18、12/25，建兩個日曆提醒）、PROJEXT 雙 12 滿額折（12/15 中午截止）、JERSCY 年末滿 2,000 折 200；移除已結束的 7 個檔期。
- 潮流：next_season 加入 SS27 彩色學院風、上班休閒一套（FashionUnited、Outlook Luxe）。

### 自我審查

- **抓取權限**：排程無人值守，WebFetch 讀品牌網址要即時核准，沒人按 → 17 個品牌與中央氣象署全部被擋（PROVENANCE_REQUIRED）。改用 WebSearch 限定網域找到新品頁再讀：JERSCY、PROJEXT、GOOPi 新品列表讀到，但 GOOPi、JERSCY 商品頁仍被擋。PLAYBOOK 6.2 已加註。
- 網站：單品卡「價格」加「價格確認」（顯示 stock_note），看得出哪些價格是舊的；資源版本 20261215a。
- 氣候：未來 3 個月含 3 月，但 climate.recent 沒有 3 月實測，先用平年值；PLAYBOOK 改成 1 月更新時補齊 11–4 月。
- 規則沒有改（版本 2026-10-25c）。

### 待改進

- **請 Robin 處理**：排程要能讀品牌官網，需在排程（或帳號）設定允許品牌網域的抓取，或讓電腦與 Claude 桌面 App 開著用內建瀏覽器；否則下期仍會沿用舊資料。
- 下期補：JERSCY 11 月新品 雙面羊毛立領外套 2631205（NT$3,980）、厚實雙面圓領針織衫 2650105、美麗諾開襟 2655101、立體羅紋哈靈頓 2631101；GOOPi 新品 Anonymous Talking F26-LS02 長袖襯衫、F26-P08 直筒褲、F26-K01 針織。
- 上期留下的仍未做：Levi's 尺寸實測、plain-me 重抓、Shopline 逐尺寸庫存、JERSCY／PROJEXT 圖片尺寸表、雙向拉鍊輕夾克。
- 2027 年 1 月更新 climate.recent（11–4 月）。

## 2026-12-01　加跑：新增 Levi's

- 模型：claude-opus-5-5
- Robin 指示：加入 Levi's 評估。
- 做法：沿用 11/30 排程的 2026-11 候選（月份與季節範圍不變，仍看 12–2 月），只加 Levi's；資料用內建瀏覽器讀台灣官網（91APP 商品 API）。
- 品牌：21 個（verified 17）。
- 結果：候選 100、入選 89、剔除 11（與 11/30 相同，Levi's 沒有被剔除的）。
- Levi's 5 件：Performance Warm 505™ 黑色直筒牛仔褲 #34（超預算 53%、34 腰只有 34 褲長要改短約 10cm）、經典長袖 Tee 黑 #37、立領哈靈頓外套 #61、四分之一拉鍊上衣 #68、鋪棉飛行夾克 #75（後三件都是羅紋或鬆緊下擺）。
- 不列入：Polo 與 Logo 短 T（夏季款、12/1 重新上架）、BEAMS／Sacai 聯名（超預算 2 倍以上）、綠色撞色半拉鍊（胸前橫條）、Baggy Drop Barrel 繭型褲、BLUE TAB 系列（8 月上架、超預算）。
- 購買紀錄：Gmail 找到 2018 年 Levi's 官網兩條 511 修身窄管（31 腰），已全數退貨退款，不寫入 orders.json，只在品牌頁註明。
- 折扣：加入 Levi's 新品 2 件 8 折／3 件 75 折（至 12/28）、指定商品滿 8,800 折 800、雙 12 限搶 2 件折 300（至 12/15）。

### 待改進

- Levi's 官網沒有成衣尺寸表，5 件都只能用官方身形對照給尺寸；可到門市試穿後把實測數字補進來。

## 2026-11-30　排程執行（雲端，無內建瀏覽器）

- 模型：claude-opus-5-5
- 執行日 11/30，月份仍是 2026-11（覆寫 11/3 加跑）；未來 3 個月 12–2 月。
- 結果：候選 95（新增 25 件 10–11 月新品）、入選 84、剔除 11（新增 WISDOM 半門襟 L 售完、Mr. Henley 極厚 T 下架、Professor.Ę 三件新品超預算 > 100%）。
- 前三名不變：GOOPi P1-S 黑褲 2 號、JERSCY 長袖超級重磅 TEE L、JERSCY 厚磅紋理長袖 Polo L。11 月新品最高：JERSCY 純棉內刷絨襯衫外套 #10、雙面羊毛襯衫外套 #12。
- 購買紀錄：MUSINSA D-300 牛津襯衫 11/3 退款；其餘 11 件已到貨（出貨＋DPEX 抵台＋購物點數）。11/3 後無新服飾訂單。清單 Issue：無。
- 折扣：蝦皮 12.12（11/26–12/14）進行中、Yahoo 雙 12 12/1 開跑、JERSCY 滿 2,000 折 200 到 12/10；新建日曆「[Ccloth] 蝦皮 12.12 全站 12 折券開搶」（12/7）。
- 潮流：換成 FW26／SS27 四個來源（Hypebeast ×2、Numéro、FashionUnited）。

### 自我審查

- 工作區 shell 連品牌網站被代理擋、沒有內建瀏覽器 → 全部改 WebFetch；庫存讀不到的保留上期狀態並寫 `stock_note`。
- GOOPi Artemis 尺寸表混了 FIT／BOX 兩種版型，只留 Size 1/2/3。
- Lativ 新品原本寫了沒有依據的 size_fallback，依 PLAYBOOK 拿掉；74282 法蘭絨判定舊款回架。
- TRANZEND Base layer 折扣結束、超預算 9%，補 budget_reason。

### 待改進

- plain-me 商品頁 WebFetch 全部失敗，價格與庫存沿用上期；下次有內建瀏覽器時重抓，或改讀蝦皮 plainme 館公開頁。
- 新品尺寸表（JERSCY、PROJEXT 圖片；Lativ 彈窗）都沒讀到，10 件新候選只能「到貨試穿為準」。排程時讓電腦與 Claude 桌面 App 保持開著，才能用內建瀏覽器。
- Shopline 逐尺寸庫存沒讀到（頁面是未渲染模板）；可改用 `shopline_new.js` 在瀏覽器裡讀。
- 雙向拉鍊輕夾克仍沒有合格款。
- 2027 年 1 月要更新 `rules.json → climate.recent`。

## 2026-11-03　加跑：新增 CLAN、TRANZEND、MOOS、C.L.A.P

- 模型：claude-opus-5-5
- Robin 指示：新增 MONS／CLAN／TRANZEND 並執行一次；MONS 確認後改為「去除 MONS，再新增 MOOS 與 C.L.A.P」。
- 品牌：20 個（verified 16、needs_url 3、closing 1）。四家新品牌都有官網，標 verified。
- 結果（月份記為 2026-11）：候選 70、入選 64（34 件近 2 個月新品、55 件未來 3 個月至少 2 個月穿得到）、剔除 6（與上輪相同）。
- 新品牌 8 件：C.L.A.P London 三釦長袖 XL #16（尺寸幾乎全對，但 2021 年長賣款）、TRANZEND 拉鍊長袖 Polo #26（超預算 63%，尺寸表推 2XL、試穿報告偏 XL）、TRANZEND Base layer #29、MOOS 竹節棉亨利領 XL #37（布薄）、C.L.A.P Classic Men #43、CLAN 比例神褲 #44、MOOS 麂皮夾克 #60、MOOS 馬海毛開襟 #61。
- 執行日 11/3，未來 3 個月改為 12 月–2 月；8 月底前上架的單品多了「不是近 2 個月上架」注意。
- Gmail：10/25 後沒有新訂單，只有 10/24 兩筆 MUSINSA 訂單的出貨通知；orders.json 不變。
- 折扣：移除已結束的 Filter017、Lativ、TAICHI；加入 MOOS 免運（11/6 截止）與包色、TRANZEND AW26 88 折、C.L.A.P Sale；雙 12（距今 39 天）建 Google 日曆提醒。
- 網站：縮圖支援 cdn.shopify.com（TRANZEND）；資源版本 20261103a。

### 待改進

- CLAN 評價與新品都在蝦皮（要登入），官網只有 7 件；若 Robin 想看蝦皮款，需要他提供商品連結。
- MOOS、TRANZEND、CLAN 官網沒有評論，排雷只能等到貨；TRANZEND 高雄有門市可試穿。
- C.L.A.P 近 2 個月沒有新品，之後每月大概只會出現 Sale 舊款。

## 2026-10-25　第二輪：近 2 個月新品、高雄季節、圖片

- 模型：claude-opus-5-5
- Robin 指示：選物／穿搭／衣櫥加圖片；每月找近 2 個月上架、當季與下一季要穿的單品；依高雄過去氣候挑未來 3 個月的單品；圖片尺寸表都要讀；上次沒做到的一併處理。
- 結果：候選 62、入選 56（31 件是近 2 個月新品、51 件至少 2 個月穿得到）、剔除 6（新增 PROJEXT Pima Boxy Tee：尺寸圖只有女模特兒，判定女款）。
- 前三名：GOOPi P1-S 黑褲 2 號、JERSCY 長袖超級重磅 TEE L（10/10 新品）、JERSCY 厚磅紋理長袖 Polo L（9/30 新品）。
- 新增候選 9 件：JERSCY 長袖重磅 TEE、長袖 Polo、美麗諾針織；GOOPi 亨利領長袖、EVD 口袋襯衫；plain-me 經典挺拔上班神褲、燈芯絨狩獵外套；YANGI White Collar Polo。
- 高雄未來 3 個月（平年值＋近 5 年偏差）：11 月 21–28°C、12 月 17–24°C、1 月 15–23°C；近年 12、1 月比平年冷約 1°C，寒流最低 7.7°C。

### 規則與程式調整

- `rules.json`：加 `climate`、`alerts.new_arrival`（> 62 天注意）、`alerts.season_fit`（未來 3 個月都用不到警告、只 1 個月注意）；版本 2026-10-25c。
- `score.py`：算未來 3 個月常見氣溫與溫度帶（`report.climate`）、每件 `season_months` 與 `arrival`；`counts` 加新品與適穿件數。
- 尺寸表圖片：JERSCY（inffits 彈窗 `#stImage`）、PROJEXT（描述最後一張）、TAICHI、Mr. Henley 全部判讀；長圖用 images.weserv.nl 裁切。JERSCY 超級重磅 TEE 改建議 XL。
- 評論：Shopline 官方評價 API，JERSCY、TAICHI、PROJEXT 抓最新 200 則（多數全 5 星）。
- 購買紀錄：MUSINSA 12 件從訂單信圖片網址取得 goodsNo，用實測尺寸 API 補 measurements 並重判（5 件直接穿、7 件注意穿法）；補商品圖 16 件。
- 網站：單品卡、專家搭配、自動配、衣櫥、清單、已購加商品圖；選物加「只看近 2 個月新品」「只看未來 3 個月適穿」；穿搭頁加高雄未來 3 個月氣溫。
- 新增 `scripts/browser/shopline_new.js`、`shopline_reviews.js`、`musinsa_actual_size.js`。

### 待改進

- plain-me 舊訂單（Billy Pants、1616 系列等）官網已下架，商品圖找不到 9 件，網站顯示類別字樣。
- Professor.Ę 官網沒有公開運費頁，國際運費只能到結帳頁才看得到（不代為操作）。
- Shopline 評價沒有身高體重，同身形樣本仍然不足；下期試 Dcard／PTT 同款討論。
- 雙向拉鍊輕夾克：12 個品牌近 2 個月新品仍沒有合格款（GOOPi 翻領短外套有雙向拉鍊但肩寬 60.5）。
- 每年 1 月更新 `rules.json → climate.recent`。

## 2026-10-25　加入 8 個品牌後重跑

- 模型：claude-opus-5-5
- 依 Robin 指示加入 YANGI、Professor.Ę、JERSCY、PROJEXT、Mr. Henley、TAICHI、VOUX、CUBOX。7 個確認官網可下單（verified）；VOUX 已宣布退出台灣市場、官網商品連結錯亂，標為 closing 不選品。
- 範圍：12 個已確認品牌（原 5 個＋新 7 個）。
- 結果：候選 54、入選 49、剔除 5（新增剔除：Professor.Ę Faded Black Denim 褲長多 10cm 且超預算 182%、CUBOX 條紋 POLO 肩寬多 12cm）。
- 前三名不變（GOOPi P1-S、Lativ 彈性西裝長褲、Lativ 工裝寬版襯衫）。新品牌最高：JERSCY 超級重磅 TEE 第 5 名、TAICHI 賈伯斯 JOBS 長袖第 9 名、YANGI Long Sleeve Crewneck 第 11 名。
- 折扣：新增 JERSCY 重磅系列與套裝、Mr. Henley 8 折、PROJEXT 部分 6 折、YANGI 夏季款約 8 折、CUBOX 5 折起、TAICHI 滿 3 件折 100／5 件折 300（10/30 截止）。都不是有明確日期的大檔，沒有新建日曆提醒。

### 規則與程式調整

- 新增「沒有尺寸表」注意（−0.1）與 `size_fallback`（官方實穿者或版型說明推估的尺寸）；沒有任何依據時顯示「到貨試穿為準」。
- 品牌狀態不是 verified 的商品自動剔除；網站「品牌」頁依狀態顯示「待確認網址」或「品牌已退場」。
- `price.basis` 可覆寫價格依據（Professor.Ę 美元價 × 32.508 換算），網站價格區塊會顯示換算方式。
- TAICHI、Mr. Henley 的尺寸表是圖片，用內建瀏覽器判讀成數字。

### 待改進

- JERSCY（inffits 尺寸工具）、PROJEXT（長圖）的尺寸表還沒讀到，下期用內建瀏覽器判讀。
- TAICHI（4.8 分／5,240 則）、PROJEXT（4.8 分／44 則）商品頁有評論，但內容要另外載入；下期試抓評論做排雷與尺寸 B。
- Professor.Ę 只有美元價、國際運費另計，實際到手價會更高。

## 2026-10-25　第一期（建置＋首次分析）

- 模型：claude-opus-5-5
- 範圍：5 個已確認品牌（plain-me、GOOPiMADE、WISDOM、Filter017、Lativ）；MIXFIT、1973、Resurrection 找不到官方賣場，標為 needs_url。
- 結果：候選 35、入選 32、剔除 3（GOOPi PC-01X 胸寬多 10cm、WISDOM WIDE PANTS 褲口多 10cm、Lativ 粗針半開襟毛衣全尺寸售完）。
- 購買紀錄：從 Gmail 匯入 23 筆（MUSINSA 2026-10-24 兩張訂單共 12 件、plain-me 官網與蝦皮 11 件）。MUSINSA 12 件全部「到貨確認」或「注意穿法」。
- 折扣：蝦皮 11.11（10/11–11/13）、Crealive 季末折扣（到 11/2）已建 Google 日曆提醒。

### 建置時的規則調整

- 原規則為 MUSINSA 設計，改為在地化：中文排雷關鍵字＋否定片語，排除「透氣」「輕薄外套」等誤判；代購溢價只適用韓、日進口款。
- 尺寸挑選：主尺寸（褲子腰圍、上衣胸寬）比範圍小 0.5cm 以上的尺寸排最後；同分取最接近範圍中心。
- 尺寸 B：≥ 5 人，或 ≥ 3 人且 ≥ 75% 一致，且該尺寸偏差 ≤ 2.5cm，才改用評論尺寸。
- 評論原文不進公開 repo，score.py 會壓縮成尺寸、身高體重、排雷類別。

### 待改進

- MUSINSA 新訂單的 goodsNo 與實測尺寸：商品頁尺寸表無法自動讀取，到貨後請量好填進 data/orders.json，或下期改用內建瀏覽器讀 MUSINSA Global。
- Lativ 尺寸表是圖片、評論 API 被 robots.txt 擋：需要 Claude 桌面版開著。03:47 排程時電腦多半在睡，Lativ 可能只有列表資料。
- 台灣品牌官網幾乎沒有評論，「樣本太少」注意會很常見；下期試 momo／蝦皮同款評論。
- 雙向拉鍊輕夾克本期沒有合格款，下期優先找。
