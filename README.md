# ReMynd for Claude Code & Codex

Your coding agent forgets everything between sessions. Your computer doesn't.

[ReMynd](https://remyndai.com) records your screen and reads the text off every frame. This wires
that into [Claude Code](https://claude.com/claude-code) and [Codex](https://openai.com/codex), so
your agent starts every session already knowing what you were working on, and **keeps knowing it as
you work**, not just at the moment the session opened.

```bash
bash <(curl -fsSL https://remyndai.com/claude/install.sh)
```

macOS, and nothing else to install. No jq, no Homebrew, no Python, no API key, no extra account.

---

## What changes

**Before.** You open Claude Code and re-explain the bug you've been chasing for an hour, the error
message you saw, the doc page you had open.

**After.** It already knows. Ask *"what was that error I hit before lunch?"* and it answers from what
was actually on your screen.

Two things get installed:

**Always-on context.** Every session opens with a digest of what you've been doing: apps, windows,
pages, and the verbatim text that was on screen. As you keep working, it's topped up: switch to Xcode
for two minutes, and your *next* prompt carries that. It never goes stale mid-session.

**The `/remynd` skill.** On-demand retrieval over your ReMynd screen history:

```
> what was I doing on Tuesday afternoon?
> find that Stripe webhook error from last week
> how much time did I actually spend in Slack this month?
```

---

## Any agent, not just coding ones

ReMynd also speaks [MCP](https://modelcontextprotocol.io), so assistants that never touch a terminal
can use your history too.

**Moments, shown.** Ask "what was that page I had open around 2pm" and the answer can be the
actual frame: the `show_moment` tool pulls the real pixels for a second of your history out of the
recording and returns them as an image, captioned with the app, window and exact time.
Recordings older than the current hour need the ReMynd app running. Frames are the raw screen and,
unlike text, they are not redacted.

In Claude Desktop the frames appear large, inline in the conversation: `show_moment` ships an
[MCP Apps](https://modelcontextprotocol.io/extensions/apps) view (`mcp/moment-viewer.html`) that lays
each frame out at the width of the chat, captioned, with click-to-enlarge. Clients without MCP Apps
still get the frames as ordinary image results. `tests/viewer-harness.cjs` renders the view in real
Chrome the way a host does (`NODE_PATH=<dir with playwright> node tests/viewer-harness.cjs <out> mcp/remynd-mcp`).

**Calls, heard.** ReMynd records and transcribes calls, and the MCP server reads the transcripts back:
`list_calls` (by day or look-back), `search_calls` (what was said, across every call) and
`call_transcript` (one call, diarized, paged for long meetings, or just the minutes you ask for).
`reconstruct_day` lists that day's calls at the top, because the screen history cannot hear.

Claude Desktop on Mac is wired up by the installer. Restart the app and ask it what you did
yesterday.

**Off-device agents** (ChatGPT, or an assistant that texts you) cannot reach a server on your
Mac, so they need a public HTTPS endpoint:

```bash
remynd-remote start     # prints a connector URL to paste in
remynd-remote rotate    # mint a new token; every old URL dies
remynd-remote stop
```

Paste the printed URL into ChatGPT under **Settings → Connectors → Add custom connector**.

> **ChatGPT custom connectors depend on your ChatGPT plan.** Check OpenAI's current plan details.
> The endpoint answers ChatGPT's connector contract (`search` and `fetch`).

The endpoint runs on your Mac and is published through a Cloudflare tunnel that `remynd-remote`
starts. ReMynd does not run a relay for it. Where your activity goes:

> Your activity goes to the agent you connect, and that agent's model provider receives what it
> reads under your account. With remote on, it also passes through the Cloudflare tunnel.

The connector URL is a key to your screen history: treat it like a password, and rotate it when you
are done.

## The `remynd` command

The same retrieval your agent uses, available to you directly:

```
remynd now                     what you're doing right now
remynd recent 60               digest of the last 60 minutes
remynd search "stripe webhook" full-text search everything you've seen
remynd day 2026-08-13          reconstruct a day
remynd apps 7                  where your time actually went
remynd text "13:30" "13:45"    verbatim screen text from a stretch of time
remynd status                  what's connected, and how fresh
```

`remynd search` gives you timestamps; feed one into `remynd text` to read everything that was on
screen around it. That's how you find the thing you half-remember.

---

## What gets sent, and what doesn't

Worth being precise about, because this is your screen.

**Everything ReMynd captured is in scope, including the text on your screen.** Not a summary of it:
the actual words. That's the point: an agent that only knows which apps you opened isn't much use.

**It goes to the agent you connect, as part of your own requests, and that agent's model provider
receives it under your account.** The database is read locally and never modified.

**Credential-shaped strings are stripped first.** API keys, tokens, `password=` lines, card numbers:
replaced with `<redacted>` before text is handed to your agent. It's on by default. Turn it off in
`~/.remynd-sync/config` if you'd rather send literally everything.

**What ReMynd never recorded can't appear.** Private and incognito windows are skipped by default in
supported browsers, and nothing is recorded while recording is paused.

**Your agent's own terminal is skipped.** ReMynd records the screen, and the screen includes Claude
Code itself. Feeding that back would have the assistant re-reading its own answers through OCR. It's
skipped by default (`exclude_agent_ui=0` to include it), and the digest says how many lines it left
out.

**You can carve out more.** ReMynd can already exclude apps and sites from capture (on Mac, site
rules need the browser extension). This plugin adds `sync_exclude`: app names and domains that are
recorded but never sent to your agent. It's empty by default.

**Turn it off any time**: set `enabled=0` in `~/.remynd-sync/config`, or remove it completely:

```bash
bash <(curl -fsSL https://remyndai.com/claude/install.sh) --uninstall
```

---

## Cost

An idle session costs **nothing**. If you haven't done anything since your last prompt, the hook
emits zero bytes.

When you have, you pay for what actually happened since your last prompt. There's a per-session
ceiling (`session_budget_pct` in the config). Past it, updates fall back to activity headlines, and
say so, once. The text is never lost; it's one `/remynd` call away.

All of it is tunable in `~/.remynd-sync/config`.

---

## Install options

```bash
bash <(curl -fsSL https://remyndai.com/claude/install.sh)          # detects what you have
bash <(curl -fsSL https://remyndai.com/claude/install.sh) --claude # Claude Code only
bash <(curl -fsSL https://remyndai.com/claude/install.sh) --codex  # Codex only
bash <(curl -fsSL https://remyndai.com/claude/install.sh) --all    # both
```

Re-running is safe. Your `settings.json` is backed up before it's touched, and restored if anything
goes wrong.

**As a Claude Code plugin**, if you'd rather have versioned updates:

```
/plugin marketplace add uda-eth/remynd-claude
/plugin install remynd@remynd
```

### Claude Code vs Codex

Claude Code gets the full experience: context at session start **and** a top-up before every prompt,
via its `SessionStart` and `UserPromptSubmit` hooks.

Codex has no per-prompt hook, so it gets context at session start (through a generated block in
`~/.codex/AGENTS.md`) plus the `remynd` command, which it runs itself when it needs something. Fresh
on demand rather than pushed, the same data either way.

---

## Requirements

- macOS 15 or later
- [ReMynd](https://remyndai.com), installed and having recorded for a while
- Claude Code and/or Codex

A brand-new ReMynd has nothing to say yet. The install stays quiet and starts working on its own once
there's history.

---

## How it works

- **`SessionStart`** injects the opening digest. Deliberately not filtered on event source, so it
  also fires after `/compact`; otherwise compaction would quietly drop your context for the rest of
  the session.
- **`UserPromptSubmit`** compares a per-session watermark against the database. Nothing new, no
  output. Something new, it sends only that.
- **Watermarks are rowids, not timestamps.** `app.db` has no index on any time column, so filtering
  by time full-scans ~873k rows (~4 seconds). Bounding by rowid first makes it ~29ms.
- **Times are stored in UTC** and converted to local for display. Bypassing the `remynd` command to
  query `app.db` directly will silently shift every window by your UTC offset.

Read-only throughout: the database is opened with `mode=ro`, and the recorder keeps writing while you
read it.

## Testing

```bash
tests/acceptance.sh
```

Runs the nine acceptance criteria from [the PRD](docs/PRD-always-hot.md) against a real profile:
silence when idle, OCR in deltas, budget behaviour, read-only guarantees, credential redaction.
