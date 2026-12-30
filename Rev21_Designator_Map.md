# Rev 2.1 — Global Sequential Designator Map

Total: **379** components (1:1 with `rev26_test.csv` / `Lumi_MainBoard_V1.0_final_bom.tsv` [107 rows / 375 qty] + 4 `BOM=No` test points `TP1~TP4`). Numbering is global and sequential, Page 01 → Page 06, in placement order within each page. `U1` = CORE-1126BJD4 (pinned).

> 2026-12-30 增补 K（**Rev 2.6 原理图终版冻结**：`15V/3A` PD + `BQ25798 2.92A` 硬件限流 + `D17` ESD + 电机方向下拉 + `CHG_INT_N`，`01_Power_Tree` / `02_Core_1126BJD4` / `03_Pico_Motion`，`374 → 379`）：
> - **`01_Power_Tree`**：
>   - **`R129` 原位替换**：`13.7kΩ (C22793)` → **`22.6kΩ · C22959`（`0603WAF2262T5E`）**，`HUSB238 ISET = 3.0A`；
>   - **新增 `R148`**：**`14kΩ · C22803`（`0603WAF1402T5E`）**，`U16.8 (VSET)` 清 `NC` 后经 **`HUSB_VSET`** 下拉至 `GND`（定档 `15V` PD）；
>   - **新增 `R149`**：**`20kΩ · C4184`（`0603WAF2002T5E`）**，与 `R124=10kΩ` 组成 `CHG_ILIM` 分压（`3.33V → 2.92A ≤ 3.0A` 硬件限流）；
>   - **新增 `D17`**：**`PESD5V0S2BT · C343998`（`BORN(伯恩半导体)`, `SOT-23-3`, 5V 双路无 VBUS 脚 ESD）**（`Pin 1→CHG_DP`, `Pin 2→CHG_DN`, `Pin 3→GND`）；
>   - **更名 `CHG_DET_N → CHG_INT_N`**（`U15.21 INT#`, `R126.2`，`256µs` 低有效脉冲中断）。
> - **`02_Core_1126BJD4`**：`U1-122` 由 `CHG_DET_N` 更名为 **`CHG_INT_N`**。
> - **`03_Pico_Motion`**：新增 **`R150 / R151 = 10kΩ · C25804`（`0603WAF1002T5E`）**，`MOT_L_FR / MOT_R_FR` 输出端下拉至 `GND`。
> - **终验门禁（ALL PASS）**：**`379` 网表器件 / `375` BOM 总量（`107` 行 + `4` `TP1~TP4`）/ `298` 网络 / `0` 悬空脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误 / `verify_rev24_pca9685.js` `170/170` 全通过**。

> 2026-12-30 增补 J（**Rev 2.5：`C144` `HUSB238 VIN` 去耦 + `R146/R147` `J38` I²C0 上拉收口**，`01_Power_Tree` / `03_Pico_Motion`，`371 → 374`）：
> - **`01_Power_Tree` 新增 `C144`**：**`CL21B105KBFNNNE · C28323`**（`SAMSUNG(三星)`, `C0805`, `1µF/50V X7R`, `HUSB238 VIN` 局部去耦：`CHG_VBUS ↔ GND`）；
> - **`03_Pico_Motion` Box 8 顶排新增 `R146 / R147`**：**`0603WAF4701T5E · C23162`**（`4.7kΩ 0603`, `C23162: 4→6`，`J38` 原生 `I2C0` 上拉：`PICO_EXT_SDA / PICO_EXT_SCL ↔ PICO_3V3`）。
> - **终验门禁（ALL PASS）**：**`374` 网表器件 / `370` BOM 总量（`103` 行 + `4` `TP1~TP4`）/ `297` 网络 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误 / `verify_rev24_pca9685.js` `133/133` 全通过**。

> 2026-12-29 增补 I（**Rev 2.4：`PCA9685PW` 舵机卸载 + `RP2040` 原生 GPIO 释放 + `INA226_ALERT_N`**，`01_Power_Tree` / `02_Core_1126BJD4` / `03_Pico_Motion` / `06_WiFi_USB_TF`，`365 → 371`）：
> - **`03_Pico_Motion` 新建 Box 8（`x=1645..2335, y=600..1140`，图框扩宽至 `Width=2380`，`OBJECTOUTSIDESHEET = 0`）**，新增 **6 颗器件**：
>   - **`U17`**：**`PCA9685PW,118 · C2678753`**（`NXP(恩智浦)`, `TSSOP-28`, I2C `0x40`, `PICO_3V3` 域；`1..5,14,24,25=GND`，`6..13,15=SERVO_PWM0~8`，`16..22=PCA_PWM9~15`，`23=PCA9685_OE_N`，`26=PCA9685_SCL`，`27=PCA9685_SDA`，`28=PICO_3V3`）；
>   - **`J38`**：**`PZ254V-12-12P · C492423`**（`XFCN(兴飞)`, `2×6P 2.54mm` 直针：`1=PICO_3V3, 2=GND, 3=PICO_EXT_SDA, 4=PICO_EXT_SCL, 5..11=PCA_PWM9~15, 12=GND`）；
>   - **`C143`**：**`100nF · C14663`**（`PICO_3V3 ↔ GND` 去耦，`C14663: 56→57`）；
>   - **`R143, R144`**：**`4.7kΩ · C23162`**（`PCA9685_SDA / PCA9685_SCL` 上拉至 `PICO_3V3`，`C23162: 2→4`）；
>   - **`R145`**：**`10kΩ · C25804`**（`PCA9685_OE_N` 上拉至 `PICO_3V3`，上电默认高阻安全态，`C25804: 46→47`）。
> - **`03_Pico_Motion` `GP2, 3, 7~13` 重映射**：
>   - `J4-4/5`（原 `GP2/3`）→ **`PCA9685_SDA / PCA9685_SCL`**；`J4-10 / J5-1 / J5-2 / J5-4`（原 `GP7~10`）→ **`BUMP_L / BUMP_R / KEY_LEFT / KEY_RIGHT`**（原生中断直连）；`J5-5`（原 `GP11`）→ **`PCA9685_OE_N`**；`J5-6/7`（原 `GP12/13`）→ **`PICO_EXT_SDA / PICO_EXT_SCL`**（原生 `I2C0` 引至 `J38`）；
>   - `R41-2..R49-2`（原 `GP2,3,7..13`）→ **`SERVO_PWM0..SERVO_PWM8`**（彻底脱离 `J4/J5`）；
>   - **`R63-2, R64-2`** 上拉电源旗标由 `+3V3` 迁至 **`PICO_3V3`**。
> - **`06_WiFi_USB_TF` 电源域迁移**：**`R118-1, R119-2, R120-2`**（`J29` 碰撞开关限流与上拉）由 `+3V3` 迁至 **`PICO_3V3`**（其余 `+3V3` 电路零影响）。
> - **`02_Core_1126BJD4` (`U1`)**：拆除 `U1-108 (BUMP_R)`、`U1-118 (BUMP_L)`、`U1-126 (KEY_RIGHT)` 旧线并置 **`NoConnect (X)`**；`U1-125` 由 `KEY_LEFT` 改接 **`INA226_ALERT_N`**。
> - **`01_Power_Tree`**：`{U2-3, R3-1}`（原匿名网）标为 **`INA226_ALERT_N`**（`R3-2` 保持 `+3V3` 不变）。
> - **终验门禁（ALL PASS）**：**`371` 网表器件 / `367` BOM 总量（`102` 行 + `4` `TP1~TP4`）/ `297` 网络 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误 / `verify_rev24_pca9685.js` `118/118` 全通过**。

