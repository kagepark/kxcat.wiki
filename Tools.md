== sh ==
=== run a command to multi nodes ===
<pre class="shell">
# kxcat sh netnode "hostname; date"
netnode-0001: netnode-0001
netnode-0001: Tue Jan 30 10:46:19 PST 2018
netnode-0002: netnode-0002
netnode-0002: Tue Jan 30 10:46:19 PST 2018
netnode-0003: netnode-0003
netnode-0003: Tue Jan 30 10:46:19 PST 2018
</pre>

=== ping test ===
<pre class="shell">
# kxcat ping test,netnode
netnode-0001: ping
netnode-0002: ping
netnode-0003: ping
test-0001: ping
</pre>

=== copy file from mgt node to multi compute nodes ===
<pre class="shell">
# kxcat cp netnode /tmp/test_file /tmp

# kxcat sh netnode ls /tmp/test_file
netnode-0001: /tmp/test_file
netnode-0003: /tmp/test_file
netnode-0002: /tmp/test_file
</pre>