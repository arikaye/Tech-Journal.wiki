to set up PAT on a router

first define Inside and Outside interfaces

create an address pool (router ips)
(config)#ip nat pool "name" 100.0.0.200 100.0.0.200 netmask 255.0.0.0 

create a list for those that can use this pool(keep the mask as 0.0.0.255)
(config)#access-list 1 permit 192.168.0.0 0.0.0.255

Overload states that the IP can be used by many (up to 64,000) clients.
(config)#ip nat inside source list 1  pool "name" overload



