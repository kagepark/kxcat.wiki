# Requirements
1. It need minimum two network devices.
2. require services
- dhcp, nfs, dns, tftp, http, ntp
3. require packages
- syslinux, ssh, git, screen, grep, coreutils, net-tools, sed, gawk, wget, ipmitool, net-snmp-utils, yum, rpm


# Update config file
`$ cd <KxCAT Home Directory>`

`$ vi etc/kxcat.cfg`

# Make Server Mac Address file
`$ vi sbin/server_list.cfg`

- Mac address format in server_list.cfg file

`<node number>|<mac address>|[<node's IPMI IP Address>]`


# example1) MGT node can access BMC IP.
`
1|0c:c4:7a:f3:ae:44|
2|ac:1f:6b:09:a0:9c|
3|0c:c4:7a:f2:d2:46|
4|0c:c4:7a:f3:ae:5a|
5|0c:c4:7a:f3:ae:50|
`
`
# kxcat nodes
Nodes       Hostname          Alias    Mode H.C. OS State
n00001 netnode-0002                 netboot ipmi netbooting
n00002 netnode-0003                 netboot ipmi booted
n00003    test-0001 aliastest-0001     boot ipmi booted
n00004 netnode-0001                 netboot ipmi booted

# kxcat hosts
    hostname     BMC IP  Node IP          Node MAC
netnode-0001 10.4.150.1 10.4.2.1 0b:c4:7a:ae:f3:51
netnode-0002 10.4.150.2 10.4.2.2 0b:c4:7a:ae:f3:43
netnode-0003 10.4.150.3 10.4.2.3 ab:1f:6b:a0:93:9c
   test-0001 10.4.151.4 10.4.1.1 0c:c4:7a:a3:fe:5a
`
