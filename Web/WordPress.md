
Enumerate a Web Application  
- [ ] `wpscan --url http://<ipaddr>:<port>/NEW --enumerate u, vt, vp`  

Brute Force 
- [ ] `wpscan --url http://<ipaddr>:<port>/NEW -u root -P passwdfile.txt` 
- [ ] `wpscan --url http://<ipaddr>:<port>/NEW --usernames userlist.txt, --passwords passwdlist.txt`

Enumerate WordPress Plugin
- [ ] `Open view source`
- [ ] `ctr +F`
- [ ] `plugins`