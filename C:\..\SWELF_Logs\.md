## **Error_Log.txt**

Contains application output that will be stored locally. App will manage file so it doesnt grow without limit. It does this via this statement "Log_App_Log_File.Length > Drives_Available_Space * .0001" if true it deletes this files and replaces it. It will store the same data in its own Windows Event Log (that you manage size of). 