> 2026-12-29 增补 H（**双目 OV9281 24-pin MIPI CSI0/CSI1 + 1.8V FSIN + 预留 VIO IMU `J37`**，`02_Core_1126BJD4` & `05_Camera_Display`，`344 → 365`）：
> - **`02_Core_1126BJD4` (`U1`)**：清除 `noConnect` 并连通 **32 个引脚**——左侧 15 脚（`3:GSENSOR_INT_1V8`, `7:CAM_FSIN_1V8`, `53/55:MIPI_CSI0_D1P/N`, `67/69:MIPI_CSI1_D1P/N`, `71/73:MIPI_CSI1_D0P/N`, `77:MIPI_CSI_PWDN0`, `79:CAM_MCLK1_SOC`, `81:CAM_MCLK0_SOC`, `87/93:I2C3_SCL/SDA_M1`, `89/91:I2C4_SCL/SDA_M2`）、右侧 11 脚（`60/62:MIPI_CSI0_CLKN/P`, `64/66:MIPI_CSI0_D0P/N`, `68/70:MIPI_CSI1_CLKP/N`, `78:MIPI_CSI_PWDN1`［2026-12-30 自 `U1-85` 改接，`U1-85` 释放标 `NC`］, `162:SPI1_MISO_M1`, `164:SPI1_CLK_M1`, `166:SPI1_CSN0_M1`, `168:SPI1_MOSI_M1`）、电源 6 脚（`228/229:VCC1V2_DVDD`, `236/237:VCC2V8_AVDD`, `238/239:VCC1V8_DOVDD`）。
> - **`05_Camera_Display` Box 3 (`x=925..1615, y=45..525`)** — 新增 **21 颗器件**：
>   - **`J35, J36`**：**`AFC01-S24FCA-00 · C262669`**（`JS(钜硕电子)`, 24P 0.5mm 翻盖下接，仁恒 **N 前 P 后**线序：`9/10=D0N/P`, `11/12=D1N/P`, `18/19=CLKN/P`；`1,4,13,14,15,16=NC`；`7,8,17,20` 及安装脚=`GND`；`22=VCC1V8_DOVDD, 23=VCC1V2_DVDD, 24=VCC2V8_AVDD`）；
>   - **`J37`**：**`HCZZ0494-7 · C7433503`**（`HC(虹成电子)`, 7P GH1.25 立贴，预留 `1.8V SPI1_M1` VIO IMU：`1=VCC_1V8, 2=GND, 3=MOSI, 4=MISO, 5=CLK, 6=CSN0, 7=GSENSOR_INT_1V8`）；
>   - **`R132..R135`**：**`2.2kΩ · C4190`**（`I2C3_SCL/SDA_M1`, `I2C4_SCL/SDA_M2` 上拉至 `VCC1V8_DOVDD`，防 PMIC 掉电倒灌）；
>   - **`R136, R139, R140`**：**`10kΩ · C25804`**（`CAM_FSIN_1V8`, `MIPI_CSI_PWDN0`, `MIPI_CSI_PWDN1` 下拉至 `GND`）；
>   - **`R137, R138, R141, R142`**：**`22Ω · C23345`**（`CAM_FSIN_1V8 → CAM0/CAM1_FSIN`, `CAM_MCLK0/1_SOC → CAM0/CAM1_MCLK` 串阻阻尼）；
>   - **`C136, C138, C140`**：**`10µF/25V · C15850`** + **`C137, C139, C141`**：**`100nF · C14663`**（`VCC2V8_AVDD`, `VCC1V8_DOVDD`, `VCC1V2_DVDD` 各 `10µF+100nF` 去耦）；
>   - **`C142`**：**`100nF · C14663`**（`VCC_1V8 ↔ GND`，紧邻 `J37`）。
> - **终验门禁（ALL PASS）**：**`365` 网表器件 / `361` BOM 总量（`100` 行 + `4` `TP1~TP4`）/ `285` 网络 / `1255` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误**。

> 2026-12-27 增补 G（**TF 卡 ESD 与 `R115` 升级**，`06_WiFi_USB_TF`，`342 → 344`）：
> - **新增 `D15, D16`**：**`ESD0524P · C484320`**（`DFN2510-10`, `~0.4pF < 1pF`, `Vrwm=5V`, qty `2`），紧邻 `J27` 且置于 `R109~R115` 前端，采用直通式配对（`1↔10, 2↔9, 4↔7, 5↔6`，`3/8→GND`）——`D15` 覆盖 `TF_DAT2, TF_DAT3, TF_CMD, TF_CLK`，`D16` 覆盖 `TF_DAT0, TF_DAT1, SDMMC0_DET_TF` + 第 4 通道保护 `VCC3V3_SD (J27.4)`；
> - **`R115`（`SDMMC0_DET`）**：`22Ω (C23345: 20→19)` → **`100Ω · C22775`（`19→20`）**（`SDMMC0_DET ↔ SDMMC0_DET_TF`）。
> - **终验门禁（ALL PASS）**：**`344` 网表器件 / `340` BOM 总量（`97` 行，`+1 = C484320`）/ `252` 网络 / `1138` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误与致命（`ONENETNAME` 多段改名线仅外观警告）**。

> 2026-12-27 增补 F（**`U3 +3V3` EN 上电时序修正**，`01_Power_Tree`，`341 → 342`）：
> - 移除 `U3.5 (EN)` 上的 `EXT_PWR_EN` 旗标（`EXT_PWR_EN` 保留为干净 2 引脚 `{U1-38, C44-2}`，`02_Core_1126BJD4` 零改动）；
> - **`R11`**：`100kΩ (C25803)` → **`22kΩ · C31850`**（`U3.5 EN → GND` 下分压，`C31850: 3→4`）；
> - **新增 `R131`**：**`100kΩ · C25803`**（`SYS_PWR → U3.5 EN` 上分压，`C25803` 总量维持 `9`）；`V_EN = 2.27V@12.6V < 7V`，启动阈值 `≈6.71V` 与 `U5 (+5V0_CLEAN)` 同步，100% 保证 **`+3V3 / AP6256 VBAT` 先于核心板 `VCC_1V8 / VDDIO_WL` 建立**。
> - **终验门禁（10/10 PASS）**：**`342` 网表器件 / `338` BOM 总量（`96` 行，0 新增 BOM 行）/ `252` 网络 / `1118` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误与致命（维持 3 条既有外观警告）**。

> 2026-12-27 增补 E（**AP6256 3 项修正 · Plan A**，`06_WiFi_USB_TF`，`340 → 341`）：
> 1. **`R93`（`BT_RST` / `U13.34 BT_REG_ON`）**：`R93.2` 自 `VCC_1V8` 公共母线断开，改下拉至 **`GND`**（`R93.1 ∈ BT_RST`, `R93.2 ∈ GND`；其余 `R90..R92, R94..R98` 均维持 `VCC_1V8`）；
> 2. **新增 `R130`（`10kΩ · C25804`）**：清除 `U13.29 (SDIO_VSEL)` `noConnected` 标记，经 `R130` 上拉至 **`VDDIO_WL (1.8V)`**（`C25804` qty `42→43`）；
> 3. **`C99 / C100`**：`12pF (C38523)`（已移出 BOM）→ **`15pF 50V C0G 0603`（`C1644`, `CL10C150JB8NNNC`, qty `1→3`）**，匹配 `Y1 (37.4MHz, CL=12pF)`（$15/2 + 4.5 = 12.0\text{pF}$）。
> - **终验门禁（12/12 PASS）**：**`341` 网表器件 / `337` BOM 总量（`96` 行 + `TP1~TP4`）/ `251` 网络 / `1116` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误与致命（维持 3 条既有外观警告）**。

> 2026-12-27 增补 D（**音频链路 3 项升级**，`04_Audio_AEC`，`339 → 340`）：
> 1. **`R78 / R79`**：`100kΩ (C25803)` → **`180kΩ ±1% 0603`（`C22827`, `0603WAF1803T5E`）**（`C22827` qty `2`，`C25803` qty `11→9`；`NS4150B` 增益调为 `Av = 1.33×`，保 `2.80 Vrms / 2.0W` 线性不削顶余量利好 AEC）；
> 2. **`C69 / C70`**：`1µF (C15849)` → **`2.2µF/16V X5R 0603`（`C23630`, `CL10A225KO8NNNC`, Basic Part）**（`C23630` qty `2`，`C15849` qty `9→7`；`C69` 接 `U10.2 CAPP / U10.4 CAPM`，`C70` 接 `U10.5 VNEG / AGND`）；
> 3. **新增 `C135`**：**`10µF/25V X5R 0805`（`C15850`, `CL21A106KAYNNNE`, Basic Part）** 并联于 **`AMP_5V` / `GND`**（紧邻 `C75`；`C15850` 总量 `19→20`）。
> - **终验门禁（ALL PASS）**：**`340` 网表器件 / `336` BOM 总量（`97` 行 + `TP1~TP4`）/ `250` 网络 / `1113` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误与致命（维持 3 条既有外观警告）**。

> 2026-12-26 增补 C（**核心板供电 3 项定点修正**，`02_Core_1126BJD4`）：
> 1. **`R26`（`CORE_VDC`, `U1.223`）**：由 `10kΩ (C25804)` 更换为 **`0Ω`（`C21189`, `0603WAF0000T5E`）**（`CORE_VDC = {U1-223, R26-2}`, `R26-1 ∈ +5V0_CLEAN`；BOM 中 `C21189` `1→2`、`C25804` `43→42`）；
> 2. **`U1.233`（`VCC_5V_S`）**：清除 `noConnected: true` 标记（`sch_SourcePin.setNoConnect`），经匿名导线 `[630,310,530,310]` + `Power` 旗标接至 **`+5V0_CLEAN`**；
> 3. **`R27.1`（`LED1` 电源指示灯）**：自 `EXT_PWR_EN` 移至 **`+3V3`**（`EXT_PWR_EN = {U1-38, U3-5, R11-2, C44-2}` 仅 4 引脚，`R27-2 ↔ LED1-2` 保持完整）。
> - **终验门禁（12/12 PASS）**：**`339` 网表器件 / `335` BOM 总量（`95` 行 + `TP1~TP4`）/ `250` 网络 / `1111` 引脚 / `0` 单引脚网 / `0` `C99000*` / `0` DRC 错误与致命（维持 3 条既有外观警告）**。

