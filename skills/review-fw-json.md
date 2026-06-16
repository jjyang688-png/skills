# FAE 固件 JSON 审查技能

> **用途**：对照客户固件申请表，逐项审查 FAE 编写的 JSON 配置文件  
> **输入**：固件申请表（.md / .docx）+ JSON 配置文件  
> **输出**：分级错误报告（致命/警告/建议）  
> **参考文档**：N10 固件更新配置-v4 + N10 JSON配置及固件生成 v1.1

---

## 审查总原则

```
1. 申请表没提的 = 不写（走默认值）
2. 申请表提了的 = 必须写对
3. 原理图才有的（LED等）= 必须对照原理图确认
4. 字段名拼写 = 致命错误
5. ctrl-iface 与字段匹配 = 致命错误
```

---

## 审查流程

```
申请表 ──→ 提取需求参数
                │
                ├──→ 1. PCI 层审查
                ├──→ 2. PHY 层审查  
                ├──→ 3. Lane_cfg 层审查 (7 种 ctrl-iface)
                ├──→ 4. 拼写与格式审查
                ├──→ 5. 文件命名审查
                └──→ 6. 输出分级报告
```

---

## 1. PCI 层审查项

### 1.1 基础参数

| 申请表关键词 | JSON 字段 | 类型 | 可选值 |
|-------------|-----------|------|--------|
| 芯片型号 | `chip` | string | `"N10"` / `"N400"` (大写!) |
| PCIe 速率 Gen3 | `gen_speed` | number | `3` |
| PCIe 通道 X4/X8 | `lane` | number | `1/2/4/8` |
| 外观形态 OCP/PCIe/落板 | `lane` | — | OCP=通常X8, PCIe卡=X4/X8 |

### 1.2 BAR 控制

| 字段 | 默认值 | 说明 | 何时用 |
|------|--------|------|--------|
| `no_bar0` | false | 关闭PF BAR0 | **绝对不要 true**（卡会废） |
| `no_bar2` | false | 关闭PF BAR2 | **绝对不要 true**（网络废） |
| `no_bar4` | false | 关闭PF BAR4 | 不做 VF 时可以 true |
| `novf` | false | true=关闭VF | 不需要 SR-IOV 时 true |
| `novf_bar0/2/4` | false | 关闭VF的BAR | novf=true 时全 true |
| `bar4-2mb` | false | PF BAR4扩到2MB | 多VM预留 |
| `bar0_8MB` | false | BAR0 8MB | MPE/rpu 模式自动开 |

### 1.3 功能开关

| 申请表关键词 | JSON 字段 | 逻辑 |
|-------------|-----------|------|
| "需要 PXE" | `enable_pxe` | `true` (默认 false) |
| "不需要 PXE" | `enable_pxe` | `false` |
| "需要 WoL" | `wol-en` | `true` |
| "不需要 WoL" | `wol-en` | `false` |
| "需要 SR-IOV" | `novf` | `false` (**反逻辑!**) |
| "不需要 SR-IOV" | `novf` | `true` |
| "需要 NCSI" | `ncsi-en` | `true` |
| "管理口为 PortX" | `ncsi-port` | 填对应 port_id |
| 强制无驱 linkup | `force-linkup` | `true` |
| 禁止降版检测 | `disable_downgrade_check` | `true` |
| 关闭整卡 PCIe | `disable` | `true` (极少用) |

### 1.4 设备标识

| 申请表关键词 | JSON 字段 | 格式 | ⚠️ 常见错误 |
|-------------|-----------|------|-------------|
| SVID | `subsystem_vendor` | `"0x0008"` | `subsystem_vendor_id` (多了_id) |
| SSID | `subsystem_id` | `"0xXXXX"` | `subsystem_id_vendor` |

### 1.5 LED 全局配置

| 申请表关键词 | JSON 字段 | 逻辑 |
|-------------|-----------|------|
| "高电平有效" | `led-act-hi-light` | `true` |
| "高电平有效" | `led-speed-hi-light` | `true` |
| "高电平有效"(第三灯) | `led3-hi-light` | `true` |
| "低电平有效" | `led-*-hi-light` | 不写 (默认 false) |
| "8Hz" | `led-8hz` | `true` |
| "4Hz/标准" | `led-8hz` | 不写 (默认 false) |

