# Windows Logging for SOC: two investigations from the event logs

Write-up of the TryHackMe room *Windows Logging for SOC* . This is a training lab, so all hosts, accounts and indicators are simulated. Room answers and flags are left out; screenshots show the evidence.

The room had two separate cases. In the first, an attacker brute-forced their way onto a Windows machine over RDP and left a backdoor behind. In the second, a user's workstation started attacking our servers, and Sysmon showed why.

**Tools:** Windows Event Viewer, Windows Security log, Sysmon (Florian Roth's config), VirusTotal

---

## Case 1: The account nobody recognised

> "Hey Michael, is `svc_sysrestore` your account? Never saw it in the user list before."
> "No, but it's likely some Windows stuff. Better not touch it."

That exchange is how many ransomware incidents start. My job was to work out where an unfamiliar account came from, using only the Windows Security log in `Practice-Security.evtx`.

### Following the failed logons

I started where most intrusions leave their first trace: failed logons. I opened the log in Event Viewer and filtered for **Event ID 4625**.

The failures were logon type 3, a network logon. That fits RDP on a modern system, because Network Level Authentication checks credentials before the remote session opens. Opening the event details showed the security ID, the targeted account and the source IP. The same source IP appeared again and again in a short space of time, aimed at the Administrator account. Someone was brute-forcing THM-PC.

<img width="1862" height="1673" alt="image" src="https://github.com/user-attachments/assets/50b7a047-9f71-4fc4-8b54-fac868f73a89" />
<img width="1867" height="1668" alt="image" src="https://github.com/user-attachments/assets/68d790a5-2796-40d0-8b12-fe40f753c391" />
<img width="1859" height="1667" alt="image" src="https://github.com/user-attachments/assets/8fd8a1fa-4e81-404b-984c-8bcc568b81c3" />


### Did they get in?

A brute force only matters if it works, so I switched to successful logons with **Event ID 4624**. I looked for logon type 10 (RDP) and compared the Source Network Address on each event with the attacker's IP.

One matched. An RDP logon to the Administrator account came from the same IP that had been guessing passwords. The attacker was in.

That event also held the most useful field in this investigation, the **Logon ID**. Windows gives every session a unique Logon ID, and any action taken during that session carries it. From here on I could tie the attacker's actions back to this logon.

<img width="1856" height="1666" alt="image" src="https://github.com/user-attachments/assets/6f026236-a038-46aa-bf00-5d24e0c7a054" />

<img width="1864" height="1667" alt="image" src="https://github.com/user-attachments/assets/5890c085-fa91-4e8f-982b-a3d2af973018" />

### What they did once inside

An attacker with admin access usually makes sure they can get back in. I filtered for **Event ID 4720** (user account created) and found an account created shortly after the malicious logon: `svc_sysrestore`.

The name was chosen to look like a built-in Windows service account, but it didn't follow the organisation's naming pattern. It was exactly the kind of account the IT team in the opening quote would have left alone.

Next I checked whether the account had been given extra privileges. **Event ID 4732** (member added to a security group) showed `svc_sysrestore` being added to two privileged groups. In both events, the Logon ID in the Subject section matched the attacker's RDP session. That linked the new account directly to the breached Administrator logon.
<img width="1860" height="1671" alt="image" src="https://github.com/user-attachments/assets/10c44139-9126-4ab5-9eb2-b14cbcfe1165" />

<img width="1869" height="1666" alt="image" src="https://github.com/user-attachments/assets/0a9191a1-d15e-4c58-b635-a4724ef793a9" />
<img width="1863" height="1670" alt="image" src="https://github.com/user-attachments/assets/072eb6fc-bd4e-4bd3-95fc-87a08d7cb793" />
<img width="1863" height="1673" alt="image" src="https://github.com/user-attachments/assets/47fa3bfe-191d-4dc1-ad21-f6f3dfab5408" />

<img width="1865" height="1676" alt="image" src="https://github.com/user-attachments/assets/fe6202f0-1532-45bc-b4c6-1bce2f5d129c" />

### Case 1 conclusion

The attacker brute-forced the Administrator password over the network and logged in over RDP. They then created a disguised local account, `svc_sysrestore`, and added it to privileged groups, giving themselves a way back in even if the Administrator password was changed. Every step after the logon carried the same Logon ID.

---

## Case 2: "I never open untrusted files"

> "Sarah, have you run any files from the Internet recently?"
> "Of course not, why? I never open any untrusted files."
> "Well, your IP is trying to brute-force our production servers."

Sarah's machine was attacking our servers, and she said she hadn't done anything unusual. If she wasn't running the attack, something on her machine was. The default Security log doesn't record enough process detail to show what, so I used Sysmon (`Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`) and worked through `Practice-Sysmon.evtx`.

### Where it started

I began with the DNS requests made under Sarah's account to see what her machine had been contacting. They pointed to **Google Chrome**, so the trail probably started in the browser.

I then filtered for **Sysmon Event ID 1** (process creation) and went through the event details. One showed a downloaded file whose name and location looked suspicious straight away.
<img width="1862" height="1671" alt="image" src="https://github.com/user-attachments/assets/1cd0dd1e-8248-49cc-ac0b-e6bc73825354" />
<img width="1861" height="1672" alt="image" src="https://github.com/user-attachments/assets/c0bd8259-d206-4592-9ddd-0bc1f141e64f" />
<img width="930" height="835" alt="Screenshot 2026-12-09 at 02 11 06" src="https://github.com/user-attachments/assets/167435b3-aeb8-4b70-88eb-bceeb4998920" />



### Where it came from

I wanted the source of the file, so I used Event Viewer's Find with URL keywords to search the log. This turned up the URL the file was downloaded from. I checked it on **VirusTotal**, and security vendors flagged it as malicious.

That explained Sarah's answer. She had downloaded a malicious file through Chrome, probably without realising what it was.

<img width="2934" height="1665" alt="image" src="https://github.com/user-attachments/assets/2873b8a3-3ff0-466e-9c28-0f704999acef" />
<img width="2935" height="1671" alt="image" src="https://github.com/user-attachments/assets/4dffc62d-146e-4e2c-9bc4-8a30c3ab826b" />


### What the malware did next

Sysmon's other events don't carry the parent process or Logon ID, so they are linked to the malware through its ProcessId. I followed three of them.

**Persistence.** Filtering for **Event ID 11** (file created) showed the malware writing a file to disk so it would run again after a reboot. The TargetFilename field showed where it was placed.

**Command and control.** Filtering for **Event ID 3** (network connection) showed the malware connecting out to an external IP on a specific port: its C2 server. That connection is how the attacker controlled Sarah's machine, and it explains the brute force against production. Sarah wasn't doing it; the malware was.

**The domain behind the IP.** Filtering for **Event ID 22** (DNS query), the QueryName field showed the domain the malware looked up before connecting, which resolved to the C2 IP.

<img width="1861" height="1673" alt="image" src="https://github.com/user-attachments/assets/cf2d4984-9e4f-4d93-9948-46e33d0d7947" />

<img width="1864" height="1676" alt="image" src="https://github.com/user-attachments/assets/79111114-727d-4da5-8b0f-db3fbca2c9e7" />


<img width="1861" height="1670" alt="image" src="https://github.com/user-attachments/assets/80425b72-76bc-4423-ac77-9dd855d3cdfc" />


<img width="932" height="832" alt="Screenshot 2026-12-09 at 02 07 46" src="https://github.com/user-attachments/assets/5a129b15-b8de-48b2-915e-0d0f7a09d893" />


### Case 2 conclusion

Sarah downloaded a malicious file through Chrome. When it ran, it set up persistence on the host and connected to a C2 server, which the attacker then used to brute-force our production servers from her IP. The persistence file, C2 IP and domain are the indicators needed to block the C2 and clean the machine.

---

## Summary

### Timelines

**Case 1: THM-PC**

| Step | Event ID | What happened |
|---|---|---|
| 1 | 4625 | Repeated failed logons (type 3) from one IP against Administrator |
| 2 | 4624 | Successful RDP logon (type 10) as Administrator from the same IP |
| 3 | 4720 | Backdoor account `svc_sysrestore` created |
| 4 | 4732 | `svc_sysrestore` added to two privileged groups, same Logon ID as step 2 |

**Case 2: Sarah's workstation**

| Step | Event ID | What happened |
|---|---|---|
| 1 | 22, 1 | Malicious file downloaded through Chrome |
| 2 | 11 | Persistence file written to disk |
| 3 | 3 | Outbound connection to the C2 server |
| 4 | 22 | DNS lookup of the C2 domain |

### MITRE ATT&CK mapping

| Case | Technique | ID |
|---|---|---|
| 1 | Brute Force: Password Guessing | T1110.001 |
| 1 | Remote Services: Remote Desktop Protocol | T1021.001 |
| 1 | Valid Accounts | T1078 |
| 1 | Create Account: Local Account | T1136.001 |
| 1 | Account Manipulation | T1098 |
| 2 | User Execution: Malicious File | T1204.002 |
| 2 | Boot or Logon Autostart Execution | T1547 |
| 2 | Command and Control (tactic) | TA0011 |
| 2 | Brute Force (against production servers) | T1110 |

### Recommendations

- Lock out or rate-limit accounts after repeated failed logons, and alert on many 4625 events from one IP.
- Don't expose RDP directly. Put it behind a VPN or gateway and require MFA for admin logons.
- Alert on every 4720 and 4732 event, especially accounts added to privileged groups, and check new accounts against the naming convention.
- Deploy Sysmon with a tuned config, since the default logs could not have solved Case 2.
- Block the C2 IP and domain, remove the persistence file, and reimage Sarah's machine.

## What I learned

- 4625 and 4624 together tell the story of a brute force: the failures show the attempt, and a 4624 from the same IP shows it worked.
- The Logon ID is the thread through an investigation. It links a logon to everything done in that session, including account creation and group changes.
- Attackers name backdoor accounts to look like system accounts, so "it's probably Windows stuff" is not a safe assumption.
- Sysmon fills gaps the Security log leaves. Event IDs 1, 3, 11 and 22 showed the download, persistence and C2 that would otherwise have been invisible.
- Sysmon events link back to their process through the ProcessId, not the Logon ID.
