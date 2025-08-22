### Using ldapdomaindump
- mkdir marvel.local
- cd marvel.local
- sudo ldapdomaindump ldaps://dcip -u 'MARVEL/fcastle' -p Password1

### using bloodhound
- sudo pip install bloodhound
- sudo neo4j console
- neo4j  browser opens up
- login to console
- username: neo4j
- password: neo4j
- sudo bloodhound
- bloodhound tool opens up 
- go to terminal
- in new tab
- mkdir bloodhound
- cd bloodhound-python -d MARVEL.local -u fcastle -p Password1 -ns dcip -c all
- goto bloodhound
- in right hand side upload button
- upload all files created
- view analysis