### 1.6 高级 PCIe 参数（仅在申请表明确提到时检查）

| 申请表关键词 | JSON 字段 | 说明 |
|-------------|-----------|------|
| "MPE" | `mpe` | bar0=8MB, 设备号10xx |
| "rpu" | `rpu` | bar0=8MB, 设备号1Cxx |
| "N10C" | `n10c` | 同 rpu, >=0.5.6.X |
| "MPE/rpu/N10C" | 三者 | **互斥，只能选一个** |
| "preset=7" | `preset` | 0~10 或 -1(不设) |
| "preset-runtime-repaire" | `preset-runtime-repaire` | 动态修复 preset |
| "fastlink" | `fastlink` | 加速 PCIe link |
| "SSC 开启/关闭" | `pci-ssc` | `true/false` |
| "force-nic-mode-3" | `force-nic-mode-3` | 虚拟化需要 |
| "bar4 none-prefetchable" | `none_prefetchable` | `true` |
| AXI 时钟分频 | `axi_clk_div` | 0~7, 0=默认 |
| 8口1G/10G自动变速 | `x8-1g-10g-autospeed` | `true` |

---

## 2. PHY 层审查项

### 2.1 速率

| 申请表关键词 | JSON 字段 | 值 |
|-------------|-----------|-----|
| 10G / 万兆 | `speed` | `10000` |
| 1G / 千兆 | `speed` | `1000` |
| 25G | `speed` | `25000` |
| 40G | `speed` | `40000` |

### 2.2 时钟方案

| 申请表关键词 | JSON 字段 | 逻辑 |
|-------------|-----------|------|
| "外部 156.25MHz" / "使用外部晶振" | `ext-pll` | `true` |
| "内部 PLL" / "不使用外部晶振" | `ext-pll` | 不写（默认 false） |
| ⚠️ 每个 phy 独立设置 | — | phy0 和 phy1 分别检查 |

### 2.3 PHY 级 SI 均衡参数

| 字段 | 类型 | 范围 | 说明 |
|------|------|------|------|
| `tx_eq_main` | number | 0~40 | **下划线**，不是连字符! |
| `tx_eq_pre` | number | 0~43 | |
| `tx_eq_post` | number | 0~63 | |
| `tx_boost` | string | `"0xFFFF"` | 每 lane 4bit |

### 2.4 KR/KX 背板协议栈（PHY 级）

| 申请表关键词 | JSON 字段 | 说明 |
|-------------|-----------|------|
| 10G KR 背板 | `pma: "10GBASE-KR"` | |
| 1G KX 背板 | `pma: "1000BASE-KX"` | ⚠️ KX≠KR! |
| 10G KX4 背板 | `pma: "10GBASE-KX4"` | |
| 40G KR4 背板 | `pma: "40GBASE-KR4"` | |
| "AN 开启" / "自协商" | `an: true` | KR/KX 默认开 |
| "AN 关闭" | `an: false` | |
| "link-training 开启" | `link-traning: true` | ⚠️ 拼写 traning 少 n! |
| "link-training 关闭" | `link-traning: false` | |
| "FEC 开启" | `fec: true` | |
| "FEC 关闭" | `fec: false` | |

> ⚠️ v4 文档允许 pma/an/fec/link-traning 写在 PHY 层（全局）或 lane_cfg 层（per-lane 覆盖）。如果 PHY 和 lane_cfg 都写了，lane_cfg 覆盖 PHY。审查时两处都要检查。

### 2.5 PHY 级 SGMII 标志

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `sgmii` | false | phy 级设置：外接电口 phy 时需设为 `true` |

> ⚠️ 这个字段和 lane_cfg 里的 `ctrl-iface: "sgmii"` 不同！phy 级 sgmii 是全局标志。

### 2.6 LED 功能分配（PHY 级）

| 字段 | 类型 | 说明 |
|------|------|------|
| `led0_act` | boolean | LED0 = ACT 灯 |
| `led0_1000M` | boolean | LED0 = 1000M 速率灯 |
| `led0_100M` | boolean | LED0 = 100M 速率灯 |
| `led0_10M` | boolean | LED0 = 10M 速率灯 |
| `led1_act/1000M/100M/10M` | boolean | LED1 同上 |
| `led2_act/1000M/100M/10M` | boolean | LED2 同上 |
| `led3` | boolean | N400 ethtool -p LED3 闪烁 |

