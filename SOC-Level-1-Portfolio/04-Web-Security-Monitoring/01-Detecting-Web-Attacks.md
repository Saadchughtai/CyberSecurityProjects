# Detecting Web Attacks: TryBankMe breach investigation

Log and network traffic analysis exercise from the TryHackMe SOC Level 1 path (Web Security Monitoring module). This is a training lab; all hosts, accounts and data are simulated.

## Scenario

TryBankMe, a small online banking platform, was breached and sensitive customer data was leaked on a darknet forum. Management believed the intrusion started through the public website. My task was to reconstruct the attack, first from the web server's `access.log` and then from a packet capture taken at the time of the attack, and recommend how to stop it happening again.

## Tools used

- `access.log` provided in the lab, reviewed manually
- Wireshark, to analyse `traffic.pcap`
- CyberChef (URL Decode), to read the encoded attack payload

## Part 1: Log-based detection

### Reviewing the log

I started by reading through `access.log` to get a picture of normal traffic and spot anything that stood out. One source IP, `192.168.1.10`, was requesting a long list of different pages within seconds of each other, far faster than a person browsing the site.

<img width="1867" height="1670" alt="image" src="https://github.com/user-attachments/assets/5066bc22-f1e7-4d89-83d8-60d3fa94fc61" />


### Directory fuzzing (reconnaissance)

The requests from `192.168.1.10` carried the user agent `FFUF v2.1.0`. ffuf is a web fuzzing tool that guesses paths from a wordlist to find hidden pages and forms. A normal visitor's browser never sends this user agent, so it is a strong indicator of automated scanning.

```
192.168.1.10 - - [20/Aug/2025:07:37:40 +0000] "GET /jobs HTTP/1.1" 404 273 "FFUF v2.1.0"
192.168.1.10 - - [20/Aug/2025:07:37:40 +0000] "GET /adminpanel HTTP/1.1" 404 273 "FFUF v2.1.0"
```

Most guesses returned 404 (page does not exist). The responses that matter are the 403s, which mean the page exists but access is forbidden, and the 200s, which mean the page exists and loaded. Those show the attacker what is actually on the server and where to go next.

<img width="1860" height="1664" alt="image" src="https://github.com/user-attachments/assets/591b9b83-f125-4bd1-ac62-edbfe85caef6" />


### Brute force against the login page

After the scan, the attacker sent repeated POST requests to `/login.php`, trying different username and password combinations. A high number of login attempts from one IP in a short window is a password-guessing brute-force attack.

<img width="1862" height="1671" alt="image" src="https://github.com/user-attachments/assets/dd0beda4-e383-4ceb-a601-1706d3aeb88f" />
<img width="1865" height="1665" alt="image" src="https://github.com/user-attachments/assets/0a3af0d8-1f3c-47f1-86ab-a6550aecddec" />

### SQL injection

The last stage in the log was a request containing a SQL injection payload. The payload was URL encoded, so I copied it into CyberChef and used the URL Decode recipe to read it in plain text.

<img width="1470" height="836" alt="Screenshot 2026-12-08 at 01 44 27" src="https://github.com/user-attachments/assets/1e5d7023-3d95-4aed-b547-355b8adf5b6f" />


The log confirmed the attack sequence, but it could not show which account was breached or what data was taken. Access logs do not record POST bodies or server responses, so I moved on to the network capture.

## Part 2: Network-based detection

### Filtering the capture

I opened `traffic.pcap` in Wireshark and applied the `http` display filter to show only web traffic. For each interesting request I used Follow > HTTP Stream to rebuild the full conversation between the attacker and the server.

<img width="1866" height="1666" alt="image" src="https://github.com/user-attachments/assets/115853d8-3e3e-4ac0-97a4-629f79c8e6a3" />


### Confirming the successful login

To find logins that worked, I filtered on redirects:

```
http.response.code == 302
```

A 302 after a POST to `login.php` means the server accepted the credentials and redirected the user to the logged-in area. Packet 13, the last request to the login form, was the successful one. Following its HTTP stream showed the username and password in the POST body. The attacker had guessed the password of an admin account, and it was a weak, predictable one.

