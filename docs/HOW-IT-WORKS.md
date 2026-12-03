# How it works

Part of [discord-digest-bot](../README.md).

## How it works

The bot runs on a schedule. On each run it reads a window of recent messages from a configured list of channels via the Discord REST API, hands those messages to an LLM to write a readable digest, validates the result, and then either posts the digest to a target channel or writes it to a local file for review. There are two periods, `weekly` and `daily`, that share one engine and are selected with `--period`. Every server-specific value lives in a JSON config file.

The `weekly` period reads a rolling window (default the last 7 days). The `daily` period reads an anchored window that snaps to a fixed clock hour (default 23:00 local), so "today" always means the same span, and it skips genuinely quiet days below a message threshold.

For each channel it reads the whole window. Discord hands back at most 100 messages per request, so the bot pages backward through a channel until it passes the start of the window or hits a safety ceiling of `max_fetch_per_channel` messages per channel per run (default 1000). On a very busy channel that means it reads up to that many messages, and if it hits the ceiling before covering the whole window it writes a clear TRUNCATED line to `./logs` naming the channel, so a busy channel never drops older messages in silence. Raise `max_fetch_per_channel` if you see that line and want the full window read.

Each run goes through these steps:

1. **Duplicate check.** When armed, the bot reads the last 50 messages in the digest channel and keeps the ones it posted itself. If one of them already has this period's header (or, with no header, falls in this period), the run logs a skip line and stops. That keeps a rerun, or a retry after the second of two messages failed, from posting the same digest again. If that read fails, the run logs a WARNING and goes ahead without the check.
2. **Read.** It reads each channel in `read_channels`. With `read_threads` on (the default), it also reads the active threads under those channels. Thread messages join their parent channel's list and are labeled with the thread name. A channel name it can't find is logged as a WARNING, and the run continues with the rest.
3. **Carryover and quiet days.** On an anchored period with `carryover` on, the bot reads back to its own last digest post, at most `max_carry_days` days. Messages from days that were skipped as quiet are marked as earlier, and the writer reports them in a short "Since the last digest" section. Today's and carried messages count together toward `min_messages`. Only messages with text count. Once the time since the last digest post passes `max_quiet_runs` minus 1 periods, any message at all is enough to post, so at most `max_quiet_runs` minus 1 runs in a row are skipped.
4. **Link context (optional, off by default).** With `link_context.enabled`, the bot fetches the links members posted and gives the writer a short title and summary for each one. See [Safety](SAFETY.md).
5. **Write.** The writer gets your `digest_instructions` plus a set of engine rules: treat member messages as data, start with the exact header line, how long to aim for, and how to name people and channels.
6. **Trim, then split.** If the draft is slightly over one Discord message (at most `trim_max_over` characters over), the writer gets one chance to shorten it. If it is still too long, the bot splits it at the paragraph break nearest the middle. It never splits right after the title line.
7. **Validate.** A draft is rejected if the first line isn't the header, if text comes before the header, if it has a code fence, if a line opens like a refusal ("I can't", "As an AI"), if a later message is under `min_part_chars`, or if it is too short, too long, or in too many parts.
8. **Secret scan, then post.** The digest is scanned for credentials. Then it is posted, or written to `./out` on a dry run.

## What data goes where

- **To the writer.** The text of members' messages in the window goes to the writer you configure. That is Anthropic's API, or the Claude Code CLI on your machine, which sends it on to the model service it is set up to use. Each message goes with its author's display name and user ID, its time, its reaction count, and its thread name if it has one.
- **Kept on disk.** Each run that gets past the quiet-day check saves its message JSON in `./digest_work/`. At the start of each run that folder is pruned to the newest eight files. Logs go to `./logs`, and dry-run digests go to `./out`.
- **Dropped.** Messages from bots are dropped before anything is sent. Only the message text is sent, without attachments or embeds.
- **Outbound requests.** The bot calls the Discord API. When link context is on, it also makes requests from your machine to the linked sites and to `api.github.com`, and the fetched summaries go to the writer too.

## Dry-run and failure behavior

- Dry run (`armed: false`): the bot generates and validates the digest but posts nothing. It writes the exact text that would have posted to a file under `./out`, so you can preview before going live. The duplicate check runs only when armed. Carryover only reaches back to a digest the bot really posted, so dry runs alone never exercise it.
- Quiet day: if a period reads fewer than `min_messages` messages with text (carried messages included), the run logs a skip line under `./logs` and posts nothing. This is expected.
- Already posted: if this period's digest is already in the channel, the run logs `skipped, already posted` and exits normally.
- Failure rule: a broken or invalid digest never posts. The run records one FAILED line under `./logs` and exits nonzero. The full error goes to standard error. A run fails when the writer fails, returns empty, runs out of tokens, or refuses; when the draft is too short, splits into too many messages, or has a part over the character limit; when it fails the shape checks in "How it works"; or when the secret scan finds a credential.
- Warnings: a missing read channel, a failed active-thread listing, a thread that can't be read, a failed read of the bot's own posts, or a failure of the whole link-context step logs a WARNING line, and the run continues. A single link that can't be fetched is left without context and logs nothing.
- Logs: skips, failures, warnings, and posted digests each append a line to `./logs/<period>_digest.log`. A success line gives the message count, the length, the day the digest covers, and how many carried messages it included. A dry run writes no log line; it prints the path of its `./out` file. If a two-part digest fails after the first part posted, the line reads `FAILED, partly posted`.

## Limitations

This bot only reads channels and posts summaries. Two things it deliberately doesn't do:

- It doesn't moderate. No warnings, no timeouts, no kicking, banning, or deleting messages. It has no moderation features, and it isn't granted moderation permissions.
- It doesn't send direct-message alerts to you or to anyone else. It posts the digest, and only to the channel you set.

If you want moderation or private alerts, you'll have to build them yourself. This tool is read-and-summarize by design, and anyone is free to build on top of it.

A few other limits:

- Archived threads and forum channels aren't read.
- The refusal check only knows English phrases.
- The duplicate check and carryover look at the last 50 messages in the digest channel. In a busy shared channel the bot's last post can fall outside that window, so give the digest its own channel.
