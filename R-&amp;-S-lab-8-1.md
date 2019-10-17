to enable sticky port security and set violation

Switch(config)#interface range fastEthernet 0/1-24
Switch(config-if-range)#switchport mode access 
Switch(config-if-range)#switchport port-security 
Switch(config-if-range)#switchport port-security maximum ##
Switch(config-if-range)#switchport port-security mac-address sticky
Switch(config-if-range)#switchport port-security vio shut


displays port security data
Switch# sh port-security
Switch# sh port-security addresses
Switch# sh port-security interface fastethernet 0/1

when interfaced to a port or range of ports the "shutdown" command will shutdown the port(s)
