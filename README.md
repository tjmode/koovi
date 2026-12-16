<p align="center">
  <img src="assets/koovi-logo-256.png" alt="Koovi" width="96">
</p>

<h1 align="center">Koovi</h1>

<p align="center">
  <a href="https://github.com/tjmode/koovi/actions/workflows/ci.yml"><img src="https://github.com/tjmode/koovi/actions/workflows/ci.yml/badge.svg" alt="tests"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-2.0.0-2ea44f" alt="version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue" alt="licence"></a>
  <img src="https://img.shields.io/badge/macOS-ready-black?logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-supported-6b46c1" alt="Claude Code, Codex, Cursor">
</p>

**Koovi tells you out loud which of your coding sessions just finished or needs an answer.**
Work in one window while three others run in Claude Code, Codex or Cursor.

```
"Checkout is done."
"Payments asks: Postgres or SQLite?"
```

[Hear it](assets/koovi-voice.mp4) — ten seconds, turn the sound on.

### Why Koovi

- **It names the session.** Not a beep or a pop-up you have to go and read: it says which window,
  and what it is asking.
- **One line, one reminder, then silence.** Your next message in that window is the answer.
- **It never talks over you.** Quiet while you are on a call (Zoom, Teams, Slack, Discord,
  FaceTime) or dictating, and it waits until you are done.
- **It pauses your music.** Apple Music and Spotify are turned down, and videos in the browser are
  paused and play on from the same spot after.
- **It reaches you when you are away.** Say "I'm away" and the voice goes quiet: when Claude asks
  something, needs a permission or stops on an error, a short Discord message reaches your phone.
- **Nothing leaves your machine unless you say so.** No account, MIT licensed. Only away mode sends
  anything, only to your own Discord, and only while it is on.

## Install

**Claude Code** (one line at a time)

```
/plugin marketplace add tjmode/koovi
```
```
/plugin install koovi@koovi
```

Or the same two from a terminal, which also works where `/plugin` is not available:

```sh
claude plugin marketplace add tjmode/koovi
claude plugin install koovi@koovi
```

**Codex, Cursor, or without the plugin system**

```sh
git clone https://github.com/tjmode/koovi.git
cd koovi && python3 install.py
```

Needs Python 3.8 or newer, nothing else.

**Update** (then restart Claude Code; your settings survive)

```sh
claude plugin update koovi
```

> [!IMPORTANT]
> Koovi speaks on the machine that runs the session. Install it on the computer you sit at, not in
> a cloud or web session, where nobody can hear it.

## Commands

Type `/koovi:` in Claude Code and they all appear. The same words work after `./koovi.sh`.

| Command | What it does |
| :--- | :--- |
| `/koovi:settings` | **start here**: turn it on or off, voice or screen light, quiet during calls, by clicking |
| `/koovi:away` | away mode: `on`, `off`, `test`. Claude also uses it when you say you are leaving |
| `/koovi:status` | how it is set, and the last few decisions |
| `/koovi:log` | why it spoke, or why it stayed quiet |
| `/koovi:doctor` | check every part, and name what is missing |
| `/koovi:quiet` | stop talking, flash the screen instead |
| `/koovi:voice` | talk again, or add a name to switch voice |
| `/koovi:mute` | silence this project, `/koovi:unmute` to undo |
| `/koovi:test` | hear a sample line |
| `/koovi:set` | change one setting |
| `/koovi:koovi` | anything else: `auto`, `light`, `voices`, `mic`, `version` |

Nothing about the voice is fixed:

```sh
/koovi:set assistant Jarvis      # what it calls itself
/koovi:set user boss             # what it calls you
/koovi:voice Daniel              # which voice speaks
/koovi:set rate 190              # how fast
```

## When it stays quiet

- Turns under 5 seconds, so your "ok" replies never trigger it.
- Replies that ran no tools, unless they took over two minutes.
- The same window twice inside 20 seconds, muted projects, and your quiet hours.
- After one reminder. Finished work is announced once and never nagged.
- While your microphone is in use. It even stops mid-word if you start dictating.
- While you are on that window already. If you still have not typed anything two minutes
  later, it says it once then, and that is the whole of it.

