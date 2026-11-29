# AD-Home-Lab

## Download the Project

Download and extract the project on the **Windows Server 2022** VM. Run the deployment scripts from **Windows PowerShell as Administrator**.

If the server has internet access during setup, download the project with PowerShell:

```powershell
Invoke-WebRequest ` -Uri "https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip" ` -OutFile "$env:USERPROFILE\Desktop\AD-Home-Lab.zip"
```

You can also [download the ZIP](https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip) on your host machine and copy it to the server VM.

1. Open the desktop on the Windows Server VM.
2. Right-click `AD-Home-Lab.zip` and select **Extract All**.
3. Open the extracted folder and locate `0-Rename-Server.ps1`.
4. Copy the path of the folder containing the scripts.
5. Open **Windows PowerShell as Administrator** and change to that folder:

```powershell
Set-Location "PASTE_THE_EXTRACTED_FOLDER_PATH_HERE"
```

## Deployment

Run the scripts on the **Windows Server VM** in the order below.

### 1. Rename the server

```powershell
.\0-Rename-Server.ps1
```

The script renames the server to `DC-01` and restarts it. After the restart, sign in, reopen elevated PowerShell, and return to the extracted folder.

### 2. Install Active Directory Domain Services

```powershell
.\01-Install-ADDS.ps1
```

The script installs AD DS and creates the `cyber.local` domain. After the server restarts, sign in with the domain administrator account, reopen elevated PowerShell, and return to the extracted folder.

### 3. Create the Active Directory objects and SMB shares

Run these scripts **one at a time**, in this order. Check the output of each script before continuing.

```powershell
.\02-Create-OUs.ps1
.\03-Create-Users.ps1
.\04-Create-Groups.ps1
.\05-Create-ServiceAccounts.ps1
.\06-Register-SPNs.ps1
.\07-Add-GroupMembers.ps1
.\08-Create-SMB-Shares.ps1
```

The standard deployment ends after the SMB shares are created. Keep Microsoft Defender and Windows Firewall enabled.

## Download Wordlists (Windows)

The project's `Wordlists` folder contains the sample files for the lab:

- `default_credentials.txt`
- `users.txt`
- `passwords.txt`

The same folder is available in the extracted project ZIP.

## Architecture

![Architecture](Screenshots/AD-Architecture.png)

## Overview

AD-Home-Lab is a PowerShell-based Active Directory lab built with **one Windows Server 2022 VM and two Windows 10 VMs**.

The server hosts the `cyber.local` domain. The first Windows 10 VM is a domain-joined workstation. The second Windows 10 VM is a standalone assessment workstation.

The lab demonstrates Active Directory deployment, SMB share permissions, service accounts, Kerberos configuration, and administrative privileges inherited through nested groups.

## Table of Contents

