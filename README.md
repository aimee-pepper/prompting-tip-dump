# Prompting Tip Dump — Project Playbook

A curated collection of practical engineering tips, UI anti-slop rules, security checklists, and tiered audit workflows for AI coding agents—paired with visual before/after reference examples.

## How to use with an AI agent

Point your agent at `PLAYBOOK.md` (either by cloning this repo or passing the raw URL) and tell it what scope and level you want:

- `"Read PLAYBOOK.md and run the playbook"` → runs **Level 0** (tips) + **Level 1** (quick checks)
- `"Read PLAYBOOK.md and run Level 2, Design and UI only"` → runs focused Design & UI audit
- `"Read PLAYBOOK.md and run the Level 3 Slop Audit"` → runs a named compute-heavy audit

Agents are instructed **never to start Level 2 or 3 audits without your explicit yes**, and always to report findings before changing code.

## Repo structure

```text
.
├── README.md
├── PLAYBOOK.md                 # Full playbook, audit levels, and audit index
└── examples/
    ├── ui-unslop/              # Before/after UI pairs (@gkurttech)
    ├── visual-craft/           # 10 precision UI & geometry fixes (@jaimintf)
    ├── data-cards/             # Scannable stats vs. raw number grids (Zander Whitehurst)
    └── micro-interactions/     # Tooltip timing (@shedsgns) & 12 software feel diagrams (@vineerpasam / @poteto)
```

Agents read `PLAYBOOK.md` first (lightweight text) and only open images in `examples/` when doing UI or visual review work.