> ⚠️ LED 功能也可以在 lane_cfg 层 per-port 覆盖。

### 2.7 其他 PHY 级参数

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `wol` | true | phy 级 WoL 能力 |
| `dandao-rxonly` | false | 单导模式-只收 |
| `dandao-txonly` | false | 单导模式-只发 |
| `pcs-pn-revert` | false | PCS 极性反转 |
| `regs-hook` | — | 10组 phy 寄存器地址-值对 |

---

## 3. Lane_cfg 层审查项

### 3.1 七种 ctrl-iface 完整字段矩阵

| 字段 | ①gpio(SFP+) | ②gpio(SFI) | ③backplane | ④sgmii(PHY) | ⑤sgmii(noPHY) | ⑥cpld | ⑦sf1204_sgmii | ⑧25gphy |
|------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| ctrl-iface | gpio | gpio | backplane | sgmii | sgmii | cpld | sf1204_sgmii | 25gphy |
| sdc | ✅I2C | `""` | ❌ | ✅MDIO | ❌ | ✅I2C | ✅ | ❌ |
| sda | ✅I2C | `""` | ❌ | ✅MDIO | ❌ | ✅I2C | ✅ | ❌ |
| mod-abs | ✅ | `""` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| rx-los | ✅ | `""` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| tx-fault | ✅ | `""` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| tx-dis | ✅ | `""` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| rs | ✅ | `""` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **lpmode** | ❌(40G) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **resetl** | ❌(40G) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **intl** | ❌(40G) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **modsell** | ❌(40G) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **addr** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ |
| **intr** | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| **reset** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **nophy** | ❌ | ❌ | ❌ | ✅false | ✅**true** | ❌ | ❌ | ❌ |
| **bank** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| link-act-led | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| speed-led | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| second-speed-led | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |

> 🔴 最致命错误：ctrl-iface 与字段不匹配。比如 backplane 写了 rx-los，sgmii 写了 mod-abs。

### 3.2 各模式详解

#### ① SFP+ (GPIO 全控制)

```json
"ctrl-iface": "gpio",
"sdc": "C5",  "sda": "C4",    // 独立 I2C 总线
"mod-abs": "A3",               // 在位检测
"rx-los": "B4",                // 光丢失
"tx-fault": "B5",              // 发送故障
"tx-dis": "D5",                // 发送关闭
"rs": "D4",                    // 速率选择
"link-act-led": "E4", "speed-led": "E5"
```

#### ② SFI (GPIO 全空) — "GPIO未使用"

```json
"ctrl-iface": "gpio",
"sdc": "", "sda": "",          // 不读模块
"mod-abs": "", "rx-los": "",   // 不检测
"tx-fault": "", "tx-dis": "", "rs": ""
// LED 按需保留
```

> ⚠️ 空字符串必须写，不能省略字段！

#### ③ Backplane (KR/KX 背板)

```json
"ctrl-iface": "backplane",
// pma/an/fec/link-traning 可写 PHY 层或 lane_cfg 层
"link-act-led": "E2", "speed-led": "E3"
```

> ⚠️ KX (1G) 和 KR (10G) 用同一个 ctrl-iface，区别在 pma 值和 phy 的 speed。

#### ④ SGMII (外接 PHY)

```json
"ctrl-iface": "sgmii",
"sdc": "C1", "sda": "C0",      // MDIO 总线 (可多 PHY 共享)
"addr": 0,                       // PHY 地址 (0~31, 共享时必填)
"intr": "B0",                   // 中断引脚
"reset": "D0",                  // 复位引脚
"nophy": false,                  // false=有外部 PHY
"link-act-led": "E4"
```

#### ⑤ SGMII no PHY (直连交换芯片)

```json
"ctrl-iface": "sgmii",
"nophy": true                    // 🔴 必须写 true！否则编译失败！
// 不需要 sdc/sda/intr/reset/addr
```

> 🔴 v1.1 文档明确："一定要添加 nophy:true，否则会生成固件失败"

#### ⑥ CPLD (经 CPLD 芯片中转)

