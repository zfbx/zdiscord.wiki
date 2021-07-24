Setting up zdiscord for use on your server is fairly simple to do but requires a few hoops to jump through on discord's side.

# Part 1 (Discord)

You are gonna need a bot token from [discord.com/developers/applications](https://discord.com/developers/applications) so head on over there in a new tab and we'll begin.

**Step 1-1:** On the page above (login to discord on the site if you haven't already) click `New Application` in the top right.

**Step 1-2:** Give your bot a name (For this I'm gonna use "Awesome Server Bot") then click `Create`.

**Step 1-3:** Copy the **APPLICATION ID** and save it somewhere for later, you'll need it soon. then Click `Bot` on the left side navigation pane.

**Step 1-4:** Click `Add Bot` and confirm you want to do that with `Yes, do it!`

**Step 1-5:** Under **TOKEN** click `Copy` and paste that somewhere safe for later **! DO NOT SHARE THIS TOKEN WITH ANYONE !**

**Step 1-6:** From here you can change your bot's profile picture and update it's name. Scroll down to the **Privileged Gateway Intents** Section and __**toggle on**__ the **PRESENCE INTENT** AND **SERVER MEMBERS INTENT** Then press `Save Changes` in the bottom right.

**Step 1-7:** Now to add the bot to your discord server *(You will need administrator permissions for the server to continue)* Take the following url and replace **CHANGE** with your App ID you saved from [Step 1-3]:

https://discord.com/oauth2/authorize?client_id=CHANGE&scope=bot&permissions=8

Then **go to the url**

**Step 1-8:** **Pick your server** from the dropdown. **Click** `Continue`. Then **Click** `Authorize`

And you've done Part 1! Your bot should now be in your discord server but offline and you should have a secret token saved from [Step 1-6] for part 2..

# Part 2 (FiveM)

**Step 2-1:** Download the zip of the repository. 

**Step 2-2:** Unzip it and copy the **inner** zdiscord folder into your fivem server resources folder (*Note: you'll also need yarn from [cfx-server-data](https://github.com/citizenfx/cfx-server-data)*)

**Step 2-3:** Open the config.js file from zdiscord in an editor and for **token** replace where it says **CHANGE** with the token from [Step 1-5]

**Step 2-4:** In the same file you need to put your discord **guild id** (Server ID) where the "000000000000000000" is. [ [How to get IDs](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) ]

**Step 2-5:** Do the same for your **staffRoles** and **WhitelistRoles** with the IDs you want to be able to use staff commands and connect to the server respectively. While at it change any other config values to what you'd like to them to be.

**Step 2-6:** Include `ensure zdiscord` or `start zdiscord` in your server.cfg and start your server. Everything should be working!

# Troubleshooting

**If you run into any issues or errors, check the [FAQ](https://github.com/zfbx/zdiscord/wiki/FAQ) section to the right as it might already be answered there**