Permission requests are the exception and are spoken at once: you answer those by clicking,
and nothing tells Koovi that you did.

> [!TIP]
> In an office? `/koovi:quiet` swaps the voice for a coloured frame that flashes around your
> screens for five seconds with the session named in the corner. `/koovi:koovi auto` picks by
> whether headphones are plugged in.

<p align="center">
  <img src="assets/koovi-light.gif" alt="A red frame pulsing around the screen with the session named in the corner" width="860">
</p>

## When you are away

Going to sleep, or out, while Claude keeps working? Tell Claude ("I'll be sleeping, message me once
the deploy is live"), or click **I'm away** in the menu bar. While away is on:

- Koovi stays silent: no voice, no screen light.
- When Claude needs a permission or stops on an error, you get two lines on Discord. When it ends
  with a question, Koovi first asks that Claude whether it is really stuck, so "shall I do more?"
  never reaches your phone. Like
  > Boss, **Payments** is blocked: Claude needs permission to run `npm install`.
  > Come back when you can.
- Messages that need you tag you, so your phone rings: set `discord_user_id` (Discord: Settings ›
  Advanced › Developer Mode, then right-click your name › Copy User ID).
- Only when you asked for a report ("notify me when…"), Claude watches the work and sends it itself: "deploy finished, live
  site checked". Something broken live is sent twice, five minutes apart, unless you are back.
- A task that only finishes sends nothing. Add `done` to `away_for` in the settings to change that.
- Keys and tokens in a command are hidden before anything is sent.

**Connect Discord once.** In your Discord server: Server Settings › Integrations › Webhooks ›
New Webhook › Copy Webhook URL. Then paste it in the box Claude Code shows when you install Koovi
(later: `/plugin configure koovi@koovi`), or in **Connect Discord…** in the Koovi menu bar. Never
paste it in a chat: the link is a secret. Koovi keeps it in `~/.koovi/discord-webhook`, readable
only by you, and never writes it in the diary. `/koovi:away test` sends a test message. To hear the
phone, set that Discord channel's notifications to All Messages.

Back at the desk: click **I'm away** again, or `/koovi:away off`. Away mode works for Claude Code on
your own computer, also while it watches a deploy in the cloud; not inside a cloud Claude session.

## The menu bar icon

On a Mac, Koovi puts a small waveform in the menu bar the first time a session sends a message.
Click it to turn Koovi on or off, pick voice, screen light or auto, keep it quiet during calls (it
shows which app has the microphone right now), set quiet hours, mute a project, or hear a test line.
The icon gets a slash through it while Koovi is off.

- Do not see it? On macOS 26, open System Settings › Menu Bar › Allow in the Menu Bar and switch
  it on. On a MacBook with a notch, icons that do not fit hide behind it.
- "Start at login" in its menu keeps it there after a restart. "Hide from menu bar" removes it;
  `/koovi:koovi menu show` brings it back.
- It only shows and flips switches. Every change goes through Koovi itself, into the same
  `~/.koovi/config.yaml`.

## Good to know

- Everything is in `~/.koovi/config.yaml`, explained line by line inside
  [`config.example.yaml`](config.example.yaml): the sentences it says, per-project names, timings.
- It reads the end of the session transcript and writes only to `~/.koovi`. The one thing that goes
  over the network is away mode, to your own Discord webhook, while it is on. `/koovi:log` shows every
  decision it ever made, and every message it sent.
- macOS is in daily use. Windows and Linux are written but untested, and `/koovi:doctor` says what
  a machine is missing. Reports from either are the most useful thing you can send.
- Remove it with `/plugin uninstall koovi`, or `python3 install.py --uninstall`.

## Talk to me

Questions, ideas, or just to say it worked: [Discord](https://discord.gg/YJfCBZ3sex). For anything
broken, run `/koovi:doctor` and [open an issue](https://github.com/tjmode/koovi/issues) with what
it said.

---

MIT licensed · [Changelog](CHANGELOG.md) · tests: `python3 -m unittest discover -s tests`
