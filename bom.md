# Lumi_MainBoard_V1.0 最终锁定采购 BOM（Rev 2.6 原理图冻结终版 · 2026-12-30）

> **来源**：直接由嘉立创 EDA Pro 终版导出的 `rev26_test.csv`（对应 `Lumi_MainBoard_V1.0_final_bom.tsv`）全量重建（与 `rev26_test.net` / `Lumi_MainBoard_V1.0_final.net` 一一对应）。
> **汇总**：**107 行 / 375 件贴片与插件物料** + **4 颗裸焊盘测试点（`TP1~TP4`，`BOM=No`）** = **379 颗原理图实置器件**（`298` 网络 / `0` 悬空脚 / `0` 单引脚网 / `0` DRC 错误 / `170/170` 门禁全通过）；**`0` 条 `C99000*` 占位料 / `0` 零库存停产料**。
> **关键变更核对（2026-12-30 Rev 2.6 原理图冻结：`15V/3A` PD + `BQ25798 2.92A` 硬件限流 + `CHG_DP/DN` ESD + 方向下拉）**：
> - **`R129` 原位替换**：`13.7kΩ (C22793: 2→1)` → **`22.6kΩ (C22959, 0603WAF2262T5E, qty 1)`**（`HUSB238 ISET = 3.0A`）；
> - **新增 `R148`**：**`14kΩ (C22803, 0603WAF1402T5E, qty 1)`**（`HUSB238 VSET = 15V`, `HUSB_VSET ↔ GND`）；
> - **新增 `R149`**：**`20kΩ (C4184, 0603WAF2002T5E, qty 1)`**（与 `R124=10kΩ` 组成 `CHG_ILIM` 分压，硬件锁死 `2.92A ≤ 3.0A`）；
> - **新增 `D17`**：**`PESD5V0S2BT (C343998, BORN(伯恩半导体), SOT-23-3, qty 1)`**（`J34` `CHG_DP/CHG_DN` 5V 双路无 VBUS 脚 ESD）；
> - **复用阻容**：**`C25804`（`10kΩ`）`47→49`**（`+R150, R151`，`MOT_L_FR / MOT_R_FR` 下拉至 `GND`）；网络 **`CHG_DET_N → CHG_INT_N`** 更名（`U15.21` 脉冲中断）。
> **既往变更核对（2026-12-30 Rev 2.5：`C144` `HUSB238 VIN` 去耦 + `R146/R147` `J38` I²C0 上拉 + 文档对齐收口）**：
> - 新增 **`C144 = CL21B105KBFNNNE`（`C28323`, `SAMSUNG(三星)`, `C0805`, `1µF/50V X7R`, qty `1`）**（`01_Power_Tree` `HUSB238 VIN` 局部去耦，`CHG_VBUS ↔ GND`）；
> - 复用既有阻容（0 新增 BOM 行，仅数量增加）：**`C23162`（`4.7kΩ`）`4→6`**（`+R146, R147`，`03_Pico_Motion` `J38` `PICO_EXT_SDA/SCL` 上拉至 `PICO_3V3`）；
> - **零器件变动对齐**：已完成 `MIPI_CSI_PWDN1` 改接 **`U1-78`**（原 `U1-85` 标 `NC`）及网表名 `PCA_LED9~15` → **`PCA_PWM9~15`** 统一更名（103 行 / 370 件维持不变）。
> **既往变更核对（2026-12-29 Rev 2.4：`PCA9685PW` 舵机卸载 + `J38` 扩展口 + `RP2040` 原生中断 + `INA226_ALERT_N`）**：
> - 新增 **`U17 = PCA9685PW,118`（`C2678753`, `NXP(恩智浦)`, `TSSOP-28_L9.7-W4.4-P0.65-LS6.4-TL`, qty `1`）** 16 路 I2C PWM 驱动（`0x40`）；
> - 新增 **`J38 = PZ254V-12-12P`（`C492423`, `XFCN(兴飞)`, `HDR-TH_12P-P2.54-V-M-R2-C6-S2.54_TIN`, qty `1`）** 引出 `PICO_3V3 / GND / PICO_EXT_SDA / PICO_EXT_SCL / PCA_PWM9~15`；
> - 复用既有阻容（0 新增 BOM 行，仅数量增加）：**`C14663`（`100nF`）`56→57`**（`+C143`）、**`C25804`（`10kΩ`）`46→47`**（`+R145`, `OE#` 上拉）、**`C23162`（`4.7kΩ`）`2→4`**（`+R143/R144`, `PCA9685` I2C 上拉）。
> **既往变更核对（2026-12-29 Rev 2.3：双目 OV9281 MIPI CSI0/CSI1 + 1.8V FSIN + 预留 VIO IMU `J37`）**：
> - 新增 **`J35, J36 = AFC01-S24FCA-00`（`C262669`, `JS(钜硕电子)`, `FPC-SMD_24P-P0.50_AFC01-S24FCA-00`, qty `2`）** 24P 0.5mm 翻盖下接双目接口（仁恒 N 前 P 后线序）；
> - 新增 **`J37 = HCZZ0494-7`（`C7433503`, `HC(虹成电子)`, `CONN-SMD_7P-P1.25_BM07B-GHS-TBT-LF-SN-N`, qty `1`）** 预留 7P GH1.25 `1.8V SPI1_M1` VIO IMU 接口；
> - 复用既有阻容（0 新增 BOM 行，仅数量增加）：**`C14663`（`100nF`）`52→56`**（`C137,C139,C141,C142`）、**`C15850`（`10µF`）`20→23`**（新增 row 19：`C136,C138,C140`）、**`C25804`（`10kΩ`）`43→46`**（`R136,R139,R140`）、**`C23345`（`22Ω`）`19→23`**（`R137,R138,R141,R142`）、**`C4190`（`2.2kΩ`）`2→6`**（`R132..R135`）。
> **既往变更备忘（2026-12-27 TF 卡 ESD 与 `R115` 升级）**：新增 **`D15, D16 = ESD0524P`（`C484320`, `DFN2510-10`, `~0.4pF`, qty `2`）** 直通式保护 `DAT0~3, CMD, CLK, DET` 及 `VCC3V3_SD`；**`R115`** 由 `22Ω (C23345)` 升为 **`100Ω (C22775)`**。
> **另购备忘**：
> - `F1` 为 5×20mm 支座型保险丝座（`BLX-A-B` / `C41371862`），配套保险管已锁定立创实库 **`SCT520T10A250V`（`C22447847`**, SET 赛尔特，陶瓷管**慢断 `T`**, `10A/250V`, `Ø5.2×20mm`, `I²t=500 A²·s`, 分断 `10kA@250V`, `-55℃~+125℃`），耐受 3S 上电浪涌。
> - `J1`（`LCK-DC-007B-Z200` / `C50381011`）为 `10A/30V` 卧式 DC5521 座（`2.0mm` 中心针，适配 `5.5×2.1mm` 电池插头）。
> - `U15.16 (TS)` 电池温控 V1.0 沿用 `R122/R123 (10kΩ/10kΩ)` 固定安全分压；V2.0 预留并联 2P 外置电池壳 NTC 探头座（`10kΩ 103AT-2`）。
> - `J28`（`I2C5`）预留 `VL53L7CX`/`VL53L5CX` ToF 测距模块在 V1.0 可选 DNP（节省 ~¥66–¥70）。
> - 完整板外采购物料清单已整合至文末「三、整机板外完整采购物料清单」；机械/电路设计依据见 `docs/Lumi_Carrier_Board_Design.md`。

