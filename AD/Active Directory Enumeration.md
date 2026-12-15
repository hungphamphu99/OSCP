- Collecting data with SharpHound
    - [ ] `sharphound -h`
    - [ ] `Import-Module .\Sharphound.ps1`
    - [ ] `Get-Help Invoke-BloodHound`
    - [ ] `Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Users\stephanie\Desktop\ -OutputPrefix "corp_audit"`
    - [ ] `ls C:\Users\stephanie\Desktop\`
- Analysing data using BloodHound
    - [ ] `bloodhound-start`
    - [ ] `bloodhound-python -u lisa -p LisaWayToGo456 -ns 192.168.128.162 -c all --zip -d sub.poseidon.yzx -dc dc02.sub.poseidon.yzx`
- LDAP
	- [ ] `ldapsearch -x -H ldap://192.168.130.122 -b "DC=hutch,DC=offsec" -s sub "(objectclass=user)" sAMAccountName description`
	- [ ] `ldapsearch -x -H ldap://192.168.186.172 -s base DC=vault,DC=offsec`
	- [ ] `ldapsearch -h 192.168.1xx.100 -bx "DC=oscp,DC=com"`

```
┌─────────────────────────────────────────────────────────────────┐
│                    OSCP AD SET METHODOLOGY                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    Validate     ┌──────────────┐              │
│  │  Start with  │───────────────▶│   Machine #1  │              │
│  │  Credentials │   WinRM/RDP     │   (WS/Client) │              │
│  └──────────────┘                 └───────┬──────┘              │
│                                           │                      │
│                         BloodHound + WinPEAS + PrivescCheck      │
│                                           ▼                      │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Look For:                                              │     │
│  │  • SeImpersonatePrivilege → SigmaPotato                │     │
│  │  • SeBackupPrivilege → SAM/SYSTEM dump                 │     │
│  │  • Registry AutoLogon → New creds                      │     │
│  │  • AllExtendedRights → Password reset                  │     │
│  │  • Saved creds → LaZagne                               │     │
│  │  • PowerShell history → Leaked passwords               │     │
│  └────────────────────────────────────────────────────────┘     │
│                                           │                      │
│                                   PrivEsc + Pivot                │
│                                    (Ligolo-ng)                   │
│                                           ▼                      │
│  ┌──────────────┐   Spray creds   ┌──────────────┐              │
│  │  Machine #2  │◀────────────────│   Internal   │              │
│  │  (SRV/Member)│   or new creds  │   Network    │              │
│  └───────┬──────┘                 └──────────────┘              │
│          │                                                       │
│  • Check MSSQL → Query for creds                                │
│  • Check shares → Sensitive files                               │
│  • Check history → PowerShell history                           │
│          │                                                       │
│          ▼                                                       │
│  ┌──────────────┐                                               │
│  │  Machine #3  │  ← SeBackupPrivilege + SAM dump               │
│  │  (DC)        │  ← DCSync if have rights                      │
│  └───────┬──────┘  ← Pass-the-Hash with Admin NTLM              │
│          │                                                       │
│          ▼                                                       │
│  ┌──────────────┐                                               │
│  │   DOMAIN     │  proof.txt + hostname + ipconfig              │
│  │   ADMIN!     │                                               │
│  └──────────────┘                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

Chain 1: ACL Abuse
```
User A (provided creds)
    │
    ├─► BloodHound finds AllExtendedRights on User B
    │
    ├─► Reset User B password
    │
    ├─► User B has GenericAll on User C (Admin)
    │
    └─► Reset User C password → Admin access
```

Chain 2: Credential Hopping
```
User A (provided creds)
    │
    ├─► WinPEAS finds AutoLogon creds → User B
    │
    ├─► User B accesses Machine #2
    │
    ├─► MSSQL on Machine #2 contains creds → User C
    │
    ├─► User C has SeBackupPrivilege on DC
    │
    └─► Dump SAM → Admin hash → PTH to DC
```

Chain 3: Service Abuse
```
User A (provided creds)
    │
    ├─► SeImpersonatePrivilege → SigmaPotato → Local Admin
    │
    ├─► Extract cached creds with mimikatz → User B
    │
    ├─► User B member of "SQL Admins" → MSSQL access
    │
    ├─► xp_cmdshell on Machine #2 → Shell
    │
    └─► Machine #2 has DCSync rights → Domain Admin
```

Chain 4: GPO Abuse
```
User A (provided creds)
    │
    ├─► BloodHound finds GPO write access
    │
    ├─► SharpGPOAbuse → Add User A to local Admins
    │
    ├─► gpupdate /force
    │
    └─► Admin on all machines affected by GPO
```