> 2026-12-26 增补 B（**最终锁定基线**：`J1` 升级卧式 `DC5521` 座，Rev 2.2 原理图冻结）：
> - **`J1`**：由 `XY301V-A-5.0-2P (C557651)` 更换为 **`LCK-DC-007B-Z200`（`C50381011`, `DC-IN-TH_DC-007B`, `10A/30V`, `2.0mm` 中心针配 `5.5×2.1mm` DC5521 电池插头）**——Pin 1 中心正极 `+` → `F1.1`（`$1N1449`，2 引脚），Pin 2 外壳负极 `-` → `GND`，Pin 3 四角金属屏蔽壳脚 → `GND`（上方独立 GND 旗标零交叉）。
> - **最终锁定导出**：`D:\workspace\pcb\project\Lumi_MainBoard_V1.0\exports\Lumi_MainBoard_V1.0_final.net` + `Lumi_MainBoard_V1.0_final_bom.tsv`。
> - **最终门禁**：**`339` 网表器件 / `335` BOM 总量（`95` 行 + `4` 颗裸焊盘测试点 `TP1~TP4`）/ `250` 网络 / `1110` 引脚（仅 `GND +J1-3`）/ `0` 单引脚网 / `0` `C99000*` / `0` `C557651` / `0` DRC 错误与致命（维持 3 条既有外观警告）**。

> 2026-12-26 增补（终版 6 项定点整改，338 → 339）：经 Canvas API (`apply_final6_v2.js`) 完成 `01_Power_Tree` 与 `03_Pico_Motion` 最后 6 项整改并保留既有布局——
> 1. **`CC1 / CC2` 彻底解短（P0）**：删除短路合并导线 `3db815a19ef56680`，改为 4 段无交叉水平短桩并显式标注网络名：`CHG_CC1` = `{J34-A5, U16-4}`、`CHG_CC2` = `{J34-B5, U16-5}`（各自严格 2 引脚）；
> 2. **`R129`（HUSB238 ISET，P1）**：`0Ω (C21189)` → **`13.7kΩ ±1% 0603`（`C22793`, `0603WAF1372T5E`）**，原生硬件定档 **`20V/2.25A = 45W`** PD 合约（`R129-1 ↔ U16-9`, `R129-2 ∈ GND`）；
> 3. **`CHG_VBUS` 输入退耦升级（P1）**：`C123` 由 `1µF/50V (C28323)` → **`10µF/50V 0805`（`C440198`, `GRM21BR61H106KE43L`）**（原位调至 `(248, 488, r=270)` 对齐 `C122`，引脚 `508/468`）；新增 **`C134 = 100nF/50V 0603`（`C14663`, `CC0603KRX7R9BB104`）** 于 `(200, 630, r=270)`（`CHG_VBUS` / `GND`）；
> 4. **`U2.8 (INA226 VBUS)` 移网（P2）**：删除合并线 `1a1e35744b35011a`，拆为两条独立水平线：`U2.9 (VIN-) → VBAT_3S`、`U2.8 (VBUS) → VBAT_PRE`（与 `U2.10 VIN+` 同网）；
> 5. **`R2`（INA226 采样电阻，P1）**：`5mΩ/2W (C2924528)` → **`4mΩ/3W ±1% ±50ppm 2512`（`C2994642`, `HoLLR2512-3W-4mR-1%`）**（`R2-1 ∈ VBAT_PRE`, `R2-2 ∈ VBAT_3S`）；
> 6. **`U8` 零库存替料（`03_Pico_Motion`）**：`SN74AHCT1G125DBVT (C2675829)` → **`SN74AHCT1G125DBVR-TP`（`C42460251`, `SOT-23-5`）**，对 pin 4 `(740,335→340)` 与 pin 5 `(740,355→350)` 补 5mil 竖向桥接，5 引脚网络 100% 保持原样（`1:GND, 2:GP28, 3:GND, 4:$3N1929→R55-1, 5:+5V0_CLEAN`）。
> - 另记：`F1` 5×20mm 保险丝座配套 **`T10AL250V` 5×20mm 慢断保险丝**。
> - 终验结果：画布实置 **`338 → 339`**（`01_Power_Tree +1`，其余 5 页 `0`）；BOM 实出 **`334 → 335`**（非 BOM 为 `TP1..TP4`），**`0` 条 `C99000*` / `C2675829` / `C2924528` / `C28323`**；Protel2 网表 **`250 nets` / `1109 pins` / `0` 单引脚网 / `0` 回归**；DRC **`0` error / `0` fatal / `0` 新增警告**（维持 3 条既有 baseline warn：`ONENETNAME ×1` + `ATTRMATCHCODE ×2`）。

> 2026-12-25 增补（BQ25798 / HUSB238 审查 5 项补丁，334 → 338）：在完整保留用户手调 `01_Power_Tree` Box2 布局前提下实施 5 项定点整改——
> 1. **`U15.18 (BATP)` 远端开尔文检测独立化**：自 `VBAT_3S` 汇流线断开（`U15.22/23` 及 `C130/C131` 仍留 `VBAT_3S`），新增 **`R128 = 100Ω`（`0603`, `C22775`, `0603WAF1000T5E`）** 经 `CHG_BATP` 接至 `VBAT_PRE`（与 `R2.1` 同网）；
> 2. **`U15.24 (SDRV)` 补防抖电容**：清除 `NC` 标记，经 `CHG_SDRV` 新增 **`C132 = 1nF/50V`（`0603`, `C1588`, `CL10B102KB8NNNC`）** 对 `GND`（`U15.25` 独立保持 `SYS_PWR`）；
> 3. **`U16.9 (ISET)` 接地定档**：清除 `NC` 标记，新增 **`R129 = 0Ω`（`0603`, `C21189`, `0603WAF0000T5E`）** 下拉至 `GND`；
> 4. **输入与 PMID 大电容升级**：`C122` 原位由 `1µF/50V (C28323)` 升级为 **`10µF/50V`（`0805`, `C440198`, `GRM21BR61H106KE43L`）**（±20mil 引脚同步适配）；PMID 电容排等距（36mil）重排并在 `C124/C125/C126` 之间新增 **`C133 = 10µF/50V`（`0805`, `C440198`, `GRM21BR61H106KE43L`）**（`CHG_PMID` / `GND`）；
> 5. **`D14` 平钳位 TVS 升级**：由 `SMBJ24A (C356754)` 更换为 **TI 原厂 `TVS2200DRVR`（`C523793`, `WSON-6_L2.0-W2.0-P0.65-BL-EP`, 22V 反向截止 / 27.7V 钳位 < 30V）**，全部 `IN` 脚（4/5/6）接 `CHG_VBUS`，全部 `GND/EP` 脚（1/2/3/7）经底母线并入 `GND`。
> 验收结果：画布实置 **`334 → 338`**；Protel2 网表 **`338 comps / 250 nets` / 0 单引脚网 / 0 回归**；BOM 实出 **`330 → 334`**（4 件非 BOM 为测试点 `TP1..TP4`），**0 条 `C99000*`**；DRC **0 error / 0 fatal / 0 新增警告**（3 条既有 baseline warn：`ONENETNAME ×1` + `ATTRMATCHCODE ×2`）。
> 视觉抛光（零电气改动）：`R128`/`C132` 右移至 Box2 右上方空白区（避开副标题与 `U15` 位号），`D14`/`C122`/`C124`/`C125`/`C133` 重叠原生 `Name` 隐藏并补置无重叠蓝色数值标注；经 `polish5` 终验网表差异 = **0**。
> **V2.0 待办备忘**：`U15.16 (TS)` 电池温控 V1.0 沿用 `R122/R123 (10kΩ/10kΩ)` 固定安全分压；V2.0 预留并联 2P 外置电池壳 NTC 探头座（`10kΩ 103AT-2`）。

