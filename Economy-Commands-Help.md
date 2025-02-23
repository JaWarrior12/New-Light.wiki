# New Light Economy Commands #
New Light features the capability to read and extract data from the Dredark Public Economy Dumps. Using these commands however, can be challenging as they require specific formatting. Please see [Dredark Data Dump Documentation](https://drednot.io/c/coder-docs/t/economy-data-dumps) for the key lists. Using Econ Commands semi-requires a basic understanding of JSON formatting.

### Command List ###  
  
- `itemschema <target_item>`; Gets item by ID, returns item data
- `searchhexcode [hex,shex,hexcode] <version> <year> <monthnumber> <day> <file> <hex_code> <extra_key (Optional)> <log_count (Optional)>`; Returns `log_count` ship entries based on the provided `hex_code`, `extra_key` is defaulted to "hex_code" but can be src (source) or dst (destination) - **Sample**:`n!hex prod 2023 4 21 ships aa561 hex_code 50`
- `detailedTransferSearch [dts,dsearch,detailed] <version> <startYear> <startMonth> <startDay> <endYear> <endMonth> <endDay> <hex_code> <filterVal>`; Searches a range of dates for all transfers to/from a given ship. Max Date Range: 365 Days (Or 5 Minutes of Runtime). Also returns all names of the target ship, and ships it interacted with, during the given range. **Sample**:`n!dts prod 2024 11 20 2024 12 20 abc123 all`

#### Guide ####
- Date Formatting: Year Month Day, April 1st 2023 -> 2023 4 1  
- File= `ships` or `log`  
- Key=Number of items  
- Version=Test or Prod (Main) 
- filterVal = The filtering to use. `normal` blocks bot/terrain sources. `all` allows everything.
- With `searchhexcode`, `extra_key` and `log_count` are only if you pick the `log` file. 
- itemschema searches by `ITEM_ID`