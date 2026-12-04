---
name: pcb-review
description: 通用硬件原理图评审、PCB 布局门禁评审、布线 SI/PI/EMC 审查、高压安规电气间隙与爬电距离核查、安全间距 DRC/DFM 验收及投板前制造文件交付终检规范。在对设计进行阶段性评审、DRC 复核、安规认证预审或生成 Gerber 投板前全量终检时触发。Triggers for schematic/placement/routing gate reviews, SI/PI/EMC audits, IPC/DFM spacing & tolerance checks, IEC 60664-1/62368-1 HV clearance & creepage verification, and pre-tape-out Gerber/BOM/manufacturing sign-off.
---

# PCB 设计审查、安规与投板前检查规范（Review）

本规范以独立工程评审视角，对硬件开发各关键里程碑实施系统化门禁检查（Gate Review），涵盖原理图完整性、PCB 布局隔离与热分布、布线 SI/PI/EMC、高压安规间隙/爬电以及 DFM 可制造性与生产交付包终检。

## 四大审查模式路由表

根据当前所处阶段，选择对应的单项门禁审查或执行投板前全量终检（模式 A → D 依次叠加）：

| 审查模式 | 适用阶段 / 触发指令 | 核心核查文档 |
|---|---|---|
| **模式 A：原理图门禁评审** | 原理图完成、准备导出网表前 | [原理图与布局门禁检查清单](references/schematic-and-placement-checklist.md)（第一部分） |
| **模式 B：PCB 布局门禁评审** | 元器件布局完成、正式大规模走线前 | [原理图与布局门禁检查清单](references/schematic-and-placement-checklist.md)（第二部分） |
| **模式 C：布线与 SI/PI/EMC 评审** | 主干走线完成或铺铜后、电气性能核查 | [布线 SI / PI / EMC 专项检查清单](references/si-pi-emc-checklist.md) |
| **模式 D：投板前安规 + DFM + 交付终检** | 加泪滴、重建铺铜、生成 Gerber 准备发板前 | [安全间距与 DFM 基线](references/safety-spacing-and-dfm-baseline.md) + [高压间隙与爬电安规](references/high-voltage-creepage-and-clearance.md) + [制造工艺与交付终检清单](references/manufacturing-and-tapeout-checklist.md) |

## 缺陷严重度分级标准

所有检出问题必须按以下三级严重度定级并给出明确整改目标模块（`pcb-schematic` / `pcb-placement` / `pcb-routing`）：

- **`P0（阻断投板 / Must Fix）`**：存在电气短路/开路（残余飞线）、高压电气间隙/爬电距离不达标、严重热失效或未塞孔大孔盘中吸锡虚焊、关键高速回流平面断裂/阻抗失控、缺失必要制造交付文档（如未提供阻抗管控表或塞孔说明）。**必须整改归零方可投板。**
- **`P1（强烈建议整改 / Should Fix）`**：SI/PI/EMC 裕量不足（如缺 `3W`、违反 `20H`、高速换层缺回流孔、包地“只包不打孔”、电源串联过孔、去耦“一”字长回路）、DFM 逼近极限（铜厚与间距冲突、无泪滴细线过孔、孤铜/尖角/碎铜、防立碑热失衡）。**原则上应在投板前修复。**
- **`P2（优化建议 / Nice to Have）`**：丝印可读性与朝向美化、空间充裕区未进一步拉大走线间距、非关键低速路径走线冗余弯绕等。

## 标准审查报告输出模板

```markdown
## PCB 工程审查报告（模式：<A / B / C / D / 全量>）
- **审查结论**：<通过 / 有条件通过（需修复 P1）/ 不通过（存在 P0 阻断项）>
- **严重度统计**：P0（X 项）/ P1（Y 项）/ P2（Z 项）

### 检出问题明细
| 编号 | 级别 | 所属领域 | 问题位置（器件/网络/层别） | 违规事实与工程风险 | 整改建议与回溯模块 |
|---|---|---|---|---|---|
| 1 | P0 | ... | ... | ... | ... |

### 已确认合规关键项摘要
- [x] ...
```

## 专题参考按需加载索引

| 专题文档 | 适用场景与核心内容 |
|---|---|
| [原理图与布局门禁检查清单](references/schematic-and-placement-checklist.md) | 原理图网络/外围/位号/散热/安规预检 + PCB 板框/叠层/20H/隔离/热源/扇出空间布局核查 |
| [布线 SI / PI / EMC 专项检查清单](references/si-pi-emc-checklist.md) | 走线几何、载流过孔、去耦扇出、拓扑阻抗等长、回流与 Stub、3W/正交/包地/RF 缝合、AGND/开尔文 |
| [安全间距与 DFM 制造基线](references/safety-spacing-and-dfm-baseline.md) | 常规 1oz 8 项间距表、1oz–4.5oz 铜厚蚀刻极限、`±20%` 公差、标准过孔/插件孔公差与 20H 验收 |
| [高压电气间隙与爬电距离安规规范](references/high-voltage-creepage-and-clearance.md) | IEC 60664-1 / 62368-1、五级绝缘、PD1–4、CTI 组别、≤50V–≤1000V 8 档表、隔离带净空与 3D 核查 |
| [制造工艺、丝印与投板交付终检清单](references/manufacturing-and-tapeout-checklist.md) | 铺铜/孤铜/尖角、泪滴重铺与 DRC、防立碑/VIPPO/散热孔/盖油开窗、丝印合规与全套制造交付物 |
