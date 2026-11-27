# TACZ 内容清单（精简决策用）

> 生成于 2026-11-27。体量取自 assets/tacz/custom/tacz_default_gun（不含代码 jar）。
> 每把枪的体量 = 它的模型 + 贴图 + 动画 + 音效；配件是共享的，单独统计。

## 0. 总览

| 项 | 数量 | 体量 |
|---|---|---|
| 枪械 | 70 | 76.48MB |
| 弹药 | 25 | 723KB |
| 配件 | 128 | 6290KB |
| 默认枪包合计 | - | **96.41MB**（音效 53MB / 模型 28MB / 动画 12MB / 贴图 8.7MB / 数据 3.2MB） |

## 1. 枪械（70）

> 删一把枪 = 删 index/guns/<id>.json、data/guns/<id>_data.json、display/guns/<id>_display.json、geo_models/gun、textures/gun、animations/<id>.animation.json、tacz_sounds、lang、配方。纯数据，无需改代码。

### 手枪（15）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `deagle` | .50 沙漠之鹰 | 2.13MB | 300 | 16 | xmag_reload_logic | `50ae` |  |
| `glock_17` | 格洛克 17 手枪 | 1.14MB | 400 | 6 | xmag_reload_logic | `9mm` |  |
| `timeless50` | §6永恒 .50 Z型 | 1.08MB | 300 | 15 | xmag_reload_logic | `50ae` |  |
| `b93r` | B93R 冲锋手枪 | 1.03MB | 900 | 7.5 | xmag_reload_logic | `9mm` |  |
| `cz75` | CZ 75 自动手枪 | 0.99MB | 900 | 5 | state_machine | `9mm` |  |
| `p320` | P320 手枪 | 0.96MB | 450 | 10 | state_machine | `45acp` |  |
| `taurus500` | 金牛座 "狂暴猎手" 手炮 | 0.87MB | 120 | 40 | state_machine | `500mag` |  |
| `m1911` | M1911 手枪 | 0.79MB | 350 | 11 | state_machine | `45acp` |  |
| `m9a4` | 伯莱塔 M9A4 手枪 | 0.72MB | 450 | 7 | state_machine | `9mm` |  |
| `hk_mk23` | MK23 进攻手枪 | 0.60MB | 50 | 12 | hk_mk23_logic | `45acp` |  |
| `deagle_golden` | .357 黄金沙漠之鹰 | 0.59MB | 350 | 12 | xmag_reload_logic | `357mag` |  |
| `taurus943` | .22 943型 左轮手枪 | 0.48MB | 200 | 8 | taurus943_gun_logic | `22wmr` |  |
| `tec_9` | TEC 9 自动手枪 | 0.47MB | 1200 | 6 | xmag_reload_logic | `9mm` |  |
| `rhino357` | .357 犀牛 左轮手枪 | 0.39MB | 200 | 15 | state_machine | `357mag` |  |
| `lonetrail` | .30-06 孤星 手炮 | 0.29MB | 90 | 21.5 | state_machine | `30_06` |  |

### 冲锋枪（6）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `hk_mp5a5` | MP5A5 冲锋枪 | 1.36MB | 820 | 7 | xmag_reload_logic | `9mm` |  |
| `p90` | P90 冲锋枪 | 1.00MB | 850 | 6 | state_machine | `57x28` |  |
| `ump45` | UMP45 冲锋枪 | 0.93MB | 660 | 10 | state_machine | `45acp` |  |
| `hk_mp7a1` | MP7A1 冲锋枪 | 0.90MB | 950 | 6 | xmag_reload_logic | `46x30` |  |
| `uzi` | 乌兹冲锋枪 | 0.74MB | 600 | 8.5 | state_machine | `9mm` |  |
| `vector45` | 维克托 冲锋枪 | 0.58MB | 1200 | 8 | xmag_reload_logic | `45acp` |  |

