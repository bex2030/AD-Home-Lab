# AD-Home-Lab

A Windows-based Active Directory home lab built with PowerShell. The lab uses one Windows Server 2022 VM and two Windows 10 VMs to demonstrate how Active Directory, DNS, SMB file shares, and group permissions work together.

- [Architecture](#architecture)
- [Before you start](#before-you-start)
- [Download the project](#download-the-project)
- [Deploy Active Directory](#deploy-active-directory)
- [Set up the Windows 10 workstations](#set-up-the-windows-10-workstations)
- [Verify the deployment](#verify-the-deployment)
- [Lab scenarios](#lab-scenarios)

## Architecture

![AD Home Lab architecture](Screenshots/AD-Architecture.png)

| Virtual machine | Operating system | Role |
| --- | --- | --- |
| `DC-01` | Windows Server 2022 | Domain controller, DNS server, and SMB file server |
| `WIN10-01` | Windows 10 | Workstation joined to `cyber.local` |
| `WIN10-02` | Windows 10 | Standalone assessment workstation in a workgroup |

| Domain setting | Value |
| --- | --- |
| DNS domain | `cyber.local` |
| NetBIOS domain | `CYBER` |

## Before you start

1. Create one Windows Server 2022 VM and two Windows 10 Pro or Enterprise VMs in VMware Workstation.
2. Connect all three VMs to the same dedicated host-only virtual network.
3. Assign the Windows Server VM a fixed IP address on that network. If VMware DHCP is enabled, choose an address outside its DHCP pool.
4. Take a snapshot of the Windows Server VM before running the deployment scripts.

Keep Microsoft Defender and Windows Firewall enabled. If a lab service needs an inbound firewall rule, scope the rule to the lab subnet.

## Download the project

Download the ZIP on a machine with internet access, then copy it to the Windows Server VM. If the Windows Server VM already has internet access during setup, you can also download it there using PowerShell:

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip" `
  -OutFile "$env:USERPROFILE\Desktop\AD-Home-Lab.zip"
```

You can also download the [repository ZIP directly](https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip).

On the Windows Server VM:

1. Place `AD-Home-Lab.zip` on the desktop.
2. Right-click the ZIP and select **Extract All**.
3. Open the extracted folder and locate the folder containing `0-Rename-Server.ps1`.
4. Copy that folder's full path from the File Explorer address bar.
5. Open **Windows PowerShell** using **Run as administrator** and change to that folder:

```powershell
Set-Location "PASTE_THE_EXTRACTED_FOLDER_PATH_HERE"
```

Keep the folder path handy. You will need to return to it after each restart.

## Deploy Active Directory

Run these scripts on the **Windows Server VM**.

### 1. Rename the server

```powershell
.\0-Rename-Server.ps1
```

The script renames the server to `DC-01` and restarts it. After Windows starts again, sign in, reopen PowerShell as administrator, and return to the extracted folder.

### 2. Install Active Directory Domain Services

```powershell
.\01-Install-ADDS.ps1
```

This script installs AD DS and creates the `cyber.local` domain. Wait for the server to restart. Then sign in with the domain administrator account, reopen PowerShell as administrator, and return to the extracted folder.

### 3. Create the directory objects and SMB shares

Run the following scripts **one at a time**, in this order. Check the output of each script before continuing.

| Order | PowerShell command | What it sets up |
| --- | --- | --- |
| 1 | `.\02-Create-OUs.ps1` | Organizational units under `KSA` |
| 2 | `.\03-Create-Users.ps1` | Lab domain users |
| 3 | `.\04-Create-Groups.ps1` | Department security groups |
| 4 | `.\05-Create-ServiceAccounts.ps1` | The `iis_server` service account |
| 5 | `.\06-Register-SPNs.ps1` | Service principal names |
| 6 | `.\07-Add-GroupMembers.ps1` | Group memberships |
| 7 | `.\08-Create-SMB-Shares.ps1` | Department SMB shares |

## Set up the Windows 10 workstations

### WIN10-01

1. Set the computer name to `WIN10-01`.
2. Set the network adapter's DNS server to the IP address of `DC-01`.
3. Open **System Properties** using `sysdm.cpl`.
4. On the **Computer Name** tab, select **Change**, choose **Domain**, and enter `cyber.local`.
5. Use an account authorized to join computers to the domain. Restart the VM when prompted.
6. At the Windows sign-in screen, select **Other user** and sign in with a lab domain account.

### WIN10-02

1. Set the computer name to `WIN10-02`.
2. Connect it to the same host-only network as `DC-01` and `WIN10-01`.
3. Keep it in a workgroup and sign in with a local Windows account.

## Verify the deployment

| Where | What to check |
| --- | --- |
| `DC-01` | Open **Active Directory Users and Computers** and confirm that `cyber.local`, the `KSA` OU, the lab users, and the department groups exist. |
| `DC-01` | Open **Computer Management → Shared Folders → Shares** and confirm that the expected department shares exist. |
| `WIN10-01` | Confirm that Windows shows `cyber.local` as the domain and that a lab domain user can sign in. |
| `WIN10-02` | Confirm that the VM is in a workgroup and shares the same isolated virtual network as the other two VMs. |

If the domain join fails, check that `WIN10-01` is using `DC-01` for DNS and that both VMs are connected to the same virtual network.

## Lab scenarios

| Scenario | What the lab demonstrates |
| --- | --- |
| SMB credential exposure and password reuse | `ahmed` has limited privileges and read access to the IT share. A support note demonstrates the risk of exposing credentials in shared files. Password reuse involving `faris` increases the impact because `faris` inherits administrative privileges through `GG_IT`. |
| Kerberoasting | `iis_server` is a service account with an HTTP SPN. The scenario illustrates why weak service account passwords are susceptible to offline guessing. |
| AS-REP Roasting | The `osama` account illustrates the risk of disabling Kerberos pre-authentication. |
| BloodHound | Visualizes how `faris` inherits administrative privileges through `GG_IT` and its nested membership in `Domain Admins`. |

## Author

**Osama Aljohani**

eCPPTv3 · eWPTXv3 · eWPTv2 · eJPTv2
