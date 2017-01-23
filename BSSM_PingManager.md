# BSSM_PingManager

The BSSM_PingManager process is executed by the BSSM Process ever x minutes to start check on the devices.
The BSSM_PingManager will download the list of devices that is manages from the database into an xml file and then it will start going through the xml file and passing parameter to the [BSSM_Pinger](BSSM_Pinger)
Most of the Setting are in the app.config file, and there are some switches to update the settings in the registry and/or the app.config file.

### Switches

<table>
<tr>
<th>Switch</th>
<th>Description</th>
</tr>
<tr>
<td>/help</td>
<td>Displays this information</td>
</tr>
<tr>
<td>/id=<number></td>
<td>Sets the Data Collector ID in the Config file</td>
</tr>
<tr>
<td>/version</td>
<td>Displays Current Version</td>
</tr>
<tr>
<td>/showappsettings</td>
<td>Show the settings for the config file</td>
</tr>
<tr>
<td>/mod</td>
<td>Modify Settings</td>
</tr>
<tr>
<td>/key=Name</td>
<td>App Setting Name use with /mod</td>
</tr>
<tr>
<td>/value=NewValue</td>
<td>New App Setting Value use with /mod</td>
</tr>
<tr>
<td>/moddb</td>
<td>Modify/add Database Settings</td>
</tr>
<tr>
<td>/server=name</td>
<td>New Server Setting Value use with /moddb</td>
</tr>
<tr>
<td>/db=name</td>
<td>Optional New Database Name Setting Value use with /moddb</td>
</tr>
</table>

### app.config

<table>
<tr>
<th>Key</th>
<th>Value</th>
<th>Description</th>
</tr>
<tr>
<td>DataCollectorID</td>
<td>0</td>
<td>Collection ID, Used when you have more then one collector install on other servers, if all on one then leave as 0</td>
</tr>
<tr>
<td>Throttle</td>
<td>5</td>
<td>The number is Ping processes it will spawn out at one time</td>
</tr>
<tr>
<td>PingXTimes</td>
<td>10</td>
<td>Parameter Passed to the Pinger for the number of times to ping the device</td>
</tr>
<tr>
<td>DataLimits</td>
<td>1000</td>
<td>Used for DataPull Option DB, limit the number of rows pulled back for the dataset</td>
</tr>
<tr>
<td>DataPull</td>
<td>XML</td>
<td>Data Pull methods are DB and XML, XML Dumps results to XML file, DB will just pull direct from database</td>
</tr>
<tr>
<td>XMLFILENAME</td>
<td>list_servers.xml</td>
<td>The file name of the Data Dump</td>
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
<td>logs\pingermanager.err.log</td>
<td>Application Error Log, if it breaks, check here</td>
</tr>
<tr>
<td>BUGFILE</td>
<td>logs\pingermanager.debug.log</td>
<td>Application Debug Log, extra messages are sent to this log file to allow you to see what it is doing.</td>
</tr>
<tr>
<td>DB_SERVER"</td>
<td>localhost</td>
<td>MySQL Database Server Name</td>
</tr>
<tr>
<td>DB_NAME</td>
<td>BSSM</td>
<td>MySQL Database Name for this application.</td>
</tr>
</table>