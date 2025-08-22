Done on api-brute-force-demo
- sudo docker-compose build
- sudo docker-compose up


### Attacking login functionality
- Explore login functionality
- username: admin and pasword anything
- capture the request in burp 
- send to intruder
- choose proper passwordlist file
- and run the attack
- you will get the password
- goto login page test the password it should work
- password:ramirez

### Using ffuf
- copy request to a text file
- ffuf -request req.txt -request-proto http -w wordlistfile -mc 200 

- Another user exists in the same application find the username and password for that user



Answer:
-  captue the request to login
- send to intruder, apply placeholder to username only and select payload, attack
- do the same for password also

- 