# Risk Assessment Report — E-Commerce Database Server

> A professional Risk assessment report evaluating the risks of a publicly accessible MySQL database server for an e-commerce company, conducted using NIST SP 800-30 Rev. 1 guidelines.

---

## System Description

The server hardware consists of a powerful CPU processor and 128GB of memory. It runs on the latest version of Linux operating system and hosts a MySQL database management system. It is configured with a stable network connection using IPv4 addresses and interacts with other servers on the network. Security measures include SSL/TLS encrypted connections.

---

## Scope

The scope of this vulnerability assessment relates to the current access controls of the system. The assessment will cover a period of three months, from June 20XX to August 20XX. NIST SP 800-30 Rev. 1 is used to guide the risk analysis of the information system.

---

## Purpose

The database server is critical to business operations as it stores customer information, sales data, and employee records that support the e-commerce platform and remote workforce. Securing this data is essential to protect customer privacy, maintain regulatory compliance, and preserve the company's reputation. A compromised or disabled server would halt sales operations, prevent remote employees from accessing necessary data, and result in significant financial losses. This vulnerability assessment aims to identify risks associated with the publicly accessible database and provide actionable recommendations to protect business continuity and sensitive information.

---

## Risk Assessment

| Threat Source | Threat Event | Likelihood | Severity | Risk |
|--------------|--------------|------------|----------|------|
| **Hacker / Outsider** | Obtain sensitive information via exfiltration | 3 | 3 | **9** |
| **Competitor** | Conduct Denial of Service (DoS) attacks | 2 | 3 | **6** |
| **Malicious Software** | Alter / Delete critical information | 2 | 3 | **6** |

### Risk Scoring Justification

**1. Hacker / Outsider → Data Exfiltration (Risk: 9)**
- **Likelihood (3 — High):** The database has been publicly accessible for three years with no access restrictions, making it an extremely attractive and easy target for automated scanning tools and opportunistic attackers.
- **Severity (3 — High):** Exfiltration of customer PII, payment data, and proprietary business intelligence would cause catastrophic reputational damage, regulatory penalties (GDPR, PCI-DSS), and loss of customer trust.

**2. Competitor → Denial of Service (Risk: 6)**
- **Likelihood (2 — Moderate):** While competitors have motive to disrupt operations, conducting a visible DoS attack carries legal and reputational risks for the attacker, making it somewhat less likely than opportunistic hacking.
- **Severity (3 — High):** An e-commerce platform experiencing downtime during peak sales periods would suffer immediate revenue loss, customer churn, and operational paralysis for remote employees dependent on the database.

**3. Malicious Software → Alter/Delete Critical Information (Risk: 6)**
- **Likelihood (2 — Moderate):** Malware could infect the server through the open network interface or via compromised remote employee endpoints, though this requires additional attack vectors beyond simple public access.
- **Severity (3 — High):** Corruption or deletion of inventory records, customer orders, or financial transactions would cripple business operations, require costly recovery efforts, and potentially cause permanent data loss if backups are inadequate.

---

## Approach

I conducted a qualitative risk assessment following NIST SP 800-30 Rev. 1 guidelines, evaluating three primary threats: external hackers seeking data exfiltration, competitors conducting denial-of-service attacks, and malicious software altering critical data. Likelihood and severity scores were derived based on the server's three-year public exposure, the high value of e-commerce data, and the potential for catastrophic business disruption. This assessment focused specifically on data confidentiality, integrity, and availability, excluding physical security and unrelated IT systems. The subjective nature of qualitative scoring was mitigated by aligning judgments with established NIST threat categories and the organization's operational context.

---

## Remediation Strategy

To remediate the identified risks, the organization should immediately restrict public database access by implementing network segmentation and requiring VPN connections for all remote employees. Multi-factor authentication (MFA) and role-based access controls should be enforced to limit data exposure according to the principle of least privilege. Database activity monitoring and intrusion detection systems should be deployed to detect exfiltration and unauthorized alterations in real time. Regular security patching, encrypted connections, and automated backups will further mitigate the impact of denial-of-service attacks and data corruption. These controls align with defense-in-depth strategies to protect the confidentiality, integrity, and availability of business-critical data.

---

## NIST SP 800-30 Rev. 1 Framework Reference

### Threat Source Categories

| Type | Examples | Description |
|------|----------|-------------|
| **Adversarial** | Employee, Customer, System administrator, Competitor, Supplier, Hacker, Hacktivist, APT | Human actors who intentionally or accidentally exploit cyber resources |
| **Accidental (Structural)** | Hardware, Software, OS, Networking, Malicious software | Non-human factors such as equipment failures or software vulnerabilities |
| **Accidental (Environmental)** | Temperature controls, Power outages, Extreme weather | Environmental or operational factors causing system failures |

### Likelihood Scale

| Qualitative | Quantitative | Description |
|-------------|--------------|-------------|
| High | 3 | Threat source is almost certain to initiate an event; could have catastrophic effects |
| Moderate | 2 | Threat source is somewhat likely; could significantly reduce functionality |
| Low | 1 | Threat source is highly unlikely; could have minor, negligible effects |

### Severity Scale

| Qualitative | Quantitative | Description |
|-------------|--------------|-------------|
| High | 3 | Multiple, severe, or catastrophic effects on business operations and assets |
| Moderate | 2 | Significant reduction in functionality of organizational operations |
| Low | 1 | Minor, negligible effects on business operations |

---

## Key Takeaways

- **Public database exposure is a critical vulnerability:** Three years of unrestricted public access creates an extremely high-risk attack surface.
- **Data exfiltration is the highest-priority risk:** With a risk score of 9, unauthorized data access poses the greatest threat to the business.
- **Defense in depth is essential:** No single control can fully protect the system; layered security (network segmentation, MFA, monitoring, backups) is required.
- **Qualitative assessments enable rapid decision-making:** NIST SP 800-30 Rev. 1 provides a structured framework for estimating risks when quantitative data is limited.

---

## Skills Demonstrated

- Vulnerability assessment methodology (NIST SP 800-30 Rev. 1)
- Qualitative risk analysis (likelihood × severity = risk)
- Threat source and threat event identification
- Business impact analysis for cybersecurity risks
- Security control recommendation (defense in depth, least privilege, MFA)
- Technical report writing for executive stakeholders

---

*Completed as part of Google Cybersecurity Certificate — Risk Management & Vulnerability Assessment*
