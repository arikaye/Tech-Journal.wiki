how to set up a router to use IPv6

- give it a prefix: 
router(config)# Ipv6 general-prefix (name) X:X:X:X::/XX (ipv6 address)

- assign that prefix to a port:
router(config-if)# Ipv6 address (name of prefix) ::0:0:0:1/XX

- enable Ipv6 local routing:
router(config)# ipv6 unicast-routing


to use isp interfaces with ipv6

- to ports connected to computers who are set to use Ipv6
router(config-if) ipv6 address autoconfig

"no shutdown"

