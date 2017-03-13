The BSSM_ColHealth application will check the collector health to make sure it has reported back in the last x many minutes.  If the results are greater then expected, this application will move the clients from the collector to the master server.  This way none of the results are missed, while the collector is down.  once it has detected that the collector is backup and running it will move the clients back to that collector.


<table>
<tr>
<th>switch</th>
<th>description</th>
</tr>
<tr>
<td>/xtime=[number]</td>
<td>Time the interval to set the threshold</td>
</tr>
<tr>
<td>/interval=[number]</td>
<td>the interval that is used for pinging on the collectors ( default is 15 minutes )</td>
</tr>
<tr>
<td>/forcerevert</td>
<td>why wait, till it see that it is back up and running, force it move the clients back, also paired with the /collectorid switch.</td>
</tr>
<tr>
<td>/forcemove</td>
<td>force a move before it auto detects it, also paired with the /collectorid switch.</td>
</tr>
<tr>
<td>/collectorid=[id]</td>
<td>The collector ID number to move clients from or back to</td>
</tr>
</table>
<br/>
<b>Example: MOVE FROM MASTER TO COLLECTOR</b><br/>
`bssm_colhealth.exe /forcerevert /collectorid=2`
<br/>
<b>Example: MOVE FROM COLLECTOR TO MASTER</b><br/>
`bssm_colhealth.exe /forcemove /collectorid=2`
<br/>