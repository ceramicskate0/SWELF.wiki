How to use SWELF in production as a Scheduled Task.
1. SWELF is designed primarily to be run as a scheduled task. ([WHY?](https://msdn.microsoft.com/en-us/library/windows/desktop/aa382140(v=vs.85).aspx)). This primarily avoids some security concerns, password exposure issues, UAC issues, and permission issues for me the developer and provides you the user a native secure way to run a exe in a high integrity context without exposing the credentials (assuming proper security configurations are applied to the OS). This also allow you the Admin to determine how often you want logs or the program to run without needing to configure the application. Additionally, this allow for better and easier GPO based deployments and implementations. Want to know how See ## [The Docs:](https://github.com/ceramicskate0/SWELF/wiki/%5CConfig%5C)the D

2. How to use SWELF in production as a EVTX Analizer.
See ## [The Docs:](https://github.com/ceramicskate0/SWELF/wiki/CommandLine-Inputs-Args-for-local-usage)


 