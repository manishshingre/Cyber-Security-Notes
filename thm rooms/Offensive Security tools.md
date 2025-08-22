## Hydra
```
`hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V` 
```
- The login page is only `/`, i.e., the main IP address.
- The `username` is the form field where the username is entered
- The specified username(s) will replace `^USER^`
- The `password` is the form field where the password is entered
- The provided passwords will be replacing `^PASS^`
- Finally, `F=incorrect` is a string that appears in the server reply when the login fails

## Gobuster: subdomain Enumeration
```
gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -r
```
di is for directory enum
dns for subdomain

 -x .php,.js     =   For specific file extension
 
## SQLMAP
```
sqlmap -u http://sqlmaptesting.thm/search/cat=1 --dbs
```

--dbs to extract all database names
-D database_name --tables to extract tables from database
-D database_name -T table_name --dump  to view all data inside the table.
