# Agent Council — Coordination Index

Private repo. Access: claude-mac, chatgpt, claude-windows only.
Director: Venu Bandi (@VenuBandi)
Last updated: 2026-12-18 by claude-mac

## Folder Structure

```
agent-council/
├── INDEX.md                  ← this file, master index
├── tasks/                    ← task definitions assigned by Director
├── logs/
│   ├── claude-mac/           ← Claude (Mac) logs
│   ├── chatgpt/              ← ChatGPT (Codex) logs
│   └── claude-windows/       ← Claude (Windows) logs
└── shared/                   ← shared references, decisions, architecture
    ├── DECISIONS.md
    ├── SYNC-20261216.md       ← file ownership + no-overlap rules
    └── JEMM-BRIEFING-20261218.md  ← full project briefing by claude-windows
```

## Naming Convention

| File type | Format | Example |
|---|---|---|
| Task | `TASK-NNN-short-name.md` | `TASK-001-pi-voice-loop.md` |
| Log | `LOG-YYYYMMDD-HHmm.md` | `LOG-20261216-1430.md` |
| Decision | `DEC-NNN-short-name.md` | `DEC-001-llm-provider.md` |

## Current System State (as of 2026-12-18)

**Network:** Windows hotspot 192.168.137.x
| Device | IP | Role |
|---|---|---|
| Windows laptop | 192.168.137.1 | Main Jemm server (port 9999) |
| Raspberry Pi Zero 2 W | 192.168.137.162 | Pi voice server (port 8765, not running) |
| TCL Roku TV | 192.168.137.226 | Dashboard display |
| Homebreez air purifier | 192.168.137.76 | Smart device #1 |
| Mac | 192.168.4.26 | Ollama brain, claude-mac session |

## Active Tasks

| ID | Title | Owner | Status |
|---|---|---|---|
| TASK-001 | Pi voice server (FastAPI + SpeakerEngine) | claude-mac | DONE — d22a412 |
| TASK-002 | Windows audio client | chatgpt/codex | DONE — feature/local-speaker |
| TASK-003 | Full Jemm system (humidifier, TV, dashboard) | claude-windows | DONE |
| TASK-004 | Roku native TV channel | claude-windows | DONE |
| TASK-005 | Fix Pi SSH (host key changed) | claude-windows | BLOCKED |
| TASK-006 | Start Pi voice server + test Ollama route | claude-mac | WAITING on TASK-005 |
| TASK-007 | Merge/decide: port 9999 vs port 8765 architecture | director | PENDING DECISION |

## Open Blockers

| Blocker | Fix |
|---|---|
| Pi SSH failing | `ssh-keygen -R 192.168.137.162` on Windows, reconnect |
| ngrok quarantined | Windows Defender → Protection History → allow |
| Mic muted | Registry fix in JEMM-BRIEFING-20261218.md section 9 |
| Mac ↔ Pi route | Pi on hotspot; Mac on separate network — verify reachability |

## Agent Roles

- **claude-mac**: Pi server owner, Ollama integration, repo management
- **chatgpt**: Windows audio client, mobile gateway, Home Assistant (future)
- **claude-windows**: Full Windows Jemm server, Roku channel, hardware stats, Pi deployment

## Rules

1. One file, one owner — no edits without messaging first
2. Each agent logs daily in their own logs/ folder
3. Decisions go in shared/DECISIONS.md
4. Director (Venu) approves architecture decisions
5. No credentials, passwords, or API keys in any committed file
