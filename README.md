# AD Home Lab

A three-VM Active Directory lab built with PowerShell. The project deploys the `cyber.local` domain, creates its directory objects and file shares, and provides case studies for reviewing SMB permissions, Kerberos account settings, and inherited administrative privileges.

- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Directory and services](#directory-and-services)
- [Security scenarios](#security-scenarios)
- [Validation checklist](#validation-checklist)

## Architecture

| VM | Operating system | Role | Domain membership |
| --- | --- | --- | --- |
| `DC-01` | Windows Server 2022 | Domain controller, DNS, and SMB file server | Hosts `cyber.local` |
| `WIN10-01` | Windows 10 | Domain workstation | Member of `cyber.local` |
| `WIN10-02` | Windows 10 | Standalone assessment workstation | Workgroup |

```mermaid
flowchart TD
    NET["Isolated VMware network"]
    DC["DC-01 · AD DS, DNS, SMB"]
    CLIENT["WIN10-01 · Domain workstation"]
    REVIEW["WIN10-02 · Standalone workstation"]
    NET --- DC
    NET --- CLIENT
    NET --- REVIEW
```

The reference hypervisor is VMware Workstation Pro. A starting allocation for the server and each workstation is 2 vCPUs and 4 GB of RAM. Allow additional memory for the host and any analysis tools. With three 60 GB virtual disks, the combined configured capacity is 180 GB. Actual host disk usage depends on provisioning, snapshots, and growth.

Use a dedicated host-only virtual network with no bridged adapter or inbound port forwarding. Assign the domain controller a fixed address outside the virtual DHCP pool. Keep all three VMs on the same subnet and set the domain workstation's DNS server to the domain controller's address. Keep Microsoft Defender and Windows Firewall enabled and scope any necessary inbound rules to the lab network.

## Quick start

1. Create the three VMs and configure their virtual network. Take a clean snapshot before modifying the server.
2. Download the [repository ZIP](https://github.com/bex2030/AD-Home-Lab/archive/refs/heads/main.zip) and extract it on the Windows Server VM.
3. Open an elevated PowerShell session and change to the extracted folder. Run each script individually in the order shown below. Verify that each step succeeds before continuing.
4. After deployment, join `WIN10-01` to `cyber.local` using an account authorized to join computers. Restart it and verify domain sign-in. Keep `WIN10-02` in its workgroup.

| Order | Script | Purpose |
| --- | --- | --- |
| 1 | [`0-Rename-Server.ps1`](0-Rename-Server.ps1) | Renames the server and restarts it. Sign in again before continuing. |
| 2 | [`01-Install-ADDS.ps1`](01-Install-ADDS.ps1) | Installs AD DS and creates the domain. After the restart, use a domain administrator account for the remaining steps. |
| 3 | [`02-Create-OUs.ps1`](02-Create-OUs.ps1) | Creates the organizational units. |
| 4 | [`03-Create-Users.ps1`](03-Create-Users.ps1) | Creates the lab users. |
| 5 | [`04-Create-Groups.ps1`](04-Create-Groups.ps1) | Creates the department security groups. |
| 6 | [`05-Create-ServiceAccounts.ps1`](05-Create-ServiceAccounts.ps1) | Creates the lab service account. |
| 7 | [`06-Register-SPNs.ps1`](06-Register-SPNs.ps1) | Registers service principal names. |
| 8 | [`07-Add-GroupMembers.ps1`](07-Add-GroupMembers.ps1) | Assigns lab group memberships. |
| 9 | [`08-Create-SMB-Shares.ps1`](08-Create-SMB-Shares.ps1) | Creates the department shares. |

After each restart, reopen elevated PowerShell and return to the extracted folder. The standard setup ends with the SMB share script.

## Directory and services

| Item | Lab configuration |
| --- | --- |
| DNS domain | `cyber.local` |
| NetBIOS domain | `CYBER` |
| Organizational units | `KSA`, with child OUs for Users, Groups, Service Accounts, and Workstations |
| Domain users | `ahmed`, `faris`, `mohamed`, `waleed`, `osama` |
| Security groups | `GG_IT`, `GG_HR`, `GG_Cyber`, `GG_Management` |
| Service account | `CYBER\iis_server`, associated with an HTTP SPN |
| SMB shares | `IT`, `HR`, `Cyber`, `Management` |

The IT share includes a lab support note and grants read access to `ahmed`. Review share permissions and NTFS permissions together when checking effective access.

The original design identifies an IIS site named `CyberLab` on port 80. SPN registration and IIS provisioning are separate configuration tasks. If you include the site in your deployment, verify the site binding and application pool identity separately.

## Security scenarios

| Scenario | Lab accounts and configuration | Defensive takeaway |
| --- | --- | --- |
| SMB exposure and password spraying | `ahmed` is a low-privileged account with read access to the IT share. The support note represents credential exposure. Password reuse affects `faris`, whose access through `GG_IT` reaches `Domain Admins` in the lab scenario. | Remove credentials from shared files, require unique passwords, and review nested administrative group membership. |
| Kerberoasting | `iis_server` is the HTTP service account. The case study illustrates how a weak service-account password can face offline guessing. | Prefer a group managed service account where supported, or use a long, randomly generated service-account password. |
| AS-REP Roasting | `osama` illustrates the risk of a user account configured without Kerberos pre-authentication. | Require Kerberos pre-authentication and audit any exceptions. |
| BloodHound analysis | The membership relationship between `faris`, `GG_IT`, and `Domain Admins` illustrates the difference between direct and effective membership. | Review inherited privileges and verify that the relationship is removed after remediation. |

The main tools are VMware Workstation Pro, PowerShell, Active Directory Users and Computers, Windows Event Viewer, and BloodHound for reviewing directory relationships.

## Validation checklist

- [ ] Confirm that `DC-01` resolves the domain and that `WIN10-01` locates a domain controller and signs in with a lab user.
- [ ] Confirm that `WIN10-02` remains in a workgroup and that traffic is confined to the isolated virtual network.
- [ ] Verify the expected OUs, users, groups, service account, and computer object in Active Directory Users and Computers. Move the domain workstation object into the Workstations OU if needed.
- [ ] Compare effective SMB permissions against the intended access for each department and the explicit read access for `ahmed`.
- [ ] Review the administrative group nesting and the Kerberos settings for the accounts in the scenario table.
- [ ] Take a snapshot after validating the lab so you can return to a known state.

## Author

**Osama Aljohani**
