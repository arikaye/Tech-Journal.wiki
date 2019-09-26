to create DHCP pools:
go to the DHCP server,
- Default gateway is the router address for a VLAN
- Leave DNS at 0.0.0.0
- Start IP address -the first IP that you want to assign (starting at 20,50, or 100)
- Subnet Mask for that VLAN
- Maximum Users - set this close to the requirements in your Subnet Table
- TFTP leave at 0.0.0.0

IP helper address (is the address of the DHCP server)
Assigning ip helper addresses
In the core switch: interface to a vlan then use the command “ip helper-address (DHCP server address)” 


