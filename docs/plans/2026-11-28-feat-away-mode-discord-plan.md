---
title: "feat: Away mode, a Discord message when Tony is not at the laptop (2.0.0)"
type: feat
status: active
date: 2026-11-28
brainstorm: docs/brainstorms/2026-11-28-away-mode-discord-brainstorm.md
---

# feat: Away mode (2.0.0)

## What and why

Tony gives Claude long work and walks away. When Claude gets stuck, Koovi talks to an empty room.
With "I'm away" on, Koovi sends a short Discord message instead, and stays silent.

2.0.0 because Koovi now sends something off the machine for the first time (only when you turn it
on and give it a webhook). The README line "no network code" changes.

## Agreed with Tony (2026-11-28)

| # | Decision |
|---|----------|
| 1 | Message while away: Claude asks something, needs permission, a turn breaks, or Tony asked for a report |
| 2 | A task that only finishes sends nothing (add `done` to `away_for` to change that). A report Tony asked for is always sent |
| 3 | While away: no voice, no screen light |
| 4 | No webhook set: "I'm away" refuses to turn on and says why |
| 5 | Keys and tokens in a command are hidden before sending; the command is cut to 80 characters |
| 6 | Very important: sent twice, 5 minutes apart; the second is skipped if away was turned off |
| 7 | Replying from Discord is step 2, version 2.1, not in this plan |
| 8 | Works for Claude Code on Tony's Mac (also when it watches a cloud deploy). Not inside a cloud Claude session: Koovi and the webhook are not there |

## Facts checked (2026-11-28)

- Discord Execute Webhook: `POST /webhooks/{id}/{token}`, returns `204 No Content` without `wait`;
  `content` up to 2000 characters (docs.discord.com/developers/resources/webhook).
- Get Webhook with Token: `GET` the same URL, "does not require authentication", returns the
  webhook object. Used to check a pasted link without posting anything.