<img width="1861" height="1671" alt="image" src="https://github.com/user-attachments/assets/208ea4d4-da6c-4f04-a106-52b38c52d673" />
<img width="1867" height="1669" alt="image" src="https://github.com/user-attachments/assets/a206dee8-8c41-4a7d-ba29-06613185f752" />
<img width="1868" height="1668" alt="image" src="https://github.com/user-attachments/assets/485f358f-005a-4116-a470-9fd1dba93848" />


### Tracing the SQL injection

I added the User-Agent header as a column in Wireshark and filtered for the injection traffic:

```
http.user_agent contains "sql"
```

This picked out requests from sqlmap, an automated SQL injection tool. Following these HTTP streams showed the injected queries and the responses the server sent back, which is where the database contents left the application.

![Image](https://github.com/user-attachments/assets/a0951e75-e181-4977-995b-b71a6dc2d73e)
<img width="1858" height="1668" alt="image" src="https://github.com/user-attachments/assets/40326be2-1ce5-4484-8f84-b3873218b753" />


## Attack timeline

| Stage | Activity | Evidence |
|---|---|---|
| Reconnaissance | Directory fuzzing with ffuf | `FFUF v2.1.0` user agent, burst of GET requests, mostly 404s |
| Credential access | Brute force on `/login.php` | Repeated POST requests from `192.168.1.10` |
| Initial access | Successful admin login | Packet 13, HTTP 302 after POST to `login.php` |
| Exploitation | SQL injection with sqlmap | `sqlmap` user agent, injected queries and database responses in HTTP streams |

## MITRE ATT&CK mapping

| Technique | ID |
|---|---|
| Active Scanning: Wordlist Scanning | T1595.003 |
| Brute Force: Password Guessing | T1110.001 |
| Valid Accounts | T1078 |
| Exploit Public-Facing Application | T1190 |

## Indicators of compromise

| Type | Value |
|---|---|
| Source IP | `192.168.1.10` |
| User agents | `FFUF v2.1.0`, `sqlmap` |
| Targeted page | `/login.php` |

## Mitigation: web application firewall rules

A web application firewall (WAF) inspects each request before it reaches the server and can allow, block or challenge it. It can also decrypt TLS, so it sees what an attacker sends over HTTPS. Based on this incident, these are the rules I would put in place:

| Rule type | Rule | Stops |
|---|---|---|
| Block attack patterns | If User-Agent contains `sqlmap` or `ffuf`, block | Automated scanning and injection tools |
| Rate limiting | Limit POST requests to `/login.php` to 5 per minute per IP | Brute force |
| Challenge-response | Show a CAPTCHA after repeated failed logins | Bots, without locking out real users |
| Managed rule set | Enable the OWASP Top 10 rule set, including SQL injection signatures | Injection payloads even when the user agent is changed |
| Threat intelligence | Block IPs on known-malicious reputation feeds | Repeat attackers and botnet traffic |

User-agent rules are easy to bypass because attackers can change the header, so they work best alongside rate limiting and payload inspection.

## Other recommendations

- Enforce a strong password policy and MFA on admin accounts. A guessable admin password was the turning point in this attack.
- Use parameterised queries in the application so user input cannot change SQL statements.
- Alert on spikes in 404 responses from one IP, and on several failed logins followed by a success.
- Keep packet capture or full request logging on critical web apps, since the access log alone could not show what was stolen.

## What I learned

- Logs and packet captures answer different questions. The log showed the sequence of the attack; the pcap showed which account fell and what the attacker sent and received.
- Status codes tell you what an attacker found: 404 means nothing there, 403 means something exists but is protected, 200 means it loaded, and a 302 after a login usually means success.
- Filtering by user agent quickly separates tool traffic (ffuf, sqlmap) from real users, although attackers can fake it.
- Payloads in logs are usually URL encoded and need decoding before you can tell what they do.
- Detection is only half the job; turning findings into WAF rules and account controls is what stops the next attack.
