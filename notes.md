# 🛡️ What is a SOC?

A **Security Operations Center (SOC)** is a facility where the information security team continuously monitors and analyzes an organization’s security posture.  
The primary purpose of a SOC is to **detect, analyze, and respond to cybersecurity incidents** using **people, processes, and technology**.

---

## Types of SOC Models

### In-House SOC
An in-house SOC is established when an organization builds its own internal cybersecurity team.  
This model requires sufficient **budget, skilled personnel, and resources** to ensure continuous operations and long-term sustainability.

### Virtual SOC
A virtual SOC does not operate from a permanent physical facility.  
SOC analysts work remotely from different locations while maintaining centralized monitoring and response capabilities.

### Co-Managed SOC
A co-managed SOC combines **internal SOC staff** with an external **Managed Security Service Provider (MSSP)**.  
Effective coordination between both teams is critical for incident detection, response, and day-to-day operations.

### Command SOC
A command SOC is a centralized unit that oversees and coordinates multiple smaller SOCs across a large region.  
This model is commonly used by **large telecommunications providers and defense agencies**.

---

## What is SIEM?

**Security Information and Event Management (SIEM)** is a security solution that collects, correlates, and analyzes logs in real time.  
Its primary purpose is to **detect, investigate, and respond to security threats** across an organization’s environment.

---

## What is Log Management?

**Log Management** centralizes the collection, storage, and access to logs across the environment, including:

- Web logs  
- Operating system logs  
- Firewall logs  
- Proxy logs  
- EDR logs  

Centralization improves investigation efficiency and reduces incident response time.

---

## What is EDR?

**Endpoint Detection and Response (EDR / ETDR)** is an endpoint security solution that continuously monitors endpoint activity.  
It uses **behavioral analytics and automated response** to detect, investigate, and contain threats at the endpoint level.

---

## SOAR (Security Orchestration, Automation, and Response)

**SOAR** enables different security tools and products in an environment to work together.  
It automates repetitive SOC tasks, reducing analyst workload and response time.

**Example**:
- Automatically querying **VirusTotal** for a source IP detected in a SIEM alert.

---

## Threat Intelligence Feed

A **Threat Intelligence Feed** is data provided by third-party vendors that contains indicators of compromise (IOCs), such as:

- Malware file hashes  
- Command-and-Control (C2) domains  
- Malicious IP addresses  

Threat intelligence helps SOC teams proactively detect and respond to known threats.

---

## Common Mistakes Made by SOC Analysts

- Over-reliance on VirusTotal results  
- Hasty analysis of malware in sandbox environments  
- Inadequate log correlation and analysis  
- Overlooking VirusTotal detection and submission dates  

---

## What is the Cyber Kill Chain?

The **Cyber Kill Chain** is a framework developed by **Lockheed Martin (2011)** to model cyber attacks across **seven sequential stages**.  
It helps SOC analysts understand attack progression, identify security gaps, and apply appropriate defensive actions.

![Cyber Kill Chain](https://github.com/user-attachments/assets/6b0de0bd-1d5b-4022-a1bd-a49bebd62c6c)

---

## Cyber Kill Chain Phases

### Reconnaissance
The attacker gathers information about the target to identify potential attack vectors.  
This includes **passive reconnaissance** (OSINT) and **active reconnaissance** involving direct interaction with the target.

### Weaponization
The attacker prepares malicious tools based on reconnaissance findings.  
This includes creating exploits, malware, or weaponized documents.

### Delivery
The attacker delivers the payload to the victim.  
Common delivery methods include **phishing emails**, malicious links, and compromised websites.

### Exploitation
The delivered payload is executed on the victim system.  
Successful exploitation provides the attacker with initial access.

### Installation
The attacker establishes persistence on the compromised system.  
This often involves installing malware, backdoors, or performing privilege escalation.

### Command and Control (C2)
The compromised system communicates with an attacker-controlled server.  
This allows the attacker to issue commands and manage the intrusion remotely.

### Actions on Objectives
The final phase where the attacker achieves their goals, such as:
- Data exfiltration  
- Credential theft  
- Lateral movement  
- System disruption  
