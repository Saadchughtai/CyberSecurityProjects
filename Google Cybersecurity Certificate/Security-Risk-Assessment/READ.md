# Security Risk Assessment – Security Hardening Recommendations

## Overview
This project was completed as part of the **Google Cybersecurity Professional Certificate**. The task involved reviewing security weaknesses within an organisation and recommending security hardening measures to reduce the risk of unauthorised access and protect sensitive customer information.

The assessment identified weaknesses related to password security, firewall configuration and user authentication. I selected three security measures and explained how their implementation could improve the organisation's security posture.

## Identified Security Weaknesses
- Employees were sharing passwords.
- The database administrator was using a default password.
- Firewalls lacked appropriate rules to control incoming and outgoing network traffic.
- The organisation relied on passwords without an additional authentication layer.

## Recommended Security Hardening Measures

### 1. Password Policies
**Identified risk:** Employees were sharing passwords, and the database administrator was using a default password.

**Recommendation:**
- Enforce unique passwords for all employees.
- Require strong password practices.
- Change default administrator credentials immediately.
- Regularly review and enforce password policies.

**Security benefit:** Reduces the risk of unauthorised access, brute-force attacks and compromised accounts.

### 2. Port Filtering
**Identified risk:** Firewalls lacked appropriate rules to control incoming and outgoing traffic, potentially exposing unnecessary ports.

**Recommendation:**
- Configure firewall rules to allow authorised traffic only.
- Block unnecessary ports and services.
- Regularly review and update firewall rules.
- Monitor firewall configurations as network requirements change.

**Security benefit:** Reduces the network attack surface and limits unnecessary communication with internal systems.

### 3. Multifactor Authentication (MFA)
**Identified risk:** Accounts relied solely on passwords, increasing the risk of unauthorised access if credentials were compromised.

**Recommendation:**
- Implement MFA for all employees.
- Prioritise administrator and privileged accounts.
- Use additional authentication factors beyond passwords.
- Maintain and regularly review MFA controls.

**Security benefit:** Adds an additional layer of identity verification and makes unauthorised account access more difficult.

## Key Learning Outcomes
- Identifying common organisational security weaknesses.
- Understanding password security and credential management.
- Understanding firewall port filtering and network security.
- Recognising the importance of MFA.
- Developing practical security recommendations.
- Assessing how security controls can reduce organisational risks.

## Security Concepts
- Password security
- Firewall configuration
- Port filtering
- Multifactor authentication (MFA)
- Access control
- Security hardening
- Risk assessment

## Disclaimer
This project is an educational risk assessment exercise completed as part of the Google Cybersecurity Professional Certificate. The recommendations are based on the scenario provided and do not represent an assessment of a real organisation.

## Author
Muhammad Saad Chughtai
