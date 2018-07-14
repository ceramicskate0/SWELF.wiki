# CommandLine Inputs/Args

SWELF will only accept command line inputs for certain reasons.

1. Read EVTX Files and output and findings as a csv file in it runing DIR unless otherwise specified.
2. Dissolve after remote deployment
3. Its passed Help command
4. App is run and told to output findings to CSV instead of send to event log forwarder


## Commands:


**-EVTX_File** C:\..\..\evtx.evtx

     Filepath to EVTX file

**-Output_CSV** C:\..\..\Fileoutput.csv

     Output Matchs as CSV

     If no file path provided it will output in CWD

**-Dissolve**

     Try to Disolve app when its complete

**-Search_Terms** C:\..\..\ [Search.txt](https://github.com/ceramicskate0/SWELF/wiki/%5CLog_Searchs%5CSearch.txt-(SWELF-SEARCH-FILE))

     FileMust be the same as Search.txt when app is installed

**-Find SEARCHTERM**

    Search EVTX file for the single SEARCHTERM

**-Help**

     Display this menu

**-Evtx_folder** C:\..\..\folername\ (Available in version 0.3.1.0 and later)

    Reads all .evtx files in the directory provided

## Example:
SWELF.exe -EVTX_File C:\Filepath\SuspiciousWindowsEvntLog.evtx -OutputCSV Findings.csv -Search_Terms C:\Filepath\Search.txt

SWELF.exe -EVTX_File C:\Filepath\SuspiciousWindowsEvntLog.evtx -OutputCSV C:\FilePath\FleName.csv -Find SEARCHTERMTOFIND detected

SWELF.exe -EVTX_Folder C:\Filepath\ -OutputCSV C:\FilePath\FleName.csv -Search_Terms C:\Filepath\Search.txt


SWELF.exe -EVTX_File C:\Filepath\SuspiciousWindowsEvntLog.evtx -OutputCSV Findings.csv -Find detected -Dissolve
