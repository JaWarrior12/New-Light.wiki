# Distribution Commands

New Light has a distribution feature, managing balances for members. All commands except *balance* are restricted to authorized leadership.


### Command List
- logloot <@member> <item> <amount>; This command can add and subtract, so a negative amount subtracts. (Leadership Command)
- reset <@member> <item>; Resets a member's balance. (Leadership Command)
- balance <@member>; Calls a members balance.
- balall; Returns all balances in server. (Leadership Command)
- addmember <@member>; Adds a member. (Leadership Command)
- removemember <@member>; Removes a member. (Leadership Command)
- defaultbal <items (Seperated by `;`); Sets the server's default balance. (Leadership Command)

##### Default Balance
The default balance items for New Light are as follows: Flux, Loaders, Rcs, & Pushers
The default balance can be changed with the `n!defaultbal` command.

##### Distribution Logging + Log Verification
New Light has two options for automatic distribution logging. The configuration option `verbal` controls which setting a server uses, *Yes* means verification while *No* means simple. The first, is the simple option. The simple option just adds the loot directly to the member's balance without verifying any item transfers. The second option, runs at 00:20 UTC every day and checks the economy logs for items transfers, verifying that the loot went to the clan storage.