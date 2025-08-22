An application is vulnerable to attack when:

- User-supplied data is not validated, filtered, or sanitized by the application.
    
- Dynamic queries or non-parameterized calls without context-aware escaping are used directly in the interpreter.
    
- Hostile data is used within object-relational mapping (ORM) search parameters to extract additional, sensitive records.
    
- Hostile data is directly used or concatenated. The SQL or command contains the structure and malicious data in dynamic queries, commands, or stored procedures.
    

Some of the more common injections are SQL, NoSQL, OS command, Object Relational Mapping (ORM), LDAP, and Expression Language (EL) or Object Graph Navigation Library (OGNL) injection. The concept is identical among all interpreters. Source code review is the best method of detecting if applications are vulnerable to injections. Automated testing of all parameters, headers, URL, cookies, JSON, SOAP, and XML data inputs is strongly encouraged. Organizations can include static (SAST), dynamic (DAST), and interactive (IAST) application security testing tools into the CI/CD pipeline to identify introduced injection flaws before production deployment.

## How to Prevent

Preventing injection requires keeping data separate from commands and queries:

- The preferred option is to use a safe API, which avoids using the interpreter entirely, provides a parameterized interface, or migrates to Object Relational Mapping Tools (ORMs).  
    **Note:** Even when parameterized, stored procedures can still introduce SQL injection if PL/SQL or T-SQL concatenates queries and data or executes hostile data with EXECUTE IMMEDIATE or exec().
    
- Use positive server-side input validation. This is not a complete defense as many applications require special characters, such as text areas or APIs for mobile applications.
    
- For any residual dynamic queries, escape special characters using the specific escape syntax for that interpreter.  
    **Note:** SQL structures such as table names, column names, and so on cannot be escaped, and thus user-supplied structure names are dangerous. This is a common issue in report-writing software.
    
- Use LIMIT and other SQL controls within queries to prevent mass disclosure of records in case of SQL injection.

1) XSS - Cross site scripting

![[Pasted image 20240307092222.png]]

If there is filtering of specific "script" tags:
![[Pasted image 20240307093005.png]]


Stored xss to fetch session cookies:
![[Pasted image 20240307093626.png]]


2) command Injection

![[Pasted image 20240307093828.png]]

3) SQL Injection 

![[Pasted image 20240307094357.png]]

For SQLmap:

1. Copy the response header and body and paste it in a file
2. ![[Pasted image 20240307100110.png]]

3. --dump --dbs --> to find the databases


Primary Defenses for sqli
Option 1: Use of Prepared Statements (with Parameterized Queries)
Option 2: Use of Properly Constructed Stored Procedures
Option 3: Allow-list Input Validation
Option 4: STRONGLY DISCOURAGED: Escaping All User Supplied Input