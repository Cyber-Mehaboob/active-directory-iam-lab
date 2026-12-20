# 🛡️ Enterprise Active Directory & IAM Home Lab (`flyindia.lab`)

![Windows Server 2022](https://img.shields.io/badge/OS-Windows%20Server%202022-0078D6?logo=windows&logoColor=white)
![Oracle VirtualBox](https://img.shields.io/badge/Hypervisor-VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-flyindia.lab-2EA44F)
![Focus](https://img.shields.io/badge/Focus-IAM%20%7C%20RBAC%20%7C%20AD%20DS-orange)

A hands-on **Active Directory (AD) Domain Controller** lab built from scratch to simulate real-world **Identity and Access Management (IAM)** operations. Rather than relying on default containers or direct user permissions, this lab implements a clean **Organizational Unit (OU) hierarchy**, **Role-Based Access Control (RBAC)** using Global Security Groups, and **least-privilege separation** between standard and privileged identities.

---

## 🎯 Project Goals & IAM Skills Demonstrated
- **Infrastructure Deployment:** Built and promoted a standalone Windows Server 2022 Domain Controller (`DC01-IAM`).
- **Network & DNS Hardening:** Configured static IPv4 addressing and self-referencing DNS to support reliable Kerberos and AD resolution.
- **Directory Architecture:** Designed a scalable, IAM-focused OU structure instead of dumping objects into default `Users` / `Computers` containers.
- **RBAC & Least Privilege:** Implemented group-based access control using Global Security Groups (`FLYINDIA-Users-Standard`, `FLYINDIA-Admins`, `FLYINDIA-PAM-Operators`).
- **Identity Lifecycle Foundations:** Created separated standard (`flyindia.user1`) and privileged (`flyindia.admin1`) accounts to mirror enterprise Joiner-Mover-Leaver (JML) and PAM practices.
- **Health Validation:** Verified `AD DS`, `DNS` Forward Lookup Zones, and `SYSVOL`/`NETLOGON` replication folders.

---

## 🖥️ Lab Environment
| Component | Specification |
| :--- | :--- |
| **Host Machine** | Windows 11 |
| **Hypervisor** | Oracle VirtualBox |
| **Guest OS** | Windows Server 2022 Standard (Desktop Experience) |
| **Server Hostname** | `DC01-IAM` |
| **Forest / Root Domain** | `flyindia.lab` (NetBIOS: `FLYINDIA`) |
| **Functional Level** | Windows Server 2016 (Forest & Domain) |
| **Networking** | Static IPv4 + Self-Referencing DNS |

---

## 🏗️ Directory Architecture (`flyindia.lab`)
```text
flyindia.lab (Root Domain)
├── FLYINDIA-Users               # Standard human identities (e.g., flyindia.user1)
├── FLYINDIA-Groups              # RBAC Global Security Groups
│   ├── FLYINDIA-Users-Standard  # Baseline access for standard employees
│   ├── FLYINDIA-Admins          # Privileged directory administrators
│   └── FLYINDIA-PAM-Operators   # Privileged Access Management support tier
├── FLYINDIA-Service-Accounts    # Non-human / application service identities
└── FLYINDIA-Privileged          # Dedicated Tier-0 / admin accounts (e.g., flyindia.admin1)
```

## 📚 Step-by-Step Lab Documentation

### 🖥️ Step 1: [Installing Windows Server 2022](<docs/Step 1: Installing Windows Server 2022.md>)

### 🖥️ Step 2: [Initial Server Configuration and First Login](<docs/STEP 2-Initial Server Configuration and First Login.md>)

### 🖥️ Step 3: [Network Configuration (Static IP & DNS)](<docs/STEP 3: Network Configuration (Static IP & DNS).md>)

### 🖥️ Step 4: [Installing Active Directory Domain Services (AD DS)](<docs/STEP-4 : Installing Active Directory Domain Services (AD DS).md>)

### 🖥️ Step 5: [Promote Server to a Domain Controller](<docs/STEP 5: Promote Server to a Domain Controller.md>)

### 🖥️ Step 6: [Post-Promotion Validation](<docs/STEP 6: Post-Promotion Validation.md>)

### 🖥️ Step 7: [IAM-Focused Active Directory Structure & RBAC](<docs/STEP 7: IAM-Focused Active Directory Structure & RBAC.md>)

### 🖥️ Step 8: [Client Domain Join & RBAC Authentication Testing](<docs/STEP 8: Client Domain Join & RBAC Authentication Testing.md>)