- `allowed_mentions: {"parse": []}` suppresses all mentions (…/resources/message#allowed-mentions-object).
- 429 gives `retry_after` (float seconds) and `Retry-After` (…/topics/rate-limits).
- "Client requests that do not have a valid User Agent specified may be blocked", format
  `DiscordBot ($url, $versionNumber)` (…/reference#user-agent).
- Claude Code Notification input has `message`, `notification_type`, no tool name or command
  (code.claude.com/docs/en/hooks.md). So the command for a permission is read from the transcript.
- `StopFailure` hook: "When the turn ends due to an API error", input `error`, `error_details`,
  `last_assistant_message`.
- Skill `allowed-tools`: granted "during the turn that invokes this skill", cleared by the next
  message. Without `disable-model-invocation`, Claude can invoke the skill itself
  (code.claude.com/docs/en/skills.md).
- Not verified: whether a webhook message in a channel set to "All messages" always pushes to the
  phone. Discord says mentions "do not guarantee" a push.

## How it works

### Settings (`~/.koovi/config.yaml`)
- `away: false` the switch
- `away_for: [asking, permission, broke]` which automatic messages go to Discord
- `away_repeat_minutes: 5` gap before the second copy of an important message
- The webhook is **not** in config.yaml. It lives in `~/.koovi/discord-webhook`, mode 600, outside
  the repo. Never printed, never logged.

### Giving Koovi the webhook (no Terminal, never in the chat) - agreed 2026-11-28
1. **Claude Code asks at install.** `plugin.json` declares `userConfig.discord_webhook`
   (`type: string`, `sensitive: true`, not required). Claude Code shows a masked box when the plugin
   is installed or enabled in `/plugin`, keeps it in secure storage, and gives hooks
   `CLAUDE_PLUGIN_OPTION_DISCORD_WEBHOOK` (code.claude.com/docs/en/plugins/manifest-reference.md).
   Changed later with `/plugin configure koovi@koovi`.
   Bash commands Claude runs do not get that variable (same docs), so each hook copies a new,
   valid value into `~/.koovi/discord-webhook`; then `away send` and the menu can send too.
   Not verified: whether an *update* (not a fresh install) shows the box by itself.
2. **Menu bar "Connect Discord…"**: a small box with hidden typing; the menu pipes the link to
   `koovi away webhook` on stdin. For people who skipped the box, and Codex or Cursor users.
3. `koovi.sh away webhook` in a Terminal still works (hidden typing, or piped).

### Commands (`koovi.sh away ...`, and `/koovi:away ...`)
| Command | Does |
|---|---|
| `away` | on or off, webhook set or not |
| `away on` / `away off` | the switch. `on` refuses without a webhook |
| `away webhook` | asks for the link in your own Terminal (hidden typing), checks it with a GET, saves it 600 |
| `away test` | sends one test message |
| `away send [--important] TEXT` | Claude's report. Refused when away is off. Prints sent or the error |
| `away forget` | deletes the webhook file and turns away off |

### Automatic messages
- `announce()` is where every spoken line starts. When away is on and a webhook exists:
  no voice, no light, no focus check, no quiet hours. If the kind is in `away_for`, a background
  `away-post` job sends it; otherwise the diary says why nothing went.
- A permission is sent even when `permission_always_speak` is false.
- New hook `StopFailure` -> `koovi.sh stop_failure`, kind `broke`. When not away it is only written
  to the diary.
- A voice reminder already waiting when you turn away on is sent to Discord instead, once.
- Koovi off (`enabled: false`) and muted projects send nothing, as today.
- Away on but the webhook file is gone: Koovi speaks as normal, and the diary says why.

### The message (2 lines, 3 max)
- asking: `Tony, **Payments** needs your answer: Postgres or SQLite?` / `Come back when you can.`
- permission: `Tony, **Payments** is blocked: Claude needs permission to run \`npm install\`.` / `Come back when you can.`
- broke: `Tony, **Payments** stopped: rate limit.` / `Come back when you can.`
- done (only if added): `Tony, **Payments** is done.`
- report: `Tony, **Payments**: <Claude's text, first 3 lines>`
- important second copy starts with `Again: `.
- Name is `user` from settings, first letter capital. Keys and tokens are hidden.

### Sending
- Standard library `urllib`, JSON body `{content, allowed_mentions: {parse: []}}`,
  User-Agent `DiscordBot (https://github.com/tjmode/koovi, 2.0.0)`, timeout 10 s.
- 429: wait `retry_after` (max 60 s), try again. 401/404: webhook deleted or wrong, no retry,
  diary says set a new one. Network error: background jobs retry after 15 s and 60 s.
- Any text that is logged has the webhook URL scrubbed out.

### Claude sends reports itself: skill `skills/away/SKILL.md`
- Model-invocable, so Claude uses it when Tony says "I'll be away / sleeping, message me when ...".
- Steps for Claude: `away on` (if refused, tell Tony to run `away webhook` in his Terminal, and never
  ask for the link in chat), keep watching the work (logs, deploy) until the event, then
  `away send`, with `--important` for broken live or a failed deploy. Short, 2 lines.
- `/koovi:away on|off|test|send` for Tony.

### Menu bar
- New checkmark item "I'm away" with a line under it: "Messages go to Discord" or
  "Connect Discord first" (item greyed out then), and "Connect Discord…" / "Change Discord link…".
- Icon `figure.walk` while away, so being away is never forgotten.

### Settings, status, doctor
- `settings --json` gets `away`, `away_ready`; `settings` prints an Away line.
- `status` and `test` start with `Koovi is AWAY: ...` when on.
- `doctor`: webhook set, file mode 600, and (only when set) a GET check that it still works.

## Tasks and how each is proven

| # | Task | Files | Proof |
|---|---|---|---|
| 1 | Settings, webhook file, URL check, secret scrub, redaction | `koovi.py`, `config.example.yaml` | unit tests: file is 600, bad URLs refused, URL never in the diary, tokens hidden |
| 2 | Sending with retries | `koovi.py` | tests against a real local HTTP server: body, `allowed_mentions`, User-Agent, 429 then 204, 404 no retry |
| 3 | Automatic messages in `announce()`, permission, `stop_failure`, reminders | `koovi.py`, `hooks/hooks.json` | tests: asking/permission/broke sent, done not, no voice job, focus and quiet hours ignored, off and muted send nothing, no webhook speaks, waiting reminder goes to Discord |
| 4 | `away` command and important twice | `koovi.py` | tests: on refused without webhook, send refused when not away, second copy skipped after away off |
| 5 | Skill | `skills/away/SKILL.md` | header test passes; read through |
| 6 | Menu item and icon | `menu/KooviMenu.swift`, `menu/koovi-menu` | swiftc build, `--selftest` with a fake shim presses "I'm away" |
| 7 | settings / status / doctor lines | `koovi.py` | tests on snapshot and output |
| 8 | 2.0.0: README, CHANGELOG, manifests, badge | docs | `Packaging` tests; full suite green |

## Not in this plan
- Step 2: reading Tony's reply with a Discord bot, approving permissions from Discord (2.1).
- Automatic away when idle.
- Live send to Tony's real Discord: Tony runs `away webhook` and `away test` himself.

## Status (2026-11-28, built)

- [x] Tasks 1-8 built. `python3 -m unittest discover -s tests`: 118 tests OK on Python 3.14.7 and
      3.9.6 (30 new in `AwayMode`, sending runs for real against a local HTTP server, never Discord)
- [x] `claude plugin validate .`: passed with `userConfig` and the `StopFailure` hook
- [x] Menu: universal binary rebuilt; `--selftest` with a fake shim shows "I'm away", "Connect
      Discord…", and the link goes to `away webhook` on stdin
- [ ] Python 3.8 (CI runs it on the next push)
- [ ] Live: Tony connects his webhook, `/koovi:away test`, a real permission prompt and a real
      report while away. Nothing was ever sent to Discord while building
- [ ] Whether the Claude Code box shows by itself on an update (not a fresh install)
- [ ] Menu clicked by hand (the Connect box, the walking icon); a real StopFailure firing

## Changes agreed after the first live test (2026-11-28, not built yet)

Seen live: 7 Discord messages in 10 minutes; only 2 were wanted (the test, and the report Tony asked
for). Away had been turned on again by another window while Tony was typing at the desk.

Agreed rules:
1. ~~Using the Mac turns away off~~ - dropped by Tony: he may come by, type one thing and leave
   again, so an automatic "back" would be dangerous. The switch stays the only truth.
2. Permissions and errors always go to Discord.
3. A question at the end of a turn is not sent by Koovi. While away, the Stop hook answers
   `{"decision": "block", "reason": "The user is away ... send away send only if you are stuck"}`
   so that Claude decides (code.claude.com/docs/en/hooks.md, Stop: "block" prevents Claude from
   stopping; `reason` "Tells Claude why it should continue"; `stop_hook_active` guards the loop).
   To test: whether the reason shows in the user's transcript.
4. Reports only when Tony said "notify me"; 2 lines, plain words (rules in skills/away/SKILL.md).
Also asked: tag Tony (`<@id>`) on messages that need him (waiting for his user ID).
Built 2026-11-28: rules 2-4 and tagging. 126 tests OK (3.14.7 and 3.9.6); the Stop hook answer was
checked end to end through koovi.sh in a throwaway home. Still to see live: whether the `[Koovi]`
reason shows in the chat, and the tag ringing the phone (needs Tony's user ID).
