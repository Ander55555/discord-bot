# Discord Moderation Bot

A small Discord bot that lets members send reports and challenge ideas to a moderator in private messages.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/report` | Everyone | The bot DMs you and asks who you want to report and why, then forwards your answer to the moderator |
| `/challenge_suggestion` | Everyone | The bot DMs you and asks for a challenge idea and how much XP it should be worth, then forwards it to the moderator |
| `/commands` | Everyone | Shows the command list (the moderator also sees the mod commands) |
| `/viewreports` | Moderator | Lists every report received |
| `/clearreports` | Moderator | Deletes all reports |
| `/reportlog` | Moderator | DMs the full report log to the moderator |

## Set it up

1. Make a bot at the [Discord Developer Portal](https://discord.com/developers/applications). Under **Bot**, turn on the **Message Content** and **Server Members** intents, then invite the bot to your server.
2. Install the library:
   ```bash
   pip install discord.py
   ```
3. Change `MODERATOR_ID` in `main.py` to your own Discord user ID.
4. Give the bot its token. The last line of `main.py` runs `bot.run(DCBT)`, but `DCBT` is never defined, so the bot will crash until you add this line near the top of the file:
   ```python
   DCBT = os.getenv("DCBT")
   ```
   Then set the token as an environment variable and start the bot:
   ```bash
   export DCBT="your-bot-token"
   python main.py
   ```
   Don't paste the token into the code: anyone who can see the repo could take over the bot.

## Good to know

Reports are stored in memory only, so they are lost when the bot restarts. Users need to allow DMs from server members or the bot can't message them.
