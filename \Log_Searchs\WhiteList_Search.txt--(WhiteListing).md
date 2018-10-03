# WhiteListing:

## General WhiteListing:
- Currently does not support commands like searching does. Whitelisting is done by search-term.
- Any combination of the following as long as they are in order. All commands in format required Below:
- [WhiteListing_Search.txt Example](https://github.com/ceramicskate0/SWELF/blob/master/examples/Log_Searchs/Whitelist_Searchs.txt)

## WhiteListing Config Syntax (Search whitelisting is in v 0.1.0.9 and later):

     {Search Term} "Tilde char" {EventLogName} "Tilde char" {EventID}

## Examples:

     "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --type=renderer~microsoft"Tilde Char "windows-sysmon/operational"Tilde Char"