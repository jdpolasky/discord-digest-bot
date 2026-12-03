# Setup guide

Part of [discord-digest-bot](../README.md).

## Prerequisites

- Python 3.10 or newer.
- A Discord bot and token (see below).
- An LLM credential: either an Anthropic API key (default) or the Claude Code CLI installed on the machine (alternative). See "LLM writer" below.
- For the default writer, the `anthropic` Python package: `pip install -r requirements.txt`.

## Create a Discord bot and get a token

1. Go to the Discord Developer Portal at https://discord.com/developers/applications and click **New Application**. Name it and create it.
2. In the left sidebar open **Bot**. Under the bot's settings, click **Reset Token** and copy the token. This token is a secret. Treat it like a password. It is the only time Discord shows it in full, so store it now.
3. Still on the **Bot** page, scroll to **Privileged Gateway Intents** and turn on **Message Content Intent**. The bot reads message text, so this intent is required. Save.
4. Invite the bot to your server. In the left sidebar open **OAuth2 > URL Generator**. Under **Scopes** check **bot**. Under **Bot Permissions** check the permissions listed in the next section. Copy the generated URL at the bottom, open it in a browser, pick your server, and authorize.
5. Make sure the bot's role can actually see the read channels and the digest channel. Channel-level permission overrides can hide a channel from the bot even when the server-wide permission is granted, so check each channel's permissions if a channel comes up empty.

### Exact bot permissions

The bot needs only these three permissions:

- View Channels, so it can read the channels it summarizes and see the digest channel.
- Read Message History, so it can fetch the recent messages in each channel. It needs this in the digest channel too, because the duplicate check and carryover read the bot's own recent posts there.
- Send Messages, so it can post the digest (needed only when `armed` is `true`).

It doesn't need any moderation or management permissions, and you shouldn't grant it any. See the Limitations section.

Don't grant Mention Everyone. The bot already blocks @everyone, @here and role pings in what it posts, and leaving that permission off adds a second safeguard.

## Store the token

Provide the token in one of two ways. The bot checks them in this order:

1. The `DISCORD_BOT_TOKEN` environment variable.
2. A file whose path is set by `discord.token_file` in your config. The code has no default path. `config.example.json` sets it to `./secrets/discord_token.txt`, so a config copied from the example uses that file. If `token_file` is missing from your config, only the environment variable is checked. Blank lines and lines starting with `#` are ignored, so the first non-comment line is read as the token.

The `secrets/` folder, `discord_token.txt`, and `config.json` are all listed in `.gitignore`, so a real token never lands in the repo. Never paste a token into `config.json` or `config.example.json`.

## LLM writer

The bot needs an LLM to turn raw messages into prose. Two backends are supported, chosen by `writer.backend` in config.

- **`anthropic` (default).** Uses the official `anthropic` Python SDK and calls the Anthropic API directly. Set the `ANTHROPIC_API_KEY` environment variable and install the package with `pip install -r requirements.txt`. Set the model in `writer.model`. The bot passes no tools to the model. If the reply stops because it ran out of tokens, or the model refuses, the run fails and nothing posts.
- **`claude_cli` (alternative).** Runs the Claude Code CLI already installed on the machine. Set `writer.backend` to `claude_cli` and, if the CLI isn't on `PATH`, set `writer.claude_cli_path` to its full path. The model is still taken from `writer.model`, and the CLI also accepts aliases such as `opus`. No Python package is needed for this path. The prompt goes in on standard input. The CLI runs with every tool turned off, in an empty folder, `./digest_work/writer_sandbox`, which is cleared before each run. See [Safety](SAFETY.md) for the exact flags.

Either way, the model id is a config value. Nothing is hardcoded, so you pick the model and can change it without touching code.

**Which model.** The example config uses `claude-opus-5-5`. Smaller models were tried in production and added details that weren't in the messages. In a digest, a made-up claim appears under a real member's name, so this bot favors the more careful model. You can set a smaller model to save on usage. If you do, read several dry runs first and check for added details.

