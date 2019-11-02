to set up BGP


set up router instance
router(config) router bgp (AS-number)


to identify peers
router(config-router) neighbor (Ip of peer) remote-as (AS# of peer)
for all directly connected networks


to advertise networks in that AS. in BGP
router(config-router) network (directly connected network) mask (subnet mask)


to advertise pre-existing routes
router(config)router ospf 1
router(config-router) default-information originate
router(config-router) exit
router(config) router bgp (AS-number)
router(config-router) redistribute ospf 1
router(config-router) exit


      

 