> 2026-12-25 增补：01_Power_Tree Box2 充电前端整体换代——删除旧「充电自动关断开关 + 宽压插拔检测」16 件
> （J2/Q2/Q3/Q4/Q5/Q6/DZ2/DZ3/R4/R5/R6/R7/R8/R9/R10/C4 及区内全部导线与 8 个网络标签），换装
> **板上 Type-C 升降压快充（3S/45W）**：
> **U15 = BQ25798RQMR（C2876593，TI QFN-29 1~4 节降压/升压充电）**；**U16 = HUSB238（C7471904，PD 取诱）**；
> **J34 = TYPE-C-31-M-12（C165948，16P，Name=TYPE-C-CHG）**；**D14 = SMBJ24A（C356754，VBUS 钳位，A→GND）**；
> **L6 = FXL0630-2R2-M（C167218，2.2µH 功率电感，SW1/SW2 之间）**；**LED2 = C72043 绿 0603（CHG_STAT 指示，
> A 极经 R127 2.2kΩ/C4190 接 CHG_REGN，C 极=CHG_STAT）**；
> R121=13.7kΩ(C22793) PROG（定 3S/750kHz）；R122/R123=10kΩ(C25804) TS 分压（CHG_REGN→TS→GND）；
> R124=10kΩ(C25804) ILIM_HIZ 上拉至 CHG_REGN；R125=10kΩ(C25804) CE# 下拉（CHG_CUTOFF→U1.106）；
> R126=10kΩ(C25804) INT# 上拉至 +3V3（CHG_DET_N→U1.122）；
> C119/C120=47nF/50V(C1622) BTST1/BTST2 自举；C121=4.7µF/25V(C1779) REGN；C122/C123=1µF/50V(C28323) VBUS；
> C124/C125=10µF/50V(C440198) + C126=100nF(C14663) PMID；C127/C128=10µF/25V(C15850) + C129=100nF SYS_PWR；
> C130=10µF/25V(C15850) + C131=100nF(C14663) VBAT_3S。
> **动静分流**：U3/U5 输入端网络标签 VBAT_3S → **SYS_PWR**（= U15.25 SYS 输出；实测 9 引脚随移：
> U3-3/U5-2/C5-2/C6-2/C20-2/C21-2/C116-2/C118-2/R20-2），**U4 仍 VBAT_3S 不变**，
> Box1 电池链（J1→F1→Q1→R2→VBAT_3S）分毫未动。
> 连接：J34 A4B9/B4A9=CHG_VBUS、A1B12/B1A12/1/2/3/4(壳腿)=GND、A5/B5=CHG_CC1/CC2(→U16.4/5)、
> A6/B6=CHG_DP、A7/B7=CHG_DN(→U15.6/7)、A8/B8=NC；U16：1=CHG_VBUS、6/7=I2C5_SDA/SCL、11=GND、
> 2/3/8/9/10=NC；U15：1=CHG_STAT、2/3/8/9=CHG_VBUS、4=CHG_BTST1、5=CHG_REGN、10/11/27=GND、
> 12/24=NC、13=CHG_CUTOFF、14/15=I2C5_SCL/SDA、16=CHG_TS、17=CHG_ILIM、18/22/23=VBAT_3S、
> 19=CHG_BTST2、20=CHG_PROG、21=CHG_DET_N、25=SYS_PWR、26/28=CHG_SW2/SW1（L6 两端；C120/C119 自举）、29=CHG_PMID。
> EDA 网表实测：**334 components，全部 56 个新器件引脚逐位核对 ERRORS(0)**；I2C5_SCL/SDA 仅新增 U15/U16 引脚、
> 原成员零丢失；CHG_CUTOFF/CHG_DET_N 正确挂 U1.106/U1.122；除上述 9 引脚 SYS_PWR 迁移外**全工程逐引脚零回归**
> （另将 04 页 AMP_BYPASS/AMP_SPK_P/AMP_SPK_N 三网名复原——先前会话遗留的无名化，连接性本就完好）。
> DRC **0 error / 0 fatal**，warn 3 条全部既有（04 页 AMP_DAC_IN ONENETNAME ×1[即 12-24 所记 $4N585..601
> 陈旧残影之一，未自清] + ATTRMATCHCODE ×2；Box2 汇流线改为逐脚标签，新增警告归零，总警告 7→3）。
> 导出：scratch/post_bq25798.net + post_bq25798_bom.csv。

> 2026-12-24 增补：04_Audio_AEC Box2 功放级换代——U11: CS8673E(C2845154) → **NS4150B（C189961，Nsiway
> MSOP-8；注意库内器件名为 `NS4150B_C189961`，按名 'NS4150B' 放置会误中用户上传件 C9900015706）**；
> J22: B2B-XH-A(C19272845, XH2.54) → **A1251WV-S-2P（C225104, CJT MX1.25 立贴）**, Name=MX1.25-2P；
> R78/R79: 1kΩ(C21190) → **100kΩ(C25803)**（原位原旋 90°，引脚零位移）；**C73/C76/C79/C80/C81/C82 删除**
> （330→324）。供电 VBAT_3S→**+5V0_CLEAN→FB1→AMP_5V**（AMP_PVCC 消亡，FB1-1 退出 VBAT_3S）；
> 差分输入 **U10.7→C72→R78→U11.3(INP)** + **AGND→C78→R79→U11.4(INN)**（Av=2.4×，fc≈1.6Hz），
> **U10.6 置 No-Connect**；U11.1=AMP_SD_CTRL、U11.2→C77→GND(Bypass)、U11.7=GND、
> U11.8/5→J22.1/2（BTL 喇叭 AMP_SPK_P/N）、J22.3/4 壳腿=GND。
> EDA 网表实测：**324 components**；消亡 15 网（AMP_PVCC/AMP_BSPR/AMP_BSNR/AMP_OUTPR_NC/AMP_OUTNR_NC/
> $4N534/535/537/547/549/551~554）、新增 7 网（AMP_5V/AMP_DAC_IN/AMP_BYPASS/AMP_INN/AMP_INN_FILT/
> AMP_SPK_P/AMP_SPK_N），**除上述外全工程逐引脚零回归**；DRC 0 error
> （warn=2 条既有 ATTRMATCHCODE + 5 条指向不存在网络($4N585..601)的 ONENETNAME 陈旧残影——
> 网表与全 6 页导线扫描均无对应对象，重开工程应自清）。
> 导出：scratch/post_ns4150b.net + post_ns4150b_bom.csv。

> 2026-12-23 增补：01_Power_Tree 删除 **SW1**（电池开关 XY301V-A-5.0-2P）——R2.2 直连 VBAT_3S 母线
>（水平导线并入原 VBAT_3S 组）；U2.8(VBUS)/U2.9(VIN-) 网名 VBAT_BAT → **VBAT_3S**，VBAT_BAT 网络消亡；
> U2.10(VIN+) 仍在 VBAT_PRE（与 R2.1/Q1.S/DZ1.K 同网）。**Q1/Q2/Q3 由 C400894(AOS AOD4185) 换为
> C5346822（UMW AOD4185，TO-252）**，同位同旋（90°/90°/270°），S/D 引脚零位移，G 脚（新旧符号栅极侧差 10mil）
> 各补 10mil 延伸线接入原栅极网。EDA 网表实测：**330 components / 245 nets / 0 dangling**（331→330，仅 -SW1），
> 除 VBAT_3S（−SW1-2，+R2-2/U2-8/U2-9）与 VBAT_BAT 消亡外全部网络逐引脚不变；
> DRC 0 error / 0 electrical warning（仅 2 条与本次改动无关的既有 ATTRMATCHCODE 属性码 warning）。
> BOM：Q1,Q2,Q3 = AOD4185(UMW) · C5346822 ×3；C400894 = 0；SW1 = 0。

> 2026-12-22 增补：新增 C116..C118（01_Power_Tree，VBAT_3S/GND 退耦，C15850 0805 10uF/25V）；
> R116/R117 由 1.5kΩ 改为 **C23162（0603 4.7kΩ）** I2C5 上拉。EDA 网表实测：331 components / 246 nets / 0 dangling，
> DRC 0 error（仅 2 条与本次改动无关的既有 ATTRMATCHCODE 属性码 warning）。
> 注：文档原计划 340 项，EDA 当前实置 331（差额为尚未绘制项），实际以网表为准。
> C117 因 R15 引脚占用原点 (940,741)，按规则移至 (950,741)（dx=-30）。

| Prefix | Range | Count |
|---|---|---|
| R | R1..R151 | 144（R4..R10 已删；R128..R151 新增） |
| C | C1..C144 | 132（C73/C76/C79..C82 已删；C119..C144 新增） |
| U | U1..U17 | 17 |
| Q | Q1..Q9 | 4（Q2..Q6 已删） |
| DZ | DZ1..DZ1 | 1（DZ2/DZ3 已删） |
| D | D1..D17 | 17（D15..D17 新增） |
| L | L1..L6 | 6 |
| FB | FB1..FB3 | 3 |
| F | F1..F1 | 1 |
| PTC | PTC1..PTC6 | 6 |
| J | J1..J38 | 37（J2 已删；J34..J38 新增） |
| SW | SW2..SW4 | 3 |
| LED | LED1..LED2 | 2 |
| Y | Y1..Y2 | 2 |
| TP | TP1..TP4 | 4 |

## 01_Power_Tree

