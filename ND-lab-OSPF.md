To set up OSPF

router(config) router ospf 1

for directly connected networks
router(config) 
router(config-router) network (network-address) (wildcard-mask) area 0
for the wildcard-mask do the inverse of the subnetmask
ex:  255.255.255.0 -> 0.0.0.255


