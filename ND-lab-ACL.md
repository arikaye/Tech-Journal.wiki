Standered ACL 


router(config)# ip access-list standard (name of list)

router(config-std-nacl)# deny host 10.157.22.26 (for a specific ip address) 

router(config-std-nacl)# deny 10.16.4.0 0.0.0.255 (for a whole network)

router(config-std-nacl)# permit any (need to add this each time or packets will be automatically denied)


Exstended ACL


router(config)# ip access-list extended (name of list)

router(config-nacl)#deny tcp host 10.0.0.2 host 10.0.1.2 eq 80 

router(config-nacl)# deny tcp 10.0.0.0 0.0.0.255 10.0.1.0 0.0.0.255 eq 23 

router(config-nacl-myacl)# permit ip any any 


to apply ACL rule to a interface

router(config)# interface FastEthernet 0/1

router(config-if)# ip access-group (name or list) (in/out)