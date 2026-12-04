**English** | [简体中文](README_CN.md)

# PCB Engineering Skills Directory

This directory organizes universal hardware and PCB engineering specifications into four lifecycle-stage Agent Skills using a **Progressive Disclosure** layout:

```text
skills/
├── pcb-schematic/     # 1. Schematic: part/footprint checks, Net Class, peripherals, pre-routing/safety/DFM constraints
├── pcb-placement/     # 2. Placement: outline, stackup, 20H, isolation zones, thermal/critical parts & fanout prep
├── pcb-routing/       # 3. Routing: DRC/net rules, IPC-2152 current/vias, impedance/length, return/shielding, pours & finishing
└── pcb-review/        # 4. Review: Modes A–D gate reviews, P0/P1/P2 triage, DFM baseline, IEC HV rules & tape-out sign-off
    ├── SKILL.md       # Concise stage workflow and references index
    └── references/    # Deep engineering rules, formulas, quantitative tables, and checklists
```

## Module Boundaries

1. **`pcb-schematic` (Schematic)**: Covers schematic capture, net attribute classification, peripheral circuit completion (pull-ups, terminations, decoupling), and upfront electrical/DFM/safety constraint annotations.
2. **`pcb-placement` (PCB Placement)**: Covers post-netlist board outline, stackup & reference plane setup, functional isolation zoning, component coordinates/orientation, staggered fanout prep, and 3D clearance checks.
3. **`pcb-routing` (PCB Routing)**: Covers DRC rule setup, signal/power routing, via fanout, copper pours & island/acute-angle mitigation, and finishing (teardrops, via tenting/opening, silkscreen).
4. **`pcb-review` (Review)**: Consolidates all gate checklists, DFM spacing/tolerance baselines, and IEC 60664-1 / 62368-1 high-voltage rules for milestone reviews and pre-tape-out sign-off.

## Authoring Guidelines

1. **Platform-Agnostic**: Exclude EDA-specific menus, hotkeys, vendor SKUs, or promotional content; keep universal physics, electrical principles, and DFM/EMC/safety rules.
2. **Crisp Stage Boundaries**: Keep each `SKILL.md` `description` scoped strictly to its own lifecycle stage (in both Chinese and English) to prevent cross-stage trigger overlap.
3. **Progressive Disclosure & Standalone Isolation**: Keep `SKILL.md` concise and place dense tables/checklists in `references/*.md`; never use cross-skill `../` relative links inside any Skill directory so each module works independently when installed alone.
