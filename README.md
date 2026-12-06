# Jibolba-Bot

A Discord bot for a private server of friends. Written in **TypeScript** with [discord.js](https://discord.js.org/), with a dash of Battle.net data pulled from my own relay API ([REACTion_To_Success](https://github.com/bbowman44/REACTion_To_Success)).

It isn't meant to be public. It's an in-joke machine for one server.

> **Status:** planning. The repo currently holds a placeholder `hello.py`; the bot itself will be TypeScript.

## Feature ideas

### Gaming
- `/wowtoken` shows the current WoW Token price in gold (from the relay API)
- `/lfg <game> <time>` posts a "who's in?" message with ✅ / ❌ reactions and pings everyone who said yes when it's time
- `/roll 2d20+3` dice roller for D&D nights and settling arguments
- `/pickgame` picks something from the group's shared game list when nobody can decide
- `/patchnotes <game>` links the latest patch notes for the games we play

### Music
- `/nowplaying`: everyone shares what they're listening to, and the bot keeps a weekly "server playlist" thread
- `/songoftheday` pins a random pick from the songs people have shared
- `/guessthesong` posts a lyric-free clue (album art, artist hint) and the first right answer wins a point

### GIFs & chaos
- `/gif <search>` grabs a GIF (Tenor/Giphy), with an optional "unhinged" mode that only searches a curated list of the server's favorites
- `/roast @friend` returns a random line from a list the server writes itself
- Auto-react: certain words or names get a custom emoji reaction
- `/quote` saves a message as a quote by replying to it, and `/quote random` brings one back later

### Server life
- `/birthday set` and an automatic birthday shout-out
- `/poll` quick polls with buttons
- Leaderboard for points earned from the games above

## Planned stack

| Piece | Choice |
|-------|--------|
| Language | TypeScript (Node.js) |
| Discord library | discord.js (slash commands + buttons) |
| Storage | SQLite to start (quotes, points, birthdays) |
| External data | Twisted Relay API (Battle.net), Tenor/Giphy for GIFs |
| Secrets | `.env` file (never committed) |

## Running it (once there's code)

```powershell
npm install
copy .env.example .env   # then fill in DISCORD_TOKEN, CLIENT_ID, GUILD_ID
npm run dev
```

## Useful docs

- discord.js guide: https://discordjs.guide/
- Discord developer portal (bot token, intents): https://discord.com/developers/applications
- Slash commands: https://discord.com/developers/docs/interactions/application-commands
