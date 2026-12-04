[English](README.md) | **简体中文**

# General PCB Routing Skills

面向 AI Agent（Antigravity / Gemini / Claude / Codex 等）的**通用硬件工程全流程 PCB Skill 集合**，按硬件开发生命周期重构为**原理图（Schematic）→ PCB 元器件布局（Placement）→ PCB 走线（Routing）→ 检查（Review）**四大阶段型模块。

> **AI 蒸馏知识库声明**：本仓库中的所有 Skill 均由作者使用 **AI 蒸馏整理（AI-distilled）**生成——在研读经典硬件工程资料、行业标准（IPC / IEC）及公开 PCB 设计与 DFM 工程文档的基础上，将知识提炼为去平台化、结构化、命令式、可执行的 `SKILL.md` 规范与量化附表。

## 设计原则

- **四阶段生命闭环**：围绕 **1. 原理图 (`pcb-schematic`) → 2. PCB 元器件布局 (`pcb-placement`) → 3. PCB 走线 (`pcb-routing`) → 4. 检查 (`pcb-review`)** 四大模块拆分归位，阶段边界清晰、杜绝跨阶段误触发。
- **渐进式披露（Progressive Disclosure）**：每个模块仅包含一份精炼的 `SKILL.md` 阶段工作流总纲与索引，所有高密度量化参数、公式、正误矩阵和检查清单下沉至各自 `references/` 目录按需读取，降低上下文冗余并保证单个 Skill 可独立使用。
- **去平台化通识规范**：剥离特定 EDA 工具菜单/快捷键、专属图层名、商城库编号与单一厂商工艺营销内容，仅保留跨 EDA（KiCad、Altium Designer、Allegro、PADS 等）与跨板厂通用的电磁物理规律、SI/PI/EMC、安规与 DFM 规则。
- **无损量化与门禁检查**：完整保留所有工程量化基准（如 3W/20H、IPC-2152 载流表、0805 扇出回路、通孔 Stub、IEC 60664-1/62368-1 间隙爬电、DFM 公差与阻焊扩展公式），并在检查模块提供 `P0/P1/P2` 分级门禁验收体系。

## 目录结构

```text
general-pcb-routing-skills/
├── README.md                                       # English documentation (default)
├── README_CN.md                                    # 中文文档
├── LICENSE
├── .gitignore
└── skills/
    ├── README.md                                   # English skills directory guide
    ├── README_CN.md                                # 中文技能目录说明
    ├── pcb-schematic/                              # 1. 原理图
    │   ├── SKILL.md
    │   └── references/
    │       ├── net-classification-and-peripherals.md
    │       ├── designators-and-markings.md
    │       ├── power-ground-and-thermal-constraints.md
    │       ├── high-speed-rf-and-analog-constraints.md
    │       └── safety-and-dfm-preconstraints.md
    ├── pcb-placement/                              # 2. PCB 元器件布局
    │   ├── SKILL.md
    │   └── references/
    │       ├── layout-principles-and-workflow.md
    │       ├── stackup-and-reference-planes.md
    │       ├── isolation-and-ground-partitioning.md
    │       ├── thermal-and-power-placement.md
    │       └── package-dfm-and-fanout-prep.md
    ├── pcb-routing/                                # 3. PCB 走线
    │   ├── SKILL.md
    │   └── references/
    │       ├── routing-fundamentals-and-net-rules.md
    │       ├── power-current-and-vias.md
    │       ├── ipc2152-ampacity-tables.md
    │       ├── high-speed-topology-impedance-and-length.md
    │       ├── return-path-crosstalk-and-shielding.md
    │       ├── precision-analog-and-kelvin-routing.md
    │       ├── via-fanout-parasitics-and-special-vias.md
    │       ├── copper-pour-islands-and-acute-angles.md
    │       └── finishing-teardrops-soldermask-and-silkscreen.md
    └── pcb-review/                                 # 4. 检查
        ├── SKILL.md
        └── references/
            ├── schematic-and-placement-checklist.md
            ├── si-pi-emc-checklist.md
            ├── safety-spacing-and-dfm-baseline.md
            ├── high-voltage-creepage-and-clearance.md
            └── manufacturing-and-tapeout-checklist.md
```

## 安装与使用方式

### 1. Antigravity / Gemini 工作区

将 `skills/` 下的 4 个模块 Skill 目录（或按需挑选单个阶段模块）复制到工作区 `.gemini/skills/` 目录：

```bash
mkdir -p /path/to/your-workspace/.gemini/skills
cp -r skills/pcb-* /path/to/your-workspace/.gemini/skills/
```

