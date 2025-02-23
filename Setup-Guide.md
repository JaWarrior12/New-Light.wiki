# Setup Guide

New Light has a semi-complex setup procedure. Please follow them exactly, if you need help please DM JaWarrior.

## Setting Up New Light
1. Invite New Light to your server, the permissions listed on the invite screen are the minimum required for New Light to function properly.
2. When New Light joins a server, an invite link is sent to the development server (only the developer sees it) so the developer can join if needed.
3. Run `n!setupserver`, this command adds your server to New Light's databases and creates a role called `QuickPing` that restricts the QuickPing commands. Running the setup command requires the user to be the server owner.   
4. `n!confighelp` provides help text on setup parameters.  
5. `/serverconfig` & `n!serverconfigalt` are you settings commands, `n!confighelp` provides help text on the parameters or see [Config Settings](https://github.com/JaWarrior12/New-Light/wiki/Setup-Guide#config-settings) below.
6. Server Owner must authorize other users for leadership command access by using `n!authuser <User ID>`
7. If you wish to use the Distribution module, use the command `n!defaultbal <items you want in balances, all separated by a semi-colon (;)>`. `n!addmember <@member>` adds users to the server's distribution list.
8. New Light WebPing is automatic setup, you simply configure the server's Battle Links channel with /serverconfig Ping Channel <Channel ID>
9. If you wish to remove leadership authorization, the `Server Owner` must use the command `n!deauthuser <UserID>`.

If the server owner is unable to use `n!setupserver` and/or `n!authuser` you can contact JaWarrior about setup and authorization. 

The developer has full authority to remotely authorize and remove authorization from users, delete server data, order New Light to leave a server, and ban users from using New Light. Misuse of New Light will result in removal of access.

### Required Permissions
The following permissions are required for the bot the function at the base level:
- Embed Links (Help Command REQUIRES This!!!!!!)
- Application Commands
- Read Messages
- Create Public Threads
- Add Reactions 
- View Channels (Must be enabled for any channel you want New Light to function in)
- Send Messages In Threads

The following permissions are required for MOST advanced features; such as distribution, ship tracking, and economy dump systems:
- Read Message History (Distro)
- Manage Threads (Distro)
- Manage Messages (Member List)
- Create Polls (Nothing Yet, Just Future-Proofing)
- Create Instant Invite (If you would like the developers to be able to join your server easily)
- Create Private Threads (Nothing Yet, Just Future-Proofing)

### Config Settings
The following are the available settings in New Light. The item in the parenthesis is the setting's argument when using `n!serverconfigat`
* **Ping Channel** (*pingchan*) : Ship Link Ping Channel ID
* **Distribution Channel** (*distshan*) : Distribution Logging Channel ID
* **Clan Percent** (*clanPercent*) : The amount of each logged item amount that goes to the clan's balance. Decimals are allowed
* **Clan Storage** (*distship*) : The _Hexcode_ of the clan's storage/distribution ship
* **Member Role** (*memrole*) : The clan's member role's ID
* **Store Member Balances** (*storebal*) : Does the clan store member balances or is all logged loot sent to the clan's balance? This is a Yes/No Value
* **Member List Channel** (*memchan*) : The Channel ID of a server's member list channel.
* **Verify Distribution Logs** (*verdist*) : Does the server use [Distribution Log Verification](https://github.com/JaWarrior12/New-Light/wiki/Distribution-Commands-Help#distribution-logging--log-verification) or just add logs to balances? This is a True/False Value
* **Require Non-Verification Proof** (*nonverProof*) : Does the server require that a screenshot be attached to distribution logs if Verify Distribution Logs is set to False. This is a True/False value.
* **Track Log Channel** (*trackLogChannel*) : Which channel the daily item transfer report will be sent to. Input Channel Id or Chanel jump (#channel-name) 
* **Track Log Filters Out Non Ship Entries?** (*logFiltersNonShips*) : Whether or not item transfers (pickups) from bot/mining loot will be included in the daily item transfer report. This is a True/False value.
* **Inventory Log Channel** (*inventoryLogChannel*) : Which channel the daily inventory report will be sent to. Input Channel Id or Channel jump (#channel-name) 
* **Auto-Translate Active?** (*translationBool*) : Is translation enabled in the server? True/False (Boolean)