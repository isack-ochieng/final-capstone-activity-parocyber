# Penetration Test Report: Web and Network Security Assessment

**Author:** Isack Ochieng

**Institution:** Parocyber

**Assessment Type:** Academic / Skills Assessment

**Date:** 9th December 2025

---

## 1. Executive Summary

This document presents the results of a controlled penetration testing exercise conducted against multiple intentionally vulnerable systems within isolated lab networks. The purpose of the assessment was to identify common security weaknesses affecting web applications, web servers, file-sharing services, and network communications, and to demonstrate the ability to document findings in a professional security report format.

Testing was limited to the networks **10.5.5.0/24** and **192.168.0.0/24** and was performed strictly for educational purposes.

---

## 2. Scope and Environment

### 2.1 In-Scope Assets

* Web application hosted at 10.5.5.12
* SMB server located within the 10.5.5.0/24 network
* Web server at 10.5.5.11
* Host at 192.168.0.10

### 2.2 Testing Platform

* Kali Linux (Ethical Hacker Course Virtual Machine)

### 2.3 Tools Utilized

* Nmap (network and service enumeration)
* smbclient (SMB share enumeration)
* Wireshark (PCAP analysis)
* Web browser (manual testing and verification)

---

## 3. Methodology

The assessment followed a structured penetration testing approach:

1. Reconnaissance and enumeration
2. Vulnerability identification
3. Controlled exploitation
4. Evidence collection
5. Remediation analysis

Each challenge represents a different attack surface commonly encountered in real-world environments.

---

## 4. Findings and Analysis

## 4.1 Challenge 1 – SQL Injection (Web Application)

### Vulnerability Description

A SQL injection vulnerability was identified in the Damn Vulnerable Web Application (DVWA) when configured at a low security level. User-supplied input was not properly sanitized, allowing arbitrary SQL queries to be executed against the backend database.

### Evidence

**Vulnerable Input Field**

<img src="https://github.com/user-attachments/assets/91193dbd-4875-4f9c-9432-c45a9d2f6857" width="638" />

**Extracted Database Credentials**

<img src="https://github.com/user-attachments/assets/7f5a6f99-8752-48f4-a468-360abb7aaf32" width="536" />

**Cracked Password Hash**

<img src="https://github.com/user-attachments/assets/e8b3dc53-7a1a-4ec1-84fe-c8009fa55f5d" width="800" />

**Authenticated Access to Target System**

<img src="https://github.com/user-attachments/assets/4a6f4dfa-bea1-4dc1-aa78-01ef65a4833c" width="700" />

### Results

* Username: **smithy**
* Password: **password**
* Flag File Location: `/home/smithy/`
* Flag Filename: `my_passwords.txt`
* Challenge Code: **8748wf8j**

### Remediation Recommendations

* Implement prepared statements and parameterized queries
* Validate and sanitize all user input
* Enforce least-privilege permissions for database accounts
* Disable verbose SQL error messages
* Use modern password hashing algorithms (bcrypt or Argon2)

---

## 4.2 Challenge 2 – Web Server Directory Listing

### Vulnerability Description

Directory indexing was enabled on the Apache web server, allowing unauthenticated users to browse internal directories and access sensitive files.

### Evidence

**Directory Enumeration via Nmap**

<img src="https://github.com/user-attachments/assets/69586995-638a-4639-ba57-f11c3377dd70" width="740" />

**Accessible Configuration Directory**

<img src="https://github.com/user-attachments/assets/233aef9b-2845-4db1-9cf8-f1ffeed32927" width="631" />

**Flag File Discovery**

<img src="https://github.com/user-attachments/assets/b0d3b202-be18-45d8-b570-c3ce065955ab" width="642" />

### Accessible Directories

* `/config/`
* `/docs/`
* `/external/`

### Results

* File Location: `/config/db_form.html`
* Filename: `db_form.html`
* Challenge Code: **aWe-4975**

### Remediation Recommendations

* Disable directory indexing (`Options -Indexes`)
* Add default index files to web directories
* Restrict access to sensitive paths

---

## 4.3 Challenge 3 – SMB Share Enumeration

### Vulnerability Description

An SMB server was discovered with multiple shares accessible without authentication, exposing internal files to anonymous users.

### Evidence

**Anonymous Share Enumeration**

<img src="https://github.com/user-attachments/assets/2587edb3-6fb5-49c3-a037-97b363cbb1b5" width="661" />

**SMB Enumeration via Nmap**

<img src="https://github.com/user-attachments/assets/db54153c-85e5-4c46-baef-637b9d69cb3c" width="460" />

**Flag Retrieval Process**

<img src="https://github.com/user-attachments/assets/fda4b277-ef7c-4202-a249-c2295fd08895" width="623" />
<img src="https://github.com/user-attachments/assets/fa6fd656-d6d6-40b2-8123-04508e28398c" width="623" />
<img src="https://github.com/user-attachments/assets/df875fb9-3726-4cc2-b7c8-3e95c6bdcde4" width="861" />
<img src="https://github.com/user-attachments/assets/5c9fa2c1-cfbc-4c76-b304-8ad44749e5a7" width="470" />

### Results

* SMB Host: **10.5.5.14**
* Anonymous Shares: `workfiles`, `print$`, `IPC$`
* Flag Share: **print$**
* Filename: `sxij42.txt`
* Challenge Code: **NWs39691**

### Remediation Recommendations

* Disable anonymous SMB access
* Restrict SMB services using firewalls and ACLs
* Limit SMB exposure to trusted hosts

---

## 4.4 Challenge 4 – PCAP Analysis

### Vulnerability Description

Network traffic analysis revealed sensitive information transmitted in clear text over HTTP, allowing passive interception of data.

### Evidence

**Packet Capture Analysis**

<img src="https://github.com/user-attachments/assets/0475cebc-1f5f-446a-9e64-cb413ab3fea0" width="900" />

**Exposed Resource Identified**

<img src="https://github.com/user-attachments/assets/040d6f12-b983-4e64-889c-a31e842a2ea2" width="820" />
<img src="https://github.com/user-attachments/assets/717b8e67-1549-487e-962d-dc11a5b831bb" width="815" />

### Results

* Target IP: **10.5.5.11**
* Exposed URL: `http://10.5.5.11/data/user_accounts.xml`
* Challenge Code: **21z-1478K**

### Remediation Recommendations

* Enforce HTTPS for all web services
* Encrypt data in transit using TLS
* Avoid transmitting sensitive data in clear text

---

## 5. Conclusion

This assessment demonstrated how common misconfigurations and insecure defaults can result in significant information exposure. The findings reinforce the importance of secure configuration management, encryption, access control, and defense-in-depth strategies within enterprise environments.

---

## 6.  Disclaimer

This document represents the final capstone assessment for the Ethical Hacker bootcamp conducted by ParoCyber in collaboration with the Cisco Networking Academy. The assessment served as a final evaluation of the knowledge and practical skills acquired throughout the training program.

All activities described in this report were performed exclusively within a controlled and authorized virtual laboratory environment provided for examination purposes. No testing was conducted against live systems, production networks or unauthorized targets.