> 若此前安装过旧版 31 个平铺 Skill 目录，请先删除旧的 `skills/pcb-*` 目录后再重新复制，避免新旧规范冲突。

### 2. Claude Code / 其他兼容 Agent Skills 规范的工具

将 `skills/pcb-*` 复制到对应项目的 `.claude/skills/` 或用户级 `~/.claude/skills/` 目录即可自动按 `name` 与中英文 `description` 触发。

### 3. 四阶段提示词调用示例

- **原理图阶段**：`请按 pcb-schematic 规范审查当前原理图的网络分类、外围补全、位号极性及电源/高速/安规预约束。`
- **布局阶段**：`请按 pcb-placement 规范规划当前板卡的四层叠层、模数/高低压隔离分区、热焊盘及关键器件布局。`
- **走线阶段**：`请按 pcb-routing 规范配置 Net Class 规则，并指导电源载流过孔、差分阻抗等长、回流缝合、铺铜与收尾处理。`
- **检查阶段**：`请按 pcb-review 规范执行投板前模式 C + 模式 D 全量检查（SI/PI/EMC、高压安规、DFM 与制造交付包）并输出 P0/P1/P2 报告。`

## 四大模块总览

| 模块 | Skill 目录 | 核心职责 | 包含参考文档 |
|---|---|---|---|
| **1. 原理图** | [`skills/pcb-schematic`](skills/pcb-schematic/SKILL.md) | 网络分类与外围补全、34 项位号/极性、载流/去耦/EP/地架构、拓扑/阻抗/RF/开尔文及高压/DFM 预约束 | 5 篇 `references` |
| **2. PCB 元器件布局** | [`skills/pcb-placement`](skills/pcb-placement/SKILL.md) | 板框定位与 3D 干涉、两/四层叠层与 20H、AGND/DGND/高压/RF 隔离、散热/采样/电容位置及交错扇出预留 | 5 篇 `references` |
| **3. PCB 走线** | [`skills/pcb-routing`](skills/pcb-routing/SKILL.md) | 走线六要素与十大纠偏、IPC-2152 载流过孔、拓扑阻抗等长、回流/3W/正交/包地/RF 缝合、铺铜防孤铜尖角及收尾工艺 | 9 篇 `references` |
| **4. 检查** | [`skills/pcb-review`](skills/pcb-review/SKILL.md) | 四大门禁审查模式、`P0/P1/P2` 缺陷定级、SI/PI/EMC 核查、DFM 间距公差、IEC 60664-1/62368-1 安规及交付终检 | 5 篇 `references` |

## 原 31 项专题知识映射索引

原 31 个平铺专题的全部规则与量化数据已按生命周期无损拆解归位，可通过下表一键定位：

