# Linux Threat Detection 1: two ways into one Linux server

Write-up of the TryHackMe room *Linux Threat Detection 1* (SOC Level 1 path, Linux Security Monitoring module). This is a training lab, so all hosts, accounts and indicators are simulated. Room answers and flags are left out; screenshots show the evidence.

Most Linux breaches still start with well-known initial access techniques. On this server I found two: a brute force against SSH that ended with root access, and a command injection in a small public web app. I investigated both from the command line, using the authentication log, the web server log and auditd.

**Tools:** Linux command line (`cat`, `grep`, `head`, `tail`), `/var/log/auth.log`, nginx access log, auditd (`ausearch`)

---
## Part 1: The SSH brute force

### Getting a baseline

SSH is the most common way into an internet-facing Linux server, so I started there. Nearly every exposed Linux machine runs it, and many still accept passwords. After switching to root with `sudo su`, I pulled every successful SSH login from the authentication log:

```bash
cat /var/log/auth.log | grep "sshd" | grep "Accepted"
```

Each `Accepted` line is a successful login, with the date, username, authentication method and source IP. From these I found when the `ubuntu` user first logged in over SSH. That gave me a picture of normal activity to compare anything suspicious against.

<img width="1861" height="1669" alt="image" src="https://github.com/user-attachments/assets/f260fb1a-e4aa-445c-b39e-c4cadbc585e3" />

### Spotting the attack

I checked the start and end of the log with `head` and `tail` to see the period it covered, then filtered for failed logins:

```bash
cat /var/log/auth.log | grep "Failed"
```

The failures began on one date and came from several IP addresses. They targeted four usernames: `root`, `sol`, `roy` and `user`. That is how botnets work: guess common account names from many addresses and wait for one weak password.

<img width="2938" height="1666" alt="image" src="https://github.com/user-attachments/assets/e7a8bb48-0b6b-477c-9c56-800d4afb4287" />


### Did it work?

A brute force only matters if it succeeds, so I took each attacking IP and checked it against the successful logins:

```bash
cat /var/log/auth.log | grep "Accepted" | grep "<attacker IP>"
```

One IP had a match: **`Accepted password for root`**. The attacker had guessed the root password and logged straight in over SSH with full control of the server. It also showed the server allowed direct root login with a password, a setting that should never be enabled on an exposed machine.

<img width="2937" height="1666" alt="image" src="https://github.com/user-attachments/assets/4cfa854c-62da-4d4e-a165-45a25f642b8c" />


---

## Part 2: The web app that ran commands

### A suspicious ping

SSH wasn't the only service exposed. The server also ran TryPingMe, a small web app that pings whatever address a user enters. Any public application can be a way in (MITRE T1190), so I read its web logs next:

```bash
cat /var/log/nginx/access.log
grep -iE "cat|\.py" /var/log/nginx/access.log
```

Most requests put an IP address in the `host` parameter, as expected. Requests from `10.14.105.255` were different. After a few ordinary-looking attempts, the client started sending Linux commands instead, such as `;whoami` to check which user the app ran as. This is command injection. The app passed the input straight into `ping -c 2 [input]`, and the `;` let the attacker run a second command of their own. The attacker then used the same flaw to try to read the application's own Python source file, most likely looking for credentials or more weaknesses.

<img width="1865" height="1669" alt="image" src="https://github.com/user-attachments/assets/675bf983-3f71-4e72-a3a6-be8d81dfee39" />


### Proving it with a process tree

Web logs show what the attacker sent, not what actually ran. To prove the commands executed, I built a process tree from the audit logs, starting with the suspicious command:

```bash
ausearch -i -x whoami
```

The `whoami` process ran as `ubuntu` with no terminal attached (`tty=(none)`), and its working directory was `/opt/trypingme`, the web app's folder. No admin had typed it. I took its parent process ID and walked up one level:

```bash
ausearch -i --pid <whoami's ppid>
```

The parent was a shell running `/bin/sh -c ping -c 2 ;whoami`. That is the injection itself, recorded by the operating system. One more step up:

```bash
ausearch -i --pid <shell's ppid>
```

The grandparent was `/usr/bin/python3 /opt/trypingme/main.py`, the TryPingMe application, started by PID 1. The chain was complete:

```
systemd (PID 1)
└── python3 /opt/trypingme/main.py
    └── /bin/sh -c ping -c 2 ;whoami
        └── whoami
```

<img width="1858" height="1668" alt="image" src="https://github.com/user-attachments/assets/631ed514-975e-47ba-b9a3-6add47f4a2a2" />


### What else the app launched

With the app's PID, I could list every process it had started:

```bash
ausearch -i --ppid <TryPingMe PID> | grep proctitle
```

Besides the reconnaissance commands, this showed the program the attacker used to open a reverse shell, giving them an interactive session on the server through the vulnerable app.

---

## Summary

### Timeline

| Stage | Evidence | What happened |
|---|---|---|
| SSH brute force | `Failed` lines in `auth.log` | Several IPs guessed passwords for `root`, `sol`, `roy` and `user` |
| SSH access | `Accepted password for root` | One attacking IP logged in as root |
| Web reconnaissance | nginx access log | `10.14.105.255` injected commands such as `;whoami` into `/ping` |
| Code execution | auditd process tree | TryPingMe app → `/bin/sh` → `whoami` |
| Reverse shell | auditd child processes | The app launched a reverse shell back to the attacker |

### MITRE ATT&CK mapping

| Technique | ID |
|---|---|
| Brute Force: Password Guessing | T1110.001 |
| External Remote Services (SSH) | T1133 |
| Valid Accounts (root) | T1078 |
| Exploit Public-Facing Application | T1190 |
| Command and Scripting Interpreter: Unix Shell | T1059.004 |
| System Owner/User Discovery (`whoami`) | T1033 |

### Recommendations

- Set `PermitRootLogin no` and switch SSH to key-based authentication only.
- Rate-limit or block repeated SSH failures (for example with fail2ban), and restrict SSH to known IP ranges or a VPN.
- Fix TryPingMe so user input never reaches a shell: validate it as an IP address and call `ping` without `sh -c`.
- Run web apps as a dedicated low-privilege user, not a general account like `ubuntu`.
- Alert whenever a web application process spawns a shell. That single rule would have caught this attack.

## What I learned

- `auth.log` tells the whole SSH story: `Failed` lines show the attempt, and an `Accepted` line from the same IP shows it worked.
- Application logs show what an attacker sent; the process tree shows what really ran.
- Walking up with `--pid` answers "where did this command come from?", and walking down with `--ppid` answers "what else did this process do?"
- A web app spawning `/bin/sh` is a strong sign of compromise, whatever command comes after it.
