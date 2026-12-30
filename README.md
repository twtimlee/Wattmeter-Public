# Wattmeter 瓦特計

[English](#english)

Wattmeter 是 Windows 筆電用的功耗表。打開後會即時顯示筆電現在用了多少電（單位是瓦，W），以及這些電用在哪裡：CPU（處理器）、顯示卡、螢幕、SSD（固態硬碟）、網路，還是其他部分。

它也會告訴你變壓器大約供應多少電、電池還能用多久、多久會充滿、累計的電費大約多少，以及哪些程式讓 CPU 比較耗電。適合想知道筆電的電用到哪裡、想讓電池撐久一點，或想確認變壓器夠不夠用的人。

有兩種畫面可以切換：資訊完整的詳細視窗，以及一直浮在其他視窗上面的小視窗（畫面上叫 HUD）。不需要系統管理員權限，除了 Python（執行這個程式要用的免費軟體）以外，不用再安裝別的東西。

這個頁面只介紹功能。完整的程式已經做好並且在使用，程式碼沒有公開，有興趣的話可以[聯絡我](https://github.com/twtimlee/Wattmeter-Public/issues/new)。

![Wattmeter 的詳細視窗：上排是總耗電、供電輸入、電池和累計電費，中間是功耗歷史圖和各部分的瓦數，下排是 CPU、獨立顯卡、螢幕與程式耗電排行](https://raw.githubusercontent.com/twtimlee/Wattmeter-Public/images/detail.png)

<sub>畫面中的數字、硬體名稱和程式名稱都是示範資料。例子裡全機用 47.0 W，電池同時以 22.0 W 充電，所以變壓器要供應 69.0 W，換算到插座端約 78.4 W。為了方便對照，示範資料沒有計入充電損耗。</sub>

## 兩種畫面

**詳細視窗**列出所有數字和圖表。版面會跟著視窗寬度重新排列，放在直立螢幕的半邊也能看，高度不夠時可以捲動。

**HUD** 只留總耗電、電池、四個主要部分和最近 90 秒的趨勢。可以拖到任何位置，雙擊會打開詳細視窗，按右鍵可以調透明度、改成更小的精簡顯示，或取消置頂。

<img src="https://raw.githubusercontent.com/twtimlee/Wattmeter-Public/images/hud.png" width="340" alt="HUD 小視窗：總耗電 47.0 W、電池 74%，以及 CPU、GPU、螢幕和其他的瓦數">

<sub>和上圖相同的示範資料。</sub>

## 功能

- **功耗歷史圖**：看最近 1、2、5 或 10 分鐘，各部分用不同顏色疊在一起。滑鼠移上去會顯示那個時間點的數值，也可以把某個部分從圖上隱藏。
- **CPU 與顯示卡**：CPU 裡的每個核心（分頭工作的運算單元）各用多少瓦，以及 CPU 有多忙、跑多快。如果筆電有 NVIDIA 獨立顯卡（和 CPU 分開的顯示晶片，多半用在遊戲和繪圖），也會顯示它的功耗、使用率、溫度、速度和記憶體用量。
- **累計電費**：把插電時從插座取用的電累加起來，乘上每度電的價格（預設 NT$5.5，可以改）。例如圖中的 2,480 Wh（瓦時，1,000 Wh 就是 1 度）是 2.48 度，乘 5.5 元等於 13.64 元。用電池的時候不計，那些電算在充電的時候。關掉程式再開會接著累計，按下重設才歸零。
- **電池時間**：用電池時顯示還能用多久，充電時顯示多久會充滿。時間用最近 3 分鐘的平均功率計算，不會因為用電突然變高就跳來跳去。
- **變壓器供電不足的提醒**：插著電，但用電超過變壓器能供應的功率時，會顯示電池正在補多少瓦。
- **程式耗電排行**：列出前 7 個程式。做法是把 CPU 核心用掉的瓦數，依各程式使用 CPU 的時間比例分攤，不包含程式用到的顯示卡和螢幕。結果是估算，適合拿來互相比較。
- **存成檔案**：按下「記錄 CSV」後，每秒把總耗電、各部分、電池和供電輸入寫進一個 CSV 檔（純文字的表格），可以用試算表軟體打開。

所有資料都存在自己的電腦，程式沒有連網功能。

## 哪些是量到的，哪些是估的

詳細視窗的每個部分都會標示「實測」或「估算」。

| 項目 | 數字從哪裡來 | 類型 |
|---|---|---|
| CPU 整顆、每個核心 | CPU 內建的能量計數器（畫面上的 RAPL），透過 Windows 讀取 | 實測 |
| CPU 裡核心以外的部分（畫面上的 SoC） | CPU 整顆減掉所有核心。CPU 內建的顯示晶片（內顯）包含在這一項，無法再單獨分出來 | 實測值相減 |
| NVIDIA 獨立顯卡（畫面上的 dGPU 或 GPU） | 顯示卡上的功耗感測器 | 實測 |
| 電池充電、放電 | 電池內建的電量計，每 10 到 45 秒才更新一次 | 實測，兩次更新之間的每秒數字是推估 |
| 螢幕 | 亮度、每秒更新幾次畫面、螢幕有沒有開 | 估算 |
| SSD、網路 | 磁碟忙碌的時間、網路傳輸量 | 估算 |
| 其他（記憶體、風扇、主機板、轉換損耗） | 用電池時，是電池放電減掉其他各項。插電時沿用之前用電池學到的數值 | 用電池時由實測推算，插電時是估算 |
| 變壓器與插座輸入 | 全機耗電加上充電需要的功率。插座端再除以變壓器效率（預設 88%） | 估算 |

**為什麼插座輸入只能用估的？** 筆電沒有感測器可以量測變壓器送進來多少電，只能從各部分的用電和電池的充電功率往回推。累計電費是用這個數字算的，所以也是估計值。

用電池時，所有的電都來自電池，而電池有電量計，總耗電就能用它校正。拔掉電源跑幾分鐘，程式會學到「其他」實際用多少，之後插電時的估算會更接近。

## 使用限制

- 只支援 Windows 10 和 11，電腦要先裝好 Python 3.9 以上。不支援 macOS 和 Linux。
- 獨立顯卡只讀得到 NVIDIA 的功耗，其他廠牌不會單獨列出。
- 有些筆電會讓閒置的獨立顯卡休眠。持續讀取 NVIDIA 顯卡的數值可能讓它一直醒著，用電池時會多耗一點電。可以在設定檔關掉這項讀取，關掉後就不會顯示獨立顯卡的功耗。
- 如果電腦沒有提供 CPU 的能量計數器，CPU 功耗會改用使用率估算，畫面上會標成「估算」。
- 螢幕、SSD 和網路的估算用的是預設參數，每台電腦不同，可以在設定檔調整。

## 聯絡

對完整版有興趣，或想問功能怎麼運作，可以[開一則 Issue](https://github.com/twtimlee/Wattmeter-Public/issues/new)（GitHub 上的留言，需要帳號）。Issue 的內容所有人都看得到，請不要寫個人資料。

---

## English

Wattmeter is a power meter for Windows laptops. While it runs, it shows how much power the laptop is using right now (in watts, W) and where that power goes: the CPU (the main processor), graphics, screen, SSD (the built-in drive), network or everything else.

It also tells you roughly how much the power adapter is supplying, how long the battery will last or take to fill, what the electricity has cost so far, and which programs make the CPU use the most power. It is for people who want to know where their laptop's power goes, make the battery last longer, or check whether their adapter is strong enough.

You can switch between two views: a detailed window with all the information, and a small window that stays on top of your other windows (called the HUD). It needs no administrator rights, and nothing to install apart from Python, the free software that runs it.

This page only introduces the program. The full version works and is in use, but its source code is not public. If you are interested, you can [contact me](https://github.com/twtimlee/Wattmeter-Public/issues/new).

![The detailed window: total power, power input, battery and electricity cost in the top row, the history chart and the breakdown by part in the middle, and CPU, graphics, screen and per-program ranking at the bottom](https://raw.githubusercontent.com/twtimlee/Wattmeter-Public/images/detail.png)

<sub>The numbers, hardware names and program names are sample data, and the interface is in Traditional Chinese. In this example the laptop uses 47.0 W while the battery charges at 22.0 W, so the adapter has to supply 69.0 W, which is about 78.4 W at the wall socket. To keep the sums easy to follow, the sample leaves out charging losses.</sub>

### Two views

**The detailed window** has every number and chart. Its layout adapts to the window width, so it also fits half of a portrait screen, and it scrolls when there is not enough height.

**The HUD** keeps only the total, the battery, four main groups and the trend of the last 90 seconds. Drag it anywhere, double-click it to open the detailed window, or right-click it to change the opacity, switch to an even smaller version or stop it staying on top.

<img src="https://raw.githubusercontent.com/twtimlee/Wattmeter-Public/images/hud.png" width="340" alt="The HUD: 47.0 W in total, battery at 74%, and the watts used by the CPU, GPU, screen and other parts">

<sub>The same sample data as above.</sub>

### Features

- **History chart**: the last 1, 2, 5 or 10 minutes, with each part stacked in its own colour. Point at the chart to read the values at that moment, or hide a part you do not need.
- **CPU and graphics**: watts for each CPU core (the units inside the CPU that work in parallel), plus how busy the CPU is and how fast it runs. If the laptop has a separate NVIDIA graphics card (a chip of its own, mostly for games and graphics work), it also shows that card's power, load, temperature, speed and memory use.
- **Electricity cost**: adds up the energy taken from the wall socket and multiplies it by your price per kWh (NT$5.5 by default, adjustable). In the picture, 2,480 Wh (watt-hours; 1,000 Wh is 1 kWh, the unit on an electricity bill) is 2.48 kWh, and at NT$5.5 that makes NT$13.64. Time on battery is not counted, because that energy is counted when the battery is charged. The total carries on after a restart until you reset it.
- **Battery time**: time left on battery, or time until full while charging. It is based on the average power of the last 3 minutes, so a short burst of heavy use does not make it jump around.
- **Adapter at its limit**: if the laptop is plugged in but needs more than the adapter can deliver, it shows how many watts the battery is adding.
- **Per-program ranking**: the top 7 programs. The watts used by the CPU cores are divided according to how much CPU time each program used. Graphics and screen power are not included. The result is an estimate, meant for comparing programs with each other.
- **Recording to a file**: once started, it writes the total, each part, the battery and the power input to a CSV file (a plain-text table) every second. The file opens in any spreadsheet program.

All data stays on your own computer. The program has no network features.

### What is measured and what is estimated

The detailed window marks each part as measured (實測) or estimated (估算).

| Item | Where the number comes from | Type |
|---|---|---|
| Whole CPU and each core | Energy counters built into the CPU ("RAPL" on screen), read through Windows | Measured |
| The rest of the CPU chip ("SoC" on screen) | Whole CPU minus all cores. The graphics built into the CPU is part of this item and cannot be separated further | Difference of measured values |
| Separate NVIDIA graphics card ("dGPU" or "GPU" on screen) | Power sensor on the card | Measured |
| Battery charging and discharging | The battery's own gauge, which updates only every 10 to 45 seconds | Measured, with estimated per-second values between updates |
| Screen | Brightness, how many times per second it redraws, and whether it is on | Estimated |
| SSD and network | How busy the disk is, and how much data is transferred | Estimated |
| Other (memory, fans, mainboard, conversion losses) | On battery: battery output minus all other items. Plugged in: the value learned earlier on battery | Derived from measurements on battery, estimated when plugged in |
| Adapter and wall-socket input | Total use plus the power needed for charging. For the wall socket, this is divided by the adapter efficiency (88% by default) | Estimated |

**Why can the wall-socket input only be estimated?** A laptop has no sensor for the power arriving from its adapter, so the program works backwards from what each part uses and how fast the battery is charging. The electricity cost is calculated from this number, so it is an estimate too.

On battery, all power comes from the battery, which does have a gauge, so the total can be corrected against it. After a few minutes unplugged, the program has learned how much "other" really uses, and later estimates on AC power get closer.

### Limits

- Windows 10 and 11 only, with Python 3.9 or later installed. macOS and Linux are not supported.
- Among separate graphics cards, only NVIDIA power can be read. Other brands are not listed separately.
- Some laptops put an idle graphics card to sleep. Reading an NVIDIA card continuously can keep it awake and use a little more battery. You can turn this reading off in the settings file, and the card's power is then no longer shown.
- If a computer does not provide the CPU energy counters, CPU power is estimated from how busy it is instead and marked as estimated.
- The screen, SSD and network estimates use default parameters. These differ between computers and can be adjusted in the settings file.

### Contact

If you are interested in the full version or want to ask how something works, please [open an Issue](https://github.com/twtimlee/Wattmeter-Public/issues/new) (a public message on GitHub, which needs an account). Issues are visible to everyone, so please do not include personal data.
