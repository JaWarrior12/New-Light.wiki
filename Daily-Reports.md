# Daily Reports
New Light offers multiple daily reports! These are posted around 00:30 AM UTC every day. These options require **Forum Channels** and manage message permissions
Current Report Options:
- Daily Item Transfer
- Daily Inventory Log

## Daily Item Transfer Reports
New Light offers daily item transfers reports for a provided list of ships. Both transfers from, and transfers to, each tracked ship will be listed. Each item is listed by total to/from each source.

### Module Config Settings
- **Track Log Channel** (_trackLogChannel_): The channel to send the daily report to.
- **Logs Filter Non-Ship Entities** (_logFiltersNonShips_): Are items collected from bots/tiles included in the daily report.

### Commands
- `updateTrackList [utl] <function> <hex_code>`; Adds/Removes a ship to/from the server's transfer track list by hex_code (DO NOT INCLUDE THE {} IN HEXCODE). Also displays the current transfer track list for the server. Valid options for the _function_ parameter: add, remove, list.


## Daily Inventory Log Reports
New Light offers daily inventory log reports for a provided list of ships. Totals of each item in the ship will be provided daily.

### Module Config Settings
- **Inventory Log Channel** (_inventoryLogChannel_): The channel to send the daily report to.

### Commands
- `updateInventoryList [uil] <function> <hex_code>`; Adds/Removes a ship to/from the server's inventory track list by hex_code (DO NOT INCLUDE THE {} IN HEXCODE). Also displays the current inventory track list for the server. Valid options for the _function_ parameter: add, remove, list.