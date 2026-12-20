# 💻 Step 8: Client Domain Join & RBAC Authentication Testing

![Step](https://img.shields.io/badge/Step-08%20of%2008-0078D6?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Domain%20Join%20%26%20RBAC-2EA44F?style=for-the-badge)
![Client](https://img.shields.io/badge/Client-CLIENT01--IAM-183A61?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-flyindia.lab-orange?style=for-the-badge)

> **🎯 Objective:** Join a Windows client workstation (**`CLIENT01-IAM`**) to the **`flyindia.lab`** domain, validate DNS and Kerberos connectivity to **`DC01-IAM`**, and verify end-to-end authentication using our standard RBAC test account (**`FLYINDIA\flyindia.user1`**).

---

## 💡 Why This Matters for IAM
Building OUs and security groups on a Domain Controller is only half the story. Joining a real client machine proves that **DNS name resolution**, **Kerberos authentication**, and **least-privilege separation** actually work in practice—confirming that `flyindia.user1` can sign in to a corporate workstation without holding local or domain administrative privileges.

---

## 📋 Prerequisites

| Requirement | Expected State |
| :--- | :--- |
| **Domain Controller** | `DC01-IAM` powered on (`192.168.56.10`) with AD DS & DNS running |
| **Client VM** | Windows 10 / 11 VM (`CLIENT01-IAM`) in Oracle VirtualBox |
| **Network Adapter** | Both `DC01-IAM` and `CLIENT01-IAM` attached to the same VirtualBox **Host-Only** or **Internal Network** |
| **Previous Step** | [Step 7: IAM OU Structure & RBAC](07-iam-ou-structure-rbac.md) |

---

## 🌐 Client IP Plan (`CLIENT01-IAM`)

| Setting | Value | Notes |
| :--- | :--- | :--- |
| **IP Address** | `192.168.56.20` | Static IP on the same `/24` lab subnet as `DC01-IAM` |
| **Subnet Mask** | `255.255.255.0` | Matches `DC01-IAM` |
| **Default Gateway** | *(Blank)* | Isolated lab network |
| **Preferred DNS Server** | `192.168.56.10` | **Critical:** Must point to `DC01-IAM` to locate `flyindia.lab` |

---

## 🛠️ Step-by-Step Implementation

### 1. Configure Static IP & DNS on `CLIENT01-IAM`
1. Log in to **`CLIENT01-IAM`** with its local account.
2. Press `Win + R`, type `ncpa.cpl`, and press **Enter**.
3. Right-click the lab network adapter → **Properties** → double-click **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following IP address** and enter:
   - **IP address:** `192.168.56.20`
   - **Subnet mask:** `255.255.255.0`
   - **Default gateway:** *(leave blank)*
5. Select **Use the following DNS server addresses** and set:
   - **Preferred DNS server:** `192.168.56.10`
6. Click **OK** to save.

### 2. Verify Connectivity & DNS Resolution
1. Open **Command Prompt** (`cmd`) on **`CLIENT01-IAM`** and run:
   ```cmd
   ping flyindia.lab
   ```
2. Confirm you receive replies from **`192.168.56.10`**.
3. *(Optional)* Verify DNS resolution directly:
   ```cmd
   nslookup flyindia.lab
   ```

### 3. Join `CLIENT01-IAM` to `flyindia.lab`
1. Press `Win + R`, type `sysdm.cpl`, and press **Enter** to open **System Properties**.
2. On the **Computer Name** tab, click **Change...**.
3. Set **Computer name** to **`CLIENT01-IAM`** (if not already set).
4. Under **Member of**, select **Domain** and type **`flyindia.lab`**, then click **OK**.
5. When prompted for credentials to join the domain, enter **`FLYINDIA\Administrator`** and the domain administrator password.
6. Wait for the **"Welcome to the flyindia.lab domain."** confirmation pop-up → click **OK** → **Restart Now**.

### 4. Test Standard User RBAC Login (`flyindia.user1`)
1. After reboot, click **Other user** on the Windows login screen.
2. Sign in with:
   - **Username:** `FLYINDIA\flyindia.user1` *(or `flyindia.user1@flyindia.lab`)*
   - **Password:** *(your lab password for `flyindia.user1`)*
3. Once the desktop loads, open **Command Prompt** (`cmd`) and run:
   ```cmd
   whoami
   whoami /groups | findstr FLYINDIA
   ```
4. Confirm:
   - `whoami` returns **`flyindia\flyindia.user1`**.
   - Group output shows membership in **`FLYINDIA\FLYINDIA-Users-Standard`**.

### 5. Confirm Computer Object in ADUC (`DC01-IAM`)
1. Switch back to **`DC01-IAM`** and open **Active Directory Users and Computers** (`dsa.msc`).
2. Click the **`Computers`** container under **`flyindia.lab`**.
3. Confirm **`CLIENT01-IAM`** is automatically registered as a domain-joined workstation.

---

## ✅ Verification & Proof of Work

- [ ] **DNS & Ping:** `ping flyindia.lab` resolves and replies from `192.168.56.10`.
- [ ] **Domain Join:** `CLIENT01-IAM` displays `Domain: flyindia.lab` in `sysdm.cpl`.
- [ ] **RBAC Login:** `FLYINDIA\flyindia.user1` authenticates cleanly and `whoami` confirms domain identity.
- [ ] **ADUC Registration:** `CLIENT01-IAM` appears in the `Computers` container on `DC01-IAM`.
- [ ] **Screenshots Saved:** Upload `07-client-ping-dns.png` and `08-client-domain-joined.png` to `screenshots/`.

| Client DNS & Connectivity (`ping flyindia.lab`) | Domain Joined & RBAC Login (`whoami`) |
| :---: | :---: |
| ![Client Ping flyindia.lab](../screenshots/07-client-ping-dns.png) | ![Client Domain Joined](../screenshots/08-client-domain-joined.png) |

---

## 🧭 Navigation

| ⬅️ Previous | 🏠 Home | ⚡ Bonus Automation |
| :--- | :---: | ---: |
| [Step 7: IAM OU Structure & RBAC](07-iam-ou-structure-rbac.md) | [Main README](../README.md) | [PowerShell Provisioning Script](../scripts/Create-IAM-Users.ps1) |
