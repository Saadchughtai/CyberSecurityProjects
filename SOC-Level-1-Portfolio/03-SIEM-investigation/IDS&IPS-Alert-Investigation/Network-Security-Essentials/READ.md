# Network Security Essentials – Perimeter Log Investigation

## About This Project

This project documents my practical investigation of network security logs as part of the TryHackMe Network Security Essentials room. I used the command line and Splunk to analyse firewall logs, VPN authentication logs and IDS alerts.

The investigation focused on identifying reconnaissance activity, suspicious VPN logins, lateral movement, Command and Control (C2) activity and possible data exfiltration.

## Lab Environment

- **Platform:** TryHackMe
- **Tools:** Linux CLI, Splunk
- **Log sources:** Firewall logs, VPN authentication logs and IDS logs

## Learning Objectives

- Analyse firewall logs to identify suspicious network activity.
- Identify reconnaissance and scanning attempts.
- Investigate VPN authentication failures and successful logins.
- Identify possible lateral movement.
- Investigate C2 activity and possible data exfiltration.
- Build a timeline from different log sources.

---

## Task 1 – Exploring the Logs

I started by navigating to the directory containing the investigation logs. I used the `head` command to review the beginning of the firewall log and understand the log format before starting the investigation.

I used the following command to view the beginning of the file:

```bash
head firewall.log
```

I also reviewed the blocked firewall requests:

```bash
cat firewall.log | grep "BLOCK" | head
```

This helped me understand the firewall log entries and identify the types of blocked traffic recorded in the file.

**Screenshots**

<img width="1863" height="1681" alt="image" src="https://github.com/user-attachments/assets/d9ff63c7-a423-48f0-892f-7e02d2e85dd0" />
<img width="1860" height="1673" alt="image" src="https://github.com/user-attachments/assets/f7aaadf8-73c8-4ee0-add8-7cad564be5c6" />
<img width="1860" height="1674" alt="image" src="https://github.com/user-attachments/assets/8cbd1544-bdc0-48c2-a69d-1249af7b0670" />



---

## Task 2 – Investigating Reconnaissance Activity

I began analysing the blocked requests to identify external IP addresses that were attempting to probe the internal network. The requests involved different ports, including SSH, Telnet, FTP, SMB and port 4444.

To identify which external IP generated the highest number of blocked requests, I used:

```bash
cat firewall.log | grep "BLOCK" | cut -d' ' -f5 | cut -d: -f1 | sort -nr | uniq -c
```

The results highlighted **203.0.113.45** as a suspicious IP address with a high number of blocked attempts.

I used this IP as a pivot point to investigate other log sources and look for related activity.

### Investigation Findings

- **Suspicious external IP:** `203.0.113.45`
- **Activity:** Multiple blocked attempts against the internal network
- **Observed ports:** 22, 23, 21, 445 and 4444

**Screenshots**

<img width="1859" height="1678" alt="image" src="https://github.com/user-attachments/assets/9b524781-1dca-4c5b-8d08-7ecfb6a5a2ea" />
<img width="1854" height="1679" alt="image" src="https://github.com/user-attachments/assets/c8a7c071-a40d-4b3a-a9ad-fbb32e376210" />



### Internal Host Targeted by Scans

During the firewall investigation, I identified the internal host targeted by the scans.

- **Targeted internal IP:** `10.0.0.20`

**Screenshots**

<img width="1854" height="1679" alt="image" src="https://github.com/user-attachments/assets/c8a7c071-a40d-4b3a-a9ad-fbb32e376210" />

---

## Task 3 – Investigating VPN Authentication

I moved on to the VPN authentication logs to investigate possible brute-force attempts.

First, I filtered the failed login entries and grouped them by source IP:

```bash
cat vpn_auth.log | grep FAIL | cut -d' ' -f3 | sort -nr | uniq -c
```

The results showed multiple failed VPN login attempts associated with the suspicious activity.

I then narrowed down the investigation using the suspicious IP address to examine the related VPN authentication events.

**Screenshots**

<img width="1863" height="1670" alt="image" src="https://github.com/user-attachments/assets/4810c61d-0e4d-4edd-8e7d-0d82851b5c80" />