**max_tokens.** Recent Claude models think before they answer, and that thinking counts toward `writer.max_tokens`. With `claude-opus-5-5` the thinking can't be turned off. The example sets `max_tokens` to 16000 so the digest has room after the thinking. If a run fails with a message about `max_tokens`, raise it.

## Setup

1. Clone or download this repo from https://github.com/jdpolasky/discord-digest-bot.
2. Install dependencies (for the default Anthropic writer): `pip install -r requirements.txt`.
3. Copy `config.example.json` to `config.json` and fill in your values (see the [config reference](CONFIG.md)).
4. Put your Discord bot token in `./secrets/discord_token.txt` or set the `DISCORD_BOT_TOKEN` environment variable.
5. For the default writer, set the `ANTHROPIC_API_KEY` environment variable.
6. Do a dry run with `armed` left at `false`: `python digest_bot.py --period weekly`. Read the file it writes under `./out`.
7. When the output looks right, set the period's `armed` to `true` in `config.json` and schedule it (see below).

### Command-line options

- `--period NAME`: which block under `periods` to run. Default `weekly`.
- `--config PATH`: the config file to use. Default `config.json` in the repo folder. This lets you keep one config per server, for example `python digest_bot.py --period daily --config configs/second-server.json`. Logs, dry-run files, and work files are named by period only, so give each server's periods distinct names (for example `daily-main` and `daily-second`), or use a separate copy of the repo per server.

## Scheduling

Run one command per period on whatever cadence you want.

An anchored window ends at the most recent `anchor_hour` before the run starts. If the run starts up to `anchor_grace_minutes` early, the window ends at the coming anchor hour instead, so a run at 22:45 still covers the day ending at 23:00. A run that starts late, for example when the machine wakes at 07:00, covers the day it missed and uses that day's date. Earlier versions always ended the window at today's anchor hour, even when the run started before it. Schedule the daily run a few minutes after `anchor_hour`.

### Windows Task Scheduler

Create a task that runs, for example nightly for the daily digest. These commands are for Command Prompt, where `^` continues a line:

```
schtasks /Create /F /TN "DiscordDigestDaily" ^
  /TR "\"C:\Path\To\python.exe\" \"C:\Path\To\discord-digest-bot\digest_bot.py\" --period daily" ^
  /SC DAILY /ST 23:05
```

And weekly, for example Fridays at 18:00:

```
schtasks /Create /F /TN "DiscordDigestWeekly" ^
  /TR "\"C:\Path\To\python.exe\" \"C:\Path\To\discord-digest-bot\digest_bot.py\" --period weekly" ^
  /SC WEEKLY /D FRI /ST 18:00
```

Set the environment variables (`ANTHROPIC_API_KEY`, and `DISCORD_BOT_TOKEN` if you use it) as system or user environment variables so the scheduled task can see them, or use the token file instead of the env var.

### cron (Linux / macOS)

Edit your crontab with `crontab -e` and add lines like:

```
# Daily digest at 23:05
5 23 * * * cd /path/to/discord-digest-bot && /usr/bin/python3 digest_bot.py --period daily >> logs/cron.log 2>&1

# Weekly digest Fridays at 18:00
0 18 * * 5 cd /path/to/discord-digest-bot && /usr/bin/python3 digest_bot.py --period weekly >> logs/cron.log 2>&1
```

cron runs with a minimal environment, so either export the credentials in the crontab or rely on the token file and an `ANTHROPIC_API_KEY` set in a profile the cron job sources.

## Upgrading

Your existing `config.json` keeps working, because every new key has a default. A few behaviors change:

- Anchored windows now end at the most recent anchor hour before the run, with a grace window (see Scheduling).
- Anchored periods carry over skipped quiet days unless you set `carryover` to `false`.
- Active threads are read unless you set `read_threads` to `false`.
- A period with `resolve_mentions` on now checks that every draft starts with `Daily Digest, {date}`, unless you set `header`.
- When the key is missing, `writer.max_tokens` now defaults to 16000.
- An armed run skips a period this bot already posted.

The example `digest_instructions` also gained rules that keep digests plain and accurate. Copy those sentences into your own `digest_instructions`. You can delete any sentence of yours about the split marker or about mentions, since the engine now supplies those rules.
