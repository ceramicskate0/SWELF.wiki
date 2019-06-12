# Steps:
1. Download app latest [Release](https://github.com/ceramicskate0/SWELF/releases)

2. Place the exe in a directory you want it to run from. (Program files (recommended), appdata, your desktop) (it should stay in that location for its lifetime)

3. Decide how to execute it See the modes to Execute SWELF [HERE](https://github.com/ceramicskate0/SWELF/wiki/How-to-Execute-SWELF)

4. Now you have options. Double click the app and run it one time to have it build out its default config (default depends on version) **OR ** place the directories and files located in repo's [Example](https://github.com/ceramicskate0/SWELF/tree/master/examples) folder in the same dir as the app. The ways to execute SWELF include but ar enot limited to Scheduled task, run key, startup folder, script, etc...

Configuration:
- App will make files it needs, but you can do this aswell.
- Once the app has the files it needs the user (you) modifies the config files ConsoleAppConfig.conf and Search.txt.
- [Search.txt](https://github.com/ceramicskate0/SWELF/wiki/%5CLog_Searchs%5CSearch.txt-(SWELF-SEARCH-FILE)) is what the app will use to search log files to find what you want.
- [ConsoleAppConfig.conf](https://github.com/ceramicskate0/SWELF/wiki/%5CConfig%5CConsoleAppConfig.conf-(SWELF-APP-CONFIG)) will tell SWLF what to do with the logs it finds.

4. App has not visual output so any errors it has will be logged to its "SWELF_Logs" folder into a log file and/or its own Windows Eventlog. (The app will manage the max size of the local text log file, which varies based on drive size for the drive the app is in)

