This is where you'll find a handful of frequently asked question (FAQ) Please check these before submitting tickets or contacting zfbx

## How do I get my discord server ID, channel ID or Role IDs?

[Click this link to learn about Discord IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)


## Intents
## Console is giving an error about "ENABLE INTENTS"
zdiscord **needs** `Presence Intent` and `Server Members Intent` from the discord bot settings to be enabled for basic functionality.
![chrome_wbqEgJ959W](https://user-images.githubusercontent.com/1414927/136641364-6f24fe87-9af4-4965-b6df-c761b9139382.png)


## Console is giving `Could not find dependency yarn for resource zdiscord.`

This resource requires FiveM's yarn module from [cfx-server-data](https://github.com/citizenfx/cfx-server-data) (resources/[system]/[builders]/yarn) so either have those resource in your resource folder or just put the yarn one in your resources and zdiscord will enable it for itself so you don't need to include it in your cfg.


## Bot is online but not responding too commands

Did you set the `DiscordGuildId` to your Discord server's id in the `config.js`? zdiscord will only reply to commands from it's trusted server


## My QBCore commands aren't showing

For QBCore support you either have to start qb-core before this resource or have qb-core as a dependency in the fxmanifest.lua which will essentially start qb-core automatically before it but the former suggestion is more recommended