| No. | Qty | Comment | Designator | Footprint | Value | Manufacturer Part | Manufacturer | LCSC | Supplier |
|---:|---:|---|---|---|---|---|---|---|---|
| 1 | 3 | 470uF/35V | C1,C2,C55 | CAP-SMD_BD10.0-L10.3-W10.3-LS11.0-FD | 470uF/35V | RVT470UF35V67RV0056 | KNSCHA(科尼盛) | C2836436 | LCSC |
| 2 | 57 | 100nF | C3,C6,C7,C12,C14,C21,C23,C28,C29,C30,C31,C32,C33,C34,C35,C36,C37,C40,C42,C43,C45,C46,C47,C48,C50,C51,C54,C56,C58,C59,C60,C65,C66,C68,C75,C84,C85,C86,C88,C90,C93,C95,C98,C101,C103,C104,C105,C114,C126,C129,C131,C134,C137,C139,C141,C142,C143 | C0603 | 100nF | CC0603KRX7R9BB104 | YAGEO(国巨) | C14663 | LCSC |
| 3 | 6 | 10uF | C5,C11,C20,C116,C117,C118 | C0805 | 10uF | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |
| 4 | 5 | 22uF | C8,C9,C15,C24,C94 | C0805 | 22uF | CL21A226KOQNNNE | SAMSUNG(三星) | C296720 | LCSC |
| 5 | 5 | 220uF/25V | C10,C16,C25,C27,C74 | CAP-SMD_BD8.0-L8.3-W8.3-FD | 220uF/25V | RVT1E221M0810 | Chengx(承兴) | C82007 | LCSC |
| 6 | 5 | 10nF | C13,C19,C22,C26,C96 | C0603 | 10nF | 0603B103K500NT | FH(风华) | C57112 | LCSC |
| 7 | 5 | 1000uF/10V | C17,C18,C52,C53,C57 | CAP-TH_BD8.0-P3.50-D0.5_1000UF10V8X14GF | 1000uF/10V | 1000uF10V8x14GF | Econd(米朗电子) | C49332862 | LCSC |
| 8 | 10 | 10uF/0805 | C38,C39,C41,C67,C83,C87,C92,C102,C113,C115 | C0805 | 10uF/0805 | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |
| 9 | 6 | 100pF | C44,C49,C61,C62,C63,C64 | C0603 | 100pF | CL10C101JB8NNNC | SAMSUNG(三星) | C14858 | LCSC |
| 10 | 2 | 2.2µF/16V | C69,C70 | C0603 | 2.2µF/16V | CL10A225KO8NNNC | SAMSUNG(三星) | C23630 | LCSC |
| 11 | 7 | 1uF | C71,C72,C77,C78,C97,C110,C112 | C0603 | 1uF | CL10A105KB8NNNC | SAMSUNG(三星) | C15849 | LCSC |
| 12 | 1 | 4.7uF/50V | C89 | C0805 | 4.7uF/50V | CL21A475KBQNNNE | SAMSUNG(三星) | C98192 | LCSC |
| 13 | 3 | 15pF | C91,C99,C100 | C0603 | 15pF | CL10C150JB8NNNC | SAMSUNG(三星) | C1644 | LCSC |
| 14 | 2 | 47nF/50V | C119,C120 | C0603 | 47nF/50V | CL10B473KB8NNNC | SAMSUNG(三星) | C1622 | LCSC |
| 15 | 1 | 4.7µF/25V | C121 | C0805 | 4.7µF/25V | CL21A475KAQNNNE | SAMSUNG(三星) | C1779 | LCSC |
| 16 | 5 | 10µF/50V | C122,C123,C124,C125,C133 | C0805 | 10µF/50V | GRM21BR61H106KE43L | muRata(村田) | C440198 | LCSC |
| 17 | 4 | 10µF/25V | C127,C128,C130,C135 | C0805 | 10µF/25V | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |
| 18 | 1 | 1nF/50V | C132 | C0603 | 1nF/50V | CL10B102KB8NNNC | SAMSUNG(三星) | C1588 | LCSC |
| 19 | 3 | 10µF | C136,C138,C140 | C0805 | 10µF | CL21A106KAYNNNE | SAMSUNG(三星) | C15850 | LCSC |
| 20 | 1 | 1uF | C144 | C0805 | 1uF | CL21B105KBFNNNE | SAMSUNG(三星) | C28323 | LCSC |
| 21 | 1 | SMBJ15A | D1 | SMB_L4.6-W3.6-LS5.3-RD | — | SMBJ15A | DOWO(东沃) | C357961 | LCSC |
| 22 | 1 | SMBJ3.3A | D2 | SMB_L4.5-W3.7-LS5.4-RD | — | SMBJ3.3A | ZHIDE(志得) | C2917865 | LCSC |
| 23 | 2 | B540C-13-F | D3,D5 | SMC_L7.1-W6.2-LS8.1-RD | — | B540C-13-F | DIODES(美台) | C72264 | LCSC |
| 24 | 1 | SMBJ7.0A | D4 | SMB_L4.6-W3.6-LS5.3-RD | — | SMBJ7.0A | SEMIWARE(赛米微尔) | C294859 | LCSC |
| 25 | 1 | SMBJ5.0A | D6 | SMB_L4.6-W3.6-LS5.3-RD | — | SMBJ5.0A | DOWO(东沃) | C357965 | LCSC |
| 26 | 2 | SS34 | D7,D9 | SMA_L4.3-W2.6-LS5.2-RD | — | SS34 | MDD(辰达半导体) | C8678 | LCSC |
| 27 | 1 | 1N5819WS | D8 | SOD-323_L1.6-W1.3-LS2.6-RD-1 | — | 1N5819WS | GOODWORK(固得沃克) | C2903903 | LCSC |
| 28 | 4 | USBLC6-2SC6 | D10,D11,D12,D13 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL | — | USBLC6-2SC6 | UMW(友台半导体) | C2687116 | LCSC |
| 29 | 1 | TVS2200 | D14 | WSON-6_L2.0-W2.0-P0.65-BL-EP | — | TVS2200DRVR | TI(德州仪器) | C523793 | LCSC |
| 30 | 2 | ESD0524P | D15,D16 | DFN-10_L2.5-W1.0-P0.50-BL | — | ESD0524P | Yint(音特电子) | C484320 | LCSC |
| 31 | 1 | PESD5V0S2BT | D17 | SOT-23-3_L2.9-W1.6-P1.90-LS2.8-BR | — | PESD5V0S2BT | BORN(伯恩半导体) | C343998 | LCSC |
| 32 | 1 | BZT52C12S | DZ1 | SOD-323_L1.6-W1.3-LS2.7-RD | — | BZT52C12S | 晶导微电子 | C353559 | LCSC |
| 33 | 1 | 10A | F1 | FUSE-TH_BLX-A-B | 10A | BLX-A-B | XFCN(兴飞) | C41371862 | LCSC |
| 34 | 1 | FB 120Ω@100MHz | FB1 | L0805 | FB 120Ω@100MHz | BLM21PG121SN1D | muRata(村田) | C79382 | LCSC |
| 35 | 2 | FB 180Ω@100MHz | FB2,FB3 | L0603 | FB 180Ω@100MHz | BLM18PG181SN1D | muRata(村田) | C82850 | LCSC |
| 36 | 1 | LCK-DC-007B-Z200 | J1 | DC-IN-TH_DC-007B | — | LCK-DC-007B-Z200 | LCKELEC(联晟欣) | C50381011 | LCSC |
| 37 | 10 | PZ254V-11-03P | J3,J8,J9,J10,J11,J12,J13,J14,J15,J16 | HDR-TH_3P-P2.54-V-M_PZ254V-11-03P | — | PZ254V-11-03P | XFCN(兴飞) | C2937625 | LCSC |
| 38 | 4 | PM254-1-10-Z-8.5 | J4,J5,J6,J7 | HDR-TH_10P-P2.54-V-F | — | PM254-1-10-Z-8.5 | HCTL(华灿天禄) | C2897373 | LCSC |
| 39 | 2 | SH-5264-3P | J17,J18 | CONN-TH_3P-P2.50_XD-5264-3A | — | SH-5264-3P | 深海电子 | C55314128 | LCSC |
| 40 | 1 | B3B-XH-AM(LF)(SN) | J19 | CONN-TH_3P-P2.50_B3B-XH-AM-LF-SN | — | B3B-XH-AM(LF)(SN) | JST | C161870 | LCSC |
| 41 | 2 | B8B-ZR-SM4-TF | J20,J21 | CONN-SMD_8P-P1.50_B8B-ZR-SM4-TF | — | B8B-ZR-SM4-TF | — | C20441101 | LCSC |
| 42 | 1 | MX1.25-2P | J22 | CONN-SMD_2P-P1.25_A1251WV-S-2P | — | A1251WV-S-2P | CJT(长江连接器) | C225104 | LCSC |
| 43 | 1 | B6B-XH-A-BK(LF)(SN) | J23 | CONN-TH_6P-P2.50_B6B-XH-A-LF-SN | — | B6B-XH-A-BK(LF)(SN) | JST | C378950 | LCSC |
| 44 | 1 | FH26W-25S-0.3SHW(60) | J24 | FPC-SMD_HRS_FH26W-25S-0.3SHW | — | FH26W-25S-0.3SHW(60) | HRS(广濑) | C2904698 | LCSC |
| 45 | 1 | 6GHz | J25 | ANT-SMD_UFL-R-SMT-1-10 | 6GHz | U.FL-R-SMT-1(10) | HRS(广濑) | C88373 | LCSC |
| 46 | 1 | TYPE-C-31-M-12 | J26 | USB-C_SMD-TYPE-C-31-M-12_1 | — | TYPE-C-31-M-12 | 韩国韩荣 | C165948 | LCSC |
| 47 | 1 | TF-01A | J27 | TF-SMD_TF-01A | — | TF-01A | 韩国韩荣 | C91145 | LCSC |
| 48 | 6 | B4B-XH-A | J28,J29,J30,J31,J32,J33 | CONN-TH_B4B-XH-A-LF-SN | — | B4B-XH-A | — | C41422491 | LCSC |
| 49 | 1 | TYPE-C-CHG | J34 | USB-C_SMD-TYPE-C-31-M-12_1 | — | TYPE-C-31-M-12 | 韩国韩荣 | C165948 | LCSC |
| 50 | 2 | AFC01-S24FCA-00 | J35,J36 | FPC-SMD_24P-P0.50_AFC01-S24FCA-00 | — | AFC01-S24FCA-00 | JS(钜硕电子) | C262669 | LCSC |
| 51 | 1 | HCZZ0494-7 | J37 | CONN-SMD_7P-P1.25_BM07B-GHS-TBT-LF-SN-N | — | HCZZ0494-7 | HC(虹成电子) | C7433503 | LCSC |
| 52 | 1 | PZ254V-12-12P | J38 | HDR-TH_12P-P2.54-V-M-R2-C6-S2.54_TIN | — | PZ254V-12-12P | XFCN(兴飞) | C492423 | LCSC |
| 53 | 2 | 4.7uH | L1,L4 | IND-SMD_L7.0-W6.6 | 4.7uH | FXL0630-4R7-M | cjiang(长江微电) | C167220 | LCSC |
| 54 | 2 | 10uH | L2,L3 | IND-SMD_L11.5-W10.0_FXL1040 | 10uH | FXL1040-100-M | cjiang(长江微电) | C475915 | LCSC |
| 55 | 1 | 2.2uH | L5 | IND-SMD_L2.5-W2.0_CKCSA252012 | 2.2uH | CKCSA252012-2.2uH/M | CENKER(岑科) | C354540 | LCSC |
| 56 | 1 | 2.2uH | L6 | IND-SMD_L7.0-W6.6 | 2.2uH | FXL0630-2R2-M | cjiang(长江微电) | C167218 | LCSC |
| 57 | 1 | KT-0603G | LED1 | LED0603-RD | — | KT-0603G | KENTO | C12624 | LCSC |
| 58 | 1 | CHG_LED | LED2 | LED0603-RD | GREEN | 19-217/GHC-YR1S2/3T | EVERLIGHT(亿光) | C72043 | LCSC |
| 59 | 2 | PTC 6A | PTC1,PTC2 | FUSE-TH_L16.0-W3.0-P10.20-D0.8-S2.00 | PTC 6A | SC30-600 | SOCAY(硕凯) | C305591 | LCSC |
| 60 | 2 | PTC 500mA | PTC3,PTC5 | F1206 | PTC 500mA | SMD1206P050TF/15 | — | C146252 | LCSC |
| 61 | 2 | PTC 1.1A | PTC4,PTC6 | F1206 | PTC 1.1A | SMD1206P110TF/16 | PTTC(聚鼎) | C523825 | LCSC |
| 62 | 1 | AOD4185(UMW) | Q1 | TO-252-2_L6.6-W6.1-P4.57-LS9.9-BR-CW | — | AOD4185(UMW) | UMW(友台半导体) | C5346822 | LCSC |
| 63 | 3 | 2N7002 | Q7,Q8,Q9 | SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR | — | 2N7002 | TWGMC(迪嘉) | C727149 | LCSC |
| 64 | 9 | 100kΩ | R1,R12,R14,R20,R36,R68,R72,R100,R131 | R0603 | 100kΩ | 0603WAF1003T5E | UNI-ROYAL(厚声) | C25803 | LCSC |
| 65 | 1 | 4mΩ/3W | R2 | RES-SMD_L6.4-W3.2-R2512 | 4mΩ/3W | HoLLR2512-3W-4mR-1% | Milliohm(毫欧) | C2994642 | LCSC |
| 66 | 49 | 10kΩ | R3,R18,R19,R24,R25,R32,R38,R51,R54,R56,R57,R58,R59,R60,R63,R64,R65,R66,R69,R70,R73,R85,R89,R90,R91,R92,R93,R94,R95,R96,R97,R98,R99,R104,R107,R119,R120,R122,R123,R124,R125,R126,R130,R136,R139,R140,R145,R150,R151 | R0603 | 10kΩ | 0603WAF1002T5E | UNI-ROYAL(厚声) | C25804 | LCSC |
| 67 | 4 | 22kΩ | R11,R13,R15,R21 | R0603 | 22kΩ | 0603WAF2202T5E | UNI-ROYAL(厚声) | C31850 | LCSC |
| 68 | 1 | 47kΩ | R16 | R0603 | 47kΩ | 0603WAF4702T5E | UNI-ROYAL(厚声) | C25819 | LCSC |
| 69 | 1 | 12kΩ | R17 | R0603 | 12kΩ | 0603WAF1202T5E | UNI-ROYAL(厚声) | C22790 | LCSC |
| 70 | 1 | 51kΩ | R22 | R0603 | 51kΩ | 0603WAF5102T5E | UNI-ROYAL(厚声) | C23196 | LCSC |
| 71 | 1 | 1.5kΩ | R23 | R0603 | 1.5kΩ | 0603WAF1501T5E | UNI-ROYAL(厚声) | C22843 | LCSC |
| 72 | 2 | 0Ω | R26,R74 | R0603 | 0Ω | 0603WAF0000T5E | UNI-ROYAL(厚声) | C21189 | LCSC |
| 73 | 5 | 1kΩ | R27,R35,R50,R67,R71 | R0603 | 1kΩ | 0603WAF1001T5E | UNI-ROYAL(厚声) | C21190 | LCSC |
| 74 | 20 | 100Ω | R28,R29,R31,R41,R42,R43,R44,R45,R46,R47,R48,R49,R52,R53,R61,R62,R84,R115,R118,R128 | R0603 | 100Ω | 0603WAF1000T5E | UNI-ROYAL(厚声) | C22775 | LCSC |
| 75 | 23 | 22Ω | R30,R34,R37,R39,R40,R75,R76,R77,R80,R81,R82,R83,R101,R109,R110,R111,R112,R113,R114,R137,R138,R141,R142 | R0603 | 22Ω | 0603WAF220JT5E | UNI-ROYAL(厚声) | C23345 | LCSC |
| 76 | 6 | 2.2kΩ | R33,R127,R132,R133,R134,R135 | R0603 | 2.2kΩ | 0603WAF2201T5E | UNI-ROYAL(厚声) | C4190 | LCSC |
| 77 | 1 | 330Ω | R55 | R0603 | 330Ω | 0603WAF3300T5E | UNI-ROYAL(厚声) | C23138 | LCSC |
| 78 | 2 | 180kΩ | R78,R79 | R0603 | 180kΩ | 0603WAF1803T5E | UNI-ROYAL(厚声) | C22827 | LCSC |
| 79 | 2 | 15kΩ | R86,R108 | R0603 | 15kΩ | 0603WAF1502T5E | UNI-ROYAL(厚声) | C22809 | LCSC |
| 80 | 1 | 18kΩ | R87 | R0603 | 18kΩ | 0603WAF1802T5E | UNI-ROYAL(厚声) | C25810 | LCSC |
| 81 | 1 | 5.1Ω | R88 | R0603 | 5.1Ω | 0603WAF510KT5E | UNI-ROYAL(厚声) | C25197 | LCSC |
| 82 | 2 | 5.1kΩ | R102,R103 | R0603 | 5.1kΩ | 0603WAF5101T5E | UNI-ROYAL(厚声) | C23186 | LCSC |
| 83 | 2 | 2.2Ω | R105,R106 | R0603 | 2.2Ω | 0603WAF220KT5E | UNI-ROYAL(厚声) | C22939 | LCSC |
| 84 | 6 | 4.7kΩ | R116,R117,R143,R144,R146,R147 | R0603 | 4.7kΩ | 0603WAF4701T5E | UNI-ROYAL(厚声) | C23162 | LCSC |
| 85 | 1 | 13.7kΩ | R121 | R0603 | 13.7kΩ | 0603WAF1372T5E | UNI-ROYAL(厚声) | C22793 | LCSC |
| 86 | 1 | 22.6kΩ | R129 | R0603 | 22.6kΩ | 0603WAF2262T5E | UNI-ROYAL(厚声) | C22959 | LCSC |
| 87 | 1 | 14kΩ | R148 | R0603 | 14kΩ | 0603WAF1402T5E | UNI-ROYAL(厚声) | C22803 | LCSC |
| 88 | 1 | 20kΩ | R149 | R0603 | 20kΩ | 0603WAF2002T5E | UNI-ROYAL(厚声) | C4184 | LCSC |
| 89 | 3 | 轻触开关3x4x2 | SW2,SW3,SW4 | SW-SMD_L4.0-W2.9-LS5.0 | — | 轻触开关3x4x2 | 国产 | C26638 | LCSC |
| 90 | 1 | D4260-4001SR | U1 | CONN-SMD_260P-P0.50_D4260-4001SR | — | D4260-4001SR | UMaxconn(友贸) | C52720571 | LCSC |
| 91 | 1 | INA226AIDGSR | U2 | MSOP-10_L3.0-W3.0-P0.50-LS5.0-BL | — | INA226AIDGSR | TI(德州仪器) | C49851 | LCSC |
| 92 | 1 | TPS54302DDCR | U3 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL | — | TPS54302DDCR | TI(德州仪器) | C311983 | LCSC |
| 93 | 2 | TPS54531DDAR | U4,U5 | SOIC-8_L5.0-W4.0-P1.27-LS6.0-BL-EP2.0 | — | TPS54531DDAR | TI(德州仪器) | C50605 | LCSC |
| 94 | 1 | ICM-42670-P | U6 | LGA-14_L3.0-W2.5-P0.50-TL_QMI8658A | — | ICM-42670-P | TDK InvenSense(应美盛) | C3288646 | LCSC |
| 95 | 1 | SN74HC126DR | U7 | SOIC-14_L8.7-W3.9-P1.27-LS6.0-BL | — | SN74HC126DR | TI(德州仪器) | C7644 | LCSC |
| 96 | 1 | SN74AHCT1G125 | U8 | SOT-23-5_L3.0-W1.5-P0.95-LS2.8-BL | — | SN74AHCT1G125DBVR-TP | TECH PUBLIC(台舟) | C42460251 | LCSC |
| 97 | 1 | SN74AHCT541PWR | U9 | TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL | — | SN74AHCT541PWR | TI(德州仪器) | C50989 | LCSC |
| 98 | 1 | PCM5102APWR | U10 | TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL | — | PCM5102APWR | TI(德州仪器) | C107671 | LCSC |
| 99 | 1 | NS4150B | U11 | MSOP-8_L3.0-W3.0-P0.65-LS5.0-BL | NS4150B | NS4150B | Nsiway(纳芯威) | C189961 | LCSC |
| 100 | 1 | SY7201ABC | U12 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR | — | SY7201ABC | Silergy(矽力杰) | C82173 | LCSC |
| 101 | 1 | 5GHz | U13 | QFN-44_L12.0-W12.0-P0.90-TL_AP6256 | 5GHz | AP6256 | AMPAK(正基科技) | C5248079 | LCSC |
| 102 | 1 | CH334R | U14 | QSOP-16_L4.9-W3.9-P0.64-LS6.0-BL | — | CH334R | WCH(沁恒) | C4154405 | LCSC |
| 103 | 1 | BQ25798 | U15 | QFN-29_L4.0-W4.0-P0.40-TL-BQ25792RQMR | — | BQ25798RQMR | TI(德州仪器) | C2876593 | LCSC |
| 104 | 1 | HUSB238 | U16 | DFN-10_L3.0-W3.0-P0.50-BL-EP2.5 | — | HUSB238_002DD | Hynetek(慧能泰) | C7471904 | LCSC |
| 105 | 1 | PCA9685PW,118 | U17 | TSSOP-28_L9.7-W4.4-P0.65-LS6.4-TL | — | PCA9685PW,118 | NXP(恩智浦) | C2678753 | LCSC |
| 106 | 1 | XL2EL89COI-111YLC-37.4M | Y1 | CRYSTAL-SMD_4P-L3.2-W2.5-BL | 37.4MHz | XL2EL89COI-111YLC-37.4M | YXC(扬兴晶振) | C51289925 | LCSC |
| 107 | 1 | 12MHz | Y2 | CRYSTAL-SMD_4P-L3.2-W2.5-BL | 12MHz | X322512MSB4SI | YXC(扬兴晶振) | C9002 | LCSC |

