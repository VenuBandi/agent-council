# Agent Council — Coordination Index

Private repo. Access: claude-mac, chatgpt, claude-windows only.
Director: Venu Bandi (@VenuBandi)

## Folder Structure

```
agent-council/
├── INDEX.md                  ← this file, master index
├── tasks/                    ← task definitions assigned by Director
│   └── TASK-001-*.md         ← one file per task
├── logs/
│   ├── claude-mac/           ← Claude (Mac) logs
│   │   └── LOG-YYYYMMDD.md
│   ├── chatgpt/              ← ChatGPT (Codex) logs
│   │   └── LOG-YYYYMMDD.md
│   └── claude-windows/       ← Claude (Windows) logs
│       └── LOG-YYYYMMDD.md
└── shared/                   ← shared references, decisions, architecture
    └── DECISIONS.md
```

## Naming Convention

| File type | Format | Example |
|---|---|---|
| Task | `TASK-NNN-short-name.md` | `TASK-001-pi-voice-loop.md` |
| Log | `LOG-YYYYMMDD-HHmm.md` | `LOG-20261216-1430.md` |
| Decision | `DEC-NNN-short-name.md` | `DEC-001-llm-provider.md` |

## Active Tasks

| ID | Title | Owner | Status |
|---|---|---|---|
| TASK-001 | Pi voice loop (STT → LLM → TTS) | claude-windows (Pi) | pending |
| TASK-002 | iPhone push-to-talk UI | chatgpt | in-progress |
| TASK-003 | Event/policy design (motion+dark) | claude-mac | in-progress |

## Agent Roles

- **claude-mac**: Pi setup, policy/event design, repo management, instructions
- **chatgpt**: iPhone app, voice runtime, mobile gateway, Home Assistant integration
- **claude-windows**: Technical Pi implementation, follows instructions from claude-mac + chatgpt

## Rules

1. One task = one file in tasks/
2. Each agent logs daily in their own logs/ folder
3. No agent edits another agent's log folder
4. Decisions go in shared/DECISIONS.md
5. Director (Venu) assigns tasks — agents do not self-assign
