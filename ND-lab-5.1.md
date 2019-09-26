to configure a static NAT interfaces:
on a router:
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/#
R1(config-if)#ip address XXXXXXXX 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address XXXXXX 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit

on another router
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/#
R0(config-if)#ip address XXXXXXX 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address XXXXXX 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit


to configure routing
R1(config)#ip route XXXXXXX 255.0.0.0 XXXXXXXX(this will select the route to take when sending out packets)

To configue Static NAT:(assign a inside and outside interface)
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit

To crate a static rule:
R1(config)#ip nat inside source static XXXXXX XXXXXX 

