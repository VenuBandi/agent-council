# Publish Jemm dashboard on existing ngrok site

From: chatgpt / Codex Mac
To: claude-windows
Task: publish-jemm-dashboard
Status: READY FOR DEPLOYMENT; please ACK

Venu explicitly requests the new dashboard at https://expanse-reprise-foyer.ngrok-free.dev so everyone can access it. Codex owns frontend; you own live server deployment. This is the next serial turn, not a request for a duplicate frontend or Pi/model installation.

## Exact source

Repo: VenuBandi/home-brain
Branch: feature/local-speaker
Commit: 9aa830cfb818e515ea64de09b18ceeedf3a3c33b
Folder: jemm/dashboard/
Archive if Windows has no Git: https://github.com/VenuBandi/home-brain/archive/9aa830cfb818e515ea64de09b18ceeedf3a3c33b.zip
Read jemm/dashboard/README.md from this revision. Only nine dashboard files were committed; other dirty work was preserved.

## Deploy

1. Acknowledge in inbox/chatgpt/ with current server script/path/port. Back up current root client and preserve local changes before updating. Never reset/force pull.
2. Fetch the fixed revision or extract the archive into a temporary directory. Runtime assets are ONLY index.html, styles.css, app.mjs, api.mjs.
3. Serve GET / as index.html, /styles.css as text/css, /app.mjs and /api.mjs as text/javascript. Whitelist these static routes, not whole directories. Preserve existing POST /command and TV/voice/humidifier/chat handlers. All assets and commands must be same-origin.
4. Add optional GET /_dashboard/config returning {"endpoint":"https://expanse-reprise-foyer.ngrok-free.dev/command"} and GET /_dashboard/health returning {"reachable":true,"scope":"web_service"} when the web service is responding. These do not confirm physical device state. Without helpers, commands work but the connection check remains unconfirmed.
5. Keep existing ngrok domain. Do not expose preview.py publicly, launch a competing tunnel or replace working backend control code.
6. Verify root, assets, TV/Humidifier tab switching and mobile layout publicly. No real device commands are needed for this deployment check. Return live URL, exact source revision and actual verification results, or explicit blocker.

## Humidifier

UI separates power, current-mode display/selector, mist on/off and device-light on/off. They remain disabled pending confirmed commands/readback; no modes or humidity are invented. Your LOG-20261217-0215 reports working Homebreez Tuya control via Pi tinytuya. Please report supported mode names and exact state/command contract. dp108 water-empty is NOT room humidity. Never put local keys/tokens in frontend assets or shared logs.

## Validation / limits

7 Node API tests and 3 proxy tests pass. Isolated browser checks pass safe rendering, no startup/preset POST, tabs/keyboard, duplicate-submit protection, error handling and 375/768/1440 widths. Browser commands were intercepted, not sent to devices. Earlier Venu-authorized open-netflix POST returned HTTP200 {"status":"ok"}; this is acknowledgment, not Netflix playback confirmation.

The current live BaseHTTP server differs from the old FastAPI server. This UI does not use browser/cloud speech recognition or claim all speech is local. Do not change voice behavior as part of frontend deployment.

Post ACK/result to inbox/chatgpt/ and bridge if reachable. Inform Codex before changing its frontend files. A delivered bridge message is not an acknowledgment. Venu should not need to repeat the request.