- [Download the Project](#download-the-project)
- [Deployment](#deployment)
- [Download Wordlists](#download-wordlists-windows)
- [Architecture](#architecture)
- [Overview](#overview)
- [Features](#features)
- [Lab Environment](#lab-environment)
- [Hardware Requirements](#hardware-requirements)
- [Virtual Machine Resources](#virtual-machine-resources)
- [Network Configuration](#network-configuration)
- [Domain Information](#domain-information)
- [Windows 10 Workstation Setup](#windows-10-workstation-setup)
- [Active Directory Structure](#active-directory-structure)
- [Services](#services)
- [Lab Scenario](#lab-scenario)
- [Attack Scenarios](#attack-scenarios)
- [Defensive Concepts](#defensive-concepts)
- [Tools Used](#tools-used)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [Screenshots](#screenshots)
- [Author](#author)

## Features

- PowerShell scripts for Active Directory deployment
- Organizational units, domain users, and department security groups
- One domain-joined Windows client and one standalone Windows assessment workstation
- Department SMB shares and an IT support note
- Nested group memberships and inherited administrative privileges
- Service accounts and Kerberos service principal names
- BloodHound visualization of Active Directory relationships

## Lab Environment

| Machine | Operating System | Role | Domain Membership |
| --- | --- | --- | --- |
| `DC-01` | Windows Server 2022 | Domain controller, DNS, and SMB file server | Hosts `cyber.local` |
| `WIN10-01` | Windows 10 Pro or Enterprise | Domain client | `cyber.local` |
| `WIN10-02` | Windows 10 | Standalone assessment workstation | Workgroup |

## Hardware Requirements

| Component | Suggested Starting Point |
| --- | --- |
| CPU | 4 or more host CPU cores |
| RAM | 16 GB host RAM |
| Storage | SSD with room for three VM disks and snapshots |
| Hypervisor | VMware Workstation Pro |

## Virtual Machine Resources

| Machine | vCPU | RAM | Virtual Disk |
| --- | --- | --- | --- |
| `DC-01` | 2 | 4 GB | 60 GB |
| `WIN10-01` | 2 | 4 GB | 40 GB |
| `WIN10-02` | 2 | 4 GB | 60 GB |

The table shows suggested allocations. Host disk usage depends on disk provisioning and snapshots.

## Network Configuration

| Setting | Configuration |
| --- | --- |
| Virtual network | Dedicated host-only VMware network |
| `DC-01` IP address | Static IP on the lab subnet |
| `WIN10-01` DNS server | IP address of `DC-01` |
| `WIN10-02` network | Same lab subnet as the other VMs |

Connect all three VMs to the same virtual network. If VMware DHCP is enabled, assign the server a static address outside the DHCP pool. Use the lab network for the assessment workstation and keep it in a workgroup.

## Domain Information

| Setting | Value |
| --- | --- |
| DNS domain | `cyber.local` |
| NetBIOS name | `CYBER` |
| Domain controller | `DC-01` |
| Domain workstation | `WIN10-01` |

## Windows 10 Workstation Setup

### WIN10-01

1. Set the computer name to `WIN10-01`.
2. Set the network adapter's DNS server to the IP address of `DC-01`.
3. Open **System Properties** by running `sysdm.cpl`.
4. Select **Computer Name → Change**.
5. Select **Domain** and enter `cyber.local`.
6. Use an account authorized to join computers to the domain.
7. Restart the VM and verify that a lab domain user can sign in.

### WIN10-02

1. Set the computer name to `WIN10-02`.
2. Connect it to the same virtual network as `DC-01` and `WIN10-01`.
3. Keep it in a workgroup and sign in with a local Windows account.

## Active Directory Structure

| Organizational Unit | Objects |
| --- | --- |
| `KSA / Users` | `ahmed`, `faris`, `mohamed`, `waleed`, `osama` |
| `KSA / Groups` | `GG_IT`, `GG_HR`, `GG_Cyber`, `GG_Management` |
| `KSA / Service Accounts` | `iis_server` |
| `KSA / Workstations` | `WIN10-01` after the domain join and placement in this OU |

## Services

### Active Directory and DNS

`DC-01` provides directory and DNS services for `cyber.local`. Use **Active Directory Users and Computers** to review the users, organizational units, and group memberships created by the scripts.

### IIS

| Setting | Value |
| --- | --- |
| Lab website | `CyberLab` |
| Port | `80` |
| Lab service account | `CYBER\iis_server` |

The deployment sequence registers the HTTP SPN. If you configure the optional IIS website, verify its binding and application pool identity separately.

### SMB File Shares

| Share | Department Group |
| --- | --- |
| `IT` | `GG_IT` |
| `HR` | `GG_HR` |
| `Cyber` | `GG_Cyber` |
| `Management` | `GG_Management` |

The IT share contains `support_notes.txt`. The `ahmed` account has read access to the share as part of the lab scenario.

## Lab Scenario

The scenario begins with `ahmed`, a low-privileged domain user. The IT support note illustrates how sensitive information can be exposed through an SMB share. Password reuse involving `faris` increases the impact because `faris` belongs to `GG_IT`, which is nested in `Domain Admins` in the lab.

The Kerberos scenarios focus on two separate account configurations. `iis_server` is a service account with an HTTP SPN, and `osama` is the user account configured without Kerberos pre-authentication.

## Attack Scenarios

| Scenario | Lab Example | What It Demonstrates |
| --- | --- | --- |
| SMB Enumeration | `ahmed` and the `IT` share | How a low-privileged account can have access to sensitive files. |
| Password Spraying and Password Reuse | `ahmed` and `faris` | How a reused password can expose an account with greater privileges. |
| Nested Group Privileges | `faris`, `GG_IT`, and `Domain Admins` | How group nesting gives a user effective administrative privileges. |
| Kerberoasting | `iis_server` | Why weak passwords on accounts with SPNs create risk from offline password guessing. |
| AS-REP Roasting | `osama` | Why Kerberos pre-authentication should be required for user accounts. |
| BloodHound Analysis | `faris` and `GG_IT` | How a membership graph shows direct and inherited privileges. |

## Defensive Concepts

- Review both SMB share permissions and NTFS permissions.
- Keep credentials out of shared documents and use unique passwords.
- Audit nested group memberships that grant administrative access.
- Use managed service accounts where supported.
- Require Kerberos pre-authentication and review any exceptions.
- Review Windows security logs for authentication and group membership changes.

## Tools Used

- VMware Workstation Pro
- Windows Server 2022 and Windows 10
- Windows PowerShell
- Active Directory Users and Computers
- Windows Event Viewer
- BloodHound

## Learning Outcomes

- Deploy an Active Directory domain using PowerShell.
- Join a Windows workstation to a domain and verify DNS and sign-in.
- Review SMB share access and identify excessive permissions.
- Explain the security impact of nested Active Directory groups.
- Identify risky service account and Kerberos configurations.

## Future Improvements

- Add Windows event log examples for the lab scenarios.
- Document the original configuration and the results after remediation.
- Add deployment and validation screenshots.

## Screenshots

### Active Directory Users and Computers

![ADUC](Screenshots/aduc.png)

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

### IIS Website

![IIS](Screenshots/iis.png)

### Domain Join

![Domain Join](Screenshots/domainjoin.png)

### Windows Attack Machine

![Windows Attack Machine](Screenshots/windows-attacker.png)

## Author

**Osama Aljohani**

### Certifications

- eCPPTv3
- eWPTXv3
- eWPTv2
- eJPTv2
