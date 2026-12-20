# 🛡️ Step 4: Installing Active Directory Domain Services (AD DS)

![Step](https://img.shields.io/badge/Step-04%20of%2008-0078D6)
![Role](https://img.shields.io/badge/Server%20Role-AD%20DS-2EA44F)
![Target](https://img.shields.io/badge/Host-DC01--IAM-183A61)
![Domain](https://img.shields.io/badge/Target%20Domain-flyindia.lab-orange)

With **`DC01-IAM`** renamed and configured with a static IPv4 address and self-referencing DNS, the next step is installing the **Active Directory Domain Services (AD DS)** role. This installs the core directory binaries and management tools (such as **ADUC** and **Active Directory PowerShell**) required to promote the server into a Domain Controller for **`flyindia.lab`**.

> **💡 Why This Matters for IAM:** Installing the AD DS role does *not* automatically make the server a Domain Controller—it stages the directory engine and administration tools first. Separating **role installation** from **domain promotion** is standard enterprise practice so engineers can validate prerequisites before creating or joining a forest.

---

## 📋 Prerequisites

| Requirement | Status / Value |
| :--- | :--- |
| **Target Server** | `DC01-IAM` (Windows Server 2022 Standard – Desktop Experience) |
| **Network Config** | Static IPv4 + Self-Referencing DNS configured |
| **Completed Step** | [Step 3: Network Configuration (Static IP & DNS)](03-network-static-ip-dns.md) |
| **Privileges** | Logged in as local `Administrator` |

---

## 🛠️ Step-by-Step Installation

1. Open **Server Manager** on `DC01-IAM`.
2. In the top-right menu, click **Manage** → **Add Roles and Features**.
3. **Before You Begin:** Review the summary and click **Next**.
4. **Installation Type:** Select **Role-based or feature-based installation** and click **Next**.
5. **Server Selection:** Confirm **Select a server from the server pool** is chosen, verify **`DC01-IAM`** is highlighted with its static IP, and click **Next**.
6. **Server Roles:**
   - Check the box for **Active Directory Domain Services**.
   - In the pop-up window, click **Add Features** to include the required management tools (ADUC, Group Policy Management, and AD PowerShell module). Do **not** uncheck anything.
   - Click **Next**.
7. **Features:** Leave all defaults selected and click **Next**.
8. **AD DS Overview:** Read the brief overview notes and click **Next**.
9. **Confirmation:** Review your selections and click **Install**.
   - *Installation typically takes 3–5 minutes.*
10. Once the progress bar displays **Configuration required. Installation succeeded on DC01-IAM**, click **Close**.

---

## ✅ Verification

Confirm the role is staged and ready for promotion:

-  **Server Manager Dashboard:** `AD DS` now appears in the left navigation pane.
-  **Notification Flag:** A yellow warning triangle appears next to the flag icon at the top of Server Manager displaying **Promote this server to a domain controller**.
-  **Screenshot Proof:** Capture the completed installation screen and save it as `screenshots/03-ad-ds-role-installed.png`.

```markdown
![AD DS Role Installed](screenshots/03-ad-ds-role-installed.png)
```
---



## 🧭 Navigation

| ⬅️ Previous | 🏠 Home | ➡️ Next |
| :--- | :---: | ---: |
| [STEP-3 : Installing Active Directory Domain Services](<docs/STEP 3: Network Configuration (Static IP & DNS).md>) | [Main README](../README.md) | [Step 5: Promote to Domain Controller](05-promote-domain-controller.md) |
