## **ConsoleAppConfig.conf**

### Summary:

Provides configuration information to the application on,
All commands Below:

  Log_Collector={IPv4 of place to send some form of eventlog over port 514}
  
  Log_Collector1-5={IPv4 of place to send some form of eventlog over port 514}
  
  output_format={"xml" or "data" or "syslog" or "syslogxml"}

### EXAMPLE:

 **example**(Send Data): Log_Collector=10.0.0.3
 
 **example**(Send Data): Log_Collector1=10.0.0.1
 
 **example**(Send Data)(max collector number): Log_Collector5=10.0.0.2
 
 **example**(Dont Send Data): Log_Collector=
 
 **example**(Dont Send Data): 
 
 **example**: outputformat=syslog