### Successful VPN Login

The investigation showed that a successful VPN login occurred, and the user was assigned an internal VPN IP address.

- **Assigned VPN IP:** `10.8.0.23`

This provided an important indicator for further investigation because the assigned VPN address could be used to search for activity within the internal network.

**Screenshots**

<img width="1860" height="1675" alt="image" src="https://github.com/user-attachments/assets/975356ff-a070-4f49-a138-6006bb12544a" />
<img width="1865" height="1675" alt="image" src="https://github.com/user-attachments/assets/ccef7875-bedf-4229-8b90-14ff4148c43a" />


---

## Task 4 – Investigating Lateral Movement

After identifying the internal VPN IP, I used the firewall logs to investigate whether the host was communicating with other internal systems.

I filtered the firewall logs for allowed connections associated with the suspicious VPN IP:

```bash
cat firewall.log | grep [REDACTED] | grep "ALLOW" | head
```

The results showed connections involving multiple internal hosts:

- `10.0.0.20`
- `10.0.0.51`
- `10.0.0.60`

The activity involved different services and ports, including SMB, RDP and SSH-related traffic.

This suggested possible lateral movement activity and required further investigation to determine whether the connections were legitimate or malicious.

**Screenshots**

<img width="1860" height="1675" alt="image" src="https://github.com/user-attachments/assets/ac2cb822-1e4f-4b47-8a59-c2dfefec1d2a" />




---

## Task 5 – Investigating Command and Control (C2)

For the next part of the investigation, I used Splunk to analyse the IDS logs and identify possible Command and Control activity.

I used a Splunk search to investigate C2-related alerts:

```text
source type=id_logs c2
```

The investigation identified an IP address associated with the C2 activity.

- **C2-associated IP:** `198.51.100.77`

This IP was observed as the destination IP in the investigation.

**Screenshots**

<img width="1860" height="1678" alt="image" src="https://github.com/user-attachments/assets/c9b85972-8a68-4a85-a093-49219469d6f9" />
<img width="1857" height="1691" alt="image" src="https://github.com/user-attachments/assets/b561e777-dae3-4eaf-a00a-fb9acaefae18" />
<img width="1856" height="1678" alt="image" src="https://github.com/user-attachments/assets/1d897f75-f8e6-423d-b187-a27d131c30bf" />


---

## Task 6 – Investigating Possible Data Exfiltration

I used Splunk to search for exfiltration-related events.

By filtering the logs using the term `exfiltration`, I was able to review the relevant events and identify the IP associated with the activity.

The findings suggested possible data exfiltration attempts. This activity would require further investigation to establish what data was involved and whether the transfer was successful.

**Screenshots**

<img width="1857" height="1684" alt="image" src="https://github.com/user-attachments/assets/97f187dc-bc70-4991-83ad-dc3424097f58" />
<img width="1856" height="1677" alt="image" src="https://github.com/user-attachments/assets/7a62e7b6-44f8-4169-b39e-4825f4072236" />



---

## Investigation Summary

During this investigation, I used the Linux command line and Splunk to analyse different network security logs and identify suspicious activity.

| Investigation | Finding |
|---|---|
| Reconnaissance | Identified suspicious external IP `203.0.113.45` |
| Internal scanning target | `10.0.0.20` |
| VPN investigation | Identified suspicious VPN authentication activity |
| Assigned VPN IP | `10.8.0.23` |
| Lateral movement | Observed connections involving multiple internal hosts |
| C2 investigation | Identified destination IP `198.51.100.77` |
| Data exfiltration | Identified events associated with possible exfiltration |

## What I Learned

This room helped me understand how different network logs can be used together during a security investigation.

I practised using Linux commands to filter firewall logs and identify suspicious IP addresses. I also used Splunk to investigate IDS alerts, C2 activity and possible data exfiltration.

I learned that investigating an incident involves correlating information from multiple log sources rather than relying on a single alert. These findings can help a SOC analyst identify suspicious activity, understand how an attacker may have accessed the network and escalate incidents for further investigation.