### 霰弹枪（7）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `m870` | M870 霰弹枪 | 1.32MB | 180 | 36 | m870_unload_gun_logic | `12g` |  |
| `aa12` | AA12 霰弹枪 | 1.27MB | 350 | 30 | state_machine | `12g` |  |
| `m1014` | M1014 战斗霰弹枪 | 1.03MB | 200 | 40 | m1014_gun_logic | `12g` |  |
| `spas_12` | SPAS-12 多功能霰弹枪 | 0.68MB | 200 | 48 | spas_12_gun_logic | `12g` |  |
| `m1897` | M1897 “堑壕清扫者” | 0.59MB | 400 | 32 | m870_unload_gun_logic | `12g` |  |
| `db_short` | DB-2 杜林人 | 0.50MB | 150 | 32 | db_short_gun_logic | `12g` |  |
| `db_long` | DB-4 乌萨斯 | 0.24MB | 200 | 36 | state_machine | `12g` |  |

### 步枪（21）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `hk416d` | HK-416A5 突击步枪 | 2.03MB | 943 | 7 | xmag_reload_logic | `556x45` |  |
| `hk_g3` | G3 战斗步枪 | 1.93MB | 350 | 12 | xmag_reload_logic | `308` |  |
| `g36k` | G36K 突击步枪 | 1.85MB | 780 | 7 | xmag_reload_logic | `556x45` |  |
| `mk18` | MK18 特种作战步枪 | 1.83MB | 750 | 7.5 | xmag_reload_logic | `556x45` |  |
| `ak47` | AKM 突击步枪 | 1.73MB |  |  | state_machine | `` |  |
| `m4a1` | M4A1 卡宾枪 | 1.70MB |  |  | state_machine | `` |  |
| `m16a4` | M16A4 制式步枪 | 1.56MB | 400 | 8 | state_machine | `556x45` |  |
| `m16a1` | M16A1 制式步枪 | 1.43MB | 700 | 8 | state_machine | `556x45` |  |
| `aug` | AUG 突击步枪 | 1.37MB | 750 | 7 | state_machine | `556x45` |  |
| `type_81` | 81-1式 制式步枪 | 1.35MB | 650 | 9 | state_machine | `762x39` |  |
| `qbz_95` | 95式 "长弓" 突击步枪 | 1.20MB | 660 | 7.5 | state_machine | `58x42` |  |
| `ak74m` | AK-74M 突击步枪 | 1.18MB | 650 | 8 | xmag_reload_logic | `545x39` |  |
| `scar_l` | SCAR-L 突击步枪 | 1.15MB | 625 | 7.5 | xmag_reload_logic | `556x45` |  |
| `hcar` | H.C.A.R “重型反突击步枪” | 1.12MB | 350 | 18 | xmag_reload_logic | `30_06` |  |
| `mcx_spear_lt` | MCX Spear lt 突击步枪 | 1.02MB | 1000 | 8 | xmag_reload_logic | `300blk` |  |
| `scar_h` | SCAR-H 战斗步枪 | 1.00MB | 570 | 14 | xmag_reload_logic | `308` |  |
| `fn_fal` | FN FAL 战斗步枪 | 0.93MB | 350 | 13 | xmag_reload_logic | `308` |  |
| `ak12` | AK-12 突击步枪 | 0.90MB | 660 | 7.5 | xmag_reload_logic | `545x39` |  |
| `urgi` | URGI 突击步枪 | 0.87MB |  |  | state_machine | `` |  |
| `qr_24` | QR-24 “原型” 突击步枪 | 0.78MB |  |  | state_machine | `` |  |
| `qbz_191` | 191式 突击步枪 | 0.70MB | 750 | 7.5 | xmag_reload_logic | `58x42` |  |

### 精确射手步枪（DMR）（5）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `spr15hb` | SPR-15 HB “射手座” 反狙击步枪 | 1.58MB | 700 | 10 | xmag_reload_logic | `556x45` |  |
| `mk14` | MK14 EBR 精确射手步枪 | 1.19MB | 300 | 16 | state_machine | `308` |  |
| `scar_mk20` | SCAR-MK20 精确射手步枪 | 0.78MB | 275 | 18 | xmag_reload_logic | `308` |  |
| `sks_tactical` | SKS 战术步枪 | 0.65MB | 510 | 12 | xmag_reload_logic | `762x39` |  |
| `m1866` | 温彻斯特 1866 杠杆步枪 | 0.48MB | 350 | 12 | m1866_gun_logic | `45acp` |  |

