# Incident Report Analysis – ICMP Flood DoS Attack

## Overview
This project was completed as part of the **Google Cybersecurity Professional Certificate**. It involves analysing a simulated Denial-of-Service (DoS) incident and applying the NIST Cybersecurity Framework (CSF) to identify security weaknesses, recommend protective measures, detect threats, respond to incidents and support recovery.

The scenario involved an ICMP flood attack that disrupted an organisation's internal network for approximately two hours. The attack exploited an improperly configured firewall, resulting in network resource exhaustion and preventing legitimate users from accessing services.

## Incident Summary
- **Incident type:** Denial-of-Service (DoS)
- **Attack method:** ICMP flood
- **Affected area:** Internal network
- **Root cause:** Improperly configured firewall
- **Impact:** Disruption of network services and access to internal resources

## NIST Cybersecurity Framework Analysis

### 1. Identify
- Identified the misconfigured firewall as the primary weakness.
- Assessed the impact of the attack on internal network availability.
- Highlighted the importance of regular security audits, vulnerability assessments and firewall configuration reviews.

### 2. Protect
- Recommended firewall rules to limit incoming ICMP traffic.
- Suggested source IP verification to help reduce spoofing.
- Recommended secure network configurations and restricting unnecessary services.
- Highlighted the importance of regularly reviewing firewall rules.

### 3. Detect
- Recommended network monitoring to identify unusual traffic patterns.
- Highlighted the use of IDS/IPS solutions to detect and filter suspicious traffic.
- Suggested configuring alerts for abnormal ICMP traffic to support timely investigation.

### 4. Respond
- Recommended blocking or rate-limiting malicious ICMP traffic.
- Suggested temporarily disabling non-critical network services where appropriate.
- Recommended analysing firewall logs and network traffic to investigate the incident.
- Highlighted incident documentation and improvements to response procedures.

### 5. Recover
- Recommended restoring critical network services.
- Suggested verifying that legitimate traffic could access company resources.
- Highlighted continued monitoring following recovery.
- Recommended reviewing recovery procedures and updating business continuity planning.

## Key Learning Outcomes
- Understanding how an ICMP flood can affect network availability.
- Recognising the security risks associated with firewall misconfigurations.
- Applying the five functions of the NIST Cybersecurity Framework.
- Understanding the importance of network monitoring and IDS/IPS.
- Developing incident response and recovery recommendations.
- Documenting incident findings and security recommendations.

## Framework
- NIST Cybersecurity Framework (CSF)

## Disclaimer
This project is an educational case-study exercise completed as part of the Google Cybersecurity Professional Certificate. The incident analysis and recommendations are based on the scenario provided and do not represent an investigation of a real organisation or network.

## Author
Muhammad Saad Chughtai
