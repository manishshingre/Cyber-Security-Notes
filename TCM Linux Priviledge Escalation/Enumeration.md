### System Enumeration

hostname
uname -a 
cat /proc.version
cat /etc/issue
lscpu
ps aux

### User Enumeration

whoami
id
sudo -l
cat /etc/passwd
cat /etc/shadow
cat /etc/group
history

### Network Enumeration

ip a
route
ip route
arp - a
ip neigh
netstat -ano

### Password Hunting

grep --color=auto -rnw '/' -ie "PASSWORD=" --color=always 2> /dev/null
locate password | more
find / -name id_rsa 2> /dev/null