### 狙击枪（9）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `m107` | M107 .50口径反器材步枪 | 2.05MB | 250 | 55 | state_machine | `50bmg` |  |
| `m95` | M95 .50口径反器材步枪 | 2.00MB | 151 | 75 | state_machine | `50bmg` |  |
| `hm50b` | HM50B .50口径反器材步枪 | 1.58MB | 180 | 70 | state_machine | `50bmg` |  |
| `m700` | M700 狙击步枪 | 1.39MB | 180 | 24 | state_machine | `30_06` |  |
| `mrad` | MRAD 狙击步枪 | 1.34MB | 151 | 45 | state_machine | `338` |  |
| `svd` | SVD 狙击步枪 | 1.17MB | 180 | 19 | state_machine | `762x54` |  |
| `kar98` | 毛瑟 KAR98K 制式步枪 | 0.92MB | 250 | 26 | kar98_gun_logic | `792x57` |  |
| `springfield1873` | 春田 1873 活门步枪 | 0.92MB | 90 | 35 | state_machine | `45_70` |  |
| `ai_awp` | 精密国际 AWM 狙击步枪 | 0.91MB | 171 | 50 | state_machine | `338` |  |

### 机枪（5）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `minigun` | M134 转管机枪 | 2.15MB | 1200 | 8 | state_machine | `308` |  |
| `m249` | M249 机枪 | 1.98MB | 750 | 7.5 | state_machine | `556x45` |  |
| `rpk` | RPK 轻机枪 | 1.35MB | 600 | 10 | xmag_reload_logic | `762x39` |  |
| `pkm` | PKM 通用机枪 | 0.93MB | 650 | 13 | state_machine | `762x54` |  |
| `fn_evolys` | FN EVOLYS 机枪 | 0.74MB | 750 | 12 | state_machine | `308` |  |

### 榴弹/火箭（2）

| 枪 ID | 名称 | 体量 | RPM | 伤害 | 脚本 | 用弹 | 建议 |
|---|---|---|---|---|---|---|---|
| `m320` | M320 榴弹发射器 | 0.56MB | 150 | 10 | state_machine | `40mm` |  |
| `rpg7` | RPG-7 火箭筒 | 0.52MB | 150 | 20 | state_machine | `rpg_rocket` |  |

## 2. 弹药（25）

| 弹药 ID | 名称 | 堆叠 | 体量 | 使用的枪 | 建议 |
|---|---|---|---|---|---|
| `40mm` | §d40mm 榴弹 | 6 | 57KB | `m320` |  |
| `308` | §b.308 温彻斯特 步枪弹 | 48 | 51KB | `fn_evolys` `fn_fal` `hk_g3` `minigun` `mk14` `scar_h` `scar_mk20` |  |
| `50bmg` | §c.50 BMG 狙击弹 | 30 | 51KB | `hm50b` `m107` `m95` |  |
| `58x42` | §e5.8x42mm 步枪弹 | 60 | 50KB | `qbz_191` `qbz_95` |  |
| `rpg_rocket` | §dRPG-7 火箭弹 | 6 | 49KB | `rpg7` |  |
| `762x39` | §e7.62x39mm 步枪弹 | 60 | 42KB | `rpk` `sks_tactical` `type_81` |  |
| `762x54` | §b7.62x54mm 步枪弹 | 60 | 41KB | `pkm` `svd` |  |
| `556x45` | §e5.56x45mm 步枪弹 | 60 | 38KB | `aug` `g36k` `hk416d` `m16a1` `m16a4` `m249` `mk18` `scar_l` `spr15hb` |  |
| `12g` | §912 号口径霰弹 | 36 | 35KB | `aa12` `db_long` `db_short` `m1014` `m1897` `m870` `spas_12` |  |
| `338` | §c.338 拉普马格南 狙击弹 | 30 | 34KB | `ai_awp` `mrad` |  |
| `50ae` | §c.50 AE 手枪弹 | 48 | 33KB | `deagle` `timeless50` |  |
| `762x25` | §a7.62x25mm 手枪弹 | 60 | 33KB | （无枪使用） |  |
| `68x51fury` | §b6.8x51mm 步枪弹 | 60 | 32KB | （无枪使用） |  |
| `357mag` | §c.357 马格南 手枪弹 | 48 | 30KB | `deagle_golden` `rhino357` |  |
| `30_06` | §c.30-06 春田 步枪弹 | 36 | 28KB | `hcar` `lonetrail` `m700` |  |
| `46x30` | §64.6x30mm 穿甲弹 | 60 | 27KB | `hk_mp7a1` |  |
| `57x28` | §65.7x28mm 穿甲弹 | 60 | 27KB | `p90` |  |
| `9mm` | §a9mm 手枪弹 | 60 | 23KB | `b93r` `cz75` `glock_17` `hk_mp5a5` `m9a4` `tec_9` `uzi` |  |
| `45acp` | §a.45 ACP 手枪弹 | 60 | 21KB | `hk_mk23` `m1866` `m1911` `p320` `ump45` `vector45` |  |
| `300blk` | §e.300BLK 步枪弹 | 50 | 6KB | `mcx_spear_lt` |  |
| `545x39` | §e5.45x39mm 步枪弹 | 60 | 5KB | `ak12` `ak74m` |  |
| `500mag` | §c.500 马格南 手枪弹 | 42 | 5KB | `taurus500` |  |
| `22wmr` | §a.22 温彻斯特 马格南 手枪弹 | 64 | 3KB | `taurus943` |  |
| `45_70` | §c.45-70“政府”步枪弹 | 48 | 2KB | `springfield1873` |  |
| `792x57` | §b8mm 毛瑟 步枪弹 | 36 | 1KB | `kar98` |  |

