# Virtual VAPT Lab

> Hands-on cybersecurity lab project demonstrating Vulnerability Assessment and Penetration Testing (VAPT) techniques in a simulated network environment using Kali Linux, Metasploitable2, DVWA, and industry-standard security tools.

![Platform](https://img.shields.io/badge/Platform-VMware-blue)
![OS](https://img.shields.io/badge/OS-Kali%20Linux-success)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Project](https://img.shields.io/badge/Type-VAPT%20Lab-orange)

---

## 📌 Project Overview

This project focuses on performing **Vulnerability Assessment and Penetration Testing (VAPT)** within a controlled virtual lab environment.

The lab simulates real-world cyberattack scenarios using an attacker machine running Kali Linux and vulnerable target systems such as Metasploitable2 and DVWA. The project demonstrates how vulnerabilities are identified, exploited, analyzed, and mitigated using penetration testing methodologies and cybersecurity tools.

The objective of this project is to gain practical experience in:
- Network reconnaissance
- Enumeration
- Vulnerability analysis
- Exploitation techniques
- Web application security testing
- Security mitigation strategies

---

## 🏗️ Lab Architecture

### Environment Setup

- **Attacker Machine:** Kali Linux
- **Target Machine:** Metasploitable2 / DVWA
- **Virtualization Platform:** VMware Workstation
- **Network Configuration:** Host-Only Network (Isolated Environment)

### Architecture Diagram

> Add architecture diagram image here

```markdown
![Architecture](Diagrams/architecture-diagram.png)
```

---

## 🔄 Project Workflow

The project follows a structured VAPT methodology:

1. Lab Setup
2. Reconnaissance & Scanning
3. Enumeration
4. Vulnerability Analysis
5. Exploitation
6. Access Verification
7. Analysis & Reporting
8. Mitigation & Defense

### Workflow Diagram

```markdown
![Workflow](Diagrams/workflow-diagram.png)
```

---

## 🛠️ Technologies & Tools Used

### Platforms
- VMware Workstation
- Kali Linux
- Metasploitable2
- DVWA (Damn Vulnerable Web Application)

### Cybersecurity Tools
- Nmap
- Metasploit Framework
- Burp Suite
- Wireshark
- Enum4linux
- Searchsploit

### Concepts Practiced
- Network Scanning
- Service Enumeration
- Vulnerability Assessment
- Exploitation
- Web Application Testing
- Linux Administration
- Security Mitigation

---

## 🔍 Reconnaissance & Enumeration

### Tool Used
- Nmap

### Example Command

```bash
nmap -sV <target-ip>
```

### Objectives
- Discover open ports
- Identify running services
- Detect service versions

### Services Identified
| Port | Service | Description |
|------|----------|-------------|
| 21 | FTP | vsftpd 2.3.4 |
| 23 | Telnet | Remote login service |
| 445 | SMB | Samba service |

### Screenshot

```markdown
![Nmap Scan](Screenshots/nmap-scan.png)
```

---

## ⚠️ Vulnerability Analysis

| Service | Vulnerability | Impact | Severity |
|----------|---------------|--------|----------|
| FTP | vsftpd 2.3.4 Backdoor | Unauthorized shell access | High |
| Telnet | Plain-text communication | Credential theft | High |
| SMB | Samba RCE | Full system compromise | High |

The vulnerabilities identified were analyzed using enumeration and vulnerability assessment techniques to determine exploitation feasibility and security impact.

---

## 💥 Exploitation Demonstrations

### 1. FTP Exploitation (vsftpd Backdoor)

- Exploited using Metasploit Framework
- Achieved remote shell access

```markdown
![FTP Exploitation](Screenshots/ftp-exploitation.png)
```

---

### 2. SMB Exploitation (Samba RCE)

- Exploited vulnerable Samba service
- Demonstrated remote command execution

```markdown
![SMB Exploitation](Screenshots/smb-exploitation.png)
```

---

### 3. Telnet Access

- Demonstrated insecure authentication practices
- Showed risks of weak/default credentials

```markdown
![Telnet Access](Screenshots/telnet-access.png)
```

---

## 🌐 Web Application Security Testing

### Platform
- DVWA (Damn Vulnerable Web Application)

### Vulnerabilities Demonstrated
- SQL Injection
- Cross-Site Scripting (XSS)

---

### SQL Injection

Payload Used:

```sql
1' OR '1'='1
```

Impact:
- Authentication bypass
- Unauthorized data access

```markdown
![SQL Injection](Screenshots/sql-injection-dvwa.png)
```

---

### Cross-Site Scripting (XSS)

Payload Used:

```html
<script>alert('XSS')</script>
```

Impact:
- Client-side script execution
- Potential session hijacking

```markdown
![XSS](Screenshots/xss-alert-popup.png)
```

---

## 🔐 Mitigation Strategies

| Vulnerability | Recommended Mitigation |
|---------------|------------------------|
| FTP Backdoor | Update FTP server, disable anonymous login, use SFTP |
| Telnet | Replace with SSH, disable port 23 |
| SMB Vulnerabilities | Disable SMBv1, restrict access, update Samba |
| SQL Injection | Prepared statements, parameterized queries |
| XSS | Input sanitization, output encoding, CSP |

---

## 📊 Skills Demonstrated

- Vulnerability Assessment
- Penetration Testing
- Network Enumeration
- Exploitation Techniques
- Web Application Security
- Security Reporting
- Virtualization
- Ethical Hacking Methodology

---

## 📁 Repository Structure

```text
virtual-vapt-lab/
│
├── README.md
├── Report/
├── Presentation/
├── Diagrams/
├── Screenshots/
└── Notes/
```

---

## ⚠️ Disclaimer

This project was conducted in a controlled and isolated lab environment for educational and ethical cybersecurity learning purposes only.

The techniques demonstrated in this repository should never be used against unauthorized systems or networks.

---

## 📚 References

- https://www.kali.org
- https://nmap.org
- https://docs.metasploit.com
- https://owasp.org
- https://www.exploit-db.com
- https://www.dvwa.co.uk

---

## 👨‍💻 Author

**Preetam Kumar**

Aspiring SOC Analyst | Cybersecurity Enthusiast | VAPT & Security Operations Learner
