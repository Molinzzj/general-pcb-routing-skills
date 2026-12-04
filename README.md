**English** | [简体中文](README_CN.md)

# General PCB Routing Skills

A **platform-agnostic hardware engineering & PCB design Agent Skills collection** (for Antigravity / Gemini / Claude / Codex and compatible agents), organized across the four core lifecycle stages: **Schematic (`pcb-schematic`) → PCB Placement (`pcb-placement`) → PCB Routing (`pcb-routing`) → Design Review (`pcb-review`)**.

> **AI-Distilled Knowledge Base**: All skills in this repository are **AI-distilled** by the author from classic hardware engineering literature, industry standards (IPC / IEC), and public PCB design & DFM references into structured, imperative, platform-agnostic `SKILL.md` specifications and quantitative reference tables.

## Design Principles

- **Four-Stage Lifecycle Closed Loop**: Organized strictly by engineering workflow — **1. Schematic (`pcb-schematic`) → 2. Placement (`pcb-placement`) → 3. Routing (`pcb-routing`) → 4. Review (`pcb-review`)** — keeping trigger boundaries crisp and eliminating cross-stage trigger conflicts.
- **Progressive Disclosure**: Each module keeps its `SKILL.md` concise as an actionable stage workflow and index, while placing dense quantitative formulas, parameter tables, DO/DON'T matrices, and gate checklists into `references/` for on-demand loading and standalone single-skill usability.
- **Platform-Agnostic Rules**: Strips away EDA-specific menus, hotkeys, proprietary layer names, part-store SKUs, and vendor marketing, preserving universal physics, SI/PI/EMC, electrical safety, and DFM/DFA principles across KiCad, Altium Designer, Allegro, PADS, and any PCB fabrication house.
- **Lossless Quantitative Benchmarks & Gate Review**: Retains key quantitative metrics (`3W`/`20H`, IPC-2152 ampacity tables, `0805` fanout loop lengths, via Stub limits, IEC 60664-1 / 62368-1 clearance & creepage baselines, DFM tolerances, and solder-mask expansion equations) alongside `P0`/`P1`/`P2` severity-graded gate reviews.

## Directory Structure

```text
general-pcb-routing-skills/
├── README.md                                       # English documentation (default)
├── README_CN.md                                    # 中文文档
├── LICENSE
├── .gitignore
└── skills/
    ├── README.md                                   # English skills directory guide
    ├── README_CN.md                                # 中文技能目录说明
    ├── pcb-schematic/                              # 1. Schematic & Pre-Routing Constraints
    │   ├── SKILL.md
    │   └── references/
    │       ├── net-classification-and-peripherals.md
    │       ├── designators-and-markings.md
    │       ├── power-ground-and-thermal-constraints.md
    │       ├── high-speed-rf-and-analog-constraints.md
    │       └── safety-and-dfm-preconstraints.md
    ├── pcb-placement/                              # 2. PCB Component Placement & Stackup
    │   ├── SKILL.md
    │   └── references/
    │       ├── layout-principles-and-workflow.md
    │       ├── stackup-and-reference-planes.md
    │       ├── isolation-and-ground-partitioning.md
    │       ├── thermal-and-power-placement.md
    │       └── package-dfm-and-fanout-prep.md
    ├── pcb-routing/                                # 3. PCB Trace Routing, Vias, Pour & Finishing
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
    └── pcb-review/                                 # 4. Gate Review, Safety & Tape-Out Sign-Off
        ├── SKILL.md
        └── references/
            ├── schematic-and-placement-checklist.md
            ├── si-pi-emc-checklist.md
            ├── safety-spacing-and-dfm-baseline.md
            ├── high-voltage-creepage-and-clearance.md
            └── manufacturing-and-tapeout-checklist.md
```

## Installation & Usage

### 1. Antigravity / Gemini Workspace

Copy all 4 stage module directories (or pick specific modules) into your workspace `.gemini/skills/` directory:

```bash
mkdir -p /path/to/your-workspace/.gemini/skills
cp -r skills/pcb-* /path/to/your-workspace/.gemini/skills/
```

> If you previously installed the legacy 31 flat `pcb-*` skill directories, remove the old directories before copying the 4 modular directories to prevent rule conflicts.

### 2. Claude Code & Compatible Agent Skills Tools

Copy `skills/pcb-*` into your project's `.claude/skills/` or user-level `~/.claude/skills/` directory. Agents will automatically match and trigger each skill via its `name` and bilingual `description`.

### 3. Four-Stage Prompt Examples

