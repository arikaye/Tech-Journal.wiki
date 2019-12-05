how to configure SNMP

- router(config)# snmp-server community (name) RW (Read & write)

configuring SYSLOG

- router(config)# no logging console

- router(config)# service timestamps log datetime msec

- router(config)# service timestamps debug datetime mse

- router(config)# logging userinfo

- router(config)# logging trap debugging

- router(config)# logging (ip of SYSLOG server)

- router(config)# logging on