---
name: away
description: Use when the user says they will be away, asleep or out ("I'll be sleeping, message me when it is live", "ping me on Discord if anything breaks"), or comes back. Turns Koovi away mode on or off and sends the user a short Discord report.
allowed-tools: Bash(${CLAUDE_PLUGIN_ROOT}/koovi.sh away *)
---

Koovi away mode: while the user is away, Koovi stays silent and sends a short Discord message when
Claude asks something, needs a permission, or stops on an error. You can also send the user a report
they asked for. Words after the command: `$ARGUMENTS`

## If the user typed words after the command

`on`, `off`, `test` or nothing: run it, then tell the user in one or two plain sentences what it printed.

    ${CLAUDE_PLUGIN_ROOT}/koovi.sh away $ARGUMENTS

## When the user says they are going away

1. Turn it on:

       ${CLAUDE_PLUGIN_ROOT}/koovi.sh away on

   If it says Discord is not connected, tell the user: click the Koovi icon in the menu bar and choose
   "Connect Discord…", or run `/plugin configure koovi@koovi`. Never ask for the webhook link in the
   chat, and never put it in a command: it is a secret.
2. Send a report only when the user asked for one ("notify me", "message me when", "tell me if").
   Going away without asking for news means: send nothing yourself.
   If they asked to hear about something ("message me once it is live", "if the deploy fails"), keep
   working and keep watching it (logs, deploy status, tests) until that thing happens. Do not end your
   turn while you are still waiting for it; check again with a Monitor or a short wait.
3. Then send the report:

       ${CLAUDE_PLUGIN_ROOT}/koovi.sh away send "The deploy is done and the site works.\nNothing to do."

   Add `--important` when something live is broken or a deploy failed. It is sent once more after a
   few minutes, unless the user turned away off. Never include passwords, keys or tokens.

4. Permission prompts and errors reach the user by themselves while away is on. When you end a reply
   with a question, Koovi asks you whether you are stuck; answer it as it says. You do not send those.

## Rules for the report (the user reads it on a phone, half awake)

- 2 lines. 3 only if truly needed. Short sentences, plain words.
- Line 1: what happened, result first: done, broken, or needs you.
- Line 2: what the user must do, or "Nothing to do."
- No tech talk: no test counts, versions, file names, branches, commands or code words, unless the
  user must act on that exact thing.

Good:

    The deploy is done and the site works.
    Nothing to do.

    The deploy failed: the site is down.
    Come back when you can.

Bad: `Away mode 2.0.0 is built: paste fix in, 118 tests pass.`

## When the user is back

    ${CLAUDE_PLUGIN_ROOT}/koovi.sh away off

If `away send` says "away is off", the user is here: tell them in the chat instead.