- **Schematic Stage**: `Review my current schematic using pcb-schematic for net classification, peripheral completion, designators/polarity, and power/high-speed/safety pre-routing constraints.`
- **Placement Stage**: `Plan the 4-layer stackup, analog/digital and HV isolation zones, thermal pads, decoupling placement, and staggered fanout clearance using pcb-placement.`
- **Routing Stage**: `Configure Net Class rules and guide power track/via sizing, differential impedance & length matching, return paths, copper pours, and finishing using pcb-routing.`
- **Review Stage**: `Run a pre-tape-out Mode C + Mode D audit (SI/PI/EMC, HV clearance/creepage, DFM tolerances, and Gerber/BOM sign-off) using pcb-review and output a P0/P1/P2 report.`

## Four Lifecycle Modules Overview

| Stage | Skill Directory | Core Responsibilities | Reference Files |
|---|---|---|---|
| **1. Schematic** | [`skills/pcb-schematic`](skills/pcb-schematic/SKILL.md) | Net classification & peripherals, 34 designator prefixes, power/decoupling/EP/grounding, topology/impedance/RF/Kelvin, HV safety & DFM pre-checks | 5 `references` |
| **2. PCB Placement** | [`skills/pcb-placement`](skills/pcb-placement/SKILL.md) | Board outline & 3D clearance, 2/4-layer stackup & 20H pullback, AGND/DGND/HV/RF isolation, thermal/sampling/decoupling placement & fanout prep | 5 `references` |
| **3. PCB Routing** | [`skills/pcb-routing`](skills/pcb-routing/SKILL.md) | Routing fundamentals & 10 defect fixes, IPC-2152 ampacity/vias, topology/impedance/length, return/3W/orthogonal/guard/RF stitching, pours & finishing | 9 `references` |
| **4. Design Review** | [`skills/pcb-review`](skills/pcb-review/SKILL.md) | Modes A–D gate reviews, `P0`/`P1`/`P2` severity triage, SI/PI/EMC checklists, DFM spacing/tolerances, IEC 60664-1/62368-1 HV rules & tape-out sign-off | 5 `references` |

## Legacy 31-Topic Knowledge Mapping

All knowledge, equations, and quantitative benchmarks from the original 31 flat skills have been losslessly reorganized into the 4 lifecycle modules:

