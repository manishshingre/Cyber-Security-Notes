Done on api-midcourse capstone

Explore the applicaion

- Register a user
- login
- place an order
- track that order
- inspect cookie
- in burp check traffic
- see order coffee request it inputs email by default from cookie 
- created another account
- try placing order in behalf of alex and track that order as well
- done by changing email and cookie
- use jwt tool to crack the token
- jwt_tool -C -d /usr/share/wordlists/rockyou.txt 'token'
- ffuf -u http://localhost/v1/FUZZ -w /usr/share/wordlists/dirb/big.txt -e .php
- you can see /admin
- ffuf -u http://localhost/v1/admin/FUZZ -w /usr/share/wordlists/dirb/big.txt -e .php
- you can see /orders.php
- search it and you can see all the orders
- copy any orderid and track it you can see bola here
- 