```json
"ctrl-iface": "cpld",
"sdc": "F1", "sda": "F0",       // CPLD 的 I2C
"intr": "A5",                    // CPLD → N10 中断
"bank": 0                        // CPLD bank 号 (0~3)
```

#### ⑦ sf1204_sgmii (万兆光转电 PHY)

```json
"ctrl-iface": "sf1204_sgmii",
"sdc": "C1", "sda": "C0",
"addr": 3,                       // 必填
"link-act-led": "E4", "speed-led": "E5",
"second-speed-led": "F0"
```

#### ⑧ 25gphy (25G 外部 PHY)

```json
"ctrl-iface": "25gphy",
// 字段同 sgmii 类似，具体参考 v4
```

### 3.3 通用字段

| 字段 | 类型 | 检查点 |
|------|------|--------|
| `nr_lane` | number | 0/1/2/3，对应 SerDes Lane |
| `port_id` | number | 0~7，**不能重复**；0~3=phy0, 4~7=phy1 |
| `mac-addr` | string | `"XX:XX:XX:XX:XX:XX"` 格式 |
| ⚠️ `port_id` | — | 不是 `prot_id`！ |

### 3.4 Per-Lane 覆盖参数

| 字段 | 说明 |
|------|------|
| `sgmii` | 覆盖 phy 级 sgmii |
| `an` / `fec` / `link-traning` / `pma` | 覆盖 phy 级背板参数 |
| `tx_eq_main` / `tx_eq_pre` / `tx_eq_post` / `tx_boost` | 覆盖 phy 级 SI |
| `hidden` | 40G only SI，per-lane 独立 SI |
| `tx_eq_main0/1/2/3` 等 | 40G 每 lane 独立 SI |
| `led0_*` / `led1_*` / `led2_*` | per-port 覆盖全局 LED |

### 3.5 40G QSFP 特有信号

| 字段 | 说明 |
|------|------|
| `lpmode` | 低功耗模式 (40G only) |
| `resetl` | 复位 (40G only) |
| `intl` | 中断 (40G only) |
| `modsell` | 模块选择 (40G only) |

### 3.6 GPIO 命名规则

| 规则 | 示例 |
|------|------|
| 格式：字母(A~F) + 数字(0~7) | `"C5"`, `"A1"`, `"F3"` |
| 同一 phy 内 GPIO 不能冲突 | 两个端口不能用同一个 pin |
| 申请表 `PC0`/`PB0` → 去 P 前缀 | `PC0` → `"C0"` |
| 不同 phy 的 GPIO 独立 | phy0 E0 ≠ phy1 E0 |

### 3.7 Lane 映射规律

| 规律 | 说明 |
|------|------|
| Lane3→Port0, Lane2→Port1... | Lane 编号越大 → port_id 越小 |
| phy0 管 port0~3，phy1 管 port4~7 | port_id 不能跨 phy |

---

## 4. 拼写和格式审查

### 4.1 高频拼写错误（🔴致命）

| ❌ 错误 | ✅ 正确 | 层级 |
|---------|---------|------|
| `nsci-en` / `nsci-port` | `ncsi-en` / `ncsi-port` | pci |
| `prot_id` | `port_id` | lane_cfg |
| `rs-los` | `rx-los` | lane_cfg |
| `subsystem_vendor_id` | `subsystem_vendor` | pci |
| `pcie-ssc` | `pci-ssc` | pci |
| `link-training` | `link-traning` | phy/lane |
| `no-phy` | `nophy` | lane_cfg |
| `"n10"` / `"n400"` | `"N10"` / `"N400"` | pci |
| `link-actived` | `link-act-led` | lane_cfg |

### 4.2 PCI 层 (连字符 `-`) vs PHY 层 (下划线 `_`)

| PCI 层 | PHY 层 |
|--------|--------|
| `tx-eq-main` | `tx_eq_main` |
| `tx-eq-pre` | `tx_eq_pre` |
| `tx-eq-post` | `tx_eq_post` |
| `led-act-hi-light` | `led0_act` / `led1_act` |
| `wol-en` | `wol` |
| `ncsi-en` | — |

### 4.3 类型错误（🔴致命）

