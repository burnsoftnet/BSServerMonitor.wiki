# BSSM_Pinger

The BSSM_Pinger console command is a child of the [BSSM_PingManager](BSSM_PingManager) process which will ping the device that is passed to it and store the results in the database.  This process will ping the device x many times to determine if the device is up, slow or down.

There are many pingers that will ping a device once, if it is not reachable it is down, which is usually good for small local networks, but for WANs a device can be down the first 5 pings, but up the next 2 and then down 3, which usually means that the site connection is slow, but now down.  So since it was reachable 2 out of 10 times [try=x], then the device is marked as slow, and not down.  In order for a device to be down it will have to fail all the amount set for the tries.

### Switches

<table>
<tr>
<th>Switch</th>
<th>Description</th>
</tr>
<tr>
<td>/try=[number]</td>
<td>Try Pinging the device x amount of times</td>
</tr>
<tr>
<td>/sid=[number]</td>
<td>Device/Server Identifier, used for database inserts</td>
</tr>
<tr>
<td>/server=[servername]</td>
<td>The Server Name or IP Address that is going to be pinged</td>
</tr>
<tr>
<td>/ip=[IPADDRESS]</td>
<td>The IP Address of the device, used as a backup just incase the name doesn't resolve.</td>
</tr>
</table>

## app.config

The app.config file ( BSSM_Pinger.exe.config ) file will also store other settings under the "appSettings"

### App Settings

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
<td>logs\pinger.err.log</td>
<td>Application Error Log, if it breaks, check here</td>
</tr>
<tr>
<td>BUGFILE</td>
<td>logs\pinger.debug.log</td>
<td>Application Debug Log, extra messages are sent to this log file to allow you to see what it is doing.</td>
</tr>
<tr>
<td>PING_TIMEOUT</td>
<td>1500</td>
<td>The acceptable amount of time before the ping expires and returns as down</td>
</tr>
<tr>
<td>REPEAT_EVT_HRS</td>
<td>4</td>
<td>Look back x amount of hours before repeating an alert in the Events section</td>
</tr>
<tr>
<td>USETRACE</td>
<td>false</td>
<td>Use the trace data if available to determine where the the connect is dead at.</td>
</tr>
</table>