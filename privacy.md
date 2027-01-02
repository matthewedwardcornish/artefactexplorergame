---
title: Privacy Policy
---

# Artefact Explorer: Privacy Policy

**Last updated:** 2 January 2027

This policy explains what information Artefact Explorer (the "bot") collects, why, and how to have it deleted. The bot is run by Matthew Cornish ("I", "me"), who is responsible for the information it stores.

## In short

- The bot stores your Discord user ID, your display name and your game progress, and only once you play or use one of the bot's commands.
- It doesn't store your messages. It never asks for your email address, real name or payment details.
- Your information is never sold, used for advertising or used to train AI.
- A server's admins can give its coop a name, which players on other servers can see along with the ship's progress.
- The leaderboards can be switched to show all servers, so players on other servers can see your display name and game figures. You can hide yourself from that view with `/global-visibility`, or under **My settings** in the game's settings thread.
- You can delete your information at any time with `/delete-my-data`.

## 1. What the bot stores

**About players.** When you press a button that does something in the game, the bot stores the details below. If you only look at something, such as a leaderboard, turn on ship pings, or use a command other than `/global-visibility` or `/delete-my-data`, it stores just your user ID and the threads it has added you to.

- your Discord user ID;
- the display name you were using on that server when you last earned a reward there;
- your coins on that server, and how many you have earned there overall;
- how many coins you have put into the ship's upgrades there and, from before January 2027, how many of each upgrade you bought. For purchases made before the bot saved this, it was worked out once from the bot's own messages in the ship's log;
- counts of what you have done in the game on that server: jobs done (by type), ships launched and landed, explorations and journeys home started, how much of each fuel you have added, how much cargo you have unloaded, and how many artefacts of each rarity you or your automatic collector have collected;
- your level and XP, which are shared between all the servers where you play;
- whether you have chosen to be hidden from the all-servers leaderboards;
- which of the game's threads the bot has added you to, so that it doesn't add you again if you leave;
- short-lived game details, such as when you can next refuel or unload, whether you helped with the current mission, whether you used the automatic collector on the latest exploration, and what you or it caught.

When you use `/profile`, or your level earns you a new title, the bot fetches your Discord profile picture to put on the card it posts. It doesn't save the picture.

If you turn on **Ship pings** in the game's settings thread, or with `/receive-notifications`, the bot gives you a role on that server and mentions the role when the ship needs its crew. Discord keeps track of who has the role, and the bot doesn't save it. Other people on the server can see the role on your profile. Turn the setting off to remove it. `/delete-my-data` doesn't remove it.

**About servers.** For each server that uses the bot, it stores:

- the server's ID, and the IDs of the channels, messages and role the game uses;
- the coop name, if an admin has chosen one;
- the message that an admin has put on the game panel, if there is one, and when it was last changed;
- the state of the game, such as the ship's fuel, destination, stars, upgrades, coins collected towards the next upgrades, and artefact and mission totals;
- the last few lines of the ship's log, and any log lines or notifications waiting to be posted. These can include the display names of players and admins, and what they did.

**Technical logs.** The bot keeps a log on the computer that runs it, to help find faults. It records events such as the bot starting up, the names of the servers it is in, and errors. If something goes wrong, the bot also sends a short description of the error to me as a private Discord message, which could include a display name. An outside service, Healthchecks.io, tells me if the bot stops working. It only receives a regular signal that the bot is running, and nothing about players or servers.

## 2. What the bot doesn't store

Discord sends every bot some routine information about the servers it is in, such as the server's channels, and the fact that a message was posted. The bot doesn't have Discord's Message Content permission, so it can't read ordinary conversations. The exception is a message that mentions the bot or is sent to it directly, which Discord does pass on; the bot ignores these and doesn't save them. It doesn't use this routine information beyond what it needs to run the game. Some of it is held in the computer's memory while the bot is running, and it isn't saved.

## 3. What the information is used for

It is used only to run the game: to keep track of the ship and your progress, add you to the game's threads, apply cooldowns, give rewards, show the leaderboards, statistics and ship's log, and fix problems.

If UK or EU data protection law applies to you, the legal basis is legitimate interests: the game can't work without remembering who played and what they earned.

## 4. Who can see it

