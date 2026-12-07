# Splunk SOC Home Lab Setup Guide

This guide walks through building a complete Security Operations Center (SOC) home lab using **VMware Workstation / VirtualBox**, **Ubuntu Server** (Splunk Enterprise), **Windows 10/11** (Victim + Splunk Universal Forwarder), and **Kali Linux** (Attacker).

---

## 1. Preparation & Downloads

* **Hypervisor:** Download and install [VMware Workstation](https://vmware.com) or [VirtualBox](https://virtualbox.org).
* **Virtual Machine Images:** Download the ISO files for:
  * **Kali Linux** (Attacker machine): [Download Kali Linux](https://www.kali.org/get-kali/#kali-installer-images)
  * **Windows 10 / 11** (Victim machine): [Download Windows 10](https://www.microsoft.com/en-in/software-download/windows10)
  * **Ubuntu Server** (Splunk Enterprise host): [Download Ubuntu Server](https://ubuntu.com/download/server)
* **Splunk Software:** Download **Splunk Enterprise** (`.deb` for Ubuntu) and the **Splunk Universal Forwarder** (`.msi` for Windows) from the official Splunk website.

---

## 2. Virtual Machine Setup

Install all three operating systems (**Windows**, **Kali Linux**, and **Ubuntu Server**) in your hypervisor and allocate sufficient resources:

| Virtual Machine | Role | Storage | RAM |
| :--- | :--- | :--- | :--- |
| **Windows 10/11** | Victim / Log Source | 40 GB | 4 GB |
| **Kali Linux** | Attacker | 40 GB | 4 GB |
| **Ubuntu Server** | Splunk SIEM Server | 40 GB | 3 GB |

---

## 3. Network Configuration

Configure each VM (**Windows**, **Kali Linux**, and **Ubuntu Server**) with **two network adapters**:

1. **Network Adapter 1 (NAT):** Provides internet access for OS updates and software downloads.
2. **Network Adapter 2 (Host-Only):** Add a second adapter and set it to **Host-Only** so all three VMs can communicate securely on a private local subnet.

---

## 4. Splunk Server Configuration (Ubuntu)

### Download & Install Splunk Enterprise
Run the following commands on your Ubuntu Server to download and unpack Splunk:

```bash
wget -O splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/10.6.2.5/linux/splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb"
sudo dpkg -i splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```

### Start Splunk & Access Web UI
Start the Splunk service, accept the license agreement, and create your administrator username and password:

```bash
sudo /opt/splunk/bin/splunk start
```

Open your browser and navigate to `http://<UBUNTU_IP>:8000` (or `http://localhost:8000` if local) and log in with your admin credentials.

![Splunk Web Login](step-01.png)
![Splunk Dashboard](step-02.png)

### Configure Receiving Port (`9997`)
1. Go to **Settings > Forwarding and receiving**.
2. Under **Receive data**, click **Configure receiving** and add port **`9997`**.

![Configure Receiving Port 9997](step-04.png)

### Create the `windows` Index
1. Go to **Settings > Indexes** and click **New Index**.
2. Set the **Index Name** to `windows` (keep all other settings as default) and click **Save**.

![Create Windows Index](step-05.png)

---

## 5. Log Forwarding Setup (Windows)

1. Download and install the **Splunk Universal Forwarder** on your Windows VM.

![Download Splunk Universal Forwarder](download%20splunk%20forwarded.png)

2. Configure **`inputs.conf`** (located in `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`) to collect **System**, **Application**, **PowerShell**, and **Security** logs:

```ini
[WinEventLog://System]
disabled = 0
index = windows
start_from = oldest
current_only = 0

[WinEventLog://Application]
disabled = 0
index = windows
start_from = oldest
current_only = 0

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows
start_from = oldest
current_only = 0

[WinEventLog://Security]
disabled = 0
index = windows
start_from = oldest
current_only = 0
```

![Configure inputs.conf](step-06.png)

3. Configure **`outputs.conf`** (located in `C:\Program Files\SplunkUniversalForwarder\etc\system\local\outputs.conf`) to forward logs to your Ubuntu Splunk server's IP address on port `9997`:

```ini
[tcpout]
defaultGroup = splunk_indexers

[tcpout:splunk_indexers]
server = 192.168.227.141:9997
```

![Configure outputs.conf](step-07.png)

4. Open **PowerShell as Administrator** and restart the Splunk Forwarder service to apply the changes:

```powershell
Restart-Service SplunkForwarder
```

---

## 6. Attack Simulation & Verification

### Verify Log Ingestion in Splunk
Open **Search & Reporting** in Splunk Web and verify that Windows logs are arriving under `index="windows"`:

![Splunk Search Verification 1](step-10.png)
![Splunk Search Verification 2](step-11.png)
![Splunk Search Verification 3](step-12.png)

### Simulate Attack from Kali Linux
From your **Kali Linux** machine, simulate a failed login attempt (e.g., via SMB or RDP) against the Windows target:

```bash
smbclient -L //<WINDOWS_IP> -U admin%WrongPassword123
```

![Kali Attack Simulation 1](step-15.png)
![Kali Attack Simulation 2](step-16.png)
![Kali Attack Simulation 3](step-18.png)

### Detect Failed Logins in Splunk
Run the following SPL query in Splunk to detect Windows Security **Event ID 4625** (Failed Logon):

```spl
index="windows" source="WinEventLog:Security" EventCode=4625
| table _time, ComputerName, Account_Name, Logon_Type, Source_Network_Address, Failure_Reason
```

![Splunk Failed Login Output 1](splunk%20output%201%20png.png)
![Splunk Failed Login Output 2](splunk%20output%202%20png.png)
