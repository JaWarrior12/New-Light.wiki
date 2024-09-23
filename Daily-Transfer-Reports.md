# Daily Item Transfer Reports
New Light offers daily item transfers reports for a provided list of ships. Both transfers from, and transfers to, each tracked ship will be listed. Each item is listed by total to/from each source.


## Module Config Settings
- **Track Log Channel** (_trackLogChannel_): The channel to send the daily report to.
- **Logs Filter Non-Ship Entities** (_logFiltersNonShips_): Are items collected from bots/tiles included in the daily report.

## Commands
- `updateTrackList [utl] <function> <hex_code>`; Adds/Removes a ship to/from the server's track list by hex_code (DO NOT INCLUDE THE {} IN HEXCODE). Also displays the current track list for the server. Valid options for the _function_ parameter: add, remove, list.