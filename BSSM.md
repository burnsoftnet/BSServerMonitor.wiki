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
<td></td>
</tr>
<tr>
<td>RUNPROGRAM</td>
<td>BSSM_PingManager.exe"</td>
<td></td>
</tr>
<tr>
<td>USE_EVENT_LOG</td>
<td>false</td>
<td></td>
</tr>
<tr>
<td>EVENT_SOURCE</td>
<td>BSSM Processs Manager</td>
<td></td>
</tr>
<tr>
<td>EVENT_LOG</td>
<td>BurnSoft</td>
<td></td>
</tr>
<tr>
<td>EVENT_ID_INFO</td>
<td>690</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
</table>