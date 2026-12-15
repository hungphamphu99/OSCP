### SNMP WALK
- [ ]  `onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt <TARGET_IP>`
##### Running processes
- [ ] `snmpwalk -c public -v2c <TARGET_IP> 1.3.6.1.2.1.25.4.2.1.2`
##### Installed software
- [ ] `snmpwalk -c public -v2c <TARGET_IP> 1.3.6.1.2.1.25.6.3.1.2`
##### Windows user
- [ ] `snmpwalk -c public -v2c <TARGET_IP> 1.3.6.1.4.1.77.1.2.25`
##### NET-SNMP-EXTEND-MIB
- [ ] `snmp-check <Target-IP> -c public`
- [ ] `snmpwalk -c public -v2c <Target-IP>`
- [ ] `snmpwalk -v2c -c public <Target-IP> 1.3.6.1.4.1.8072.1.3.2`  
##### Kiểm tra toàn bộ enterprise OID của Net-SNMP
- [ ] `snmpwalk -v2c -c public <Target-IP> 1.3.6.1.4.1.8072`  
