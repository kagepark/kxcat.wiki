== Change directory ==
<pre class="shell">
# cd sbin
</pre>

== run Uninstall script ==
<pre class="shell">
# ./uninstall_xcat.sh
Are you sure remove xCAT and KxCAT (y/[n])?y
Power off whole nodes
Remove nodes
Handling localhost in /etc/hosts.
Handling mgt in /etc/hosts.
Getting reverse zones, this may take several minutes for a large cluster.
Completed getting reverse zones.
Updating zones.
Completed updating zones.
Restarting named
Restarting named complete
Updating DNS records, this may take several minutes for a large cluster.
Completed updating DNS records.
DNS setup is completed
Stop daemons
Uninstall xCAT
Stopping xcatd (via systemctl): [ OK ]
Stopping conserver (via systemctl): [ OK ]
</pre>