# Step 3: Network Configuration (Static IP & DNS)

Before promoting **`DC01-IAM`** to an Active Directory Domain Controller for **`flyindia.lab`**, you must configure a **static IPv4 address** and point the **Preferred DNS server** to the local server itself. This prevents dynamic IP changes and avoids Active Directory and Kerberos name-resolution failures later in the lab.

---

## Prerequisites

- **VM:** `DC01-IAM` running Windows Server 2022 Standard (Desktop Experience)
- **Completed:** [Step 2: Initial Server Configuration & Hostname](02-initial-server-config.md)
- **VirtualBox Adapter:** Dedicated **Internal Network** (e.g., `LabNet`) or **Host-Only Adapter** recommended for isolated lab communication

---

## Recommended Lab IP Plan

| Setting | Value (Example) | Notes |
| :--- | :--- | :--- |
| **IP Address** | `192.168.10.10` | Static address on your isolated lab subnet |
| **Subnet Mask** | `255.255.255.0` | Standard `/24` lab network |
| **Default Gateway** | *(Blank)* | Leave blank on an isolated Internal Network |
| **Preferred DNS Server** | `127.0.0.1` *(or `192.168.10.10`)* | Self-references the local Domain Controller DNS |

*(Adjust the IP values above if your lab uses a different subnet.)*

---

## Step-by-Step Instructions

1. In **Server Manager**, click **Local Server**.
2. Click the **Ethernet** link (next to IPv4 address assigned by DHCP) to open **Network Connections** — *or press `Win + R`, type `ncpa.cpl`, and press **Enter***.
3. Right-click the active network adapter connected to your lab network and select **Properties**.
4. Double-click **Internet Protocol Version 4 (TCP/IPv4)**.
5. Select **Use the following IP address** and enter:
   - **IP address:** `192.168.10.10`
   - **Subnet mask:** `255.255.255.0`
   - **Default gateway:** *(leave blank if using an isolated Internal Network)*
6. Select **Use the following DNS server addresses** and set:
   - **Preferred DNS server:** `127.0.0.1` *(or `192.168.10.10`)*
7. Click **OK** to close IPv4 Properties, then click **OK** (or **Close**) on the Ethernet Properties window.

---

## Verification

1. Open **Command Prompt** (`cmd`) and run:
   ```cmd
   ipconfig /all
   ```
2. Confirm the following output on your lab adapter:
   - **DHCP Enabled:** `No`
   - **IPv4 Address:** `192.168.10.10 (Preferred)`
   - **Subnet Mask:** `255.255.255.0`
   - **DNS Servers:** `127.0.0.1` *(or `192.168.10.10`)*
3. Refresh **Server Manager → Local Server** and verify the static IPv4 address is displayed next to the adapter.
4. **Screenshot proof:** Save the `ipconfig /all` output as `screenshots/02-ipconfig-static-dns.png`.

---

## Navigation

- **Previous:** [Step 2: Initial Server Configuration & Hostname](02-initial-server-config.md)
- **Next:** [Step 4: Install Active Directory Domain Services (AD DS)](04-install-ad-ds.md)
- **Back to Repo:** [README.md](../README.md)