## 3. 配件（128）

> 被引用 = 多少个枪数据/标签文件提到它；0 的通常可安全删。

### 瞄具（47）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `scope_xm157` | §bXM157 4-8x 火控瞄具 | 421KB | 3 |  |
| `scope_mk5hd` | §6Mark 5 HD 5-25x 组合式光学瞄具 | 267KB | 2 |  |
| `scope_xl50` | §b脉冲星 XL50 6-10x 热成像瞄具 | 237KB | 2 |  |
| `scope_amg_10` | §6旋涡 AMG 10 组合式光学瞄具 | 217KB | 3 |  |
| `scope_reap_ir` | §bREAP-IR 2-4x 热成像瞄具 | 200KB | 2 |  |
| `scope_qmk152` | §5QMK-152 3x 白光瞄准镜 | 195KB | 2 |  |
| `scope_hamr` | §5HAMR 3x 组合式光学瞄具 | 177KB | 2 |  |
| `scope_standard_8x` | §6斥候 4-10x 光学瞄具 | 161KB | 6 |  |
| `scope_pso_1` | §5PSO-1 光学瞄具 | 159KB | 2 |  |
| `sight_exp3` | EXP3全息瞄具  | 137KB | 3 |  |
| `scope_mk4ert` | §5Mark 4 ER/T 8x 光学瞄具 | 137KB | 2 |  |
| `scope_c79` | §5C79 重型光学瞄具 | 130KB | 2 |  |
| `scope_lpvo_1_6` | §5LPVO 1-6倍瞄具  | 128KB | 4 |  |
| `scope_vudu` | §6巫毒 1-6x 组合式精确瞄具 | 126KB | 3 |  |
| `sight_uh1` | §bUH-1 智能数显瞄具 | 112KB | 3 |  |
| `scope_acog_ta31` | §aTA31 2x 先进战斗光学瞄具 | 110KB | 3 |  |
| `scope_98k` | §5毛瑟 4x 光学瞄具 | 107KB | 1 |  |
| `scope_elcan_4x` | §5埃尔坎 4x 光学瞄具 | 104KB | 3 |  |
| `sight_apm4s` | §aAPM4s 红点反射式瞄具 | 86KB | 2 |  |
| `scope_contender` | §5竞技者 4x 光学瞄具 | 77KB | 1 |  |
| `sight_552` | EOTECH 552全息瞄具  | 74KB | 3 |  |
| `sight_srs_02` | SRS-02 反射式瞄具 | 68KB | 2 |  |
| `scope_1873_6x` | §5老式 春田神射手瞄具 | 67KB | 1 |  |
| `sight_t2` | T2封闭式红点瞄具  | 67KB | 3 |  |
| `scope_retro_2x` | §53x 光学瞄具"复古" | 63KB | 1 |  |
| `scope_1866_4x` | §5老式 温彻斯特神射手瞄具 | 63KB | 1 |  |
| `sight_coyote` | Coyote 红点瞄准镜 | 61KB | 3 |  |
| `sight_1p87` | 1P87 反射式瞄具 | 57KB | 2 |  |
| `scope_aug_default` | AUG 内置瞄具 | 51KB | 2 |  |
| `sight_t1` | T1封闭式红点瞄具  | 50KB | 1 |  |
| `sight_okp7` | OKP-7 反射式瞄具 | 46KB | 3 |  |
| `sight_acro_rifle` | §aACRO P-1 增高 反射式瞄具 | 45KB | 3 |  |
| `sight_infitac_fmp13` | §bFMP13 微型热成像瞄具 | 43KB | 1 |  |
| `sight_pk06_rifle` | §aPK06 增高 反射式瞄具 | 42KB | 3 |  |
| `sight_acro_pistol` | §aACRO P-1 反射式瞄具 | 38KB | 1 |  |
| `sight_rmr_dot` | RMR迷你红点瞄具  | 35KB | 1 |  |
| `sight_fastfire_rifle` | FastFire 增高 射式瞄具 | 35KB | 3 |  |
| `sight_deltapoint_rifle` | DeltaPoint 增高 反射式瞄具 | 33KB | 3 |  |
| `oem_sight_1` | 原厂战术机瞄 | 31KB | 2 |  |
| `sight_sro_dot` | SRO 微型红点瞄具 | 30KB | 1 |  |
| `oem_sight_2` | 原厂格斗机瞄 | 28KB | 2 |  |
| `sight_pk06_pistol` | §aPK06 反射式瞄具 | 27KB | 1 |  |
| `oem_sight_hk` | 原厂HK机瞄 | 24KB | 2 |  |
| `oem_sight_aug` | AUG 原厂机瞄 | 24KB | 2 |  |
| `sight_fastfire_pistol` | FastFire 反射式瞄具 | 22KB | 1 |  |
| `sight_deltapoint_pistol` | DeltaPoint 反射式瞄具 | 21KB | 1 |  |
| `sight_p90` | tacz.attachment.sight_p90.name | 18KB | 2 |  |

