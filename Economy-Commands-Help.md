# New Light Economy Commands #
New Light features the capability to read and extract data from the Dredark Public Economy Dumps. Using these commands however, can be challenging as they require specific formatting. Please see [Dredark Data Dump Documentation](https://pub.drednot/prod/coder-docs) for the key lists. Using Econ Commands semi-requires a basic understanding of JSON formatting.

### Command List ###  
  
- readecon (Dev Only)  
- econitemsnew <version> <year> <monthnumber> <day> <keys> (returns all items created by a source)  
- itemschema <target_item> (gets item by ID, returns item data)
- econdata <version> <year> <monthnumber> <day> <key> (Returns count data from the summary file)
- readlogs <version>  <year> <monthnumber> <day> <key> (Key is how many entries you want, returns `key` log entries)
- readships <version> <year> <monthnumber> <day> <key> (Key is how many entries you want, returns `key` ship entries)
- searchhexcode [hex,shex,hexcode] <version> <year> <monthnumber> <day> <hex_code> <extra_key> <log_count> (returns `log_count` ship entries based on the provided `hex_code`, `extra_key` is defaulted to "hex_code" but can be src (source) or dst (destination))