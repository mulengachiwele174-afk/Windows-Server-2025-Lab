<div align="center">

# 🖥️ Windows Server 2025 Administration Lab

### Enterprise-Style Active Directory Environment | Virtualized Home Lab

*Deploy · Configure · Manage · Secure · Troubleshoot*

![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![VirtualBox](https://img.shields.io/badge/Oracle-VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Domain%20Services-5E5E5E?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-F59E0B?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Lab Architecture](#-lab-architecture)
4. [Technologies & Tools](#-technologies--tools)
5. [Progress Dashboard](#-progress-dashboard)
6. [Implementation Log](#-implementation-log)
7. [Troubleshooting Log](#-troubleshooting-log)
8. [Skills Demonstrated](#-skills-demonstrated)
9. [Roadmap](#-roadmap)
10. [Project Evidence](#-project-evidence)
11. [About the Author](#-about-the-author)
12. [License & Copyright](#-license--copyright)

---

## 📌 Project Overview

This repository documents a hands-on **Windows Server 2025** administration lab built on **Oracle VirtualBox**. The environment simulates a small enterprise network, with a Domain Controller providing identity, DNS, DHCP, and Group Policy services to a domain-joined **Windows 11** client.

The goal is to turn theoretical IT knowledge into practical, repeatable skills, and to document each step in a clear, professional format.

> **Current focus:** DHCP configuration and network services (Day 10)

---

## 🎯 Objectives

- Deploy and configure Windows Server 2025 in a virtualized environment.
- Establish a stable network foundation: static addressing, DNS, and time configuration.
- Build an Active Directory domain with Organizational Units, users, and security groups.
- Join and manage a Windows 11 client within the domain.
- Enforce department-level controls using Group Policy Objects (GPOs).
- Deliver automatic IP configuration through DHCP.
- Develop systematic troubleshooting and technical documentation habits.

---

## 🏛️ Lab Architecture

### Environment Summary

| Component | Configuration |
|---|---|
| **Domain** | `Mulenga.lab` |
| **Domain Controller** | `Server2025-DC01` (Windows Server 2025) |
| **Server IP Address** | `192.168.1.10 / 24` (static) |
| **Default Gateway** | `192.168.1.1` |
| **DNS** | Hosted on the Domain Controller |
| **DHCP Scope** | `192.168.1.100 – 192.168.1.200` |
| **Client** | Windows 11 (domain-joined) |
| **Hypervisor** | Oracle VirtualBox |

### 3D Topology

![Windows Server 2025 lab diagram](images/lab-diagram.svg)

### Directory Structure

```text
Mulenga.lab
└── Employees (OU)
    ├── Accounts Department
    ├── HR Department
    ├── ICT Department
    ├── Marketing Department
    ├── Operation Department
    └── Research Department
```

---

## 🧰 Technologies & Tools

| Technology | Purpose |
|---|---|
| **Windows Server 2025** | Domain Controller, DNS, DHCP, Group Policy |
| **Windows 11** | Domain-joined client for validation and testing |
| **Oracle VirtualBox** | Virtualization platform |
| **Active Directory Domain Services** | Centralized identity and access management |
| **Group Policy Management** | Policy-based configuration and restrictions |
| **DNS** | Forward and reverse name resolution |
| **DHCP** | Automated IP address assignment |
| **PowerShell / Command Prompt** | Administration, diagnostics, and verification |

---

## 📊 Progress Dashboard

| Phase | Focus | Status |
|:--:|---|:--:|
| 1 | Server deployment | ✅ Complete |
| 2 | Initial server configuration | ✅ Complete |
| 3 | Active Directory and DNS | ✅ Complete |
| 4 | Client onboarding and user management | ✅ Complete |
| 5 | Group Policy administration | ✅ Complete |
| 6 | Network services (DHCP) | 🔄 In progress |
| 7 | File services and permissions | ⏳ Planned |

---

## 🗂️ Implementation Log

### Phase 1: Server Deployment

<details>
<summary><b>Day 1: Windows Server 2025 Installation</b></summary>

- Created a virtual machine in Oracle VirtualBox.
- Installed Windows Server 2025 and completed the initial setup.
- Signed in as Administrator and explored the Server Manager dashboard.

**Outcome:** A working server platform ready for configuration.
</details>

### Phase 2: Initial Configuration

<details>
<summary><b>Day 2: Server Configuration and Networking</b></summary>

- Renamed the server to `Server2025-DC01`.
- Configured the time zone using PowerShell (`Get-TimeZone` / `Set-TimeZone`).
- Assigned a static IPv4 address, subnet mask, and gateway.
- Configured DNS in preparation for Active Directory.
- Installed available Windows updates.
- Verified connectivity with `ipconfig` and `ping`.

**Outcome:** A correctly identified, time-synchronized server with a fixed network identity.
</details>

### Phase 3: Active Directory and DNS

<details>
<summary><b>Day 3: Domain Controller Deployment</b></summary>

- Installed the Active Directory Domain Services role.
- Promoted the server to a Domain Controller and created the forest `Mulenga.lab`.
- Set the Directory Services Restore Mode (DSRM) password.
- Verified name resolution with `nslookup`.
- Created a reverse lookup zone to resolve the `UnKnown` server name.

**Outcome:** A functioning Domain Controller with working DNS.
</details>

<details>
<summary><b>Day 4: Organizational Units</b></summary>

- Created Organizational Units in Active Directory Users and Computers.
- Enabled protection from accidental deletion.

**Outcome:** A directory structure that supports per-department policy and delegation.
</details>

### Phase 4: Client Onboarding and User Management

<details>
<summary><b>Day 5: Client Networking</b></summary>

- Installed Windows 11 as a client machine.
- Pointed the client's DNS to the Domain Controller.
- Tested connectivity with `ping` and adjusted firewall settings to allow ICMP.

**Outcome:** A client able to reach and resolve the domain.
</details>

<details>
<summary><b>Day 6: Domain Join and User Creation</b></summary>

- Joined the Windows 11 client to `Mulenga.lab`.
- Created department users and security groups.
- Resolved a domain sign-in failure (see the Troubleshooting Log).

**Outcome:** A domain-joined client with working domain authentication.
</details>

<details>
<summary><b>Day 7: User Account Lifecycle</b></summary>

- Created a user account with a temporary password.
- Signed in on the client and changed the password at first logon.
- Disabled the account as an administrator to block access.

**Outcome:** Hands-on experience with the account lifecycle, from creation to disablement.
</details>

### Phase 5: Group Policy Administration

<details>
<summary><b>Day 8: Group Policy Management</b></summary>

- Created GPOs and linked them to the Employees OU and each departmental OU.

**Outcome:** A policy structure aligned with the directory design.
</details>

<details>
<summary><b>Day 9: Department Policy Configuration</b></summary>

- Configured settings per department (for example, restricting Control Panel access).
- Validated enforcement on the client with `gpupdate /force` and `gpresult /r`.

**Outcome:** Verified, department-specific policy enforcement.
</details>

### Phase 6: Network Services

<details open>
<summary><b>Day 10: DHCP Server (in progress)</b></summary>

- Installed the DHCP Server role.
- Defining the scope `192.168.1.100 – 192.168.1.200` with mask `255.255.255.0`.
- Scope options: router `192.168.1.1`, DNS `192.168.1.10`, domain `Mulenga.lab`.
- Removing surplus scopes so only `192.168.1.0` remains.
- Next: authorize the server, then verify client leases with `ipconfig /renew`.
</details>

---

## 🛠️ Troubleshooting Log

| # | Issue | Root Cause | Resolution |
|:--:|---|---|---|
| 1 | `nslookup` showed **Server: UnKnown** | No reverse (PTR) record for the DNS server address | Created an IPv4 reverse lookup zone for `192.168.1` |
| 2 | Ping to the client failed | Windows Firewall blocking ICMP echo requests | Allowed the ICMP rule in the firewall |
| 3 | Domain sign-in rejected | Typed `MULENGA/user` with a forward slash | Used `MULENGA\user` or `user@Mulenga.lab` |
| 4 | DHCP console listed hundreds of scopes | Unintended extra scope creation | Removed extra scopes, kept `192.168.1.0` |
| 5 | Server had no internet access | Under investigation: VirtualBox adapter mode and DNS forwarders | 🔄 In progress |

> **Lesson learned:** Many problems that look like server faults are small configuration details. Reading output carefully and testing one layer at a time (gateway, IP, then DNS) saves time.

---

## 🧠 Skills Demonstrated

| Domain | Skills |
|---|---|
| **Server Administration** | Installation, hostname, time zone, updates, static addressing |
| **Directory Services** | Forest creation, OUs, users, security groups, account lifecycle |
| **Group Policy** | GPO creation, OU linking, settings, validation with `gpresult` |
| **Networking** | TCP/IP, DNS (forward and reverse), DHCP scopes and options |
| **Client Management** | Domain join, domain authentication, policy testing |
| **Troubleshooting** | Layered diagnosis with `ping`, `nslookup`, `ipconfig`, `gpresult` |
| **Documentation** | Structured technical write-ups and progress tracking |

---

## 🚀 Roadmap

- [x] Windows Server 2025 deployment
- [x] Hostname, time zone, static IP, DNS
- [x] Active Directory Domain Services and domain controller promotion
- [x] Organizational Units, users, and security groups
- [x] Windows 11 client domain join
- [x] Department Group Policy objects and testing
- [ ] DHCP: scope, authorization, and lease verification
- [ ] Department file shares with NTFS and share permissions
- [ ] Mapped drives via Group Policy
- [ ] Password and account lockout policy
- [ ] Internet connectivity and DNS forwarders
- [ ] Second Domain Controller, backups, and PowerShell automation

---

## 📸 Project Evidence

Screenshots are organized by phase for easy review:

- Server installation and initial configuration
- Static IP, DNS, and connectivity checks
- Active Directory structure (OUs, users, groups)
- Group Policy creation, linking, and validation
- DHCP scope and address leases

> 🔒 Sensitive information, such as passwords, is excluded from all documentation.

---

## 👤 About the Author

**Mulenga Chiwele**
IT Graduate | Aspiring IT Support & Systems Administration Professional

I am pursuing opportunities in IT support, networking, system administration, and cybersecurity. This lab is part of my commitment to learning by doing, building practical skills, and documenting them clearly.

🔗 **LinkedIn:** [linkedin.com/in/mulenga-chiwele-712a64365](https://linkedin.com/in/mulenga-chiwele-712a64365)

---

## 📄 License & Copyright

Copyright © 2026 Mulenga Chiwele. All rights reserved except as stated below.

This project is licensed under the [MIT License](LICENSE). You may use, copy, and modify the code and documentation, provided the copyright notice and license are included in all copies.

All screenshots, diagrams, and written documentation in this repository are original work from my personal home lab. Windows Server, Windows 11, and Oracle VirtualBox are trademarks of their respective owners (Microsoft and Oracle). This project is not affiliated with or endorsed by them.

---

<div align="center">

⭐ *Learning by doing. Build skills. Solve problems. Keep learning.* ⭐

</div>