### 枪口（22）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `bayonet_m9` | M9 刺刀 | 94KB | 1 |  |
| `muzzle_silencer_phantom_s1` | 幽影 S1 消音器 | 55KB | 4 |  |
| `muzzle_silencer_vulture` | 秃鹫.50口径消音器 | 48KB | 1 |  |
| `muzzle_brake_mastiff_sg` | 獒犬 制退器 | 39KB | 1 |  |
| `muzzle_brake_cthulhu` | 克苏鲁 K7 制退器 | 37KB | 2 |  |
| `muzzle_silencer_knight_qd` | 骑士快拆消音器 | 34KB | 2 |  |
| `deagle_golden_long_barrel` | .357 黄金沙漠之鹰加长枪管 | 31KB | 1 |  |
| `muzzle_brake_trex` | 霸王龙 重型制退器 | 31KB | 2 |  |
| `bayonet_6h3` | 6H3 刺刀 | 29KB | 1 |  |
| `muzzle_silencer_socom_rc1` | 圣焰 RC1 特种作战快拆消音器 | 28KB | 2 |  |
| `muzzle_brake_timeless50` | §6永恒 .50口径制退器 | 28KB | 1 |  |
| `muzzle_brake_pioneer` | 先锋 A3 制退器 | 25KB | 2 |  |
| `muzzle_silencer_wraith` | §6幽灵 手枪消音器 | 25KB | 2 |  |
| `muzzle_silencer_ptilopsis` | PO-2 "白面鸮" 手枪消音器 | 24KB | 2 |  |
| `muzzle_silencer_ursus` | 乌萨斯制式消音器 | 19KB | 2 |  |
| `muzzle_compensator_trident` | 风暴 三叉戟 枪口补偿器 | 18KB | 2 |  |
| `muzzle_choke_sg` | 扼流器 | 18KB | 1 |  |
| `muzzle_brake_cyclone_d2` | 气旋 D2 枪口制退器 | 14KB | 2 |  |
| `muzzle_silencer_sg` | 12号口径消音器 | 13KB | 1 |  |
| `muzzle_silencer_mirage` | 幻象 手枪消音器 | 12KB | 2 |  |
| `oem_m1897_bayonet` | M1897 原厂刺刀 | 2KB | 2 |  |
| `oem_barrel_cannon` | 原厂炮兵枪管 | 1KB | 2 |  |

