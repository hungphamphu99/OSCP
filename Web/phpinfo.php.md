- [ ] check - 1
	`allow_url_include`
- [ ] check - 2 
	`DOCUMENT_ROOT` 
- [ ] check - 3 
	`$_SERVER['AUTH_USER'] and $_SERVER['AUTH_PASSWORD']
- SPX <=0.4.15
	- [ ] `CVE-2024-42007`
		![[Screenshot 2026-11-03 at 17.44.38.png]]
	 - [ ] `python3 CVE-2024-42007.py -t http://192.168.105 M08/' -f '/etc/passwd" -k "a2a90ca2f9f0ea04d267b16fb8e63800"`