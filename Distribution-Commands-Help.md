# Distribution Commands

New Light has a distribution feature, managing balances for members. All commands except *balance* are restricted to authorized leadership.


### Command List
- `logloot <@member> <item> <amount>`; This command can add and subtract, so a negative amount subtracts. (Leadership Command)
- `reset <@member> <item>`; Resets a member's balance. (Leadership Command)
- `balance <@member>`; Calls a members balance.
- `balall`; Returns all balances in server. (Leadership Command)
- `addmember <@member>`; Adds a member. (Leadership Command)
- `removemember <@member>`; Removes a member. (Leadership Command)
- `defaultbal <items (Seperated by *;*)>`; Sets the server's default balance. (Leadership Command)
- `deleteitem <@member> <item>`; Deletes An Item From A Member's Balance. (Leadership Command)

##### Non-User Balances
Non-User Balances are balances that do not connect to a discord account. Non-User Balances cannot have any *SPACES* in the balance name! To work with NUBs you just type the balance name instead of <@user>.
Example: *n!addmember testBalance* or *n!balance testBalance* or *n!logloot testBalance flux 500* or *n!removemember testBalance*

##### Default Balance
The default balance items for New Light are as follows: Flux, Loaders, Rcs, & Pushers
The default balance can be changed with the `n!defaultbal` command.

##### Distribution Logging + Log Verification
New Light has two options for automatic distribution logging. The configuration option `verbal` controls which setting a server uses, *Yes* means verification while *No* means simple. The first, is the simple option. The simple option just adds the loot directly to the member's balance without verifying any item transfers. The second option, runs at 00:20 UTC every day and checks the economy logs for items transfers, verifying that the loot went to the clan storage.
###### Distribution Logging Reaction Guide
⏫ == Added Loot To Balances (Non-Verification Option)  
⬆ == Added Log To Be Verified (Verification Option)  
❌ == Item Counts/Ship Hexcodes Do Not Match; No Transfer Found (Verification Option)  
✅ == Transfer Found, Balances Verified & Updated (Verification Option)  
🤷 == Error (Verification Option)  