| # | 原专题名称 | 原理图 (`pcb-schematic`) | 元器件布局 (`pcb-placement`) | PCB 走线 (`pcb-routing`) | 检查 (`pcb-review`) |
|---|---|---|---|---|---|
| 1 | PCB 网络分类与约束 | [网络分类与外围](skills/pcb-schematic/references/net-classification-and-peripherals.md) | — | [走线基础与网络规则](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [原理图与布局清单](skills/pcb-review/references/schematic-and-placement-checklist.md) |
| 2 | PCB 布局设计指导 | [网络分类与外围](skills/pcb-schematic/references/net-classification-and-peripherals.md) | [布局原则与流程](skills/pcb-placement/references/layout-principles-and-workflow.md) | — | [原理图与布局清单](skills/pcb-review/references/schematic-and-placement-checklist.md) |
| 3 | PCB 常见丝印标识 | [位号与丝印规划](skills/pcb-schematic/references/designators-and-markings.md) | [封装与扇出预留](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [收尾工艺与丝印](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 4 | PCB 位号丝印排版 | [位号与丝印规划](skills/pcb-schematic/references/designators-and-markings.md) | — | [收尾工艺与丝印](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 5 | PCB 走线设计指导 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [走线基础与网络规则](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 6 | PCB 电流与线宽 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [载流与换层过孔](skills/pcb-routing/references/power-current-and-vias.md) / [IPC-2152 表](skills/pcb-routing/references/ipc2152-ampacity-tables.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 7 | PCB 电源过孔放置 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [载流与换层过孔](skills/pcb-routing/references/power-current-and-vias.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 8 | PCB 电容过孔扇出 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [散热与去耦定位](skills/pcb-placement/references/thermal-and-power-placement.md) | [扇出与特殊过孔](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 9 | PCB 常用信号拓扑 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [布局原则与流程](skills/pcb-placement/references/layout-principles-and-workflow.md) | [拓扑阻抗与等长](skills/pcb-routing/references/high-speed-topology-impedance-and-length.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 10 | 四层板叠层与 Layout | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [叠层与参考平面](skills/pcb-placement/references/stackup-and-reference-planes.md) | [拓扑阻抗与等长](skills/pcb-routing/references/high-speed-topology-impedance-and-length.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 11 | PCB 3W 与 20H 规则 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [叠层与参考平面](skills/pcb-placement/references/stackup-and-reference-planes.md) | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 12 | 电源作为参考平面 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [叠层与参考平面](skills/pcb-placement/references/stackup-and-reference-planes.md) | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 13 | 信号回流路径 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 14 | PCB 相邻层正交布线 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 15 | 关键信号包地屏蔽 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 16 | PCB 天线区域过孔缝合 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [隔离与模数分区](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 17 | PCB 板边地过孔 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [回流串扰与屏蔽](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 18 | 模拟地与数字地分区 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [隔离与模数分区](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [精密模拟与开尔文](skills/pcb-routing/references/precision-analog-and-kelvin-routing.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 19 | PCB 开尔文走线 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [散热与去耦定位](skills/pcb-placement/references/thermal-and-power-placement.md) | [精密模拟与开尔文](skills/pcb-routing/references/precision-analog-and-kelvin-routing.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 20 | PCB 通孔寄生效应 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [扇出与特殊过孔](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 21 | PCB 密集过孔排布 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [封装与扇出预留](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [扇出与特殊过孔](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC 清单](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 22 | PCB 盘中孔设计 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [封装与扇出预留](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [扇出与特殊过孔](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 23 | PCB 热焊盘与散热过孔 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [散热与去耦定位](skills/pcb-placement/references/thermal-and-power-placement.md) | [扇出与特殊过孔](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 24 | PCB 铺铜基础 | [高速射频与模拟约束](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [隔离与模数分区](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [铺铜、孤铜与尖角](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 25 | PCB 铺铜战略与尖角防护 | [电源地与散热预约束](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [叠层与参考平面](skills/pcb-placement/references/stackup-and-reference-planes.md) | [铺铜、孤铜与尖角](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 26 | PCB 孤铜消除与锚定 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [铺铜、孤铜与尖角](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 27 | PCB 防立碑设计 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [封装与扇出预留](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [铺铜、孤铜与尖角](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 28 | PCB 泪滴设计 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [收尾工艺与丝印](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 29 | PCB 过孔盖油与开窗 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [收尾工艺与丝印](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [制造与交付终检](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 30 | PCB 安全间距与 DFM | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [叠层与参考平面](skills/pcb-placement/references/stackup-and-reference-planes.md) | [走线基础与网络规则](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [安全间距与 DFM 基线](skills/pcb-review/references/safety-spacing-and-dfm-baseline.md) |
| 31 | PCB 电压安全规范 | [安规与 DFM 预约束](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [隔离与模数分区](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [走线基础与网络规则](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [高压间隙与爬电安规](skills/pcb-review/references/high-voltage-creepage-and-clearance.md) |

## 致谢（Acknowledgements）

- 衷心感谢 **嘉立创（JLC / JLCPCB）** 在硬件工程科普、PCB 布局布线技术资料、DFM 可制造性规范分享以及开源硬件生态建设方面的长期贡献。
- 本仓库中的全部 Agent Skills 均由作者在参考学习公开技术文档与通用行业标准（IPC-2152、IPC-2221A、IEC 60664-1、IEC 62368-1 等）的基础上，使用 **AI 蒸馏**整理并去平台化抽象而成，旨在帮助硬件工程师与 AI Agent 更高效地落地规范化设计。

## 贡献与提交规范

- 采用约定式提交（Conventional Commits）：`chore: ...`、`feat(skill): ...`、`refactor(skills): ...`、`docs: ...`。
- 新增或修订规则请按阶段归属写入对应模块（`pcb-schematic` / `pcb-placement` / `pcb-routing` / `pcb-review`），保持去平台化、命令式表达与渐进式披露结构，并避免在 Skill 内部使用跨 Skill 的 `../` 相对链接。

## 免责声明

本仓库内容为通用硬件与 PCB 工程设计通识参考，具体产品的安全规范（如安规认证、高压爬电、车规/医疗标准）、阻抗叠层参数及极限载流设计请务必结合目标板厂工艺能力与实测/仿真结果最终确认。
