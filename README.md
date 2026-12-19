# Active Directory IAM Home Lab

A hands-on **Active Directory (AD) Domain Controller** lab built from scratch using **Windows Server 2022** on **Oracle VirtualBox**. The goal of this project is to simulate enterprise **Identity and Access Management (IAM)** workflows—including directory structuring, Role-Based Access Control (RBAC), least-privilege separation, and identity lifecycle management (Joiner-Mover-Leaver).

---

## Lab Objectives
* Deploy and configure a standalone Windows Server 2022 Domain Controller (`DC01-IAM`).
* Configure static IPv4 addressing and local DNS for reliable Kerberos/AD resolution.
* Build an IAM-focused Organizational Unit (OU) hierarchy instead of relying on default containers.
* Implement **RBAC** using Global Security Groups to separate standard and privileged access.
* Practice user provisioning, group membership management, and post-promotion validation.

---

## Environment & Prerequisites
| Component | Specification |
| :--- | :--- |
| **Hypervisor** | Oracle VirtualBox |
| **Host OS** | Windows 11 |
| **Server OS** | Windows Server 2022 Standard (Desktop Experience) |
| **Server Hostname** | `DC01-IAM` |
| **Domain / Forest** | `flyindia.lab` (NetBIOS: `FLYINDIA`) |
| **Network Config** | Static IPv4 with self-referencing DNS |

---

## Architecture Overview

```text
flyindia.lab (Domain)
├── FLYINDIA-Users               # Standard user identities (e.g., flyindia.user1)
├── FLYINDIA-Groups              # RBAC Global Security Groups
│   ├── FLYINDIA-Users-Standard
│   ├── FLYINDIA-Admins
│   └── FLYINDIA-PAM-Operators
├── FLYINDIA-Service-Accounts    # Non-human / service identities
└── FLYINDIA-Privileged          # Privileged admin accounts (e.g., flyindia.admin1)
