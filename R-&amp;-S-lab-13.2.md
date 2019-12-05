how to set up DHCP snooping


turn on dhcp snooping on switch
- router(config)# ip dhcp snooping


enable it on vlans
- router(config)# ip dhcp vlan #


set interface faceing the DHCP server as trusted
- router(config)# interface (interface)


- router(config-if)# ip dhcp snooping trust
