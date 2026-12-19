# Step 2: Initial Server Configuration & Hostname (`DC01-IAM`)

After completing the Windows Server 2022 installation in Step 1, perform initial server configuration tasks: setting the local `Administrator` password, logging in for the first time, verifying server health through **Server Manager**, and assigning a clear hostname (`DC01-IAM`) before promoting the server to a Domain Controller for **`flyindia.lab`**.

---

## Step-by-Step Instructions

1. In **Oracle VirtualBox**, select **`DC01-IAM`** and click **Start** (if it is already powered on, go straight to login).
2. Complete any initial customization screen and confirm your local **`Administrator`** password is set.
3. Send `Ctrl + Alt + Del` to the VM (in VirtualBox: **Input → Keyboard → Insert Ctrl-Alt-Del**) and sign in as **`Administrator`**.
4. Wait for the **Server Manager** dashboard to open automatically.
5. In the left sidebar of **Server Manager**, click **Local Server**.
6. Under **Properties**, click the current **Computer name** link to open **System Properties**.
7. Click **Change...**, enter **`DC01-IAM`** as the computer name, and click **OK**.
8. When prompted to restart, choose **Restart Now** and let the VM reboot.
9. Log back in as **`Administrator`**, open **Server Manager → Local Server**, and confirm **Computer name** now displays **`DC01-IAM`**.

---

## Verification

- **Hostname persisted:** `DC01-IAM` is shown under **Local Server → Computer name** after rebooting.
- **Dashboard health:** No blocking OS errors appear in **Server Manager**.
- **Screenshot proof:** Save this view as `screenshots/01-server-manager-local.png` (crop out any sensitive details).

---

## Navigation

- **Previous:** [Step 1: Installing Windows Server 2022](01-windows-server-2022-install.md)
- **Next:** [STEP 3: Network Configuration (Static IP & DNS)](<docs/STEP 3: Network Configuration (Static IP & DNS).md>)
- **Back to Repo:** [README.md](../README.md)