| New | Old | Device Key | Display Value |
|---|---|---|---|
| J1 | J2 | DC5521_10A | LCK-DC-007B-Z200 · C50381011（DC-IN-TH_DC-007B，10A/30V，2.0mm 中心针配 5.5×2.1mm 插头；Pin1+→F1.1，Pin2-→GND，Pin3 4×壳腿→GND） |
| F1 | F1 | F_10A | BLX-A-B · C41371862（5×20mm 支座型保险丝座，配套 T10AL250V 慢断保险丝） |
| Q1 | Q1 | Q_PMOS | AOD4185(UMW) · C5346822 |
| DZ1 | DZ1 | DZ_12V | BZT52C12S |
| R1 | R_PG1 | R_100K | 0603WAF1003T5E |
| R2 | R_SHUNT | R_SHUNT | 4mΩ/3W · C2994642（HoLLR2512-3W-4mR-1%，±1% ±50ppm 2512） |
| D1 | D1 | TVS_15V | SMBJ15A |
| C1 | C_BULK1 | C_470U | 贴片电解电容470UF_35V_+80%/-20%_CE-08SMD |
| C2 | C_BULK2 | C_470U | 贴片电解电容470UF_35V_+80%/-20%_CE-08SMD |
| PTC1 | PTC1 | PTC_6A | SC30-600 |
| U2 | U7 | U_INA226 | INA226AIDGSR（U2.8 VBUS / U2.10 VIN+ → VBAT_PRE，U2.9 VIN- → VBAT_3S） |
| R3 | R_INA_ALT | R_10K | 10kΩ |
| C3 | C_INA | C_100NF | CC0603KRX7R9BB104 |
| J34 | — | TYPE-C-CHG | TYPE-C-31-M-12 · C165948（16P，2026-12-25 新装） |
| D14 | — | TVS_22V | TVS2200DRVR · C523793（TI WSON-6，22V 平钳位 27.7V < 30V；4/5/6→CHG_VBUS，1/2/3/7→GND） |
| U16 | — | HUSB238 | HUSB238 · C7471904（PD 取诱） |
| U15 | — | BQ25798 | BQ25798RQMR · C2876593（降压/升压 3S/45W） |
| L6 | — | L_2R2 | FXL0630-2R2-M · C167218（2.2uH，SW1/SW2） |
| LED2 | — | CHG_LED | GREEN 0603 · C72043（CHG_STAT） |
| R121 | — | R_13K7 | 13.7kΩ · C22793（PROG=3S/750kHz） |
| R122 | — | R_10K | 10kΩ · C25804（REGN→TS） |
| R123 | — | R_10K | 10kΩ · C25804（TS→GND） |
| R124 | — | R_10K | 10kΩ · C25804（REGN→ILIM_HIZ） |
| R125 | — | R_10K | 10kΩ · C25804（CE#→GND） |
| R126 | — | R_10K | 10kΩ · C25804（+3V3→INT#） |
| R127 | — | R_2K2 | 2.2kΩ · C4190（REGN→LED2.A） |
| R128 | — | R_100R | 100Ω · C22775（U15.18 BATP → VBAT_PRE，开尔文检测） |
| R129 | — | R_13K7 | 13.7kΩ · C22793（0603WAF1372T5E ±1%，U16.9 ISET → GND，原生 20V/2.25A = 45W PD） |
| C119 | — | C_47NF_50V | 47nF/50V · C1622（BTST1-SW1） |
| C120 | — | C_47NF_50V | 47nF/50V · C1622（BTST2-SW2） |
| C121 | — | C_4U7_25V | 4.7µF/25V · C1779（REGN） |
| C122 | — | C_10U_50V | 10µF/50V · C440198（VBUS，GRM21BR61H106KE43L） |
| C123 | — | C_10U_50V | 10µF/50V · C440198（VBUS，GRM21BR61H106KE43L） |
| C124 | — | C_10U_50V | 10µF/50V · C440198（PMID） |
| C125 | — | C_10U_50V | 10µF/50V · C440198（PMID） |
| C126 | — | C_100NF | 100nF · C14663（PMID） |
| C127 | — | C_10U_25V | 10µF/25V · C15850（SYS_PWR） |
| C128 | — | C_10U_25V | 10µF/25V · C15850（SYS_PWR） |
| C129 | — | C_100NF | 100nF · C14663（SYS_PWR） |
| C130 | — | C_10U_25V | 10µF/25V · C15850（VBAT_3S） |
| C131 | — | C_100NF | 100nF · C14663（VBAT_3S） |
| C132 | — | C_1NF_50V | 1nF/50V · C1588（U15.24 SDRV → GND，CL10B102KB8NNNC） |
| C133 | — | C_10U_50V | 10µF/50V · C440198（PMID，GRM21BR61H106KE43L） |
| C134 | — | C_100NF | 100nF · C14663（VBUS 高频退耦，CC0603KRX7R9BB104） |
| U3 | U6 | U_54302 | TPS54302DDCR |
| C5 | C_IN4A | C_10UF_0805 | 10uF |
| C6 | C_IN4B | C_100NF | CC0603KRX7R9BB104 |
| C7 | C_BT4 | C_100NF | CC0603KRX7R9BB104 |
| L1 | L4 | L_4R7 | 4.7uH |
| R11 | R_EN4 | R_22K | 22kΩ · C31850（0603WAF2202T5E，U3.5 EN → GND 下分压；2026-12-27 由 100kΩ 换装） |
| R131 | — | R_100K | 100kΩ · C25803（0603WAF1003T5E，SYS_PWR → U3.5 EN 上分压；与 U5 同步启动） |
| C8 | C_OUT4A | C_22UF | 22uF |
| C9 | C_OUT4B | C_22UF | 22uF |
| C10 | C_OUT4C | C_220UF | 220uF/25V-SMT |
| D2 | D_TVS_3V3 | TVS_3V3 | SMBJ3.3A |
| R12 | R_FB4_TOP | R_100K | 0603WAF1003T5E |
| R13 | R_FB4_BOT | R_22K | 22kΩ |
| PTC2 | PTC_STS | PTC_6A | SC30-600 |
| U4 | U4 | U_54531 | TPS54531DDAR |
| C11 | C_IN2A | C_10UF_0805 | 10uF |
| C12 | C_IN2B | C_100NF | CC0603KRX7R9BB104 |
| R14 | R_EN2 | R_100K | 0603WAF1003T5E |
| R15 | R_EN2_BOT | R_22K | 22kΩ |
| C13 | C_SS2 | C_10NF | 0603B103K500NT |
| C14 | C_BT2 | C_100NF | CC0603KRX7R9BB104 |
| D3 | D_FLY2 | D_SS54 | B540C-13-F |
| L2 | L2 | L_10U | 10uH |
| C15 | C_OUT2A | C_22UF | 22uF |
| C16 | C_OUT2B | C_220UF | 220uF/25V-SMT |
| C17 | C_BULK_S1 | C_1000UF | 1000uF |
| C18 | C_BULK_S2 | C_1000UF | 1000uF |
| D4 | D5 | TVS_7V | SMBJ7.0A |
| R16 | R_FB2A | R_47K | 47kΩ |
| R17 | R_FB2B | R_12K | 12kΩ |
| R18 | R_FB2_BOT | R_10K | 10kΩ |
| R19 | R_CMP2 | R_10K | 10kΩ |
| C19 | C_CMP2 | C_10NF | 0603B103K500NT |
| U5 | U5 | U_54531 | TPS54531DDAR |
| C20 | C_IN3A | C_10UF_0805 | 10uF |
| C21 | C_IN3B | C_100NF | CC0603KRX7R9BB104 |
| R20 | R_EN3 | R_100K | 0603WAF1003T5E |
| R21 | R_EN3_BOT | R_22K | 22kΩ |
| C22 | C_SS3 | C_10NF | 0603B103K500NT |
| C23 | C_BT3 | C_100NF | CC0603KRX7R9BB104 |
| D5 | D_FLY3 | D_SS54 | B540C-13-F |
| L3 | L3 | L_10U | 10uH |
| C24 | C_OUT3A | C_22UF | 22uF |
| C25 | C_OUT3B | C_220UF | 220uF/25V-SMT |
| D6 | D_TVS_5V | TVS_5V0 | SMBJ5.0A |
| D7 | D_PICO | D_SS34 | SS34 |
| R22 | R_FB3A | R_51K | 51kΩ |
| R23 | R_FB3B | R_1K5 | 1.5kΩ |
| R24 | R_FB3_BOT | R_10K | 10kΩ |
| R25 | R_CMP3 | R_10K | 10kΩ |
| C26 | C_CMP3 | C_10NF | 0603B103K500NT |
| C116 | — | C_10UF_0805 · C15850 | 10uF |
| C117 | — | C_10UF_0805 · C15850 | 10uF |
| C118 | — | C_10UF_0805 · C15850 | 10uF |

## 02_Core_RV1126B

| New | Old | Device Key | Display Value |
|---|---|---|---|
| U1 | U1 | U1_SODIMM260 | D4260-4001SR |
| C27 | C_CORE_BULK | C_220UF | 220uF/25V-SMT |
| C28 | C_CORE1 | C_100NF | CC0603KRX7R9BB104 |
| C29 | C_CORE2 | C_100NF | CC0603KRX7R9BB104 |
| C30 | C_CORE3 | C_100NF | CC0603KRX7R9BB104 |
| C31 | C_CORE4 | C_100NF | CC0603KRX7R9BB104 |
| C32 | C_CORE5 | C_100NF | CC0603KRX7R9BB104 |
| C33 | C_CORE6 | C_100NF | CC0603KRX7R9BB104 |
| C34 | C_CORE7 | C_100NF | CC0603KRX7R9BB104 |
| C35 | C_CORE8 | C_100NF | CC0603KRX7R9BB104 |
| C36 | C_CORE9 | C_100NF | CC0603KRX7R9BB104 |
| C37 | C_CORE10 | C_100NF | CC0603KRX7R9BB104 |
| C38 | C_CORE_3V3_10U | C_10UF_0805 | 10uF |
| C39 | C_1V8_10U | C_10UF_0805 | 10uF |
| C40 | C_1V8_100N | C_100NF | CC0603KRX7R9BB104 |
| C41 | C_SD3V3_10U | C_10UF_0805 | 10uF |
| C42 | C_SD3V3_100N | C_100NF | CC0603KRX7R9BB104 |
| C43 | C_CORE_3V3 | C_100NF | CC0603KRX7R9BB104 |
| R26 | R_VDC | R_0R | 0Ω · C21189（0603WAF0000T5E，U1.223 CORE_VDC ← +5V0_CLEAN） |
| R27 | R_LED1 | R_1K | 1kΩ（+3V3 → LED1 电源指示灯；2026-12-26 由 EXT_PWR_EN 移至 +3V3） |
| C44 | C_PG_LED | C_100PF | 100pF |
| LED1 | LED1 | LED_GREEN | 绿色LED0603 |
| R28 | R_PWRON | R_100R | 100Ω |
| SW2 | SW1 | SW_TACT | 轻触开关3x4x2 |
| C45 | C_PWRON | C_100NF | CC0603KRX7R9BB104 |
| R29 | R_RST | R_100R | 100Ω |
| SW3 | SW2 | SW_TACT | 轻触开关3x4x2 |
| C46 | C_RST | C_100NF | CC0603KRX7R9BB104 |
| R30 | R_BOOT | R_22R | 22Ω |
| SW4 | SW3 | SW_TACT | 轻触开关3x4x2 |
| R31 | R_DBG_TX | R_100R | 100Ω |
| J3 | J4 | J4_HDR3P | 排母2.54mm 1X3pin |
| D8 | D_DBG_RX | D_1N5819 | 1N5819WS |
| R32 | R_DBG_RX_PU | R_10K | 10kΩ |

