# discord-digest-bot

![discord-digest-bot banner](assets/banner.png)

Your Discord server, summarized. A small bot that reads what your community talked about and posts a short summary back into the server, every day and every week.

## What it is

Discord is where a lot of communities live now, and a busy server moves fast. Dozens of channels, hundreds of messages a day, and nobody can keep up with all of it. Good conversations scroll away. Someone steps out for the weekend, comes back to a wall of backlog, and just gives up on catching up.

This bot fixes that. It sits in your server, reads the recent messages in the channels you pick, and uses Claude to write a short, readable recap of what actually happened. Then it posts that recap right back into a channel, so anyone can catch up in a minute.

It runs two ways: a daily digest covers the last day, and a weekly digest covers the last week. You host it yourself with your own Discord bot and your own Claude API key. It's open source and free under the MIT license.

### Sample digest

This sample is invented. The names and channels are made up.

```
Daily Digest, Tue Oct 13

Over in #showcase, Marisol shared a small script that renames photo files by the date they were taken. Two people asked for a Windows version, and she posted one an hour later.

In #help, Theo's bot could not see a private channel. Priya pointed out that the bot's role needs View Channel on that channel too, and that fixed it.

Four new members said hello in #introductions. Welcome, everyone!
```

## Quick start

1. Install Python 3.10 or newer, then run `pip install -r requirements.txt`.
2. Create a Discord bot and get its token. The steps and the exact permissions are in [docs/SETUP.md](docs/SETUP.md).
3. Copy `config.example.json` to `config.json` and fill it in. Every field is explained in [docs/CONFIG.md](docs/CONFIG.md).
4. Put the bot token in `./secrets/discord_token.txt`, and set the `ANTHROPIC_API_KEY` environment variable.
5. Do a dry run: `python digest_bot.py --period weekly`. It writes the digest to `./out` instead of posting it, so you can read it first.
6. When it looks right, set `armed` to `true` in `config.json` and put it on a schedule ([docs/SETUP.md](docs/SETUP.md#scheduling)).

## Documentation

- [Setup guide](docs/SETUP.md): the bot and its token, the Claude writer, command-line options, scheduling on Windows or cron, and upgrading.
- [Config reference](docs/CONFIG.md): every setting in `config.json`.
- [How it works](docs/HOW-IT-WORKS.md): each step of a run, what data goes where, dry runs and failures, and known limits.
- [Safety](docs/SAFETY.md): how it blocks stray pings, scans for secrets, sandboxes the writer, and handles prompt injection and posted links.

## Why it exists

I built this for a Discord server I started. We got active enough that people kept falling behind, and anyone who stepped away for a few days had no easy way back in. I wanted one short post a day that said "here's what you missed," written well enough that people would actually read it.

If you run a community and want to keep people in the loop without anyone scrolling back through a thousand messages, this is for you.

## Who made this

Built by Joshua Polasky, a strategy and operations consultant. Business first, then AI. If you're an owner or leader who wants help figuring out where AI fits in your business, get in touch: joshua.polasky@gmail.com or [LinkedIn](https://linkedin.com/in/joshuapolasky).

## License

MIT. See `LICENSE`.
