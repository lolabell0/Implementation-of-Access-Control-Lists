# 🌐 Security Justification for Access Control Lists (ACLs)

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Topic](https://img.shields.io/badge/Topic-Network%20Security-green)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Research-lightgrey)

---

## 📌 Author Information

| Field | Details |
|---|---|
| **Name** | Damilola Bello |

---

## 📑 Table of Contents

1. [Overview](#overview)
2. [Admin VLAN to Sales VLAN (Allowed Access)](#1-admin-vlan-to-sales-vlan-allowed-access)
3. [Sales VLAN to Admin VLAN (Restricted Access)](#2-sales-vlan-to-admin-vlan-restricted-access)
4. [IT VLAN (Full Access)](#3-it-vlan-full-access)
5. [General Policy](#4-general-policy)
6. [Security Principle](#5-security-principle)
7. [Potential Security Implications of Misconfiguration](#6-potential-security-implications-of-misconfiguration)
8. [Secure Remote Access (SSH Configuration)](#secure-remote-access-ssh-configuration)

---

## Overview

Access Control Lists (ACLs) were implemented on the router to regulate and secure inter-VLAN communication among the three departments — **Administration**, **Sales**, and **IT** — according to the company's internal access policy.
<img width="1920" height="991" alt="Picture1" src="https://github.com/user-attachments/assets/d0ff2181-3ebb-46c7-ac28-687fbde264af" />

The goal of these ACLs is to enforce the **principle of least privilege**, ensuring that each department only has the level of access necessary to perform its job functions. This minimizes the risk of unauthorized access, data breaches, and internal threats.

---

## 1. Admin VLAN to Sales VLAN (Allowed Access)

**Rule:**
```
permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
```

**Justification:**

The Administration department (HR and Finance) needs to send reports and financial summaries to the Sales department for business analysis and performance review. Therefore, access from Admin to Sales is permitted.

However, to protect sensitive administrative data such as payroll and employee records, Admin devices are restricted from directly accessing the IT VLAN. This ensures that technical network areas are kept isolated from sensitive financial systems, reducing the risk of data manipulation or accidental misconfiguration by non-technical staff.

---

## 2. Sales VLAN to Admin VLAN (Restricted Access)

**Rule:**
```
deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
permit ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
```

**Justification:**

The Sales department interacts with customers and external parties, increasing exposure to potential malware or phishing attacks. To protect confidential financial and HR data, Sales devices are not allowed to access the Admin VLAN.

However, Sales personnel often require system or technical support from the IT department, so communication from Sales to IT is permitted. This setup ensures operational efficiency while maintaining data confidentiality.

---

## 3. IT VLAN (Full Access)

**Rule:**
```
permit ip 192.168.30.0 0.0.0.255 any
```

**Justification:**

The IT Support department manages the company's network, devices, and servers. To perform maintenance, updates, and troubleshooting, IT staff require unrestricted access to all VLANs. Allowing full access enables IT personnel to monitor, configure, and secure the network effectively without being blocked by ACL restrictions.

Although this access is broad, it is justified because the IT VLAN is typically restricted to trained network administrators who understand network security protocols and operate under strict authorization policies.

---

## 4. General Policy

At the end of each ACL, a `permit ip any any` statement was added to allow all other non-restricted traffic (like internet access or necessary network services). This ensures that while inter-departmental communication is tightly controlled, essential services and global network communication remain unaffected.

---

## 5. Security Principle

The ACL design follows the **Principle of Least Privilege**, meaning:

- Each department is granted only the access necessary to perform its specific duties.
- Sensitive VLANs (like Admin) are shielded from unnecessary exposure.
- IT has elevated privileges for operational reasons.
- The configuration prevents lateral movement of potential threats between departments.

This structure significantly reduces the attack surface and enhances internal security while maintaining productivity.

---

## 6. Potential Security Implications of Misconfiguration

If the ACLs were misconfigured (for example, by placing `permit` statements before `deny` statements, or applying them to the wrong interface/direction), several risks could occur:

- Sensitive HR or finance data could become accessible to unauthorized users.
- Malware introduced in one VLAN could easily spread to others.
- IT would lose visibility or control over certain VLANs, leading to delayed troubleshooting or downtime.
- The company's compliance with data protection standards could be compromised.

Hence, careful ACL design, placement, and testing are essential for a secure and efficient enterprise network.

<img width="1920" height="1080" alt="Picture2" src="https://github.com/user-attachments/assets/2a8a574e-df86-46d9-b0a1-7f1865338837" />

---

## Secure Remote Access (SSH Configuration)

SSH was configured on the router to allow secure management while disabling Telnet.

**Key Commands Used:**

```
hostname company
ip domain-name company.com
username admin privilege 15 secret <password>
crypto key generate rsa
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
```
<img width="1142" height="685" alt="Picture3" src="https://github.com/user-attachments/assets/e1e623ca-3c4a-459f-8b5c-2380af5246cf" />

---

