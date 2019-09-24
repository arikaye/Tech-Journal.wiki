to set a switch to factory default
unplug switch and re-plug and hold the mode button

an error will appear and after that
enter the command "flash_init"

dir flash will now work

delete config.txt and vlan.dat

delflash:XXXXXXXX

"boot" will set it back to factory state
 



resetting password:

from recovery mode
initialize flash  (flash_init)

rename do not delete config.text
"rename flash:config.text flash:config.old" 

type "boot" to load switch 

now we need to rename the file again to its original name

Switch#rename flash:config.old flash:config.text

Destination filename [config.text]

!--- Press Return or Enter.

Switch#

Sw1# conf t


!--- To overwrite existing secret password

Sw1(config)#enable secret <new_secret_password>

!--- To overwrite existing console password

Sw1(config-line)#line con 0
Sw1(config-line)#password <new_console_password