## 03_Pico_Motion

| New | Old | Device Key | Display Value |
|---|---|---|---|
| J4 | J_PICO_L1 | HDR_1X10P | 间距2.54mm蓝色排母座1x10pin |
| J5 | J_PICO_L2 | HDR_1X10P | 间距2.54mm蓝色排母座1x10pin |
| J6 | J_PICO_R1 | HDR_1X10P | 间距2.54mm蓝色排母座1x10pin |
| J7 | J_PICO_R2 | HDR_1X10P | 间距2.54mm蓝色排母座1x10pin |
| C47 | C_PICO_VSYS | C_100NF | CC0603KRX7R9BB104 |
| C48 | C_PICO_3V3 | C_100NF | CC0603KRX7R9BB104 |
| R33 | R_U0_TX | R_2K2 | 2.2kΩ |
| R34 | R_U0_RX | R_22R | 22Ω |
| C49 | C_U0_RX | C_100PF | 100pF |
| R35 | R_PRST_S | R_1K | 1kΩ |
| R36 | R_PRST_PD | R_100K | 0603WAF1003T5E |
| Q7 | Q_PRST | Q_2N7002 | 2N7002 |
| U6 | U14 | U14_ICM42670P | ICM-42670-P (C3288646) |
| R37 | R_IMU_MISO | R_22R | 22Ω |
| C50 | C_IMU1 | C_100NF | CC0603KRX7R9BB104 |
| C51 | C_IMU2 | C_100NF | CC0603KRX7R9BB104 |
| R38 | R_IMU_CS | R_10K | 10kΩ |
| R39 | R_IMU_SCK | R_22R | 22Ω |
| R40 | R_IMU_MOSI | R_22R | 22Ω |
| C52 | C_SRV_B1 | C_1000UF | 1000uF |
| C53 | C_SRV_B2 | C_1000UF | 1000uF |
| J8 | J7 | HDR_1X3M | PZ254V-11-03P |
| R41 | R_SRV1 | R_100R | 100Ω |
| J9 | J8 | HDR_1X3M | PZ254V-11-03P |
| R42 | R_SRV2 | R_100R | 100Ω |
| J10 | J9 | HDR_1X3M | PZ254V-11-03P |
| R43 | R_SRV3 | R_100R | 100Ω |
| J11 | J10 | HDR_1X3M | PZ254V-11-03P |
| R44 | R_SRV4 | R_100R | 100Ω |
| J12 | J11 | HDR_1X3M | PZ254V-11-03P |
| R45 | R_SRV5 | R_100R | 100Ω |
| J13 | J19 | HDR_1X3M | PZ254V-11-03P |
| R46 | R_SRV6 | R_100R | 100Ω |
| J14 | J13 | HDR_1X3M | PZ254V-11-03P |
| R47 | R_SRV7 | R_100R | 100Ω |
| J15 | J14 | HDR_1X3M | PZ254V-11-03P |
| R48 | R_SRV8 | R_100R | 100Ω |
| J16 | J15 | HDR_1X3M | PZ254V-11-03P |
| R49 | R_SRV9 | R_100R | 100Ω |
| U7 | U12 | U12_74HC126 | SN74HC126DR |
| R50 | R_STS_DIR | R_1K | 1kΩ |
| R51 | R_DIR_PD | R_10K | 10kΩ |
| C54 | C_U12 | C_100NF | CC0603KRX7R9BB104 |
| R52 | R_STS_TX | R_100R | 100Ω |
| R53 | R_STS_RX | R_100R | 100Ω |
| R54 | R_STS_PU | R_10K | 10kΩ |
| C55 | C_STS_BULK | C_470U | 贴片电解电容470UF_35V_+80%/-20%_CE-08SMD |
| J17 | J16 | CONN_5264 | SH-5264-3P |
| J18 | J17 | CONN_5264 | SH-5264-3P |
| U8 | U13 | U13_74AHCT1G125 | SN74AHCT1G125DBVR-TP · C42460251（pin 4/5 各补 5mil 竖向桥接：740,335→340 & 740,355→350） |
| C56 | C_U13 | C_100NF | CC0603KRX7R9BB104 |
| R55 | R_LED_DATA | R_330R | 330Ω |
| J19 | J_LED | J_SERVO_3P | XH2.54-WI-3P |
| C57 | C_LED_BULK | C_1000UF | 1000uF |
| PTC6 | — | PTC_1A1 | SMD1206P110TF/16 |
| U9 | U15 | U_541 | SN74AHCT541PWR |
| C58 | C_U15 | C_100NF | CC0603KRX7R9BB104 |
| J20 | J_MOT_L | J_MOTOR_8P | SMD_ZH1.5MM-8P |
| J21 | J_MOT_R | J_MOTOR_8P | SMD_ZH1.5MM-8P |
| C59 | C_MOT_L | C_100NF | CC0603KRX7R9BB104 |
| C60 | C_MOT_R | C_100NF | CC0603KRX7R9BB104 |
| R56 | R_PWML_PU | R_10K | 10kΩ |
| R57 | R_PWMR_PU | R_10K | 10kΩ |
| R58 | R_FRL_PD | R_10K | 10kΩ |
| R59 | R_FRR_PD | R_10K | 10kΩ |
| R60 | R_BRK_ID | R_10K | 10kΩ |
| R61 | R_PWML_S | R_100R | 100Ω |
| C61 | C_PWML | C_100PF | 100pF |
| R62 | R_PWMR_S | R_100R | 100Ω |
| C62 | C_PWMR | C_100PF | 100pF |
| R63 | R_KEYL_PU | R_10K | 10kΩ |
| R64 | R_KEYR_PU | R_10K | 10kΩ |
| R65 | R_BRK_PD | R_10K | 10kΩ |
| R66 | R_FGL_PU5 | R_10K | 10kΩ |
| R67 | R_FGL_S | R_1K | 1kΩ |
| R68 | R_FGL_GPD | R_100K | 0603WAF1003T5E |
| Q8 | Q_FGL | Q_2N7002 | 2N7002 |
| R69 | R_FGL_PU | R_10K | 10kΩ |
| C63 | C_FGL | C_100PF | 100pF |
| R70 | R_FGR_PU5 | R_10K | 10kΩ |
| R71 | R_FGR_S | R_1K | 1kΩ |
| R72 | R_FGR_GPD | R_100K | 0603WAF1003T5E |
| Q9 | Q_FGR | Q_2N7002 | 2N7002 |
| R73 | R_FGR_PU | R_10K | 10kΩ |
| C64 | C_FGR | C_100PF | 100pF |
| TP1 | TP_PWM_L | TP_1P | POGOPIN_C9900178328 · TESTPOINT-SMD_BD1.5-D0.8 · BOM=No |
| TP2 | TP_PWM_R | TP_1P | POGOPIN_C9900178328 · TESTPOINT-SMD_BD1.5-D0.8 · BOM=No |
| TP3 | TP_BRAKE | TP_1P | POGOPIN_C9900178328 · TESTPOINT-SMD_BD1.5-D0.8 · BOM=No |
| TP4 | TP_DIR_L | TP_1P | POGOPIN_C9900178328 · TESTPOINT-SMD_BD1.5-D0.8 · BOM=No |

## 04_Audio_Chain

