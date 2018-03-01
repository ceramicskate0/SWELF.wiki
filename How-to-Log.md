In the Windows World [Logging](https://msdn.microsoft.com/en-us/library/windows/desktop/aa385780(v=vs.85).aspx) is some what complicated but not impossible.
1. Lets start with identifying what we want [Start here](https://msdn.microsoft.com/en-us/library/windows/desktop/aa363667(v=vs.85).aspx)(thats on you/the business) keep in mind that IO ops are a thing and logging **everything ** will slow the system down but dont panic and not log anything the OS can log alot and not slow down to much. 
* Word of advise unless your system is super fast leave logging of permission usage and process tracking alone. Consider Sysmon.

