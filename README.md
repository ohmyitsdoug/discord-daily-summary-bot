# Discord Daily Summary Bot

**[Add to Discord](https://discord.com/oauth2/authorize?client_id=1570160234176184440&permissions=85056&integration_type=0&scope=bot)**

Reads pasted daily-game results in a channel and keeps a per-game leaderboard for each channel.

**Built-in games:** Krillion, Alphablitz, Daily Banana, Wordle, Dialed

## Commands
- `/dgs set-channel` — choose the one channel where leaderboards and the nightly recap post (needs **Manage Server**). Results posted there count too.
- `/dgs watch channel` — also read results from another channel, e.g. #wordle (needs **Manage Server**)
- `/dgs unwatch channel` — stop reading a channel
- `/dgs channels` — show where the bot reads and posts
- `/dgs today` — today's standings for every game (posted for everyone; `private:True` to see it alone)
- `/dgs yesterday` — yesterday's final standings
- `/dgs day days_ago:N` — standings for any day in the past week (0 = today … 6)
- `/dgs week` — last 7 days per game: daily wins 🏆, average score, days played
- `/dgs games` — list the games this channel tracks
- `/dgs addgame` — paste a sample result, pick which number is the puzzle # and which is the score, choose higher/lower is better
- `/dgs setlink name url` — set or change the Play link for an added game (creator or moderator only)
- `/dgs removegame name` — remove an added game (creator or moderator only)

A recap of the previous day posts automatically at 12:00 AM Pacific in the chosen channel, if it had scores.

## How data stays separate
Every score and every added game is stored with its server ID, and every lookup filters by it. One server never sees another server's data.

## Rules
- Every leaderboard post (commands and the nightly recap) ends with Play buttons for the games on that board. Built-in games link to krillion.io, alphablitz.online, dailybanana.io, the NYT Wordle page and dialed.gg/color. Added games get a button once they have a link, set in `/dgs addgame` or with `/dgs setlink`.
- **Dialed (dialed.gg):** paste the Color Daily share ("Color Daily — Nov 18" / "44.13/50" / link). The score goes on the date in the share, so late or early posts land on the right day. The daily link alone also works, since it carries the score. Challenge links and Discord's preview card are ignored, because the card shows the high score, not yours.
- Each server has one post channel (`set-channel`) and any number of channels it reads results from (`watch`). All of them feed one leaderboard for the server.
- The bot only posts in the post channel. In watched channels it just adds a 📊 reaction to results it captures. Leaderboard commands used elsewhere point people to the post channel.
- When a channel is chosen or watched (and whenever the bot restarts), it reads back through today's messages in it and adds any results it finds, without reacting to them.
- One message can hold several games; each one is captured.
- Only the last 7 days of scores are kept; older ones are deleted at midnight Pacific. Added games are kept.
- One score per player, per game, per puzzle. Re-posting or editing updates the score.
- Each puzzle number belongs to one day, worked out from the numbers players post. Someone posting tomorrow's puzzle just after midnight Eastern still lands on tomorrow with everyone else. Games without a puzzle number use the Pacific date of the post.
- Ties share a rank. Wordle X/6 ranks below 6/6.
- The bot reacts 📊 to posts it captured.

## Setup
1. https://discord.com/developers/applications → New Application → **Bot** → Reset Token (copy it).
2. On the Bot page, turn on **Message Content Intent**.
3. OAuth2 → URL Generator: scopes `bot` + `applications.commands`; permissions: View Channels, Send Messages, Embed Links, Read Message History, Add Reactions. Open the URL to invite it.
4. Run:
   ```
   pip install -r requirements.txt
   DISCORD_TOKEN=your-token python bot.py
   ```
   (Windows PowerShell: `$env:DISCORD_TOKEN="your-token"; python bot.py`)

Slash commands can take a few minutes to appear the first time.

## Hosting
It must stay running for the recap and for capturing posts. Railway, fly.io, or a Raspberry Pi all work. Set `DB_PATH` to a persistent volume so scores survive restarts.

## Tests
`python test_parsers.py` checks the parsers against real sample pastes.

## Deploying to Fly.io (Windows)
1. Install flyctl in PowerShell: `iwr https://fly.io/install.ps1 -useb | iex`, then reopen PowerShell.
2. `fly auth signup` (or `fly auth login`) and add a card.
3. In this folder:
   ```
   fly apps create smidgen-daily-games-bot
   fly volumes create bot_data --size 1 --region iad -a smidgen-daily-games-bot
   fly secrets set DISCORD_TOKEN=your-token -a smidgen-daily-games-bot
   fly deploy --ha=false
   ```
4. `fly logs` should show `Logged in as …`.

Updating later: edit the code, run `fly deploy`. Scores live on the volume and survive deploys.
Backup: `fly ssh sftp get /data/scores.db`.

## Policies
- Privacy Policy: https://ohmyitsdoug.github.io/discord-daily-summary-bot/privacy.html
- Terms of Service: https://ohmyitsdoug.github.io/discord-daily-summary-bot/terms.html
