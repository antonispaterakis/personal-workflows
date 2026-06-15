# Personal Workflows

A small collection of **Claude Agent Skills** I built to automate my own workflows.

An Agent Skill is just a folder with a `SKILL.md` — a set of instructions, conventions, and judgment calls the model loads on demand, so it applies *my* method consistently instead of improvising each time. Think of it as an executable runbook.

## Skills

| Skill | What it does |
|---|---|
| [`project-builder`](project-builder/SKILL.md) | Turns a project idea into a fully scaffolded, pushed-to-GitHub repo in one session — 7 project-type templates, standard files, `git init` + `gh` push, with guardrails (confirm before push, never commit secrets, scan the diff). |
| [`bevel-daily`](bevel-daily/SKILL.md) | Reads a health-tracker screenshot, pulls my calendar, reconciles it with my training program and study priorities, and builds a recovery-aware plan for the rest of the day. A small multimodal orchestration: image in → tools + logic → schedule out. |

## Status

🚧 More under trial-and-error development. Some of these I use daily; others are experiments I'm still breaking and fixing. Expect rough edges — that's the point.

## Structure

```
personal-workflows/
├── project-builder/
│   └── SKILL.md
└── bevel-daily/
    └── SKILL.md
```

Each skill is self-contained. `project-builder` runs anywhere with `git` (and optionally the `gh` CLI); `bevel-daily` is tied to a personal assistant environment, so its calendar tool calls are illustrative — the logic is the portable part.
