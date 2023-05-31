# Setup Commands #
New Light Server Configuration Commands

### Command List ###
- setupserver <parameters>; Serverconfig will setup the server in the databases, it has the same parameters as the config commands. Use `n!help setupserver` for help text.
- authuser <user_ID>; Authorizes a user for leadership commands, must be the server owner to use this command.
- deauthuser <user_ID>; Removes authorization from a user, must be the server owner to use.
- authlist; Lists all authorized users in a server, must be a server owner to use. 
- confighelp; Configuration Help
- /serverconfig (SLASH COMMAND) <Option> <Input>; Use confighelp for what the options mean, then input the values. ClanPercent can be a decimal.
- serverconfigalt <option> <input>; Text command version of /serverconfig. Same options, use n!confighelp for an options list.
- memberlistconfig [mlc]; Sets up the member list for the server, you must already specify a channel for memchan and role for memrole.