- **People on your server.** If an admin puts a message on the game panel with `/admin-message`, everyone who can see the panel can read it. Please don't put personal information in it. An admin can change or remove it at any time. The game panel, the ship's log and the leaderboards show players' display names with their actions, rewards, coins, coins earned overall, level, XP, what they have spent on the ship's upgrades, and their counts of jobs, launches, landings, fuel, cargo and artefacts. Anyone who can see those channels can see this. Because levels are shared, your level on one server also shows on the leaderboard of any other server where you play. The bot doesn't say which other servers those are. `/profile` posts a card with your Discord profile picture, display name, title, rank, coins, level, XP and counts of artefacts, fuel, landings and jobs to everyone in the channel where you use it, unless you choose the `private` option. When you earn a new title, the bot posts a card with your profile picture, display name, title and level in the game's chat thread, or in its notifications thread if there's no chat.
- **Players on other servers.** Anyone on a server that uses the bot can switch its player leaderboards to show all servers. That view lists players from every server with their display name, level, XP, coins, coins earned overall, what they have spent on upgrades, and their counts of jobs, launches, landings, fuel, cargo and artefacts, added up over all the servers where they play. The display name is the one saved on the server where the leaderboard is shown, or if you haven't played there, on the server where you have earned the most. The leaderboards don't say which servers you play on. To be left out of the all-servers view, use `/global-visibility` and choose `hide`, or turn off **All-servers leaderboards** under **My settings**.
- **Coop names on other servers.** If an admin gives the server's coop a name, `/global-leaderboard` shows that name on every server that uses the bot, with the ship's type and stars and the coop's artefact and mission totals. That list doesn't show the server's Discord name or ID, or anything about individual players. Please don't put personal information in a coop name. An admin can change or remove the name at any time with `/coop-name`, and a coop without a name isn't listed.
- **Discord.** The bot works through Discord, so everything it posts is also handled by Discord under [Discord's Privacy Policy](https://discord.com/privacy).
- **Me.** I can see the stored information in order to run and fix the bot.

I don't sell your information or share it with anyone else, unless the law requires it.

## 5. Where it is kept, and how it is protected

The information is kept on private computers that I run, not on a public website or service. On the computer that runs the bot, its folder is restricted to the account that runs it. The saved game and its backup copies are encrypted. The key is kept on the same computer, because the bot needs it to start, so encryption protects a file that is copied or leaked but not against someone who gains full access to that computer. No system is perfectly secure. If someone gains unauthorised access to your information, I will tell Discord, and I will tell the people affected as the law and Discord's rules require.

## 6. How long it is kept

- **Player and server information** is kept while the game is running, so that your progress is still there when you come back. It is deleted sooner if you use `/delete-my-data` or ask me to delete it.
- **If the bot is removed from a server,** that server's game, including its coop name, is kept so that it can carry on if the bot is added again. Someone who manages the server can ask for it to be deleted. The coop isn't shown on the global leaderboard while the bot is away.
- **Backup copies** are made when an admin uses `/reset`, and sometimes before an update, so that mistakes can be undone. They can include an earlier coop name or admin message. This means `/reset` alone doesn't delete everything. Deleting your information with `/delete-my-data`, or asking me to do it, covers the backup copies too.
- **Technical logs** are kept for a limited time, and older entries are removed as new ones are added.
- **If the bot is shut down for good,** all the stored information will be deleted.

## 7. Your choices and rights

**To delete your information,** use `/delete-my-data` on any server that has the bot. After you confirm, it straight away removes your name, coins, coins earned, level, XP, upgrade spending, game counts, your choice about the all-servers leaderboards and the record of threads you were added to on every server where you've played, and from the backup copies. It can't be undone. If you play again afterwards, the bot will start a new record.

**To stay off the all-servers leaderboards** without deleting anything, use `/global-visibility` and choose `hide`, or turn off **All-servers leaderboards** under **My settings** in the game's settings thread. A leaderboard that was already posted by a command changes the next time someone uses its buttons.

**If you can't use the command,** or you want a copy of your information or to have it corrected, contact [artefactexplorergame@gmail.com](mailto:artefactexplorergame@gmail.com). Please include your **Discord user ID**. To find it, turn on Developer Mode in Discord's Advanced settings, then right-click your name and choose Copy User ID. I may ask you to confirm that the account is yours.

I will reply and complete the request as soon as I can, and within 30 days at most.

Messages the bot has already posted on a server, such as ship's log entries, stay in that server's channels. The server's moderators can delete them, and you can ask me for help with this too.

Depending on where you live, you may have other rights, such as the right to object to how your information is used. You can also complain to your local data protection authority.

## 8. Children

The bot isn't meant for anyone under 13, or under the minimum age for using Discord in their country if that is higher. If you think that someone under that age has used the bot, contact me and I will delete their information.

## 9. Changes to this policy

If the bot starts to collect or use information differently, I will update this page and the date at the top.

## 10. Contact

For any question about privacy, contact [artefactexplorergame@gmail.com](mailto:artefactexplorergame@gmail.com).