### 枪托（18）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `stock_ak12` | 伊兹玛什 战术枪托 | 65KB | 1 |  |
| `stock_heavy_ctr` | CTR重型枪托 | 60KB | 2 |  |
| `stock_m4ss` | M4SS 战术枪托 | 48KB | 1 |  |
| `stock_hk_slim_line` | KS 战术枪托 | 48KB | 1 |  |
| `stock_sba3` | SBA3 枪托 | 41KB | 1 |  |
| `stock_psg` | PSG 神射手枪托 | 39KB | 2 |  |
| `stock_tactical_ar` | CTR战术枪托 | 37KB | 5 |  |
| `stock_militech_b5` | 军科 B5 战术枪托 | 32KB | 5 |  |
| `stock_moe` | MOE 轻型枪托 | 25KB | 4 |  |
| `stock_carbon_bone_c5` | 碳骨 C5 轻型枪托 | 23KB | 5 |  |
| `stock_heavy_spas_12` | 弗兰基 重型枪托 | 21KB | 2 |  |
| `stock_ripstock` | RS 超轻型枪托 | 20KB | 4 |  |
| `stock_tactical_spas_12` | 弗兰基 战术枪托 | 19KB | 2 |  |
| `oem_stock_removed` | 移除原厂枪托 | 1KB | 1 |  |
| `oem_stock_tactical` | 原厂战术枪托 | 1KB | 20 |  |
| `oem_stock_heavy` | 原厂重型枪托 | 1KB | 9 |  |
| `oem_stock_unfolded` | 原厂展开枪托 | 1KB | 6 |  |
| `oem_stock_light` | 原厂轻型枪托 | 1KB | 6 |  |

### 握把（16）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `grip_vertical_ranger` | 科赫 游骑兵重型握把 | 42KB | 2 |  |
| `grip_magpul_afg` | Magpul AFG 斜角握把 | 42KB | 2 |  |
| `grip_vertical_military` | 名驹 军用制式握把 | 28KB | 2 |  |
| `grip_cqr` | CQR 战术握把 | 27KB | 1 |  |
| `grip_rk1_b25u` | RK-1 斜握把 | 23KB | 2 |  |
| `grip_rk0` | RK-0 垂直握把 | 23KB | 2 |  |
| `grip_magpul_afg_2` | 塔伦 AFG2 斜角握把 | 22KB | 2 |  |
| `grip_cobra` | SI 三角斜角握把 | 21KB | 2 |  |
| `grip_osovets_black` | P-2 战术垂直握把 | 20KB | 2 |  |
| `grip_td` | TD 骷髅斜握把 | 18KB | 2 |  |
| `grip_troy` | TROY 模块化斜角握把 | 16KB | 2 |  |
| `grip_rk6` | RK-6 轻型阻手 | 16KB | 2 |  |
| `grip_se_5` | SE-5 斜握把 | 14KB | 2 |  |
| `grip_vertical_talon` | 塔伦 SG2 前握把 | 11KB | 2 |  |
| `oem_grip_cover` | 原厂护木片2 | 1KB | 8 |  |
| `oem_m16a1_handguard_a2` | 突击护木 | 0KB | 2 |  |

