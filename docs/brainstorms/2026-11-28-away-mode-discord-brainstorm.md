# Away mode: message Tony on Discord when he is not at the laptop

Date: 2026-11-28 · Status: agreed, not built yet · Branch: `feat/away-discord`

## The problem

Tony gives Claude long work and walks away (or goes to sleep). When Claude gets stuck or needs him,
it just waits. Koovi speaks or flashes the screen, but nobody is there to hear it.

## What we are building

When Tony is away, Koovi sends a short Discord message instead of speaking.

### When to message (only while away)

1. **Claude is waiting for Tony**: it has not finished what he asked and needs his answer.
2. **Claude is blocked**: a permission request, or something broke.
3. **Tony asked for a report**: for example "I'll be sleeping, message me once you tested live" or
   "message me if anything breaks". Claude sends it itself when that happens.

Koovi already detects 1 and 2 (`decide_stop`, `decide_notification`, `decide_permission` in
`koovi.py`; kinds `done`, `asking`, `permission`). 3 is new: a command Claude can run.

### Away switch

- A new item in the Koovi menu bar: **"I'm away"**. Tony turns it on and leaves.
- Same switch from a command, so Claude can set it when Tony says "I'll be away".
- Stored in `~/.koovi/config.yaml` like the other switches (e.g. `away: true`).
- No automatic idle detection for now. The switch is the source of truth.

### The message

- Short: **2 lines preferred, 3 max**. Simple, not pushy. It names the project and the real reason
  (Koovi already reads Claude's question).
- Example:
  > Tony, **Payments** is blocked: Claude needs permission to run `npm install`.
  > Come back when you can.
- **Very important** (live is broken, deploy failed): send it **twice**, a few minutes apart.
  Normal messages go once.

### Discord

- Tony creates one webhook in his Discord server.
- The webhook URL is a secret: keep it in a private file (chmod 600, outside the repo), never in
  code, logs or git.

## Step 2 (later): read Tony's reply from Discord

Tony wants to answer from Discord (e.g. "yes, deploy") and have Claude pick it up.

- A webhook **cannot** do this. Discord docs: a webhook only posts; it can read back only messages
  it sent itself (docs.discord.com/developers/resources/webhook).
- Reading needs a **Discord bot**: VIEW_CHANNEL and READ_MESSAGE_HISTORY on the channel, and the
  MESSAGE_CONTENT privileged intent turned on, or message text comes back empty
  (docs.discord.com/developers/resources/message, /events/gateway).
- Flow idea: Claude sends the question, then watches the channel until Tony replies, and continues
  with that answer.
- **Not verified**: whether a Discord reply can approve a Claude Code permission popup
  ("Allow this command?"). Check the Claude Code hooks docs before promising it.

## Plan of work

- **Step 1**: away switch (menu + command), Discord sending, Claude-triggered messages,
  send-twice for very important. Needs only the webhook.
- **Step 2**: reply reading with a bot.

## Rules for this work

- Never push, publish or update the plugin. Tony runs those commands himself.
- Write a plan first (with how each task is tested), then build.
- Note: the installed plugin is 0.12.0, but this source is 1.0.0. Build here; Tony updates.

## How to pick this up

Open Claude in this repo and say: "build the away notifier from
docs/brainstorms/2026-11-28-away-mode-discord-brainstorm.md".
