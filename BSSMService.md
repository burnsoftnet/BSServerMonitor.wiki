# BSSMService

The BSSMService Is the main process that runs on a desktop or server as a service. This will then run the [BSSM](BSSM) process which will manage the run times for all the other processes. All Setting are stored in the app.config ( BSSMService.exe.config ) file in the Settings tree.

### AppSettings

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
<td>DO_HEALTH_CHECK</td>
<td>false</td>
<td>Enable heath check to see if the process is working properly</td>
</tr>
<tr>
<td>SHORTPATH</td>
<td>~1</td>
<td>DOS 8 bit ShortPath Version</td>
</tr>
<tr>
<td>TIMER_INTERVAL</td>
<td>15</td>
<td>Timer Interval for Health Check</td>
</tr>
<tr>
<td>EVENT_SOURCE</td>
<td>BSSM Service Controller</td>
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
<td>EVENT_ID_ERROR</td>
<td>710</td>
<td>The Windows NT Event Log Error ID</td>
</tr>
</table>

