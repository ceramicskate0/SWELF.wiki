In the Windows World [Logging](https://msdn.microsoft.com/en-us/library/windows/desktop/aa385780(v=vs.85).aspx) is some what complicated but not impossible.
> 1. Lets start with identifying what we want [Start here](https://msdn.microsoft.com/en-us/library/windows/desktop/aa363667(v=vs.85).aspx), [Here](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd772712(v=ws.10)), and [Here](https://docs.microsoft.com/en-us/powershell/wmf/5.0/audit_script) (but its up to you/the business what gets turned on) keep in mind that IO ops are a thing and logging everything will slow the system down but dont panic and not log anything the OS can log alot and not slow down to much. 
* Word of advise unless your system is super fast leave logging of permission usage and process tracking alone. Consider Sysmon.
Want more follow this [Link](https://github.com/ceramicskate0/SWELF/wiki/Helpful-or-Useful-External-Tools-Information)

> 2. [Microsoft Recommendations can be found here](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)

Reference Sites/Good reads on what other think you should log:

> - [Security minded Monitoring](https://www.malwarearchaeology.com/cheat-sheets)
> - [Lateral Movement Detection](https://www.jpcert.or.jp/english/pub/sr/20170612ac-ir_research_en.pdf)
> - [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon) with [Example starting Config](https://github.com/SwiftOnSecurity/sysmon-config)

