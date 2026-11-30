# AD-Home-Lab

## Objective

Build a Windows-based Active Directory home lab to practice deploying and administering a domain, reviewing SMB share permissions, and analyzing how account settings and nested groups affect security.

## Overview

AD-Home-Lab uses PowerShell scripts to deploy the `cyber.local` domain on Windows Server 2022. The lab includes two Windows 10 VMs. One joins the domain, and the other remains a standalone assessment workstation.

The project covers Active Directory users, groups, organizational units, SMB shares, and Kerberos service accounts. The scenarios illustrate credential exposure, password reuse, inherited administrative privileges, Kerberoasting, and AS-REP Roasting. BloodHound visualizes the directory relationships behind those privileges.

## Table of Contents

- [Architecture](#architecture)
- [Lab Environment](#lab-environment)
- [Hardware Requirements](#hardware-requirements)
- [Network Configuration](#network-configuration)
- [Download the Project](#download-the-project)
- [Deployment](#deployment)
- [Windows 10 Workstation Setup](#windows-10-workstation-setup)
- [Verify the Deployment](#verify-the-deployment)
- [Active Directory Structure](#active-directory-structure)
- [Services](#services)
- [Lab Scenarios](#lab-scenarios)
- [Tools Used](#tools-used)
- [Screenshots](#screenshots)
- [Author](#author)

## Architecture

![Architecture](Screenshots/AD-Architecture.png)

## Lab Environment

| Machine | Operating System | Role | Domain Membership |
| --- | --- | --- | --- |
| `DC-01` | Windows Server 2022 | Domain controller, DNS server, and SMB file server | Hosts `cyber.local` |
| `WIN10-01` | Windows 10 Pro or Enterprise | Domain workstation | Member of `cyber.local` |
| `WIN10-02` | Windows 10 | Standalone assessment workstation | Workgroup |

| Domain Setting | Value |
| --- | --- |
| DNS domain | `cyber.local` |
| NetBIOS name | `CYBER` |

## Hardware Requirements

The lab uses **VMware Workstation Pro**. A host with 16 GB of RAM and an SSD is a starting point for running all three VMs. Allow space for the virtual disks and snapshots.

| Machine | vCPU | RAM | Virtual Disk |
| --- | --- | --- | --- |
| `DC-01` | 2 | 4 GB | 60 GB |
| `WIN10-01` | 2 | 4 GB | 40 GB |
| `WIN10-02` | 2 | 4 GB | 60 GB |

## Network Configuration

1. Connect all three VMs to the same dedicated host-only VMware network.
2. Assign `DC-01` a static IP address on the lab subnet. If VMware DHCP is enabled, choose an address outside its DHCP pool.
3. Set the DNS server on `WIN10-01` to the IP address of `DC-01` before joining the domain.
4. Take a clean snapshot of the server before starting the deployment.

Keep Microsoft Defender and Windows Firewall enabled. Scope any required inbound firewall rules to the lab subnet.

## Download the Project

On the **Windows Server VM**, open **Windows PowerShell as Administrator** and complete the steps below.

### 1. Download the ZIP File

If the server VM has internet access, run:

```powershell
iwr "https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip" -OutFile "$HOME\Desktop\AD-Home-Lab.zip"
```

If the server VM is offline, [download the ZIP](https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip) on your host machine and copy it to the server desktop as `AD-Home-Lab.zip`. Then continue to Step 2.

### 2. Extract the ZIP File to the Desktop

```powershell
Expand-Archive -Path "$HOME\Desktop\AD-Home-Lab.zip" -DestinationPath "$HOME\Desktop"
```

### 3. Open the Extracted Project Folder in PowerShell

```powershell
cd "$HOME\Desktop\AD-Home-Lab-main"
```

Run `dir` to list the files. When you see `0-Rename-Server.ps1`, continue to [Deployment](#deployment).

## Deployment

Run the following scripts on the **Windows Server VM** from an elevated PowerShell session.

### 1. Rename the Server

```powershell
.\0-Rename-Server.ps1
```

The script renames the server to `DC-01` and restarts it. After the restart, sign in, reopen PowerShell as Administrator, and return to the extracted project folder.

### 2. Install Active Directory Domain Services

```powershell
.\01-Install-ADDS.ps1
```

The script installs Active Directory Domain Services and creates `cyber.local`. After the server restarts, sign in with the domain administrator account, reopen PowerShell as Administrator, and return to the extracted project folder.

### 3. Create Directory Objects and SMB Shares

Run each command individually in the order shown. Check that each script completes successfully before continuing.

| Order | PowerShell Command | Purpose |
| --- | --- | --- |
| 1 | `.\02-Create-OUs.ps1` | Create the organizational units. |
| 2 | `.\03-Create-Users.ps1` | Create the lab domain users. |
| 3 | `.\04-Create-Groups.ps1` | Create the department security groups. |
| 4 | `.\05-Create-ServiceAccounts.ps1` | Create the `iis_server` service account. |
| 5 | `.\06-Register-SPNs.ps1` | Register the service principal names. |
| 6 | `.\07-Add-GroupMembers.ps1` | Assign group memberships. |
| 7 | `.\08-Create-SMB-Shares.ps1` | Create the department SMB shares. |

## Windows 10 Workstation Setup

### WIN10-01 — Domain Workstation

1. Set the computer name to `WIN10-01`.
2. Set the network adapter's DNS server to the IP address of `DC-01`.
3. Run `sysdm.cpl` to open **System Properties**.
4. Open the **Computer Name** tab, select **Change**, and choose **Domain**.
5. Enter `cyber.local`, then provide the credentials of an account authorized to join computers to the domain.
6. Restart the VM. At the sign-in screen, select **Other user** and sign in with a lab domain account.

### WIN10-02 — Standalone Workstation

1. Set the computer name to `WIN10-02`.
2. Connect it to the same isolated virtual network as `DC-01` and `WIN10-01`.
3. Keep it in a workgroup and sign in with a local Windows account.

## Verify the Deployment

| Machine | Verification |
| --- | --- |
| `DC-01` | Open **Active Directory Users and Computers** and confirm that the domain, OUs, users, and groups exist. |
| `DC-01` | Open **Computer Management → Shared Folders → Shares** and confirm that the department shares exist. |
| `WIN10-01` | Confirm that the workstation belongs to `cyber.local` and that a lab domain user can sign in. |
| `WIN10-02` | Confirm that the workstation remains in a workgroup and is connected to the lab network. |

If the domain join fails, verify that `WIN10-01` uses `DC-01` for DNS and that both VMs are connected to the same virtual network.

## Active Directory Structure

| Organizational Unit | Objects |
| --- | --- |
| `KSA / Users` | `ahmed`, `faris`, `mohamed`, `waleed`, `osama` |
| `KSA / Groups` | `GG_IT`, `GG_HR`, `GG_Cyber`, `GG_Management` |
| `KSA / Service Accounts` | `iis_server` |
| `KSA / Workstations` | `WIN10-01` after the computer object is moved into this OU |

## Services

### Active Directory and DNS

`DC-01` provides directory and DNS services for `cyber.local`.

### SMB File Shares

| Share | Department Group |
| --- | --- |
| `IT` | `GG_IT` |
| `HR` | `GG_HR` |
| `Cyber` | `GG_Cyber` |
| `Management` | `GG_Management` |

The `IT` share contains `support_notes.txt`. The lab grants `ahmed` read access to this share.

### IIS

| Setting | Value |
| --- | --- |
| Optional website | `CyberLab` |
| Port | `80` |
| Service account | `CYBER\iis_server` |

The deployment scripts register the HTTP SPN. If you provision the optional IIS website, verify the site binding and application pool identity separately.

## Lab Scenarios

### 1. SMB Enumeration and Credential Exposure

`ahmed` is a low-privileged domain user with read access to the `IT` share. The `support_notes.txt` file illustrates how shared files can expose sensitive account information. Review both SMB share permissions and NTFS permissions to determine effective access.

### 2. Password Spraying and Nested Group Privileges

The scenario illustrates the risk of password reuse between `ahmed` and `faris`. The impact is greater for `faris` because the account belongs to `GG_IT`, which is nested in `Domain Admins`. This relationship gives `faris` effective domain administrative privileges.

### 3. Kerberoasting

`iis_server` is a service account with an HTTP SPN. The scenario illustrates why weak service account passwords are susceptible to offline guessing. A group managed service account can reduce this risk where supported.

### 4. AS-REP Roasting

The lab configures `osama` without Kerberos pre-authentication to illustrate the risk of this setting. Require pre-authentication for user accounts and review any exceptions.

### 5. BloodHound Analysis

BloodHound visualizes the relationship between `faris`, `GG_IT`, and `Domain Admins`. The graph shows how nested group membership grants administrative privileges indirectly.

## Tools Used

- VMware Workstation Pro
- Windows Server 2022 and Windows 10
- Windows PowerShell
- Active Directory Users and Computers
- Windows Event Viewer
- BloodHound for visualizing directory relationships and inherited privileges
- [PowerView](tools/PowerView.ps1) for reviewing Active Directory users, groups, and permissions

### PowerView

PowerView is a third-party script from the [PowerSploit project](https://github.com/PowerShellMafia/PowerSploit). The project ZIP includes [`tools/PowerView.ps1`](tools/PowerView.ps1) and the [original PowerSploit license](tools/PowerSploit-LICENSE.txt).

PowerView is optional. The deployment scripts run independently of it. Its availability in a PowerShell session depends on the workstation's script policy and endpoint protection. Directory queries also depend on connectivity to the domain controller and the permissions of the account used.

## Screenshots

### Active Directory Users and Computers

![ADUC](Screenshots/aduc.png)

### PowerView — Domain User Listing

![PowerView listing domain users in the AD home lab](Screenshots/powerview-domain-users.png)

### SMB Enumeration

![SMB Enumeration](Screenshots/smb-enumeration.png)

### Password Spraying

![Password Spraying](Screenshots/passwordspraying.png)

### Kerberoasting

![Kerberoasting](Screenshots/kerberoasting.png)

### AS-REP Roasting

![AS-REP Roasting](Screenshots/asreproasting.png)

### BloodHound

![BloodHound](Screenshots/bloodhound.png)

## Author

**Osama Aljohani**

- eCPPTv3
- eWPTXv3
- eWPTv2
- eJPTv2