| # | Original Topic | Schematic (`pcb-schematic`) | Placement (`pcb-placement`) | Routing (`pcb-routing`) | Review (`pcb-review`) |
|---|---|---|---|---|---|
| 1 | Net Classification & Constraints | [Net Class & Peripherals](skills/pcb-schematic/references/net-classification-and-peripherals.md) | — | [Routing & Net Rules](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [Schematic & Placement](skills/pcb-review/references/schematic-and-placement-checklist.md) |
| 2 | PCB Layout Guidance | [Net Class & Peripherals](skills/pcb-schematic/references/net-classification-and-peripherals.md) | [Layout Principles](skills/pcb-placement/references/layout-principles-and-workflow.md) | — | [Schematic & Placement](skills/pcb-review/references/schematic-and-placement-checklist.md) |
| 3 | Silkscreen Designators | [Designators & Markings](skills/pcb-schematic/references/designators-and-markings.md) | [Package & Fanout Prep](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [Finishing & Silkscreen](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 4 | Silkscreen Placement | [Designators & Markings](skills/pcb-schematic/references/designators-and-markings.md) | — | [Finishing & Silkscreen](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 5 | PCB Routing Guidance | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [Routing & Net Rules](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 6 | Current & Trace Width | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [Power & Vias](skills/pcb-routing/references/power-current-and-vias.md) / [IPC-2152 Tables](skills/pcb-routing/references/ipc2152-ampacity-tables.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 7 | Power Via Placement | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [Power & Vias](skills/pcb-routing/references/power-current-and-vias.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 8 | Capacitor Via Fanout | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [Thermal & Power Placement](skills/pcb-placement/references/thermal-and-power-placement.md) | [Vias & Fanout](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 9 | Signal Topology | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Layout Principles](skills/pcb-placement/references/layout-principles-and-workflow.md) | [Topology, Impedance & Length](skills/pcb-routing/references/high-speed-topology-impedance-and-length.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 10 | 4-Layer Stackup & Layout | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Stackup & Reference Planes](skills/pcb-placement/references/stackup-and-reference-planes.md) | [Topology, Impedance & Length](skills/pcb-routing/references/high-speed-topology-impedance-and-length.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 11 | 3W & 20H Rules | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Stackup & Reference Planes](skills/pcb-placement/references/stackup-and-reference-planes.md) | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 12 | Power as Reference Plane | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [Stackup & Reference Planes](skills/pcb-placement/references/stackup-and-reference-planes.md) | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 13 | Signal Return Current Path | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 14 | Orthogonal Layer Routing | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 15 | Guard Trace Shielding | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 16 | Antenna Area Via Stitching | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Isolation & Ground Partition](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 17 | Board-Edge GND Vias | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | — | [Return, Crosstalk & Shielding](skills/pcb-routing/references/return-path-crosstalk-and-shielding.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 18 | AGND / DGND Partitioning | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [Isolation & Ground Partition](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [Precision Analog & Kelvin](skills/pcb-routing/references/precision-analog-and-kelvin-routing.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 19 | Kelvin Connection Routing | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Thermal & Power Placement](skills/pcb-placement/references/thermal-and-power-placement.md) | [Precision Analog & Kelvin](skills/pcb-routing/references/precision-analog-and-kelvin-routing.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 20 | Through-Hole Via Effects | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | — | [Vias & Fanout](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 21 | Dense Via Array | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [Package & Fanout Prep](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [Vias & Fanout](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [SI/PI/EMC Checklist](skills/pcb-review/references/si-pi-emc-checklist.md) |
| 22 | Via-in-Pad (VIPPO) | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [Package & Fanout Prep](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [Vias & Fanout](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 23 | Thermal Pad & Vias | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [Thermal & Power Placement](skills/pcb-placement/references/thermal-and-power-placement.md) | [Vias & Fanout](skills/pcb-routing/references/via-fanout-parasitics-and-special-vias.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 24 | Copper Pour Basics | [High-Speed, RF & Analog](skills/pcb-schematic/references/high-speed-rf-and-analog-constraints.md) | [Isolation & Ground Partition](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [Copper Pour & Acute Angles](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 25 | Copper Pour Strategy & Acute Angles | [Power, Ground & Thermal](skills/pcb-schematic/references/power-ground-and-thermal-constraints.md) | [Stackup & Reference Planes](skills/pcb-placement/references/stackup-and-reference-planes.md) | [Copper Pour & Acute Angles](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 26 | Copper Island Mitigation | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [Copper Pour & Acute Angles](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 27 | Tombstoning Prevention | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [Package & Fanout Prep](skills/pcb-placement/references/package-dfm-and-fanout-prep.md) | [Copper Pour & Acute Angles](skills/pcb-routing/references/copper-pour-islands-and-acute-angles.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 28 | Teardrop Design | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [Finishing & Silkscreen](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 29 | Via Tenting & Opening | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | — | [Finishing & Silkscreen](skills/pcb-routing/references/finishing-teardrops-soldermask-and-silkscreen.md) | [Manufacturing & Tape-out](skills/pcb-review/references/manufacturing-and-tapeout-checklist.md) |
| 30 | Safety Spacing & DFM | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [Stackup & Reference Planes](skills/pcb-placement/references/stackup-and-reference-planes.md) | [Routing & Net Rules](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [Safety Spacing & DFM](skills/pcb-review/references/safety-spacing-and-dfm-baseline.md) |
| 31 | HV Creepage & Clearance | [Safety & DFM Pre-constraints](skills/pcb-schematic/references/safety-and-dfm-preconstraints.md) | [Isolation & Ground Partition](skills/pcb-placement/references/isolation-and-ground-partitioning.md) | [Routing & Net Rules](skills/pcb-routing/references/routing-fundamentals-and-net-rules.md) | [HV Creepage & Clearance](skills/pcb-review/references/high-voltage-creepage-and-clearance.md) |

## Acknowledgements

- Special thanks to **JLCPCB (JLC / 嘉立创)** for its long-standing commitment to hardware engineering education, open PCB layout/routing guides, DFM manufacturing capabilities, and the open-source hardware community.
- All Agent Skills in this repository were **distilled with AI** by studying public engineering references, DFM guidelines, and universal industry standards (IPC-2152, IPC-2221A, IEC 60664-1, IEC 62368-1), removing EDA-tool-specific and vendor-specific details to form a clean, platform-agnostic rule set.

## Contributing

- Follow Conventional Commits: `chore: ...`, `feat(skill): ...`, `refactor(skills): ...`, `docs: ...`.
- Place additions or edits into the appropriate lifecycle stage module (`pcb-schematic`, `pcb-placement`, `pcb-routing`, or `pcb-review`), keep the Progressive Disclosure structure, keep rules platform-agnostic, and avoid cross-skill `../` relative links inside any Skill directory.

## Disclaimer

This repository serves as a general hardware and PCB engineering reference. For final production designs — especially regulatory safety compliance (HV creepage/clearance, automotive, or medical certifications), controlled impedance stackups, and thermal/ampacity limits — always verify against your target PCB manufacturer's process capabilities, simulations, and physical measurements.
