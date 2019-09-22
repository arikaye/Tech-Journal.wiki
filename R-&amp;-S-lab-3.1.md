to set a password with encryption:
switch(config)#enable password XXXXX
switch(config)#enable secret student
switch(config)#service password-encryption 

to set a name for remote logins:
switch(config)# ip domain-lookup
switch(config)# ip domain-name ari.com
switch(config)# ip name-server "ip"
switch(config)# username ari privilege 15 password 0 XXXXX

to set upp SSH 
switch(config)# crypto key generate rsa
switch(config)# ip ssh authentication-retries 3
switch(config)# ip ssh time-out 120

configure LINE:
switch(config)# line con 0
switch(config-line)# password XXXXX
switch(config-line)# login local
switch(config-line)# exec-timeout 0 0
switch(config-line)# logging synchronous 
switch(config-line)# line vty 0 15
switch(config-line)# password XXXXX
switch(config-line)# login local
switch(config-line)# exec-timeout 00
switch(config-line)# logging synchronous
switch(config-line)# transport synchronous
switch(config-line)# transport input ALL
switch(config-line)# do wr (this will save the configuration)

to show the MAC address table:
switch#SH MAC address-table

