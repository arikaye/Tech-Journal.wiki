to set up vlans on a network

switch(config)# vlan (#)
switch(config-vlan)#name (name)
switch(config-vlan)#exit


to set port mode the port or range of ports

switch(config-if)switchport mode access
switch(config-if)switchport mode trunk


to assign ports to a vlan

switch(config-if)switchport access vlan (#)