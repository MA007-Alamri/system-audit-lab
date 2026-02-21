# System Audit Lab

## Section 1: System Inventory

| Component | Details |
|-----------|----------|
| Device Model | MacBook Air (13-inch, M3, 2024) |
| OS | macOS Sequoia 15.1 |
| Processor | Apple M3 Chip |
| RAM | 16 GB |
| Storage | 494.38 GB SSD (380 GB available) |
| Display | 13.6-inch Retina (2560 x 1664) |

---

## Section 2: Access Control Model

macOS primarily uses the Discretionary Access Control (DAC) model.

According to NIST Special Publication 800-12, DAC is a type of access control where the owner of a resource determines who is allowed to access it and what privileges they have.

Example from my system:  
On my MacBook Air, applications must request permission to access protected resources such as the camera, microphone, files, and full disk access. Without explicit user approval in System Settings → Privacy & Security, access is denied.

This demonstrates the Principle of Least Privilege (PoLP) because applications only receive the minimum permissions required to function. By default, access to sensitive resources is restricted until the user grants approval.

---

## Section 3: Process Analysis

### Process 1
- Name: Safari
- PID: 476
- Description: Safari is Apple's native web browser used for accessing websites and online services.
- Security Risk: From an attacker perspective, Safari could be exploited through malicious websites, browser vulnerabilities, or phishing attacks. This may result in data leakage such as saved credentials, cookies, or session tokens.

### Process 2
- Name: ChatGPT
- PID: 3061
- Description: ChatGPT is a user application used for AI interaction and content generation.
- Security Risk: If compromised, the application could expose sensitive conversations or cached data. An attacker could also leverage the application as an entry point for social engineering or data exfiltration.

### Process 3
- Name: Finder
- PID: 490
- Description: Finder is the macOS file management process responsible for browsing and organizing files.
- Security Risk: If an attacker gains access to Finder through privilege escalation or malware, they could access sensitive files, perform lateral movement, or exfiltrate confidential data from the system.

---

## Section 4: Technical Requirements

This document follows proper Markdown formatting including headings, tables, and lists.  
The file was committed with a descriptive commit message and successfully pushed to the GitHub repository.
