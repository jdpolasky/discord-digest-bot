# Config reference

Part of [discord-digest-bot](../README.md).

Copy `config.example.json` to `config.json`. All values are placeholders in the example; replace them. Every key added since the first release has a default in code, so an older `config.json` still loads.

`discord`
- `guild_id`: your server's ID (enable Developer Mode in Discord, right-click the server, Copy Server ID).
- `token_file`: path to the token file. Relative paths resolve against the repo folder. Ignored if `DISCORD_BOT_TOKEN` is set. There is no default in code; the example sets `./secrets/discord_token.txt`.
- `read_channels`: list of channel names (not IDs) to read and summarize. These must be text channels. With `read_threads` on, the bot also reads their active threads. A name it can't find is logged as a WARNING and skipped.
- `read_threads`: `true` (default) reads the active threads under each read channel. `false` reads the channels only.

`writer`
- `backend`: `anthropic` (default) or `claude_cli`.
- `model`: the model id to write with. Set this; there is no default. The example uses `claude-opus-5-5`.
- `max_tokens`: maximum tokens the writer may produce, thinking included (Anthropic backend). Default 16000.
- `effort`: optional. When set, it is sent to the Anthropic API as the effort level. Leave it out to use the model's default.
- `timeout_seconds`: how long the Claude Code CLI may run before the run fails. Default 600.
- `claude_cli_path`: path to the Claude Code CLI (only for the `claude_cli` backend). Default `claude` (found on `PATH`).

`limits`
- `max_pings`: cap on how many distinct users one digest will @-mention. Beyond the cap, further users appear as plain names. Default 6.
- `message_char_limit`: hard per-message character ceiling (Discord's limit is 2000). A part over this fails the run.
- `max_messages`: the most messages one digest may split into. Default 2. At 1, the bot never splits.
- `min_digest_chars`: a digest shorter than this is treated as broken and doesn't post. Default 200. A period can set its own value.
- `max_fetch_per_channel`: ceiling on how many messages to pull per channel per run while paging through the window. Default 1000. If a channel hits this cap before the pager reaches the start of the window, the run logs a TRUNCATED line under `./logs` naming the channel and reads no further in it. Raise this to read more of a very busy channel.
- `target_chars`: the length the writer is asked to aim for per message on a busy day. Default 1600, which leaves room for mentions.
- `trim_max_over`: a draft up to this many characters over `message_char_limit` gets one trim pass before the split. Default 200. Set 0 to turn the trim pass off.
- `min_part_chars`: a second or later message shorter than this fails the run. Default 40.

`link_context`
- `enabled`: `false` (default) fetches nothing. `true` fetches posted links for context.
- `max_links`: most links fetched per run, first seen first. Default 8.
- `timeout_seconds`: per request. Default 10.
- `max_bytes`: most bytes read from any one response. Default 200000.
- `summary_chars`: cap on each link's summary. Default 2500.

`periods` (a block per period, e.g. `weekly` and `daily`)
- `digest_channel_id`: the channel ID the digest posts to.
- `armed`: `false` writes a dry-run file to `./out` and posts nothing; `true` posts to the digest channel. This is the on/off switch.
- `window_days`: length of the read window in days.
- `anchored`: `false` for a rolling window ending now; `true` for a window that snaps to `anchor_hour`.
- `anchor_hour`: the local hour (0 to 23) the anchored window snaps to.
- `anchor_grace_minutes`: if the next anchor hour is at most this many minutes away, the window ends there instead. Default 30. See Scheduling.
- `min_messages`: below this many messages the run skips and posts nothing. Set 0 to never skip. Only messages with text count.
- `min_digest_chars`: this period's minimum digest length. Falls back to `limits.min_digest_chars`. The example weekly uses 40, so a short quiet-week note can post.
- `carryover`: `true` reads back to the bot's last digest so skipped quiet days are reported. Defaults to the value of `anchored`.
- `max_carry_days`: the furthest back carryover reads. Default 7.
- `max_quiet_runs`: once the time since the last digest post passes this many minus 1 periods, any message at all is enough to post, so at most this many minus 1 runs in a row are skipped. Default 3. Set 0 to turn this off.
- `resolve_mentions`: `true` enables the `{{name}}` and `{{#channel}}` token system so the digest can safely @-mention people and link channels. `false` turns all pings off.
- `tag_all_named`: `false` (default) asks the writer to tag only the people a highlight is about. `true` asks it to tag everyone it names. `max_pings` still caps the pings; if you turn this on, consider raising `max_pings` to about 12.
- `header`: the exact first line of every digest. `{date}` becomes the run's day, like `Tue Oct 13`. `{range}` becomes the window's days, like `Oct 7-13` or `Sep 30-Oct 6`. An empty string means no header. If this key is missing, a period with `resolve_mentions` on uses `Daily Digest, {date}`, and other periods use no header. The header is checked on every draft, so keep your `digest_instructions` from asking for a different first line.
- `channel_name`: display name of the digest channel, used only in dry-run text.
- `digest_instructions`: the prompt that tells the LLM how to write the digest. Edit this to change the digest's voice and shape. The engine adds its own rules after it (header, length, split marker, mentions, carryover), so you don't need to repeat those.
