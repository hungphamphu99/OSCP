# Algermon

## 1. Machine Information
* **Target IP:** `192.168.x.65`
* **OS:** Windows
* **Difficulty:** Intermediate
- **Attack Summary:** Remote code execution on **SmarterMail** (`CVE-2019-7214`, `EDB-ID: 49216`) exposed on port `9998` allowed gaining a reverse shell on the target host.

---

## 2. Initial Access

- **Vulnerability Explanation:** SmarterMail exposes a web interface on port `9998` (`100.0.6919`) vulnerable to remote code execution via `CVE-2019-7214` (`EDB-ID: 49216`), allowing an unauthenticated attacker to execute arbitrary commands on the Windows target[cite: 3, 4].
- **Vulnerability Fix:** Upgrade SmarterMail to a patched build addressing `CVE-2019-7214`, restrict access to the administrative/web interface to trusted networks only, and apply principle of least privilege to the service account.
- **Severity:** Critical
- **Steps to reproduce the attack:** Performed a full TCP port scan with `nmap`, identified SmarterMail version `100.0.6919` on port `9998` via page source, located `CVE-2019-7214` (`EDB-ID: 49216`), configured the exploit with target IP, attacker IP, and port, started a listener, and ran the exploit to obtain a shell.

## 3. Service Enumeration

| IP Address | Ports Open |
| :--- | :--- |
| `192.168.x.65` | TCP: 21, 80, 135, 139, 445, 5040, 7680, 9998, 17001, 49664, 49665, 49666, 49667, 49668, 49669 |

```bash
nmap -sV -sC -A -T4 --open -p- 192.168.x.65 -oN nmap-192.168.x.65.txt
```
```bash
# Nmap 7.991 scan initiated Mon Nov  9 08:20:53 2026 as: /usr/lib/nmap/nmap --privileged -sV -sC -A -T4 --open -p- -oN nmap-192.168.x.65.txt 192.168.130.65
Nmap scan report for 192.168.130.65
Host is up (0.048s latency).
Not shown: 63058 closed tcp ports (reset), 2462 filtered tcp ports (no-response)
Some closed ports may be reported as filtered due to --defeat-rst-ratelimit
PORT      STATE SERVICE       VERSION
21/tcp    open  ftp           Microsoft ftpd
| ftp-syst: 
|_  SYST: Windows_NT
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| 04-29-20  09:31PM       <DIR>          ImapRetrieval
| 11-09-26  05:18AM       <DIR>          Logs
| 04-29-20  09:31PM       <DIR>          PopRetrieval
|_04-29-20  09:32PM       <DIR>          Spool
80/tcp    open  http          Microsoft IIS httpd 10.0
|_http-server-header: Microsoft-IIS/10.0
| http-methods: 
|_  Potentially risky methods: TRACE
|_http-title: IIS Windows
135/tcp   open  msrpc         Microsoft Windows RPC
139/tcp   open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds?
5040/tcp  open  unknown
7680/tcp  open  tcpwrapped
9998/tcp  open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
| uptime-agent-info: HTTP/1.1 400 Bad Request\x0D
| Content-Type: text/html; charset=us-ascii\x0D
| Server: Microsoft-HTTPAPI/2.0\x0D
| Date: Mon, 09 Nov 2026 13:24:17 GMT\x0D
| Connection: close\x0D
| Content-Length: 326\x0D
| \x0D
| <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN""http://www.w3.org/TR/html4/strict.dtd">\x0D
| <HTML><HEAD><TITLE>Bad Request</TITLE>\x0D
| <META HTTP-EQUIV="Content-Type" Content="text/html; charset=us-ascii"></HEAD>\x0D
| <BODY><h2>Bad Request - Invalid Verb</h2>\x0D
| <hr><p>HTTP Error 400. The request verb is invalid.</p>\x0D
|_</BODY></HTML>\x0D
|_http-server-header: Microsoft-IIS/10.0
17001/tcp open  remoting      MS .NET Remoting services
49664/tcp open  msrpc         Microsoft Windows RPC
49665/tcp open  msrpc         Microsoft Windows RPC
49666/tcp open  msrpc         Microsoft Windows RPC
49667/tcp open  msrpc         Microsoft Windows RPC
49668/tcp open  msrpc         Microsoft Windows RPC
49669/tcp open  msrpc         Microsoft Windows RPC
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.991%E=4%D=11/9%OT=21%CT=1%CU=42564%PV=Y%DS=4%DC=T%G=Y%TM=6AF1C9
OS:95%P=x86_64-pc-linux-gnu)SEQ(SP=103%GCD=1%ISR=10C%TI=I%CI=I%TS=U)SEQ(SP=
OS:104%GCD=1%ISR=10B%TI=I%CI=I%TS=U)SEQ(SP=104%GCD=1%ISR=10D%TI=I%CI=I%TS=U
OS:)SEQ(SP=107%GCD=1%ISR=10D%TI=I%CI=I%TS=U)SEQ(SP=FC%GCD=1%ISR=10F%TI=I%CI
OS:=I%TS=U)OPS(O1=M578NW8NNS%O2=M578NW8NNS%O3=M578NW8%O4=M578NW8NNS%O5=M578
OS:NW8NNS%O6=M578NNS)WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FF70)EC
OS:N(R=Y%DF=Y%T=80%W=FFFF%O=M578NW8NNS%CC=N%Q=)T1(R=Y%DF=Y%T=80%S=O%A=S+%F=
OS:AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=80%W=0%S=A%A=O%F=R%O=%RD=0%Q=)T5(
OS:R=Y%DF=Y%T=80%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=80%W=0%S=A%A=O%
OS:F=R%O=%RD=0%Q=)T7(R=N)U1(R=Y%DF=N%T=80%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G
OS:%RUCK=G%RUD=G)IE(R=N)

Network Distance: 4 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2026-11-09T13:24:17
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled but not required

TRACEROUTE (using port 80/tcp)
HOP RTT      ADDRESS
1   58.75 ms 192.168.45.1
2   58.67 ms 192.168.45.254
3   58.81 ms 192.168.251.1
4   58.90 ms 192.168.130.65

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Nov  9 08:24:37 2026 -- 1 IP address (1 host up) scanned in 223.77 seconds
```

## 4. Initial Access - SmartMail to RCE
First, viewing the page source reveals that SmarterMail is running version `100.0.6919`

![SmarterMail version in page source](./assets/1-smartermail-version.png)

Using `exploit-db`, finding a remote code execution exploit for SmarterMail (`EDB-ID: 49216`, `CVE-2019-7214`):

![SmarterMail RCE exploit details](./assets/2-smartermail-exploit.png)

Download the exploit, update the target IP, attacker IP, and port. Starting a listener on the attacking machine:
```bash
rlwrap nc -lvnp <Port>
```

Executing the exploit:
```bash
python3 CVE-2019-7214.py
```

Successfully established a connection to the target machine:
![Connection established to target](./assets/3-target-connection.png)

---

## 5. Post-Exploitation 

Proof.txt value:
```bash
type C: \Users\Administrator\Desktop\proof.txt ; whoami; hostname ; ipconfig /all
```

![proof](./assets/4-proof.png)