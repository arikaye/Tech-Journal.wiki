router> "Enable" - gets you into privileged mode (router<#)
router># "config t" - gets you into configuration mode (router(config)#)
router(config-if)# - is the interface config mode

to allow console access:
ex:
Switch(config)#line con 0
Switch(config-line)#password XXXXX
Switch(config-line)#logging synchronous
Switch(config-line)#login
Switch(config-line)#history size 15
Switch(config-line)#exec-timeout 6 45

to allow telnet access:
ex:
Switch(config)#line vty 0 15
Switch(config-line)#exec-timeout 8 20
Switch(config-line)#password XXXXX
Switch(config-line)#logging synchronous
Switch(config-line)#login
Switch(config-line)#history size 15

to set host name:
switch(config)# hostname XXXXX

to set a password: 
switch(config)# enable secret XXXXX

to set password encryption:
switch(config)# service password encryption

To set a switch with a ip address:
ex:
Switch(config)#interface Vlan1
Switch(config-if)#ip address 192.168.1.2 255.255.255.0
Switch(config-if)#ip default-gateway 192.168.1.1

"no shut down is a command use to keep a device from shutting down and keeping config settings