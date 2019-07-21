# Summary:

SWELF is a C# application that will read you stored event logs, analyze them, and store/forward them to what yo have configured. This cuts down on junk logs you SIEM will see. This saves on data usage for your SIEM's input and help with analysis. SWELF attempts to be a drop and run application. It has no GUI but does tell you everything through your windows [Eventlog](https://docs.microsoft.com/en-us/windows/win32/wes/windows-event-log) service. It will register its own log and communicate with you that way. It is a logging agent after all. The developer did set out to make it as simple an app as possible and as such all design decisions are intended to reflect that train of thought.

SWELF will also take steps to Identify log tampering and attempts to tamper with SWELF. 