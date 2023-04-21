# Setup Commands #
New Light Server Configuration Commands

### Command List ###
- setupserver <pingChannel_ID> <distroChannel_ID> <clanPercent> <distShip (Hexcode)> <memberRole_ID> <storeBals?>; Adds server to New Light's databases and configures server settings. `storeBals` is yes or no (Defaults to "No"), this setting is if the clan stores member balances or if all loot goes to the clan. Must be the server owner to use this command.
- authuser <user_ID>; Authorizes a user for leadership commands, must be the server owner to use this command.
- deauthuser <user_ID>; Removes authorization from a user, must be the server owner to use.
- authlist; Lists all authorized users in a server, must be a server owner to use. 
- confighelp; Configuration Help
- /serverconfig (SLASH COMMAND) <Option> <Input>; Use confighelp for what the options mean, then input the values. ClanPercent can be a decimal.