# WhiteListing:
Example Config

[WhiteListing_Search.txt](https://github.com/ceramicskate0/SWELF/blob/master/examples/Log_Searchs/Whitelist_Searchs.txt)

## Command Change Summary:
WhiteListing Search commands can be combined in v. 0.1.1.0 to apply to a single log source and/or eventid.

## Notes:
~ is "Tilde Char". App only needs {Search Commands in v 0.1.0.9}/{Search Term} to run. But the more details you provide the better the search.

Curretnly does not support commands like searching does.


## General WhiteListing:
Any combination of the following as long as they are in order. All commands in format required Below:

"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --type=renderer~microsoft"Tilde Char "windows-sysmon/operational"Tilde Char"

## WhiteListing Config Syntax:
{Search Commands in v 0.1.0.9}/{Search Term} "Tilde char" {EventLogName} "Tilde char" {EventID}

## Examples:
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --type=renderer~microsoft"Tilde Char "windows-sysmon/operational"Tilde Char"