| New | Old | Device Key | Display Value |
|---|---|---|---|
| U10 | U8 | U8_PCM5102A | PCM5102APWR |
| C65 | C_DAC_CP | C_100NF | CC0603KRX7R9BB104 |
| C66 | C_DAC_AV | C_100NF | CC0603KRX7R9BB104 |
| C67 | C_DAC_AVB | C_10UF_0805 | 10uF |
| C68 | C_DAC_DV | C_100NF | CC0603KRX7R9BB104 |
| C69 | C_CP_FLY | C_2U2_16V | 2.2µF/16V · C23630（CL10A225KO8NNNC，U10.2 CAPP ↔ U10.4 CAPM） |
| C70 | C_VNEG | C_2U2_16V | 2.2µF/16V · C23630（CL10A225KO8NNNC，U10.5 VNEG ↔ AGND） |
| R74 | R_AGND_BRIDGE | R_0R | 0Ω |
| C71 | C_LDOO | C_1UF | 1uF |
| R75 | R_DAC_LRCK | R_22R | 22Ω |
| R76 | R_DAC_DIN | R_22R | 22Ω |
| R77 | R_DAC_BCK | R_22R | 22Ω |
| C72 | C_AC_L | C_1UF | 1uF |
| R78 | R_INP_SER | R_180K | 180kΩ · C22827（0603WAF1803T5E，Av=1.33× 线性余量） |
| R79 | R_INN_BIAS | R_180K | 180kΩ · C22827（0603WAF1803T5E，对称偏置） |
| FB1 | FB_AMP | FB_3A | BLM21PG121SN1D（入网改 +5V0_CLEAN→AMP_5V） |
| C74 | C_AMP_BULK | C_220UF | 220uF/25V-SMT（入网改 AMP_5V） |
| C75 | C_AMP_100N1 | C_100NF | CC0603KRX7R9BB104（入网改 AMP_5V） |
| C135 | — | C_10U_25V | 10µF/25V · C15850（CL21A106KAYNNNE，AMP_5V 中频去耦） |
| U11 | U9 | U11_NS4150B | NS4150B · C189961 |
| C77 | C_BYPASS | C_1UF | 1uF（原 C_GVDD 改接 U11.2 Bypass） |
| C78 | C_AC_N | C_1UF | 1uF（改接 AGND→R79→INN 偏置） |
| J22 | J12 | J_SPK_MX125 | A1251WV-S-2P (MX1.25-2P 立贴) · C225104 |
| J23 | J18 | J_HDR6P | XH2.54*6P_直插 |
| C83 | C_MIC_10U | C_10UF_0805 | 10uF |
| C84 | C_MIC_100N | C_100NF | CC0603KRX7R9BB104 |
| R80 | R_MIC_SCK | R_22R | 22Ω |
| R81 | R_MIC_WS | R_22R | 22Ω |
| R82 | R_MIC_SD0 | R_22R | 22Ω |
| R83 | R_AEC_LB | R_22R | 22Ω |
| R84 | R_MUTE_S | R_100R | 100Ω |
| R85 | R_MUTE_PD | R_10K | 10kΩ |

> 2026-12-24：C73 / C76 / C79 / C80 / C81 / C82 六电容已随 CS8673E→NS4150B 换代删除（表中不再列出）。

## 05_Camera_Display

| New | Old | Device Key | Display Value |
|---|---|---|---|
| J24 | J6 | J_FH26W_25P | FH26W-25S-0.3SHW(60) |
| C85 | C_LCD_1V8 | C_100NF | CC0603KRX7R9BB104 |
| C86 | C_LCD_3V3 | C_100NF | CC0603KRX7R9BB104 |
| R86 | R_LCD_RST_SER | R_15K | 15kΩ |
| R87 | R_LCD_RST | R_18K | 18kΩ |
| U12 | U11 | U11_SY7201 | SY7201ABC |
| C87 | C_BL_IN1 | C_10UF_0805 | 10uF |
| C88 | C_BL_IN2 | C_100NF | CC0603KRX7R9BB104 |
| L4 | L_BL | L_4R7 | 4.7uH |
| D9 | D_BL | D_SS34 | SS34 |
| C89 | C_BL_OUT1 | C_4U7_50V | 4.7uF |
| C90 | C_BL_OUT2 | C_100NF | CC0603KRX7R9BB104 |
| R88 | R_SET | R_5R1 | 5.1Ω |
| R89 | R_BL_PD | R_10K | 10kΩ |
| J35 | — | AFC01-S24FCA-00 | AFC01-S24FCA-00 · C262669（左目 OV9281 MIPI CSI0，24P 0.5mm 下接，仁恒 N 前 P 后） |
| J36 | — | AFC01-S24FCA-00 | AFC01-S24FCA-00 · C262669（右目 OV9281 MIPI CSI1，24P 0.5mm 下接，仁恒 N 前 P 后） |
| J37 | — | HCZZ0494-7 | HCZZ0494-7 · C7433503（7P GH1.25 预留 1.8V SPI1_M1 VIO IMU） |
| R132 | — | R_2K2 | 2.2kΩ · C4190（I2C3_SCL_M1 → VCC1V8_DOVDD 上拉） |
| R133 | — | R_2K2 | 2.2kΩ · C4190（I2C3_SDA_M1 → VCC1V8_DOVDD 上拉） |
| R134 | — | R_2K2 | 2.2kΩ · C4190（I2C4_SCL_M2 → VCC1V8_DOVDD 上拉） |
| R135 | — | R_2K2 | 2.2kΩ · C4190（I2C4_SDA_M2 → VCC1V8_DOVDD 上拉） |
| R136 | — | R_10K | 10kΩ · C25804（CAM_FSIN_1V8 → GND 下拉） |
| R137 | — | R_22R | 22Ω · C23345（CAM_FSIN_1V8 → CAM0_FSIN 串阻） |
| R138 | — | R_22R | 22Ω · C23345（CAM_FSIN_1V8 → CAM1_FSIN 串阻） |
| R139 | — | R_10K | 10kΩ · C25804（MIPI_CSI_PWDN0 → GND 下拉） |
| R140 | — | R_10K | 10kΩ · C25804（MIPI_CSI_PWDN1 → GND 下拉） |
| R141 | — | R_22R | 22Ω · C23345（CAM_MCLK0_SOC → CAM0_MCLK 串阻） |
| R142 | — | R_22R | 22Ω · C23345（CAM_MCLK1_SOC → CAM1_MCLK 串阻） |
| C136 | — | C_10UF_0805 | 10µF · C15850（VCC2V8_AVDD 去耦） |
| C137 | — | C_100NF | 100nF · C14663（VCC2V8_AVDD 去耦） |
| C138 | — | C_10UF_0805 | 10µF · C15850（VCC1V8_DOVDD 去耦） |
| C139 | — | C_100NF | 100nF · C14663（VCC1V8_DOVDD 去耦） |
| C140 | — | C_10UF_0805 | 10µF · C15850（VCC1V2_DVDD 去耦） |
| C141 | — | C_100NF | 100nF · C14663（VCC1V2_DVDD 去耦） |
| C142 | — | C_100NF | 100nF · C14663（VCC_1V8 去耦，紧邻 J37） |

## 06_WiFi_USB_TF