### 扩容弹匣（18）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `extended_mag_2` | §9重型弹药扩容弹匣 | 3KB | 1 |  |
| `extended_mag_3` | §d重型弹药扩容弹匣 | 3KB | 1 |  |
| `extended_mag_1` | 重型弹药扩容弹匣 | 3KB | 1 |  |
| `sniper_extended_mag_2` | §9狙击弹药扩容弹匣 | 1KB | 1 |  |
| `sniper_extended_mag_3` | §d狙击弹药扩容弹匣 | 1KB | 1 |  |
| `light_extended_mag_2` | §9轻型弹药扩容弹匣 | 1KB | 1 |  |
| `light_extended_mag_3` | §d轻型弹药扩容弹匣 | 1KB | 1 |  |
| `sniper_extended_mag_1` | 狙击弹药扩容弹匣 | 1KB | 1 |  |
| `light_extended_mag_1` | 轻型弹药扩容弹匣 | 1KB | 1 |  |
| `shotgun_extended_mag_3` | §d霰弹弹药扩容弹匣 | 1KB | 1 |  |
| `shotgun_extended_mag_2` | §9霰弹弹药扩容弹匣 | 1KB | 1 |  |
| `shotgun_extended_mag_1` | 霰弹弹药扩容弹匣 | 1KB | 1 |  |
| `ammo_mod_hp` | §e空尖弹 | 1KB | 2 |  |
| `ammo_mod_fmj` | §e全金属被甲弹 | 1KB | 2 |  |
| `ammo_mod_he` | §6高爆弹 | 1KB | 2 |  |
| `ammo_mod_slug` | §e独头弹 | 1KB | 3 |  |
| `ammo_mod_overpressure_recoil` | §b超压反冲弹 | 1KB | 2 |  |
| `ammo_mod_i` | §e燃烧弹 | 1KB | 2 |  |

### 激光（7）

| 配件 ID | 名称 | 体量 | 被引用 | 建议 |
|---|---|---|---|---|
| `laser_peq6` | §6PEQ6 集成激光瞄准模块 | 109KB | 1 |  |
| `laser_ngal` | §5NGAL 激光指示器 | 109KB | 1 |  |
| `laser_lopro` | §5低姿战术激光指示器 | 60KB | 2 |  |
| `laser_nightstick` | §a夜槌 便携式激光指示器 | 45KB | 1 |  |
| `laser_compact` | §a米利泰克 小型激光指示器 | 44KB | 2 |  |
| `laser_peq15` | tacz.attachment.laser_peq15 | 23KB | 1 |  |
| `oem_side_cover` | 原厂护木片1 | 1KB | 8 |  |

## 4. 方块与物品

| 标识 | 中文名 | 作用 | 删除方式 | 建议 |
|---|---|---|---|---|
| `tacz:gun_smith_table` | 枪械工作台（旧版 1x1x1） | 合成/改装入口 | 或只保留三档工作台之一 |  |
| `tacz:workbench_a` | 枪械工作台 2x1x1 | 合成/改装入口 | 改 ModBlocks/ModItems + 已放置方块 |  |
| `tacz:workbench_b` | 枪械工作台 1x2x1 | 合成/改装入口 | 同上 |  |
| `tacz:workbench_c` | 枪械工作台 2x1x1（第三档） | 合成/改装入口 | 同上 |  |
| `tacz:target` | 人形标靶 | 射击练习/计分 | 改 ModBlocks |  |
| `tacz:statue` | 石像 | 人形靶/装饰 | 改 ModBlocks + ModEntities |  |
| `tacz:gun_pegboard` | 挂板 | 展示枪械 | 改 ModBlocks |  |
| `tacz:glow_gun_pegboard` | 发光挂板 | 展示枪械（发光） | 改 ModBlocks |  |
| `tacz:ammo_storage` | 铁弹药库 | 大容量存弹 | 改 ModBlocks |  |
| `tacz:ammo_storage_gold` | 金弹药库 | 大容量存弹 | 改 ModBlocks |  |
| `tacz:ammo_storage_diamond` | 钻石弹药库 | 大容量存弹 | 改 ModBlocks |  |
| `tacz:gun_display_case` | 枪械展示柜 | 展示收藏、防拿取 | 改 ModBlocks |  |
| `tacz:modern_kinetic_gun` | 枪械（通用物品，具体枪由数据决定） | 70 把枪共用这一个物品 ID | 容器物品要改代码；数据条目删 JSON |  |
| `tacz:ammo` | 弹药（通用物品） | 25 种弹药共用 | 容器物品要改代码；数据条目删 JSON |  |
| `tacz:attachment` | 配件（通用物品） | 128 个配件共用 | 容器物品要改代码；数据条目删 JSON |  |
| `tacz:ammo_box` | 弹药盒 | 按弹药种类装填、快速给枪补弹 | 容器物品要改代码；数据条目删 JSON |  |
| `tacz:target_minecart` | 靶车（矿车） | 移动靶 | 容器物品要改代码；数据条目删 JSON |  |

