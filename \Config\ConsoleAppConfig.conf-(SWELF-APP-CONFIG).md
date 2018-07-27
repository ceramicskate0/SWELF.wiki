## **ConsoleAppConfig.conf**

### Summary:

> This file provides configuration information to the application on.


Commands:

  **Log_Collector**={IPv4 of place to send some form of eventlog over port 514}
  
  **Log_Collector1-5**={IPv4 of place to send some form of eventlog over port 514}
  
  **output_format**={"xml" or "data" or "syslog" or "syslogxml"}

  **central_app_config** ={http://{IP or URL with or without uncommonport socket}/DirPath to dir containing config files}

  **central_plugin_search_config** ={http://{IP or URL with or without uncommonport socket}/DirPath to dir containing Search file}

  **central_search_config**={http://{IP or URL with or without uncommonport socket}/DirPath to dir containing search files}

 **log_level**  ={It will search windows event log for severity level of event log and return just those logs}{ "verbose","infomrtaion","warning","critical"}


### EXAMPLE:

 **example**(Send Data): Log_Collector=10.0.0.3
 
 **example**(Send Data): Log_Collector1=10.0.0.1
 
 **example**(Send Data)(max collector number): Log_Collector5=10.0.0.2
 
 **example**(Dont Send Data): Log_Collector=
 
 **example**(Dont Send Data): 
 
 **example**: outputformat=syslog

 **example**: central_app_config=http://127.0.0.1:8080/SWELF/examples/Config/

 **example**: log_level=infomrtaion
