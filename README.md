# General PCB Routing Skills

面向 AI Agent（Antigravity / Gemini / Claude / Codex 等）的**通用硬件工程 PCB 原理图布线预约束与布局走线 Skill 集合**。

本项目将经典 PCB 布局、走线、叠层、电源地、回流路径、过孔、铺铜、散热、安规与可制造性（DFM）知识蒸馏为结构化、命令式、可执行、可审查的 `SKILL.md` 规范，帮助 AI 在**绘制电路图（原理图连接规划与布线约束预留）**以及**后续 PCB 布局走线与设计评审**时严格遵守工程约束。

## 设计原则

- **去平台化通识规范**：剥离特定 EDA 工具菜单/快捷键、专属图层名、商城库编号与单一厂商工艺营销内容，仅保留跨 EDA（KiCad、Altium Designer、Allegro、PADS 等）与跨板厂通用的电磁物理规律、信号/电源完整性（SI/PI）与 DFM/EMC 规则。
- **双阶段工程闭环**：每个 Skill 均覆盖**阶段一：电路图绘制与布线预约束**和**阶段二：PCB 布局与走线执行规则**，防止原理图阶段漏留关键器件或网络属性导致后期无法布线。
- **量化与可视化还原**：保留关键量化参数（如 3W/20H、过孔孔径/载流、爬电距离、散热焊盘比例等），并还原空间拓扑与正误对照要点。
- **即查即检**：每个 Skill 末尾内置布线前/布线后自检清单。

## 目录结构

```text
general-pcb-routing-skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── README.md
    └── <kebab-case-skill-name>/
        ├── SKILL.md
        └── references/          # 可选：量化参数表与扩展参考
```

## 安装与使用方式

### 1. Antigravity / Gemini 工作区

将整个 `skills/` 目录下的所需 Skill 软链接或复制到工作区 `.gemini/skills/` 目录：

```bash
mkdir -p /path/to/your-workspace/.gemini/skills
cp -r skills/* /path/to/your-workspace/.gemini/skills/
```

### 2. Claude Code / 其他兼容 Agent Skills 规范的工具

将 `skills/` 复制到对应项目的 `.claude/skills/` 或用户级 `~/.claude/skills/` 目录即可自动按 `name` 与 `description` 触发。

### 3. 提示词调用示例

- 原理图阶段：`请结合 PCB 布局、电源去耦、模拟/数字地与开尔文走线 Skill，审查当前原理图并补充布线预约束。`
- PCB 阶段：`请按四层板叠层、回流路径、3W/20H、过孔扇出与铺铜 Skill 检查当前 PCB 布局走线方案。`

## 已收录 Skill 索引

