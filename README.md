Network Penetration Testing & Traffic Analysis Lab Report

Prepared by:
Isack Ochieng

1. Lab Context and Test Environment

This assessment documents a series of controlled penetration testing exercises conducted against intentionally vulnerable systems. The purpose was to identify common misconfigurations and insecure implementations across web applications, file-sharing services, and network communications.

Operating Platform

Kali Linux (Ethical Hacker Course Virtual Machine)

Target Address Spaces

10.5.5.0/24

192.168.0.0/24

Primary Utilities

Nmap

smbclient

Wireshark

Web browser (manual inspection)

All testing was performed in an authorized lab environment strictly for academic purposes.

2. Assessment Goals

The objectives of this engagement were to:

Discover insecure web application behavior

Identify exposed directories and sensitive resources

Enumerate SMB services and misconfigured file shares

Analyze captured network traffic for information leakage

Recommend effective remediation strategies for each finding

3. Challenge 1 – Web Application SQL Injection
3.1 Vulnerability Summary

A SQL injection vulnerability was identified within the Damn Vulnerable Web Application (DVWA) when configured at a low security level. Improper handling of user input allowed direct interaction with backend database queries.

3.2 Evidence of Exploitation

Vulnerable Input Field Identified

<img width="638" height="140" alt="SQL injection input field" src="https://github.com/user-attachments/assets/91193dbd-4875-4f9c-9432-c45a9d2f6857" />

User Credentials Extracted from Database

<img width="536" height="62" alt="Bob Smith user account" src="https://github.com/user-attachments/assets/7f5a6f99-8752-48f4-a468-360abb7aaf32" />

Password Hash Successfully Cracked (MD5)

<img width="1066" height="418" alt="Password cracked" src="https://github.com/user-attachments/assets/e8b3dc53-7a1a-4ec1-84fe-c8009fa55f5d" />

Authenticated Access as Compromised User

<img width="766" height="437" alt="SSH login and flag access" src="https://github.com/user-attachments/assets/4a6f4dfa-bea1-4dc1-aa78-01ef65a4833c" />
3.3 Results

Username: smithy

Password: password

User Home Directory: /home/smithy/

Flag File: my_passwords.txt

Challenge Code: 8748wf8j

3.4 Recommended Mitigations

To prevent SQL injection vulnerabilities:

Implement prepared statements and parameterized queries

Enforce strict input validation and sanitization

Apply least-privilege principles to database accounts

Suppress detailed SQL error messages in production

Replace weak hashing (MD5) with bcrypt or Argon2

4. Challenge 2 – Web Server Directory Exposure
4.1 Vulnerability Summary

The Apache web server was found to have directory indexing enabled, allowing unauthenticated users to browse internal directories and files via a web browser.

4.2 Reconnaissance Findings

Directory Enumeration Using Nmap

<img width="740" height="295" alt="Nmap HTTP enumeration" src="https://github.com/user-attachments/assets/69586995-638a-4639-ba57-f11c3377dd70" />

Manual Inspection of Exposed Configuration Directory

<img width="631" height="377" alt="Config directory contents" src="https://github.com/user-attachments/assets/233aef9b-2845-4db1-9cf8-f1ffeed32927" />

Flag File Located Through Directory Listing

<img width="642" height="231" alt="Challenge 2 flag" src="https://github.com/user-attachments/assets/b0d3b202-be18-45d8-b570-c3ce065955ab" />
4.3 Exposed Directories

The following directories were accessible via browser-based enumeration:

/config/

/docs/

/external/

4.4 Flag Details

File Location: /config/db_form.html

Filename: db_form.html

Challenge Code: aWe-4975

4.5 Recommended Mitigations

Disable directory indexing using server configuration (e.g., Options -Indexes)

Ensure default index files (index.html) are present

Restrict access to sensitive directories using access controls

5. Challenge 3 – SMB Share Enumeration
5.1 Service Discovery

An SMB service was identified on the internal network through port scanning.

Host: 10.5.5.14

Open Ports: 139, 445 (Samba)

5.2 Enumeration Evidence

Anonymous Share Listing

<img width="661" height="356" alt="SMB shares list" src="https://github.com/user-attachments/assets/2587edb3-6fb5-49c3-a037-97b363cbb1b5" />

SMB Share Enumeration via Nmap Script

<img width="460" height="185" alt="SMB enumeration scan" src="https://github.com/user-attachments/assets/db54153c-85e5-4c46-baef-637b9d69cb3c" />

File Discovery in Accessible Shares

<img width="623" height="79" alt="SMB file search" src="https://github.com/user-attachments/assets/fda4b277-ef7c-4202-a249-c2295fd08895" /> <img width="623" height="79" alt="Additional SMB file" src="https://github.com/user-attachments/assets/fa6fd656-d6d6-40b2-8123-04508e28398c" /> <img width="861" height="55" alt="Flag copied" src="https://github.com/user-attachments/assets/df875fb9-3726-4cc2-b7c8-3e95c6bdcde4" /> <img width="470" height="100" alt="Flag opened" src="https://github.com/user-attachments/assets/5c9fa2c1-cfbc-4c76-b304-8ad44749e5a7" />
5.3 Share Analysis

Available Shares

homes

workfiles

print$

IPC$

Anonymous Access Enabled

workfiles

print$

IPC$

5.4 Flag Details

Share Name: print$

Filename: sxij42.txt

Challenge Code: NWs39691

5.5 Recommended Mitigations

Disable anonymous and guest SMB access

Restrict SMB exposure using firewalls and ACLs

Limit SMB services to trusted internal hosts only

6. Challenge 4 – Packet Capture (PCAP) Analysis
6.1 File Analysis Overview

A packet capture file (SA.pcap) was analyzed to identify sensitive data transmitted in clear text over the network.

Analysis Tool

Wireshark

6.2 Observations

Target Host IP: 10.5.5.11

Discovered Directories:

/test/

/data/

/includes/

/passwords/

/styles/

/javascript/

/webservices/

<img width="1355" height="414" alt="Wireshark packet analysis" src="https://github.com/user-attachments/assets/0475cebc-1f5f-446a-9e64-cb413ab3fea0" />
6.3 Flag Retrieval

Exposed Resource URL

<img width="820" height="382" alt="Flag URL" src="https://github.com/user-attachments/assets/040d6f12-b983-4e64-889c-a31e842a2ea2" />

Flag File Content

<img width="815" height="603" alt="Challenge 4 flag" src="https://github.com/user-attachments/assets/717b8e67-1549-487e-962d-dc11a5b831bb" />

URL: http://10.5.5.11/data/user_accounts.xml

Challenge Code: 21z-1478K

6.4 Recommended Mitigations

Enforce HTTPS for all web services

Encrypt sensitive data in transit using TLS

Avoid transmitting credentials or sensitive files in clear text

7. Lessons Learned

Default configurations frequently expose sensitive resources

Anonymous access significantly increases attack surface

Unencrypted traffic enables passive information disclosure

Layered security controls are essential for effective defense

8. Ethical Use Statement

All techniques demonstrated in this report were executed within a controlled and authorized lab environment for educational evaluation only. No testing was performed against unauthorized systems.