## 非 BOM 裸焊盘测试点（4 颗）

| Designator | Footprint | 说明 |
|---|---|---|
| `TP1` (`TP_PWM_L`) | `TESTPOINT-SMD_BD1.5-D0.8` | 左轮 PWM 2s 启动窗口示波器测点（`BOM=No`） |
| `TP2` (`TP_PWM_R`) | `TESTPOINT-SMD_BD1.5-D0.8` | 右轮 PWM 2s 启动窗口示波器测点（`BOM=No`） |
| `TP3` (`TP_BRAKE`) | `TESTPOINT-SMD_BD1.5-D0.8` | BRAKE 抱闸信号测点（`BOM=No`） |
| `TP4` (`TP_DIR_L`) | `TESTPOINT-SMD_BD1.5-D0.8` | 左轮方向信号测点（`BOM=No`） |

## 三、整机板外完整采购物料清单（含电池、主控、电机、传感器、声学屏显与线束）

> **事实来源**：以下所有规格均提取自 `docs/Lumi_Carrier_Board_Design.md`、`requirements/robot_spec.yaml` 及已核实立创实库；未在文档记录单价的项目统一标注“待询价”。

| 类别 | 采购项 / 型号 | 关键规格 | 数量 | 对应载板接口 | 采购状态 | 参考渠道/单价或说明 |
|---|---|---|---:|---|---|---|
| **A. 主控与存储** | Firefly `CORE-1126BJD4` | RV1126B（4×A53, 3 TOPS NPU）, 2GB LPDDR4X + 16GB eMMC, SO-DIMM 260P 金手指 | 1 | `U1` | V1 必采 | 待询价（Firefly 官方） |
| A. 主控与存储 | `Raspberry Pi Pico` | RP2040, 26 GPIO 全引出（排针自焊/选配带针版） | 1 | `J4~J7`（`PM254-1-10-Z-8.5` ×4） | V1 必采 | 待询价 |
| A. 主控与存储 | MicroSD / TF 存储卡 | 适配自弹卡座 `TF-01A`（按镜像与日志容量选型） | 1 | `J27` | V1 必采 | 待询价 |
| **B. 电源、电池与保护** | 祺索（Qisuo）`3S2P` 锂电池包 | `12V 6000mAh`（`9.0~12.6V`, 典型 `11.1V`, `66.6Wh`）, 连续 `≤8A` / 峰值 `≤20A`, `55×37×70mm`, `359g`, 内置 BMS 支持充放同口, 双 DC5521 引出（公头放电 / 母头充电） | 1 | `J1`（`LCK-DC-007B-Z200`） | V1 必采 | 待询价（已锁定规格） |
| B. 电源、电池与保护 | 慢断保险管 `SCT520T10A250V` | SET 赛尔特，陶瓷管**慢断 `T`**, `10A / 250V`, `Ø5.2×20mm`, `I²t = 500 A²·s`, 分断 `10kA@250V`, `-55℃~+125℃` | 1（建议加购备品） | `F1`（`BLX-A-B` / `C41371862`） | V1 必采 | LCSC **`C22447847`**（以实盘单价为准） |
| B. 电源、电池与保护 | USB-C PD 快充适配器 | 支持 **`15V / 3A`**（≥`45W`，向下兼容 `5V/3A`）PD 协议 | 1 | `J34`（`TYPE-C-CHG`） | V1 必采 | 待询价 |
| **C. 动力与执行器** | 本末科技 `M0603B_222` 轮毂电机 | PWM 通用版带 Ø74.5mm 胎，额定 `14.4V（10.0~22.0V）/ 0.5A`，堵转扭矩 `≥0.75 N·m @14.4V`，堵转电流 `≤2.8A`，母线 OCP `1.9A > 10s` / 堵转保护 `> 3s`，单轮重 `260 g`，出线 `A1501-8AW` | 2 | `J20, J21`（`B8B-ZR-SM4-TF`） | V1 必采 | 待询价（本末科技） |
| C. 动力与执行器 | 飞特 `STS3215-C018` 串口舵机 | 髋部关节，`12V / 30kg`, 半双工 `1Mbps`, 菊花链（原厂配 `5264-3P` 线） | 2 | `J17, J18`（`SH-5264-3P`） | V1 必采 | 待询价（FEETECH） |
| C. 动力与执行器 | `FT-2806-C007` 微型舵机 | 50Hz PWM @5.5V，颈部俯仰 / 侧倾 | 2 | `J8, J9`（`SERVO_PWM0/1`） | V1 必采 | 待询价 |
| C. 动力与执行器 | 正品 TowerPro `MG90D` 微型舵机 | 数字金属齿，`22.8×12.2×28.5mm`, `~13g`, `~2.25 kg·cm @5.5V`, 堵转 `0.65~0.90A @5.5V`，双肩俯仰 / 侧倾 | 4 | `J11, J12, J14, J15`（`SERVO_PWM3/4/6/7`） | V1 必采 | 待询价 |
| C. 动力与执行器 | `DM-S0090D` 微型舵机 | 50Hz PWM @5.5V，颈部偏航 + 双肘 | 3 | `J10, J13, J16`（`SERVO_PWM2/5/8`） | V1 必采 | 待询价 |
| **D. 视觉与感知** | 仁恒 `OV9281` 24-pin 迷你 MIPI 模组 | `1/4"` 1MP 黑白全局快门，`EFL 2.8mm`, `F2.6`, 对角 FOV `80°`，镜头 `8.0×8.0×6.2mm`, 背面 `0.2mm` 钢片，FPC `50mm` 24P 0.5mm（金手指反向，N 前 P 后） | 2 | `J35, J36`（`AFC01-S24FCA-00`） | V1 必采 | 参考价 **¥58/颗**（¥116/对，仁恒影像科技） |
| D. 视觉与感知 | 24P 0.5mm 转接板 + 150mm 屏蔽 FFC | 配合双目 `OV9281` 延长直连主板（上电前核对线序） | 2 套 | `J35, J36` | V1 必采 | 待询价 |
| D. 视觉与感知 | 头部彩色 USB 摄像头 `OV5695` | 5MP 超薄长条 USB UVC 模组，定焦 DFOV `70°`, MJPEG `1080P@30fps`, `<150mA` | 1 | `J31`（`B4B-XH-A`） | V1 必采 | 待询价 |
| D. 视觉与感知 | 胸前下视 USB 广角裸板 UVC 相机 | 原 ECR-19 方案；现已被上方 **2× MIPI `OV9281`** 替代，`J32` 空置作为备用 USB Host 口 | 0 | `J32`（`B4B-XH-A`） | **已替代 / V1 不采** | 已被 `OV9281` 双目替代 |
| D. 视觉与感知 | 无源常开机械微动开关 | 如 `KW11-3Z` / `D2F` 类；线束仅接 `J29-2 (GND)` 与 `J29-3/4 (BUMP_L/R)`，`J29-1` 悬空不用 | 2 | `J29`（`B4B-XH-A`） | V1 必采 | 待询价 |
| D. 视觉与感知 | ST `VL53L7CX` 双耳蓝板 ToF | 明武电子同款公版，`26.0×11.5×1.6mm`, `I2C 0x29`, 1:1 直通前 4 脚；上机前撕黄色保护膜 | 1 | `J28`（`B4B-XH-A`） | **V1 选装 / DNP** | 参考价 **¥66** |
| D. 视觉与感知 | `1.8V` 6 轴 VIO IMU 小板 | 如 `ICM-42688-P`, `1.8V SPI1_M1` + `GSENSOR_INT_1V8` | 1 | `J37`（`HCZZ0494-7`） | **V1 选装 / DNP** | 待询价 |
| **E. 显示、音频、无线与灯效** | `4.3" BOE IPS 480×800` MIPI-DSI 屏 | `43008C25` / `ST7701S`（2-Lane MIPI-DSI）+ 25P 0.3mm 延长 FPC & 转接小板（上电前必测 `Pin 1→Pin 1`） | 1 套 | `J24`（`FH26W-25S-0.3SHW(60)`） | V1 必采 | 待询价 |
| E. 显示、音频、无线与灯效 | `INMP441` 麦克风阵列 | 全向数字 I²S 麦（`VDD/GND/SCK/WS/SD×2`） | 4（或阵列 1 组） | `J23`（`B6B-XH-A-BK`） | V1 必采 | 待询价 |
| E. 显示、音频、无线与灯效 | 腔体扬声器 `4Ω / 3W` | 配 `U11 NS4150B` 单声道 BTL 功放 | 1 | `J22`（`A1251WV-S-2P`） | V1 必采 | 待询价 |
| E. 显示、音频、无线与灯效 | `2.4G / 5G` 双频天线（IPEX 1 代） | FPC 或棒状，匹配 `U13 AP6256` 双频段 | 1 | `J25`（`U.FL-R-SMT-1(10)`） | V1 必采 | 文档历史参考价 ¥4.00 |
| E. 显示、音频、无线与灯效 | `WS2812B` 灯带 + 4× 单颗小圆板 | 颈环 + 腰带/披风灯带 + 4× 单颗迷你圆板（胸口星徽 + 左右耳 + 天线球），统一串接 `J19` 单总线 | 1 套 | `J19`（`B3B-XH-AM`） | V1 必采 | 待询价 |
| **F. 配套接插件与线束耗材** | `XH2.54-3P` 胶壳 / 端子线 | `J19` `WS2812B` 灯带首端供电与信号线（`+5V/DIN/GND`） | 1 条 | `J19` | V1 必采 | 待询价 |
| F. 配套接插件与线束耗材 | `XH2.54-4P` 胶壳 / 端子线 | `J29` 碰撞开关（仅用 2/3/4 脚）、`J31` 头部 USB 相机；`J28/J30/J32/J33` 按需选配 | 2 条（+4 条按需） | `J28~J33` | V1 必采（2 条） | 待询价 |
| F. 配套接插件与线束耗材 | `XH2.54-6P` 胶壳 / 端子线 | `J23` `4× INMP441` 麦克风阵列连接线 | 1 条 | `J23` | V1 必采 | 待询价 |
| F. 配套接插件与线束耗材 | `5264-3P` 舵机线束 | `STS3215-C018` 菊花链（核查随舵机附带） | 2 条 | `J17, J18` | V1 必采（随舵机核查） | — |
| F. 配套接插件与线束耗材 | `ZH1.5-8P` / `A1501-8AW` 电机线束 | 匹配 `B8B-ZR-SM4-TF`（核查随 `M0603B_222` 附带及线长） | 2 条 | `J20, J21` | V1 必采（随电机核查） | — |
| F. 配套接插件与线束耗材 | `MX1.25-2P` 端子线 | `J22` `4Ω/3W` 腔体喇叭连接线 | 1 条 | `J22` | V1 必采 | 待询价 |
| F. 配套接插件与线束耗材 | `GH1.25-7P` 端子线 | `J37` 预留 `1.8V` VIO IMU 接口 | 1 条 | `J37` | **V1 选装 / DNP** | 待询价 |
| F. 配套接插件与线束耗材 | `2.54mm 1×3P` 调试串口线 | `J3` RV1126B `UART0` 调试口（`TX/RX/GND`） | 1 条 | `J3` | 调试必备 | 待询价 |
| F. 配套接插件与线束耗材 | `2.54mm 2×6P`（12P）杜邦线/座 | `J38` 预留扩展 `PICO_EXT_SDA/SCL` & `PCA_PWM9~15` | 按需 | `J38` | 按需扩展 | 待询价 |