| New | Old | Device Key | Display Value |
|---|---|---|---|
| U13 | U10 | U10_AP6256 | 5GHz |
| C91 | C_RF_BLK | C_15PF | 15pF |
| J25 | J1 | J1_IPEX | 6GHz |
| L5 | L_WIFI | L_2U2_WIFI | CKCSA252012-2.2UH/M |
| C92 | C_WF_LDO | C_10UF_0805 | 10uF |
| R90 | R_BT_HW_PU | R_10K | 10kΩ |
| R91 | R_BT_WH_PU | R_10K | 10kΩ |
| R92 | R_WL_WK_PU | R_10K | 10kΩ |
| R93 | R_BT_RST_PD | R_10K | 10kΩ · C25804（2026-12-27 改下拉至 GND；R93.1→BT_RST） |
| R130 | — | R_10K | 10kΩ · C25804（U13.29 SDIO_VSEL → VDDIO_WL 1.8V 上拉） |
| R94 | R_SD1_D2 | R_10K | 10kΩ |
| R95 | R_SD1_D3 | R_10K | 10kΩ |
| R96 | R_SD1_CMD | R_10K | 10kΩ |
| R97 | R_SD1_D0 | R_10K | 10kΩ |
| R98 | R_SD1_D1 | R_10K | 10kΩ |
| R99 | R_WL_EN_PD | R_10K | 10kΩ |
| C93 | C_WL_EN | C_100NF | CC0603KRX7R9BB104 |
| R100 | R_LPO_PD | R_100K | 0603WAF1003T5E |
| FB2 | FB_WF_VBAT | FB_181 | BLM18PG181SN1D |
| C94 | C_WF_22U | C_22UF | 22uF |
| C95 | C_WF_100N | C_100NF | CC0603KRX7R9BB104 |
| C96 | C_WF_10N | C_10NF | 0603B103K500NT |
| FB3 | FB_WF_VDDIO | FB_181 | BLM18PG181SN1D |
| C97 | C_WF_1V8A | C_1UF | 1uF |
| C98 | C_WF_1V8B | C_100NF | CC0603KRX7R9BB104 |
| Y1 | Y1 | Y_37M4 | XL2EL89COI-111YLC-37.4M |
| R101 | R_XTAL | R_22R | 22Ω |
| C99 | C_XTAL1 | C_15PF | 15pF · C1644（CL10C150JB8NNNC，匹配 Y1 37.4MHz CL=12pF） |
| C100 | C_XTAL2 | C_15PF | 15pF · C1644（CL10C150JB8NNNC，匹配 Y1 37.4MHz CL=12pF） |
| J26 | J3 | J3_USBC | TYPE-C-16PIN-L6.0 |
| R102 | R_CC1 | R_5K1 | 5.1kΩ |
| R103 | R_CC2 | R_5K1 | 5.1kΩ |
| R104 | R_USB_ID | R_10K | 10kΩ |
| D10 | D_ESD1 | D_ESD_USB | USBLC6-2SC6 |
| R105 | R_OTG_DP | R_2R2 | 2.2Ω |
| R106 | R_OTG_DM | R_2R2 | 2.2Ω |
| R107 | R_VBUS1 | R_10K | 10kΩ |
| R108 | R_VBUS2 | R_15K | 15kΩ |
| C101 | C_VBUSDET | C_100NF | CC0603KRX7R9BB104 |
| J27 | J5 | J5_TF | TF110-AG1-004 |
| C102 | C_TF_10U | C_10UF_0805 | 10uF |
| C103 | C_TF_100N | C_100NF | CC0603KRX7R9BB104 |
| R109 | R_TF_D2 | R_22R | 22Ω |
| R110 | R_TF_D3 | R_22R | 22Ω |
| R111 | R_TF_CMD | R_22R | 22Ω |
| R112 | R_TF_CLK | R_22R | 22Ω |
| R113 | R_TF_D0 | R_22R | 22Ω |
| R114 | R_TF_D1 | R_22R | 22Ω |
| R115 | R_TF_DET | R_100R | 100Ω · C22775（0603WAF1000T5E，SDMMC0_DET ↔ SDMMC0_DET_TF） |
| D15 | — | ESD0524P | ESD0524P · C484320（DFN2510-10，TF_DAT2/DAT3/CMD/CLK 直通 ESD） |
| D16 | — | ESD0524P | ESD0524P · C484320（DFN2510-10，TF_DAT0/DAT1/DET/VCC3V3_SD 直通 ESD） |
| J28 | J_TOF | J_HDR4P | XH2.54-4P |
| R116 | R_I2C5_SCL | C23162 · 0603WAF4701T5E | 4.7kΩ |
| R117 | R_I2C5_SDA | C23162 · 0603WAF4701T5E | 4.7kΩ |
| J29 | J_BUMP | J_HDR4P | XH2.54-4P |
| R118 | R_BUMP_3V3 | R_100R | 100Ω |
| R119 | R_BUMPL_PU | R_10K | 10kΩ |
| R120 | R_BUMPR_PU | R_10K | 10kΩ |
| C104 | C_BUMPL | C_100NF | CC0603KRX7R9BB104 |
| C105 | C_BUMPR | C_100NF | CC0603KRX7R9BB104 |
| J30 | J_UART3 | J_HDR4P | XH2.54-4P |
| PTC3 | PTC_UART3 | PTC_500MA | SMD1206P050TF/15 |
| U14 | U_HUB | U_FE11S | FE1.1S |
| R121 | R_HUB_REXT | R_2K7 | 2.7kΩ |
| Y2 | Y_HUB | Y_12M | 12MHz |
| C106 | C_HUB_X1 | C_22PF | CL10C220JB8NNNC |
| C107 | C_HUB_X2 | C_22PF | CL10C220JB8NNNC |
| R122 | R_HOST_DP | R_2R2 | 2.2Ω |
| R123 | R_HOST_DM | R_2R2 | 2.2Ω |
| R124 | R_HUB_RST | R_10K | 10kΩ |
| C108 | C_HUB_RST | C_100NF | CC0603KRX7R9BB104 |
| R125 | R_HUB_VBUSM | R_10K | 10kΩ |
| R126 | R_HUB_OVC | R_10K | 10kΩ |
| R127 | R_HUB_TEST | R_10K | 10kΩ |
| C109 | C_HUB_5V | C_10UF_0805 | 10uF |
| C110 | C_HUB_5VN | C_100NF | CC0603KRX7R9BB104 |
| C111 | C_HUB_3V3A | C_10UF_0805 | 10uF |
| C112 | C_HUB_3V3B | C_100NF | CC0603KRX7R9BB104 |
| PTC4 | PTC_USB_CAM | PTC_1A1 | SMD1206P110TF/16 |
| C113 | C_VBUS_CAM | C_10UF_0805 | 10uF |
| C114 | C_VBUS_CAMN | C_100NF | CC0603KRX7R9BB104 |
| PTC5 | PTC_USB_AUX | PTC_500MA | SMD1206P050TF/15 |
| C115 | C_VBUS_AUX | C_10UF_0805 | 10uF |
| D11 | D_ESD_U1 | D_ESD_USB | USBLC6-2SC6 |
| J31 | J_CAM_HEAD | J_HDR4P | XH2.54-4P |
| D12 | D_ESD_U2 | D_ESD_USB | USBLC6-2SC6 |
| J32 | J_CAM_CHEST | J_HDR4P | XH2.54-4P |
| D13 | D_ESD_U3 | D_ESD_USB | USBLC6-2SC6 |
| J33 | J_USB_AUX | J_HDR4P | XH2.54-4P |

## 2026-12-29 增补 I（Rev 2.4：`03_Pico_Motion` Box 8 新增 6 件 + 跨域迁网汇总）

| New | Old | Device Key | Display Value / 真实 LCSC |
|---|---|---|---|
| U17 | — | PCA9685PW,118 | `PCA9685PW,118 · C2678753`（NXP `TSSOP-28`，I2C `0x40`，`PICO_3V3` 域；`LED0~8=SERVO_PWM0~8`，`LED9~15=PCA_PWM9~15`，`OE#=PCA9685_OE_N`） |
| J38 | — | PZ254V-12-12P | `PZ254V-12-12P · C492423`（XFCN `2×6P 2.54mm`：`1=PICO_3V3, 2=GND, 3=PICO_EXT_SDA, 4=PICO_EXT_SCL, 5..11=PCA_PWM9~15, 12=GND`） |
| C143 | — | C_100NF | `100nF · C14663`（`CC0603KRX7R9BB104`，`U17` `PICO_3V3 ↔ GND` 去耦） |
| R143 | — | R_4K7 | `4.7kΩ · C23162`（`0603WAF4701T5E`，`PCA9685_SDA ↔ PICO_3V3` 上拉） |
| R144 | — | R_4K7 | `4.7kΩ · C23162`（`0603WAF4701T5E`，`PCA9685_SCL ↔ PICO_3V3` 上拉） |
| R145 | — | R_10K | `10kΩ · C25804`（`0603WAF1002T5E`，`PCA9685_OE_N ↔ PICO_3V3` 上拉） |

- **既有器件迁网**：`R41-2..R49-2` → `SERVO_PWM0..8`；`J4-4/5/10` → `PCA9685_SDA / PCA9685_SCL / BUMP_L`；`J5-1/2/4/5/6/7` → `BUMP_R / KEY_LEFT / KEY_RIGHT / PCA9685_OE_N / PICO_EXT_SDA / PICO_EXT_SCL`；`R63-2, R64-2, R118-1, R119-2, R120-2` → `PICO_3V3`；`U1-125` + `{U2-3, R3-1}` → `INA226_ALERT_N`；`U1-108/118/126` → `NC`。

## 2026-12-30 增补 J（Rev 2.5：收口新增 3 件）

| New | Old | Device Key | Display Value / 真实 LCSC |
|---|---|---|---|
| C144 | — | C_1U_50V | `1µF/50V · C28323`（`CL21B105KBFNNNE`，`0805 X7R`，`01_Power_Tree` `HUSB238 VIN` 局部去耦 `CHG_VBUS ↔ GND`） |
| R146 | — | R_4K7 | `4.7kΩ · C23162`（`0603WAF4701T5E`，`03_Pico_Motion` `J38 I2C0` `PICO_EXT_SDA ↔ PICO_3V3` 上拉） |
| R147 | — | R_4K7 | `4.7kΩ · C23162`（`0603WAF4701T5E`，`03_Pico_Motion` `J38 I2C0` `PICO_EXT_SCL ↔ PICO_3V3` 上拉） |

## 2026-12-30 增补 K（Rev 2.6 原理图冻结：新增 5 件 + 替换 1 件 + 网络更名）

| New | Old | Device Key | Display Value / 真实 LCSC |
|---|---|---|---|
| R129 | R129 (`13.7kΩ C22793`) | R_22K6 | `22.6kΩ · C22959`（`0603WAF2262T5E`，`HUSB238 ISET = 3.0A`） |
| R148 | — | R_14K | `14kΩ · C22803`（`0603WAF1402T5E`，`U16.8 VSET` 清 NC 经 `HUSB_VSET ↔ GND` 定档 `15V`） |
| R149 | — | R_20K | `20kΩ · C4184`（`0603WAF2002T5E`，与 `R124=10kΩ` 组成 `CHG_ILIM` 分压，硬件锁死 `2.92A ≤ 3.0A`） |
| D17 | — | PESD5V0S2BT | `PESD5V0S2BT · C343998`（`BORN`, `SOT-23-3`, `1→CHG_DP, 2→CHG_DN, 3→GND`） |
| R150 | — | R_10K | `10kΩ · C25804`（`0603WAF1002T5E`，`03_Pico_Motion` `MOT_L_FR ↔ GND` 方向下拉） |
| R151 | — | R_10K | `10kΩ · C25804`（`0603WAF1002T5E`，`03_Pico_Motion` `MOT_R_FR ↔ GND` 方向下拉） |

- **网络更名**：`CHG_DET_N → CHG_INT_N`（`{U15.21, R126.2, U1.122}`，`256µs` 低有效脉冲中断）。
