# Setup Guide

New Light has a semi-complex setup procedure. Please follow them exactly, if you need help please DM JaWarrior#1305.

### Setup
1. Invite New Light to your server, it requires `Administrator` permissions.
2. When New Light joins a server, an invite link is sent to the development server (only the developer sees it) so the developer can join if needed.
3. Run `n!setupserver <ID Of Battle Links Channel> <Distribution Logging Channel> <Clan Percent of Distro Loot> <Clan Storage Ship's Hexcode> <Member Role ID> <Store Member Balances?>`, this command adds your server to New Light's databases and creates a role called `QuickPing` that restricts the QuickPing commands. Running the setup command requires the user to have `Administrator` permissions.   
4. `n!confighelp` provides help text on setup parameters.  
5. `/serverconfig` & `n!serverconfigalt` are you settings commands, `n!confighelp` provides help text on the parameters
6. Server Owner must authorize other users for leadership command access by using `n!authuser <User ID>
7. If you wish to use the Distribution module, use the command `n!defaultbal <items you want in balances, all separated by a semi-colon (;)>`. `n!addmember <@member>` adds users to the server's distribution list.
8. New Light WebPing is automatic setup, you simply configure the server's Battle Links channel with /serverconfig Ping Channel <Channel ID>
If you wish to remove leadership authorization, the `Server Owner` must use the command `n!deauthuser <UserID>`.

If the server owner is unable to use `n!setupserver` and/or `n!authuser` you can contact JaWarrior#1305 about setup and authorization. 

The developer has full authority to remotely authorize and remove authorization from users, delete server data, order New Light to leave a server, and ban users from using New Light. Misuse of New Light will result in removal of access.