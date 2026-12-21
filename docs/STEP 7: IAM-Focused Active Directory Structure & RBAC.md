# 🏗️ Step 7: IAM-Focused Active Directory Structure & RBAC

![Step](https://img.shields.io/badge/Step-07%20of%2008-0078D6?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-OUs%20%26%20RBAC-2EA44F?style=for-the-badge)
![Server](https://img.shields.io/badge/Host-DC01--IAM-183A61?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-flyindia.lab-orange?style=for-the-badge)

> **🎯 Objective:** Design and build an IAM-ready **Organizational Unit (OU)** hierarchy, create **Role-Based Access Control (RBAC)** security groups, provision separated standard and privileged test identities, and assign group-based memberships in **`flyindia.lab`**.

---

## 💡 Why This Matters for IAM
In enterprise environments, leaving accounts inside the default `Users` container makes **Group Policy (GPO)** targeting, **delegated administration**, and **auditing** difficult. Separating standard users, privileged admins, service accounts, and RBAC groups into dedicated OUs enforces **least privilege** and prepares the directory for future **PAM** and **SIEM** integrations.

---

## 📋 Prerequisites

| Requirement | Expected State |
| :--- | :--- |
| **Target Server** | `DC01-IAM` running healthy AD DS & DNS |
| **Active Session** | Signed in as `FLYINDIA\Administrator` |
| **Tool Required** | Active Directory Users and Computers (`dsa.msc`) |
| **Previous Step** | [Step 6: Post-Promotion Validation](06-post-promotion-validation.md) |

---

## 🗂️ Target Directory Architecture

```text
flyindia.lab
├── FLYINDIA-Users                 # Standard human identities (flyindia.user1)
├── FLYINDIA-Groups                # RBAC Global Security Groups
│   ├── FLYINDIA-Users-Standard
│   ├── FLYINDIA-Admins
│   └── FLYINDIA-PAM-Operators
├── FLYINDIA-Service-Accounts      # Non-human / application service identities
└── FLYINDIA-Privileged            # Dedicated privileged accounts (flyindia.admin1)
```

---

## 🛠️ Step-by-Step Implementation

### 1. Open Active Directory Users and Computers (ADUC)
1. In **Server Manager**, click **Tools** → **Active Directory Users and Computers** *(or press `Win + R` → run `dsa.msc`)*.
2. Expand **`flyindia.lab`** in the left navigation pane.

### 2. Create the Core OU Structure
Create four top-level Organizational Units under **`flyindia.lab`**. Repeat these steps for each OU:
1. Right-click **`flyindia.lab`** → **New** → **Organizational Unit**.
2. Enter the OU name, keep **Protect container from accidental deletion** checked, and click **OK**:
   - `FLYINDIA-Users`
   - `FLYINDIA-Groups`
   - `FLYINDIA-Service-Accounts`
   - `FLYINDIA-Privileged`

### 3. Create RBAC Security Groups
1. Right-click **`FLYINDIA-Groups`** → **New** → **Group**.
2. Configure:
   - **Group scope:** `Global`
   - **Group type:** `Security`
3. Repeat to create all three RBAC groups:

| Group Name | Scope | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **`FLYINDIA-Users-Standard`** | Global | Security | Baseline access for standard end-users |
| **`FLYINDIA-Admins`** | Global | Security | Elevated administrative access for IAM engineers |
| **`FLYINDIA-PAM-Operators`** | Global | Security | Privileged Access Management support & vault operations |

### 4. Create Test Identities (Standard vs. Privileged)
1. **Standard User (`flyindia.user1`):**
   - Right-click **`FLYINDIA-Users`** → **New** → **User**.
   - **First name:** `FlyIndia` | **Last name:** `User1` | **User logon name:** `flyindia.user1` (`flyindia.user1@flyindia.lab`).
   - Click **Next**, set a lab password *(never commit passwords to GitHub)*, adjust password flags as needed for lab testing, and click **Next → Finish**.
2. **Privileged User (`flyindia.admin1`):**
   - Right-click **`FLYINDIA-Privileged`** → **New** → **User**.
   - **First name:** `FlyIndia` | **Last name:** `Admin1` | **User logon name:** `flyindia.admin1` (`flyindia.admin1@flyindia.lab`).
   - Click **Next**, set a strong lab password, and click **Next → Finish**.

### 5. Assign Users to RBAC Security Groups
Never assign permissions directly to individual user accounts—always assign via groups:
1. Open the **`FLYINDIA-Groups`** OU.
2. Double-click **`FLYINDIA-Users-Standard`** → **Members** tab → **Add...** → type `flyindia.user1` → **Check Names** → **OK** → **Apply → OK**.
3. Double-click **`FLYINDIA-Admins`** → **Members** tab → **Add...** → type `flyindia.admin1` → **Check Names** → **OK** → **Apply → OK**.

---

## ✅ Verification & Proof of Work

- [ ] **OUs Created:** `FLYINDIA-Users`, `FLYINDIA-Groups`, `FLYINDIA-Service-Accounts`, and `FLYINDIA-Privileged` appear directly under `flyindia.lab`.
- [ ] **RBAC Groups Created:** `FLYINDIA-Users-Standard`, `FLYINDIA-Admins`, and `FLYINDIA-PAM-Operators` exist as Global Security Groups inside `FLYINDIA-Groups`.
- [ ] **Identities Separated:** `flyindia.user1` resides in `FLYINDIA-Users` and `flyindia.admin1` resides in `FLYINDIA-Privileged`.
- [ ] **Memberships Verified:** `flyindia.user1` is a member of `FLYINDIA-Users-Standard`, and `flyindia.admin1` is a member of `FLYINDIA-Admins`.
- [ ] **Screenshots Saved:** Upload `05-aduc-ou-structure.png` and `06-rbac-group-members.png` to `screenshots/`.

| ADUC OU Structure (`flyindia.lab`) | RBAC Group Membership (`FLYINDIA-Admins`) |
| :---: | :---: |
| ![ADUC OU Structure](https://github.com/Cyber-Mehaboob/active-directory-iam-lab/blob/main/screenshots/Step-7%20OUs%20creation.png) | ![RBAC Group Membership](https://github.com/Cyber-Mehaboob/active-directory-iam-lab/blob/main/screenshots/Step-7%20Role%20based%20group%20membership.png) |

---

## 🧭 Navigation

| ⬅️ Previous | 🏠 Home | ➡️ Next |
| :--- | :---: | ---: |
| [Step 6: Post-Promotion Validation](06-post-promotion-validation.md) | [Main README](../README.md) | [Step 8: Client Domain Join & RBAC Testing](08-client-domain-join.md) |
