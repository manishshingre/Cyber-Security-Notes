
## System Enumeration
- systeminfo
- (optional) systeminfo | findstr /B /C: "OS Name" /C:"OS Version" /C: "System Type"
- wmic qfe
- wmic logicaldisk get caption, description,providername


## User Enumeration
- shell
- whoami
- whoami /priv
- whoami /groups
- net user
- net user username
- net localgroup
- net localgroup administrators

## Network Enumeration
- ipconfig
- ipconfig /all
- arp -a
- if there is an extra ip than it is suspuscious
- route print
- you can get any extra network if there
- netstat -ano

## Password Enumeration
- findstr /si password \*.txt
- cd ..
- findstr /si password \*.txt \*.ini \*.config

## Firewall/Antivirus Enumeration
- sc query windefend
- sc queryex type= service
- netsh advfirewall firewall dump
- netsh firewall show state
- netsh firewall show config

## Using Automated tools
- You can upload any exe or folder into compromised machine via meterpreter by following command
- upload filepath
- If you dont have rights to execute any executables on the machine or if running an exe is failing and you cannot move ahead then in meterpreter session
- run post/multi/recon/local_exloit_suggester
