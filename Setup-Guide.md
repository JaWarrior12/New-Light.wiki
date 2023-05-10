# Setup Guide

New Light has a semi-complex setup procedure. Please follow them exactly, if you need help please DM JaWarrior#1305.

### Setup
1. Invite New Light to your server, it requires `Administrator` permissions.
2. When New Light joins a server, an invite link is sent to the development server (only the developer sees it) so the developer can join if needed.
3. Run `n!setupserver <ID Of Battle Links Channel> <Distribution Logging Channel> <Clan Percent of Distro Loot> <Clan Storage Ship's Hexcode> <Member Role ID> <Store Member Balances?>`, this command adds your server to New Light's databases and creates a role called `QuickPing` that restricts the QuickPing commands. Running the setup command requires the user to have `Administrator` permissions.   
3a.`n!confighelp~ provides help text on setup parameters.
4. The user who runs the setup command is the first on the authorization list for leadership restricted commands, using `n!authuser <UserID>` adds a user to this list, to use that command you must already be on the list.
5. If you wish to use the Distribution module, use the command `n!defaultbal <items you want in balances, all separated by a semi-colon (;)>`. `n!addmember <@member>` adds users to the server's distribution list.
6. *OPTIONAL*: If you wish to use the [Web Based Ping System](https://New-Light-Discord-Bot.jawarrior.repl.co) simply DM JaWarrior#1305 and ask about setup.

If you wish to remove leadership authorization, the `Server Owner` must use the command `n!deauthuser <UserID>`.

The developer has full authority to remotely authorize and remove authorization from users, delete server data, order New Light to leave a server, and ban users from using New Light. Misuse of New Light will result in removal of access.