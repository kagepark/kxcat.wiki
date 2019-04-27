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