**SYSMON:**
* If your using [SYSMON](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) (Highly recommended) and want a starting point for a config file there is a 1 size fits all config file at https://github.com/SwiftOnSecurity/sysmon-config. This will further reduce logs created and sent to SIEM. There is also a good one here https://github.com/ion-storm/sysmon-config. Need a SIEM? AlienVault and Security Onion(with Elk stack) is a good free placed to start.

**POWERSHELL SCRIPT BLOCK LOGS:**
* Enabling this is required for full SWELF operation and for you the end user to get full visibility into what is going on with Powershell on your endpoint.

REF: https://docs.microsoft.com/en-us/powershell/wmf/5.0/audit_script