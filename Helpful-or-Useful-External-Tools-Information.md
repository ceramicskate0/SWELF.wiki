None of the projects below have i created or maintain.

## **SYSMON:**
* If your using [SYSMON](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) (Highly recommended) and want a starting point for a config file there is a 1 size fits all config file at https://github.com/SwiftOnSecurity/sysmon-config. This will further reduce logs created and sent to SIEM. There is also a good one here https://github.com/ion-storm/sysmon-config. Need a SIEM? AlienVault and Security Onion(with Elk stack) is a good free placed to start. Here is information on syslog https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon

## **POWERSHELL SCRIPT BLOCK LOGS:**
* Enabling this is required for full SWELF operation and for you the end user to get full visibility into what is going on with Powershell on your endpoint.

REF: https://docs.microsoft.com/en-us/powershell/wmf/5.0/audit_script

## **Detect Injected Thread:**
* Used for Memory resident malware (fileless malware) often uses a form of memory injection to get code execution. Get-InjectedThread looks at each running thread to determine if it is the result of memory injection.

REF: https://gist.github.com/jaredcatkinson/23905d34537ce4b5b1818c3e6405c1d2

## **PowerForensics:**
PowerForensics provides an all in one platform for live disk forensic analysis

REF: https://github.com/Invoke-IR/PowerForensics

## **DeepBlueCLI:**
DeepBlueCLI 2.0. Eric Conrad, Backshore Communications, LLC. deepblue at backshore dot net.

REF: https://github.com/sans-blue-team/DeepBlueCLI

## **Revoke Obfuscation:**
Revoke-Obfuscation is a PowerShell v3.0+ compatible PowerShell obfuscation detection framework.

REF: https://github.com/danielbohannon/Revoke-Obfuscation

# **References on where to start finding what to hunt for (Searchs.txt):**

### Help/starting place for Log Hunting

* [Living of the Land repo](https://github.com/api0cradle/LOLBAS)

* [Testing and Reference repo](https://github.com/redcanaryco/atomic-red-team)