# Setup Commands #
New Light Server Configuration Commands

### Command List ###
- `setupserver`; Serverconfig will setup the server in the databases, it has the same parameters as the config commands. Use `n!help setupserver` for help text.
- `authuser <@user>`; Authorizes a user for leadership commands, must be the server owner to use this command.
- `deauthuser <@user>`; Removes authorization from a user, must be the server owner to use.
- `authlist`; Lists all authorized users in a server, must be a server owner to use. 
- `confighelp`; Configuration Help
- `/serverconfig (SLASH COMMAND) <Option> <Input>`; Use confighelp for what the options mean, then input the values. ClanPercent can be a decimal.
- `serverconfigalt <option> <input>`; Text command version of /serverconfig. Same options, use n!confighelp or see [Here](https://github.com/JaWarrior12/New-Light/wiki/Setup-Guide#config-settings) for an options list.
- `memberlistconfig [mlc]`; Sets up the member list for the server, you must already specify a channel for memchan and role for memrole.
- `serversettings`; Lists the configuration settings of the server

### Member List ###
New Light has a member list feature, which can be activated by configuring a Member Role and Member List Channel. Once you have designated both those parameters with the `serverconfig` command simply run `n!memberlistconfig` or `n!mlc`. The member list is updated hourly for ever server. Currently, the _Highest Role_ a member has is displayed. Memember List runs every `6` hours, starting everytime the loop reloads. This means it is NOT set times, but variable.
#### Setup Steps:
1. Get the ID of your member role (Your @clan role). Use `/serverconfig` and select the _Member Role_ option. In the value box, input the role ID.
2. Get the ID of your member list channel (Where you want the list posted). Use `/serverconfig` and select the _Member List Channel_ option. In the value box, input the channel ID.
3. Run the `n!memberlistconfig` command.