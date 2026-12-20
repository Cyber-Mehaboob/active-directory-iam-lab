# 🚀 Step 5: Promote Server to a Domain Controller 

![Step](https://img.shields.io/badge/Step-05%20of%2008-0078D6?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Domain%20Controller-2EA44F?style=for-the-badge)
![Forest](https://img.shields.io/badge/Forest-flyindia.lab-orange?style=for-the-badge)
![NetBIOS](https://img.shields.io/badge/NetBIOS-FLYINDIA-183A61?style=for-the-badge)

> **🎯 Objective:** Promote **`DC01-IAM`** into the root Domain Controller for a brand-new Active Directory forest (**`flyindia.lab`**), enabling **DNS**, **Global Catalog (GC)**, and **Directory Services Restore Mode (DSRM)** recovery.

---

## 💡 IAM Concept: Forest, Global Catalog & DSRM
Promoting the first Domain Controller establishes the **security boundary** (Forest) and **authentication authority** (Kerberos/LDAP) for the entire organization:
- **Global Catalog (GC):** Stores a searchable partial replica of all objects in the forest for fast logins and universal group lookups.
- **Integrated DNS:** Automatically creates the SRV records clients need to locate Domain Controllers.
- **DSRM Password:** A dedicated recovery credential used only if Active Directory needs offline repair—kept separate from day-to-day admin accounts.

---

## 📋 Prerequisites

| Requirement | Expected State |
| :--- | :--- |
| **Target Server** | `DC01-IAM` (Windows Server 2022 Standard – Desktop Experience) |
| **AD DS Role** | Installed and awaiting post-deployment configuration |
| **Network Config** | Static IPv4 + Self-Referencing DNS verified |
| **Previous Step** | [Step 4: Installing Active Directory Domain Services](04-install-ad-ds.md) |

---

## 🛠️ Step-by-Step Promotion

1. **Launch the Promotion Wizard:**
   - Open **Server Manager** on `DC01-IAM`.
   - Click the **yellow notification flag** at the top → select **Promote this server to a domain controller**.
2. **Deployment Configuration:**
   - Select **Add a new forest**.
   - Enter Root domain name: **`flyindia.lab`**.
   - Click **Next**.
3. **Domain Controller Options:**
   - **Forest functional level:** `Windows Server 2016`
   - **Domain functional level:** `Windows Server 2016`
   - Keep **Domain Name System (DNS) server** and **Global Catalog (GC)** checked.
   - Set a strong **DSRM password** *(store it securely outside GitHub; never commit passwords)*.
   - Click **Next**.
4. **DNS Options:**
   - Ignore the expected *DNS delegation* warning (this is a new, isolated lab forest) and click **Next**.
5. **Additional Options:**
   - Confirm the **NetBIOS domain name** auto-fills as **`FLYINDIA`**.
   - Leave it as is and click **Next**.
6. **Paths:**
   - Leave the default **Database**, **Log files**, and **SYSVOL** folder paths (`C:\Windows\NTDS` and `C:\Windows\SYSVOL`) unchanged and click **Next**.
7. **Review Options & Prerequisites Check:**
   - Review the configuration summary and click **Next**.
   - Wait for **All prerequisite checks passed successfully** (green checkmark), then click **Install**.
8. **Automatic Reboot & First Domain Login:**
   - Wait for `DC01-IAM` to finish promotion and reboot automatically.
   - At the login screen, press `Ctrl + Alt + Del` and sign in as **`FLYINDIA\Administrator`**.

---

## ✅ Verification & Proof of Work

- [ ] **Domain Login Active:** The Windows login prompt displays **`FLYINDIA\Administrator`**.
- [ ] **Server Manager Healthy:** Dashboard loads with **AD DS** and **DNS** listed cleanly.
- [ ] **AD Tools Available:** **Active Directory Users and Computers (ADUC)** and **DNS Manager** appear under **Tools**.
- [ ] **Screenshot Saved:** Save the completed promotion / dashboard screen in `screenshots/04-dc-promotion-complete.png`.

![Domain Controller Promotion Complete](../screenshots/04-dc-promotion-complete.png)

---

## 🧭 Navigation

| ⬅️ Previous | 🏠 Home | ➡️ Next |
| :--- | :---: | ---: |
| [Step 4: Install AD DS](<docs/STEP-4 : Installing Active Directory Domain Services (AD DS).md>) | [Main README](../README.md) | [Step 6: Post-Promotion Validation](06-post-promotion-validation.md) |