| # | 专题板块 | Skill 目录 | 适用场景 | 状态 |
|---|---------|-----------|---------|------|
| 1 | PCB 常用拓扑结构 | [`skills/pcb-signal-topology`](skills/pcb-signal-topology/SKILL.md) | 原理图端接预留、点对点/菊花链/Fly-by/星型/远端簇/T型拓扑规划与布线 | ✅ 已收录 |
| 2 | PCB 电源过孔放置 | [`skills/pcb-power-via-placement`](skills/pcb-power-via-placement/SKILL.md) | 电源网络载流标注、换层过孔并联排布、防电流回环与大电流铜皮过渡 | ✅ 已收录 |
| 3 | PCB 板边地过孔 | [`skills/pcb-board-edge-gnd-vias`](skills/pcb-board-edge-gnd-vias/SKILL.md) | 板边 GND 缝合过孔屏蔽 EMI、降接地阻抗、散热与机械加固规范 | ✅ 已收录 |
| 4 | PCB 常见丝印标识 | [`skills/pcb-silkscreen-designators`](skills/pcb-silkscreen-designators/SKILL.md) | 原理图元件位号前缀统一、认证/无铅/ESD/环保丝印标识规范 | ✅ 已收录 |
| 5 | PCB 布局设计指导 | [`skills/pcb-layout-guidance`](skills/pcb-layout-guidance/SKILL.md) | 原理图模块化分区、布局六原则、接口/晶振/去耦电容空间排布与常见错误审查 | ✅ 已收录 |
| 6 | PCB 走线设计指导 | [`skills/pcb-routing-guidance`](skills/pcb-routing-guidance/SKILL.md) | 走线六要素、线宽优先级、先滤波后供电与十大常见走线缺陷纠偏 | ✅ 已收录 |
| 7 | 四层板叠层与布局 | [`skills/pcb-four-layer-stackup-layout`](skills/pcb-four-layer-stackup-layout/SKILL.md) | 四层板叠层方案、0.5oz 内层载流、特性阻抗/共面铺铜、蛇形等长与制造交付规范 | ✅ 已收录 |
| 8 | PCB 3W 与 20H 规则 | [`skills/pcb-3w-20h-rules`](skills/pcb-3w-20h-rules/SKILL.md) | 2W/3W/10W 信号串扰隔离间距、蛇形线间距与 20H/100H 电源平面内缩规范 | ✅ 已收录 |
| 9 | 电源作为参考平面 | [`skills/pcb-power-reference-plane`](skills/pcb-power-reference-plane/SKILL.md) | 电源层作为 AC 参考平面的四个前置条件、地/电选型对比与跨层缝合电容约束 | ✅ 已收录 |
| 10 | 信号回流路径 | [`skills/pcb-return-current-path`](skills/pcb-return-current-path/SKILL.md) | 原理图去耦/跨分割桥接电容预留、连续参考平面规划与抗 EMI 走线审查 | ✅ 已收录 |
| 11 | PCB 通孔寄生效应 | [`skills/pcb-through-hole-via-effects`](skills/pcb-through-hole-via-effects/SKILL.md) | 原理图高速网络过孔等级与Stub预约束、PCB换层过孔寄生C/L控制与回流/对称检查 | ✅ 已收录 |
| 12 | PCB 铺铜基础 | [`skills/pcb-copper-pour-basics`](skills/pcb-copper-pour-basics/SKILL.md) | 数字/模拟铺铜选型、全填充与网格权衡及射频天线净空约束 | ✅ 已收录 |
| 13 | PCB 铺铜战略与尖角防护 | [`skills/pcb-copper-pour-strategy`](skills/pcb-copper-pour-strategy/SKILL.md) | 原理图散热/阻抗/高压预约束、铺铜回流规划、两层板顶层铺铜决策及尖角铜箔消除 | ✅ 已收录 |
| 14 | PCB 开尔文走线 | [`skills/pcb-kelvin-connection`](skills/pcb-kelvin-connection/SKILL.md) | 原理图高/低侧采样与差分网络预留、毫欧级采样电阻四线分离走线审查 | ✅ 已收录 |
| 15 | PCB 电容过孔扇出 | [`skills/pcb-capacitor-via-fanout`](skills/pcb-capacitor-via-fanout/SKILL.md) | 原理图去耦电容归属标注、滤波顺序规划及 PCB 去耦电容过孔扇出与 PI 审查 | ✅ 已收录 |
| 16 | PCB 热焊盘与散热过孔 | [`skills/pcb-thermal-pad-and-vias`](skills/pcb-thermal-pad-and-vias/SKILL.md) | 原理图裸露焊盘网络确认与散热标注、PCB QFN/功率器件热焊盘过孔阵列与防漏锡工艺选型 | ✅ 已收录 |
| 17 | PCB 相邻层正交布线 | [`skills/pcb-orthogonal-layer-routing`](skills/pcb-orthogonal-layer-routing/SKILL.md) | 原理图快边沿网络分级、多层板相邻信号层走线规划与串扰审查 | ✅ 已收录 |
| 18 | PCB 孤铜消除与锚定 | [`skills/pcb-copper-island-mitigation`](skills/pcb-copper-island-mitigation/SKILL.md) | 铺铜防死铜规则设置、密集引脚修整、EMI/ESD 及 DFM 审查 | ✅ 已收录 |
| 19 | PCB 位号丝印排版 | [`skills/pcb-silkscreen-placement`](skills/pcb-silkscreen-placement/SKILL.md) | 原理图位号/极性核对、PCB收尾丝印排版与DFM可制造性审查 | ✅ 已收录 |
| 20 | PCB 密集过孔排布 | [`skills/pcb-dense-via-array`](skills/pcb-dense-via-array/SKILL.md) | 原理图高密度总线/引脚分组约束及 PCB 密集扇出、多层板反焊盘与通道审查 | ✅ 已收录 |
| 21 | PCB 网络分类与约束 | [`skills/pcb-net-classification`](skills/pcb-net-classification/SKILL.md) | 原理图 Net Class 分组、上下拉/收发器/安规标注与 PCB 规则建立 | ✅ 已收录 |
| 22 | PCB 电流与线宽 | [`skills/pcb-current-trace-width`](skills/pcb-current-trace-width/SKILL.md) | 原理图大电流网络与铜厚预约束、PCB IPC-2152 线宽/温升核查与并联过孔数量计算 | ✅ 已收录 |
| 23 | PCB 防立碑设计 | [`skills/pcb-tombstoning-prevention`](skills/pcb-tombstoning-prevention/SKILL.md) | 小封装阻容原理图约束、焊盘对称设计、走线与铺铜热均衡审查 | ✅ 已收录 |
| 24 | PCB 过孔盖油与开窗 | [`skills/pcb-via-tenting-and-opening`](skills/pcb-via-tenting-and-opening/SKILL.md) | 原理图测试/散热过孔规划、阻焊扩展计算及 PCB DFM/Gerber 审查 | ✅ 已收录 |
| 25 | 模拟地与数字地分区 | [`skills/pcb-agnd-dgnd-partitioning`](skills/pcb-agnd-dgnd-partitioning/SKILL.md) | 混合信号电路原理图接地规划、ADC 跨界布局与回流检查 | ✅ 已收录 |
| 26 | PCB 泪滴设计 | [`skills/pcb-teardrop-design`](skills/pcb-teardrop-design/SKILL.md) | 细线宽过孔/焊盘制造容差与柔性板抗应力强化、高速差分与射频排除审查 | ✅ 已收录 |
| 27 | 关键信号包地屏蔽 | [`skills/pcb-guard-trace-shielding`](skills/pcb-guard-trace-shielding/SKILL.md) | 晶振/时钟/敏感模拟线包地规划、杂散电容核算与密集地过孔设计 | ✅ 已收录 |
| 28 | PCB 安全间距与DFM | [`skills/pcb-safety-spacing`](skills/pcb-safety-spacing/SKILL.md) | 原理图铜厚/高密冲突预判、PCB DRC间距基线(4~11.8mil)、标准孔径与20H平面内缩核查 | ✅ 已收录 |
| 29 | PCB 天线区域过孔缝合 | [`skills/pcb-antenna-area-via-stitching`](skills/pcb-antenna-area-via-stitching/SKILL.md) | 原理图 RF 匹配/净空约束、50Ω 共面馈线与天线参考地缝合过孔排布 | ✅ 已收录 |
| 30 | PCB 盘中孔设计 | [`skills/pcb-via-in-pad`](skills/pcb-via-in-pad/SKILL.md) | 原理图细间距 BGA/散热焊盘工艺预判及 PCB 盘中孔尺寸与塞孔填平审查 | ✅ 已收录 |
| 31 | PCB 电压安全规范 | [`skills/pcb-voltage-creepage-clearance`](skills/pcb-voltage-creepage-clearance/SKILL.md) | 原理图强弱电隔离定级与高压标注、PCB电气间隙(空气)/爬电距离(FR-4 IIIa)核查与隔离带净空 | ✅ 已收录 |

## 贡献与提交规范

- 采用约定式提交（Conventional Commits）：`chore: ...`、`feat(skill): add <skill-name>`、`docs: ...`。
- 新增或修订 Skill 请保持去平台化、命令式表达与双阶段结构。

## 免责声明

本仓库内容为通用硬件与 PCB 工程设计通识参考，具体产品的安全规范（如安规认证、高压爬电、车规/医疗标准）、阻抗叠层参数及极限载流设计请务必结合目标板厂工艺能力与实测/仿真结果最终确认。
