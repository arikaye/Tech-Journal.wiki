to display portSTP status:
switch#show spanning-tree detail

to find the root bridge you could run "show spanning-tree detail" on each switch untill it says it is the root bridge. or you could locate the root bridge MAC address from any switch by running the same command and then find the device with that mac address. There are a few other ways as well.


to show VLAN ID and MAC address of a switch:
switch# show int vlan1