| 字段 | 正确类型 | ❌ 错误写法 |
|------|---------|------------|
| `nophy` | boolean | `"false"` `"true"` |
| `ext-pll` | boolean | `"true"` |
| `an` / `fec` / `link-traning` | boolean | `"true"` `"false"` |
| `addr` | number/hex string | `"0x0"` 或 `0` 都可以 |
| `bank` | number | `"0"` |
| `port_id` | number | `"0"` |
| `nr_lane` | number | `"3"` |
| `novf` / `novf_bar*` | boolean | `"true"` |

---

## 5. 文件命名审查

### 5.1 命名结构

```
N10G-X{lanes}-{form}-{ports}-{features}-{customer}.json
```

### 5.2 特征标记

| 标记 | 触发条件 |
|------|---------|
| `extpll` | 任一 phy 开启外部晶振 |
| `nopxe` | PXE 关闭（和默认不同） |
| `an` | SFP/SFI 默认 AN 关，如开启则加 |
| `noanlt` | KR 默认 AN+训练开，如关闭则加 |
| `ncsi` | NCSI 开启 |
| `nosriov` | SR-IOV 关闭（如不同于默认） |
| `mix` | 多种端口类型混合 |
| `asym` | 非对称速率 |
| `SVIDxxxx-SSIDxxxx` | 定制 SVID/SSID |

### 5.3 命名规则（来自 v1.1）

| 规则 | 示例 |
|------|------|
| 分隔符用 `-`，不用 `_` | ✅ `N10G-X4-xx` ❌ `N10G_X4_xx` |
| 客户简称：首字全拼+余字首字母 | 华电众信 → `huadzx` |
| 客户简称放最后 | `N10G-X4-...-huadzx.json` |
| SVID/SSID 定制 → 体现在文件名 | `...SVID8803-SSID80C8-xxx.json` |
| N400 开头特殊 | `N400L-X4F` / `N400L-X2F` / `N400G-X1` |

---

## 6. 跨层一致性检查

| 检查项 | 说明 |
|--------|------|
| phy 数量 = lane_cfg 端口数 | phy0 最多 4 个, phy1 最多 4 个 |
| port_id 不重复不跨 phy | 0~3↔phy0, 4~7↔phy1 |
| speed 与端口类型一致 | SGMII→1000, KR→10000, SFP+→10000 |
| ext-pll 与 10G/1G 一致 | 10G 可能需要, 1G 通常不需要 |
| 同 phy 内 GPIO 不冲突 | 同一 pin 不能两个端口共用 |
| 同 phy 内 LED pin 不冲突 | 同一 LED pin 不能两个端口共用 |

---

## 7. 常见客户错误（申请表本身可能有问题）

| 场景 | 风险 | FAE 应做 |
|------|------|---------|
| 申请表无 LED 信息 | 灯不亮/乱亮 | **必须找客户要原理图确认** |
| GPIO 表写 PC0/PB0 | 这是 MCU 侧命名, N10 侧可能不同 | 对照原理图确认 |
| "GPIO未使用" 但实际有 CPLD | 客户漏填 CPLD 芯片 | 问客户是否有 CPLD |
| KX vs SGMII no phy 混淆 | 都是 1G 背板, 配置不同 | 和客户确认 |
| SGMII PHY addr 不写 | 多 PHY 共享 MDIO 时必填 | 检查原理图 Strap 电阻 |

---

## 8. 输出格式

```
🔴 致命 (编译报错/硬件不工作):
  - 字段拼写错误 (prot_id, rs-los, nsci...)
  - 字段连字符/下划线用错 (pci层 vs phy层)
  - 类型错误 (bool 写成 string)
  - ctrl-iface 与字段不匹配 (backplane 写了 rx-los)
  - SGMII no phy 漏写 nophy:true
  - port_id 重复或跨 phy
  - 同 phy 内 GPIO 冲突

🟡 警告 (功能不符合申请表):
  - 功能开关写反 (PXE/WoL/SR-IOV/NCSI)
  - 速率/时钟方案与申请表不一致
  - GPIO 映射与申请表不一致
  - MAC 地址不匹配
  - 申请表有但 JSON 缺失的字段
  - pma 值不对 (KX 用了 KR 的 pma)

🟢 建议 (不影响功能但不规范):
  - 申请表没提的字段多余的
  - 默认值显式写出来 (如 ext-pll: false)
  - 文件名缺特征标记
  - 缺注释
  - 命名不符合规范
```
