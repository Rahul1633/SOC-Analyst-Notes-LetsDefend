# 🛡️ What is a SOC?

A **Security Operations Center (SOC)** is a facility where the information security team continuously monitors and analyzes an organization’s security posture.  
The primary purpose of a SOC is to detect, analyze, and respond to cybersecurity incidents.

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

# 🎯 MITRE ATT&CK Framework

## What is the MITRE ATT&CK Framework?

**MITRE ATT&CK** is a framework introduced by **MITRE in 2013** that documents adversary **tactics and techniques** across the attack lifecycle.  
It enables systematic analysis of cyber attacks and is widely used for **detection, investigation, and defense planning**.

---

## What is the MITRE ATT&CK Matrix?

The **MITRE ATT&CK Matrix** is a visual representation of adversary tactics and techniques.  
It helps security teams **classify, analyze, and visualize attacker behavior**, and it can be customized for different environments and use cases.

---

## Types of MITRE ATT&CK Matrices

### Enterprise Matrix
The **Enterprise Matrix** is the first and most comprehensive MITRE ATT&CK matrix.  
It focuses on attack techniques targeting **enterprise and large organizational environments**.

### Mobile Matrix
The **Mobile Matrix** focuses on attack techniques targeting **mobile devices**.  
It is used to assess and improve the security of individual and enterprise mobile environments.

### ICS Matrix
The **ICS Matrix** focuses on attack techniques targeting **Industrial Control Systems (ICS)**.  
It supports security analysis and defense planning for industrial environments.

---

## What is a Tactic?

A **tactic** represents the attacker’s **objective or goal** at a specific stage of an attack.  
In MITRE ATT&CK, tactics group related adversary behaviors and appear in the **top row of the matrix**.

---

## Types of Tactics

### Enterprise Tactics
![Enterprise Tactics](https://github.com/user-attachments/assets/7587e04b-2bf6-4393-9dda-65bc41be3e95)

### Mobile Tactics
![Mobile Tactics](https://github.com/user-attachments/assets/eb03e680-03bc-402d-9928-03aed2f5681a)

### ICS Tactics
![ICS Tactics](https://github.com/user-attachments/assets/2d27403c-58c0-4c8a-b8b6-0e617941f73b)

---

## What are Techniques and Sub-Techniques?

While **tactics** describe *what* the attacker wants to achieve, **techniques and sub-techniques** describe *how* the attacker achieves those objectives.  
They define specific methods used to accomplish each tactic and are mapped under their respective tactics in the matrix.

---

## Types of Techniques and Sub-Techniques

- Enterprise Techniques  
- Mobile Techniques  
- ICS Techniques  

---

## What is a Procedure?

A **procedure** describes the **real-world implementation** of a technique or sub-technique.  
It shows how specific tools, scripts, or malware are used by attackers to carry out a technique in practice.

![Procedure Example](https://github.com/user-attachments/assets/8e0536fc-7c4d-4c2c-9c12-83897108a312)

---

## What are Mitigations?

**Mitigations** are defensive measures mapped to MITRE ATT&CK techniques.  
Each mitigation includes a **unique ID, name, and description** to guide effective risk reduction and response.

![Mitigations](https://github.com/user-attachments/assets/2985a045-004b-45d8-b18e-78cf262c5925)

---

## Types of Mitigations

- Enterprise Mitigations  
- Mobile Mitigations  
- ICS Mitigations  

---

## Groups

**APT (Advanced Persistent Threat) Groups** are organized threat actors that conduct **targeted and sustained cyber attacks**, sometimes with state sponsorship.  
In MITRE ATT&CK, group profiles map known techniques and behaviors to help identify and analyze adversary activity.

---

## Software

In MITRE ATT&CK, **Software** refers to tools and malware used by threat actors.  
Each software entry includes a **unique ID, name, and description** to support adversary tracking and analysis.

![Software Example](https://github.com/user-attachments/assets/e15bfb55-b788-4533-9531-5b328a8e31aa)


## 🎣 Introduction to Phishing

A **phishing attack** is a type of cyber attack that typically aims to steal a user’s personal or sensitive information by tricking them into clicking malicious links in emails or executing malicious files on their system.

Phishing attacks fall under the **Delivery** phase of the **Cyber Kill Chain** model, as they represent the method used to transmit malicious content to the victim.

## What is Malware?

**Malware** is software created by attackers to compromise systems, steal information, disrupt operations, or maintain unauthorized access.

## Types of Malware

- **Backdoor**: Provides persistent unauthorized access to a system.
- **Adware**: Displays unwanted advertisements and may alter browser settings.
- **Ransomware**: Encrypts and/or exfiltrates data to extort payment.
- **Virus**: Self-replicates by infecting other files to maintain persistence.
- **Worm**: Self-propagates

