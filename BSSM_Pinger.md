# BSSM_Pinger

The BSSM_Pinger console command is a child of the BSSM_PingManager process which will ping the device that is passed to it and store the results in the database.  This process will ping the device x many times to determine if the device is up, slow or down.

There are many pingers that will ping a device once, if it is not reachable it is down, which is usually good for small local networks, but for WANs a device can be down the first 5 pings, but up the next 2 and then down 3, which usually means that the site connection is slow, but now down.  So since it was reachable 2 out of 10 times [try=x], then the device is marked as slow, and not down.  In order for a device to be down it will have to fail all the amount set for the tries.

## Switches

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

