# 🖥️ Step 1: Installing Windows Server 2022 (`DC01-IAM`)

In this step, you prepare the virtual machine in Oracle VirtualBox and install **Windows Server 2022 Standard (Desktop Experience)** from the ISO file. This establishes the base operating system for your **`flyindia.lab`** Active Directory IAM lab.

---

## Prerequisites

- **Host OS:** Windows 11
- **Hypervisor:** Oracle VirtualBox
- **Media:** Windows Server 2022 Evaluation ISO (64-bit)
- **Target Hostname:** `DC01-IAM`

---

## Step-by-Step Instructions

1. Open **Oracle VirtualBox** and click **New**.
2. Name the virtual machine **`DC01-IAM`**, select your downloaded **Windows Server 2022 ISO**, and check **Skip Unattended Installation** so you can choose the edition manually.
3. Confirm **Type** is **Microsoft Windows** and **Version** is **Windows 2022 (64-bit)**.
4. Allocate at least **4096 MB RAM**, **2 CPU cores**, and a **50 GB** virtual hard disk (VDI), then finish creating the VM.
5. Select **`DC01-IAM`** and click **Start**.
6. If prompted to boot from CD/DVD, press any key to boot from the ISO.
7. Select your language, time, and keyboard format, then click **Next**.
8. Click **Install now**.
9. On the edition selection screen, choose **Windows Server 2022 Standard (Desktop Experience)** to enable the full GUI for Server Manager and ADUC administration.
10. On **License Terms**, check **I accept the terms** and click **Next**.
11. On **Installation type**, select **Custom: Install Windows Server operating system only (advanced)**.
12. Select the unallocated virtual disk space and click **Next** to begin copying files.
13. Wait for the installation to finish and reboot.
14. After the reboot, set a strong password for the built-in local **`Administrator`** account (store it outside GitHub; do not commit passwords to the repository).

---

## Verification

- The VM boots cleanly to the lock screen without ISO errors.
- Pressing `Ctrl + Alt + Del` (via VirtualBox **Input → Keyboard → Insert Ctrl-Alt-Del**) lets you sign in as `Administrator` and opens **Server Manager**.

---

## Navigation

- **Next:** [ STEP -2 Initial Server Configuration and First Login](<docs/STEP 2-Initial Server Configuration and First Login.md>)
- **Back to Repo:** [README.md](../README.md)