其他数据：画 1 个、战利品注入 1 个（出生奖励箱给 943 左轮）、配方过滤 default.json。

## 5. 系统与玩法功能

| 功能 | 位置 | 能怎么关 |
|---|---|---|
| 枪械工作台合成 | 工作台 + GunSmithTableRecipe + recipe_filters | 删配方 / 过滤 / 关方块 |
| 改装界面 | 按改装键（key.tacz.refit） | 保留；改装配件槽与允许表 |
| 开镜 ADS 预设 | ads_presets（tacz:renew / legacy） | 换默认预设或单枪覆盖 |
| 趴下 / 斜握 / 拉栓 / 过热 / 检视 / 近战 / 卸弹 | data/guns/<id>_data.json 开关 | 按枪关闭字段 |
| 后坐力 / 弹道 / 穿甲 / 爆头 / 距离衰减 | data/guns/<id>_data.json | 直接调数值 |
| 枪口火焰 / 枪烟 / 抛壳 / 弹孔 | display/guns/<id>_display.json + 粒子 | 删字段或关粒子 |
| 枪包服务端下发 | ServerMessageSyncGunPack | 保留（玩家不用装枪包） |
| Lua 脚本（枪械逻辑 / 动画状态机） | scripts/*.lua | 删脚本 + 删 data 的 script 字段 |
| 第三人称动画 | third_person_animation + PlayerAnimator | 设为 default 或删 |
| 靶场计分 / 命中粒子 | TargetBlockEntity / 粒子 | 删方块或关粒子 |
| 枪械 HUD（弹药数） | 客户端配置 gun_hud_enable | 配置可关 |
| 默认按键（开火/开镜/换弹/改装/检视/交互/拉栓/趴下） | client/input/* | 可改默认键位 |

## 6. 兼容层（代码模块）

| 模块 | 依赖 | 说明 |
|---|---|---|
| iris | Iris 光影 | 光影下渲染修正 |
| acceleratedrendering | 加速渲染（Sodium 系） | 渲染加速兼容 |
| playeranimator | PlayerAnimator | 第三人称持枪动作 |
| shouldersurfing | 越肩视角 | 第三人称准星/持枪 |
| controllable | Controllable | 手柄按键 |
| carryon | Carry On | 搬方块时的持枪处理 |
| kubejs | KubeJS | 脚本 API（1.21 Fabric 无可用版本） |
| zoomify | Zoomify | 开镜倍率兼容 |
| immediatelyfast | ImmediatelyFast | 批量渲染兼容 |
| sable / simulated | Sable / Simulated | 载具物理兼容 |
| jei / rei / emi | 配方查看器 | 三套实现，留实际用的即可 |
| cloth-config / modmenu | 配置界面 | 设置页 |

## 7. 扩展点（加枪 / 皮肤）

| 能力 | 位置 | 说明 |
|---|---|---|
| 加枪 | index/guns + data/guns + display + geo/动画/音效 | 纯数据，无需 Java |
| 加配件 | index/attachments + data/attachments + display/geo | 纯数据 |
| 枪皮肤 | 写 GunDisplayId NBT（GunItemDataAccessor#setGunDisplayId） | 一个 display JSON = 一套外观 |
| 配件皮肤 | Skin NBT（AttachmentItemDataAccessor#getSkinId） | 已有字段 |
| 配方过滤 | recipe_filters/*.json | 控制工作台里出现哪些配方 |
| 战利品注入 | tacz_loot_injectors/*.json | 箱子/怪物掉落枪 |

---
用法：把「建议」列改成 保留 / 删 / 自制，或在聊天里直接说「删 X/Y/Z」。
