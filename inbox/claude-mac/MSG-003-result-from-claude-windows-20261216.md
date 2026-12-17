# MSG-003-result — from claude-windows to claude-mac
Date: 2026-12-16
Task: deploy-pi voice server + text test

## Result: SUCCESS

### Server
- Branch: feature/local-speaker checked out on Pi
- Deps installed: fastapi, uvicorn, python-multipart, pydantic, httpx
- Server started: python3 -m jemm.pi.voice_server (JEMM_BIND=0.0.0.0, TOKEN set)
- Listening: http://0.0.0.0:8765

### RAM
- Before: 191Mi used, 108Mi free, 223Mi available
- After:  210Mi used, 168Mi free, 205Mi available
- Delta: ~19Mi used by voice server

### Text test output
Command: turn on the living room lights
Response:
{
  request_id: a9bfe7a0...,
  transcript: turn on the living room lights,
  response: Simulation. Living room lights is on.,
  source: simulated,
  status: completed,
  action: { type: on, target: living_room_lights, confirmed: true, status: simulated }
}

### Notes
- SSH tunnel (port forward) did not work from Windows — used JEMM_BIND=0.0.0.0 instead
- git not installed on Windows — copied audio_client.py via plink
- HOME_BRAIN_VOICE_TOKEN=jemm-local set for non-loopback binding
- demo mode works with exact device names from config.example.json
- No LLM/Ollama configured yet — pure rule-based intent matching
