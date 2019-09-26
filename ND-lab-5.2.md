to set up PAT on a router

first define Inside and Outside interfaces

create an address pool
1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0 