SIEM stands for **Security Information and Event Management system**.
 It is a tool that collects data from various endpoints/network devices across the network, stores them at a centralized place, and performs correlation on them.
 ![[Pasted image 20231121002027.png]]
Location Linux stores logs:
- /var/log/httpd : Contains HTTP Request  / Response and error logs.
- /var/log/cron   : Events related to cron jobs are stored in this location.
- /var/log/auth.log and /var/log/secure : Stores authentication related logs.  
- /var/log/kern : This file stores kernel related events.

Some common methods used by these SIEM solutions:
1. Agent/Forwarder
2. Syslog
3. Manual upload
4. Port-Forwarding