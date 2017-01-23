# About

The BSSM is the main process, even though [BSSMService](BSSMService) is the one that kicks it off, the BSSM is Manager and Task Scheduler of this Project. All the Settings are stored the in AppSettings of the app.config ( BSSM.exe.config )

## Child Processes

[BSSM_PingManager](BSSM_PingManager) <br/>
[DBMaint](DBMaint)  <br/>
[BSSM_ColHealth](BSSM_ColHealth) <br/>
[BSSM_NMAP](BSSM_NMAP) <br/>
[BSSM_WebManager](BSSM_WebManager) <br/>
[BSPortManager](BSPortManager) <br/>

## AppSettings

<table>
<tr>
<th>Key</th>
<th>Value</th>
<th>Description</th>
</tr>
<tr>
<td>DEBUG</td>
<td>false</td>
<td>Enable Debugging Log</td>
</tr>
<tr>
<td>CONSOLE</td>
<td>false</td>
<td>Push Messages to console window ( not useful when running as a service )</td>
</tr>
<tr>
<td>LOGFILE</td>
<td>logs\bssm.err.log</td>
<td>Application Error Log, if it breaks, check here</td>
</tr>
<tr>
<td>BUGFILE</td>
<td>logs\bssm.debug.log</td>
<td>Application Debug Log, extra messages are sent to this log file to allow you to see what it is doing.</td>
</tr>
<tr>
<td>SHORTPATH</td>
<td>~1</td>
<td>DOS 8 bit ShortPath Version</td>
</tr>
<tr>
<td>TIMER_INTERVAL</td>
<td>15</td>
<td>Pinger Timer Interval, Run PingManager every x minutes</td>
</tr>
<tr>
<td>RUNPROGRAM</td>
<td>BSSM_PingManager.exe"</td>
<td>PingManager Executable</td>
</tr>
<tr>
<td>USE_EVENT_LOG</td>
<td>false</td>
<td>Enabled messages and error to send to the Windows NT Event Log</td>
</tr>
<tr>
<td>EVENT_SOURCE</td>
<td>BSSM Processs Manager</td>
<td>The Source name used for the Windows NT Event Log</td>
</tr>
<tr>
<td>EVENT_LOG</td>
<td>BurnSoft</td>
<td>The Windows NT Eventlog to put the messages in.</td>
</tr>
<tr>
<td>EVENT_ID_INFO</td>
<td>690</td>
<td>The Windows NT Event Log Information ID</td>
</tr>
<tr>
<td>EVENT_ID_WARN</td>
<td>700</td>
<td>The Windows NT Event Log Warning ID</td>
</tr>
<tr>
<td>EVENT_ID_ERROR"</td>
<td>710</td>
<td>The Windows NT Event Log Error ID</td>
</tr>
<tr>
<td>RunOnFirstRun</td>
<td>true</td>
<td>When the Service First Starts up, Run the Ping Manager</td>
</tr>
<tr>
<td>DBMAINT_ENABLED</td>
<td>true</td>
<td>Enabled Database Maintenance App</td>
</tr>
<tr>
<td>DBMAINT_TIMER_INTERVAL</td>
<td>60</td>
<td>Check Database with DB Maintenance App Every x minutes</td>
</tr>
<tr>
<td>DBMAINT_TIMER_APP</td>
<td>dbmaint.exe</td>
<td>DB Maintenance App Executable</td>
</tr>
<tr>
<td>COLHEALTH_ENABLED</td>
<td>false</td>
<td>Enabled Collector Health.  If you have other collectors then enable this so ensure that they are monitored, but if you are just using the main server for pinging ( recommended with small environments ) then leave to false</td>
</tr>
<tr>
<td>COLHEALTH_APP</td>
<td>BSSM_ColHealth.exe</td>
<td>Health Check Collector App</td>
</tr>
<tr>
<td>COLHEALTH_APP_xTimesInterval</td>
<td>2</td>
<td>Max Interval Times before saying, hey this hasn't reported back, If the pinger is running every 15 minutes then it will activate when it has not reported back in 15 minutes time X amount, in this case 2 which will be 30 minutes</td>
</tr>
<tr>
<td>COLLECTDATA_ENABLED</td>
<td>false</td>
<td>The Collect Data routine will use nmap to gather information from the device such as open ports and trace routes</td>
</tr>
<tr>
<td>COLLECTDATA_APP</td>
<td>BSSM_NMAP.exe</td>
<td>The Collector Executable to use.</td>
</tr>
</tr>
<tr>
<td>COLLECTDATA_APP_ARG</td>
<td>/gatherdata</td>
<td>the Parameter to pass to the Collector App to start gathering data from the devices assigned to this collector</td>
</tr>
<tr>
<td>COLLECTDATA_TIME_HOUR</td>
<td>09</td>
<td>The Hour to start collecting data, 00-23 format</td>
</tr>
<tr>
<td>COLLECTDATA_TIME_MINUTE</td>
<td>00</td>
<td>The minute of the COLLECTDATA_TIME_HOUR to start on, 00-59 format</td>
</tr>
<tr>
<td>PROCESSDATA_APP</td>
<td>BSSM_NMAP.exe</td>
<td>The Preocess Data will process the information tht was collected from the Collect Data Routine</td>
</tr>
<tr>
<td>PROCESSDATA_APP_ARG</td>
<td>/processdata</td>
<td>the Parameter to pass to the Collector App to start processing data from the results from the /gatherdata switch/td>
</tr>
<tr>
<td>PROCESSDATA_TIME_HOUR</td>
<td>10</td>
<td>The Hour to start processing data, 00-23 format</td>
</tr>
<tr>
<td>PROCESSDATA_TIME_MINUTE</td>
<td>00</td>
<td>The minute of the PROCESSDATA_TIME_HOUR to start on, 00-59 format</td>
</tr>
<tr>
<td>DO_DAILY_ARCHIVE</td>
<td>false</td>
<td>The Do Daily Archive will sum up and average out all the results for the day.  Only one Server needs to perform this task</td>
</tr>
<tr>
<td>DO_DAILY_ARCHIVE_TIME_HOUR</td>
<td>00</td>
<td>The Hour to start daily archive of raw ping data, 00-23 format</td>
</tr>
<tr>
<td>DO_DAILY_ARCHIVE_TIME_MINUTE</td>
<td>10</td>
<td>The minute of the DO_DAILY_ARCHIVE_TIME_HOUR to start on, 00-59 format</td>
</tr>
</tr>
<tr>
<td>DO_MONTHLY_ARCHIVE</td>
<td>false</td>
<td>Time to check to see if it is the start of the month to run the monthly wrap up</td>
</tr>
<tr>
<td>DO_MONTHLY_ARCHIVE_TIME_HOUR</td>
<td>00</td>
<td>The Hour to start monthly archive of Daily Summary of the raw ping data, 00-23 format</td>
</tr>
<tr>
<td>DO_MONTHLY_ARCHIVE_TIME_MINUTE</td>
<td>40</td>
<td>The minute of the DO_MONTHLY_ARCHIVE_TIME_HOUR to start on, 00-59 format</td>
</tr>
<tr>
<td>WEBCHECK_ENABLED</td>
<td>false</td>
<td>Application to Check Websites</td>
</tr>
<tr>
<td>WEBCHECK_APP</td>
<td>BSSM_WebManager.exe</td>
<td>WebCheck Executable Name</td>
</tr>
<tr>
<td>WEBCHECK_INTERVAL</td>
<td>10</td>
<td>Interval in minutes to run the WebCheck App</td>
</tr>
<tr>
<td>PORTCHECK_ENABLED"</td>
<td>false</td>
<td>Application to Check the Health of the ports</td>
</tr>
<tr>
<td>PORTCHECK_APP"</td>
<td>BSPortManager.exe"</td>
<td>Port Check Executable</td>
</tr>
<tr>
<td>PORTCHECK_INTERVAL</td>
<td>10</td>
<td>Interval in minutes to run the Port Check App</td>
</tr>
</table>

**NOTE: ALOT OF THIS CAN BE CONFIGURED THROUGH THE [BSSM_Setup](BSSM_Setup) App.**