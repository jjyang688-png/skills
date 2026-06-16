# Mucse FAE Firmware Skills

沐创 FAE 固件定制审查技能集。

## Skills

### review-fw-json

对照客户固件申请表，逐项审查 FAE 编写的 JSON 配置文件。

- **输入**：固件申请表（.md / .docx）+ JSON 配置文件
- **输出**：分级错误报告（🔴致命 / 🟡警告 / 🟢建议）
- **覆盖**：v4 配置文档 + v1.1 固件生成文档 全部字段

**6 大检查项：**
1. PCI 层 — gen_speed / lane / chip / PXE / WoL / NCSI / SVID / LED
2. PHY 层 — speed / ext-pll / tx_eq / pma / an / fec / link-traning
3. Lane_cfg 层 — 8 种 ctrl-iface 完整字段矩阵 + GPIO 映射
4. 拼写格式 — 15 条高频错误 + PCI连字符 vs PHY下划线
5. 文件命名 — 特征标记 / 命名规范
6. 跨层一致性 — GPIO冲突 / port_id重复 / 速率匹配

## 使用方式

在 Claude Code 中加载技能文件后，直接说：

> "帮我审查这个 JSON，申请表是 xxx.docx"

即可自动完成审查。

## 参考文档来源

技能知识蒸馏自以下沐创内部文档：
- N10 固件更新配置-v4
- N10 JSON配置及固件生成 v1.1

加载此技能后**不再需要原始文档**。
