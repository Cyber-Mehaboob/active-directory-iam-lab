# ✅ Step 6: Post-Promotion Validation (`flyindia.lab`)

![Step](https://img.shields.io/badge/Step-06%20of%2008-0078D6?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-AD%20Health%20%26%20DNS-2EA44F?style=for-the-badge)
![Server](https://img.shields.io/badge/Host-DC01--IAM-183A61?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-flyindia.lab-orange?style=for-the-badge)

> **🎯 Objective:** Confirm that **`DC01-IAM`** is operating cleanly as the root Domain Controller for **`flyindia.lab`** by validating **Server Manager health**, **Active Directory Users and Computers (ADUC)**, **DNS Forward Lookup Zones**, and **SYSVOL / NETLOGON** shares before building IAM OUs and RBAC groups.

---

## 💡 Why This Matters for IAM
Provisioning users, security groups, or Group Policy Objects (GPOs) on an unverified Domain Controller leads to silent Kerberos authentication failures, broken GPO replication, and domain-join errors later. Running a structured post-promotion health check is standard enterprise practice for IAM and Directory Services engineers.

---

## 📋 Prerequisites

| Requirement | Expected State |
| :--- | :--- |
| **Target Server** | `DC01-IAM` rebooted after Domain Controller promotion |
| **Active Session** | Signed in as `FLYINDIA\Administrator` |
| **Previous Step** | [Step 5: Promote Server to a Domain Controller](05-promote-domain-controller.md) |

---

## 🛠️ Step-by-Step Validation

### 1. Verify Server Manager Dashboard Health
1. Open **Server Manager** on **`DC01-IAM`**.
2. Review the **Dashboard** and confirm:
   - **AD DS**, **DNS**, and **Local Server** display **green** status bars.
   - Zero critical service or event errors appear.

### 2. Validate Active Directory Users and Computers (ADUC)
1. In **Server Manager**, click **Tools** → **Active Directory Users and Computers** *(or press `Win + R` → run `dsa.msc`)*.
2. Confirm **`flyindia.lab`** loads cleanly in the left navigation pane.
3. Expand **`flyindia.lab`** and verify the default containers exist:
   - `Builtin`
   - `Computers`
   - `Domain Controllers` *(confirm `DC01-IAM` is listed inside)*
   - `Users`

### 3. Validate DNS Forward Lookup Zone
1. In **Server Manager**, click **Tools** → **DNS**.
2. Expand **`DC01-IAM`** → **Forward Lookup Zones** → **`flyindia.lab`**.
3. Confirm the following records are populated:
   - `_msdcs` subfolder (Active Directory SRV records)
   - `Host (A)` record pointing `DC01-IAM` to its static IPv4 (`192.168.56.10`)
   - `Name Server (NS)` and `Start of Authority (SOA)` records

### 4. Verify `SYSVOL` and `NETLOGON` Shares
1. Open **File Explorer** and navigate to:
   ```text
   C:\Windows\SYSVOL
   ```
2. Confirm the **`domain`** and **`sysvol`** folders exist.
3. Open **Command Prompt** (`cmd`) and run:
   ```cmd
   net share
   ```
   Verify both **`SYSVOL`** and **`NETLOGON`** appear in the active shares list.

---

## ✅ Verification & Proof of Work

- [ ] **Server Manager:** Green status on `AD DS`, `DNS`, and `Local Server`.
- [ ] **ADUC (`dsa.msc`):** `flyindia.lab` domain and default containers verified.
- [ ] **DNS Manager:** `flyindia.lab` Forward Lookup Zone and `DC01-IAM` A-record verified.
- [ ] **SYSVOL / NETLOGON:** Folders and shares confirmed via File Explorer and `net share`.
- [ ] **Screenshots Saved:** Upload `03-ad-ds-promotion-complete.png` and `04-dns-forward-lookup.png` to `screenshots/`.

| Server Manager AD DS Health | DNS Forward Lookup Zone (`flyindia.lab`) |
| :---: | :---: |
| ![Server Manager AD DS Health](../screenshots/03-ad-ds-promotion-complete.png) | ![DNS Forward Lookup Zone](../screenshots/04-dns-forward-lookup.png) |

---

## 🧭 Navigation

| ⬅️ Previous | 🏠 Home | ➡️ Next |
| :--- | :---: | ---: |
| [Step 5: Promote to Domain Controller](05-promote-domain-controller.md) | [Main README](../README.md) | [Step 7: IAM OU Structure & RBAC](07-iam-ou-structure-rbac.md) |
