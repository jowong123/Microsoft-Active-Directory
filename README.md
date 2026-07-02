[README.md](https://github.com/user-attachments/files/29579257/README.md)
# Microsoft-Active-Directory# Active Directory Home Lab

A hands-on home lab project demonstrating the setup and administration of a Windows Server 2022 Active Directory environment using VirtualBox. This project simulates a real-world corporate network with a Domain Controller, domain-joined client, Organizational Units, user accounts, and Group Policy Objects.

---

## Lab Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller OS | Windows Server 2022 Standard Evaluation (Server Core) |
| Client OS | Windows 11 Enterprise Evaluation (x64) |
| Domain Name | corp.local |
| DC Hostname | DC01 |
| DC IP Address | 192.168.10.10 (static) |
| Client IP Address | 192.168.10.20 (static) |
| Network Type | VirtualBox Internal Network (isolated lab network) |

---

## Network Diagram

```
┌─────────────────────────────────────────────┐
│           VirtualBox Internal Network        │
│                  (labnet)                    │
│                                             │
│  ┌──────────────────┐   ┌────────────────┐  │
│  │      DC01        │   │  DESKTOP-WIN11 │  │
│  │  Windows Server  │   │   Windows 11   │  │
│  │      2022        │   │   Enterprise   │  │
│  │  192.168.10.10   │   │  192.168.10.20 │  │
│  │  Domain: corp.   │   │  DNS: 192.168. │  │
│  │  local           │   │  10.10         │  │
│  └──────────────────┘   └────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## Project Structure

```
corp.local
└── Corp (top-level OU)
     ├── IT
     ├── Sales
     ├── HR
     └── _ServiceAccounts
```

---

## What Was Built

### 1. Domain Controller Setup
- Installed Windows Server 2022 (Server Core) in VirtualBox
- Assigned a static IP address (`192.168.10.10`) and set DNS to loopback (`127.0.0.1`)
- Renamed the server to `DC01`
- Installed the Active Directory Domain Services role
- Promoted the server to a Domain Controller, creating a new forest (`corp.local`) with integrated DNS

```powershell
# Install AD DS role
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest -DomainName "corp.local" -InstallDns
```

### 2. Organizational Unit Structure
Created a departmental OU hierarchy to organize users and computers, following best practice of separating custom objects from Microsoft's default containers.

```powershell
New-ADOrganizationalUnit -Name "Corp" -Path "DC=corp,DC=local"
New-ADOrganizationalUnit -Name "IT" -Path "OU=Corp,DC=corp,DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "OU=Corp,DC=corp,DC=local"
New-ADOrganizationalUnit -Name "HR" -Path "OU=Corp,DC=corp,DC=local"
New-ADOrganizationalUnit -Name "_ServiceAccounts" -Path "OU=Corp,DC=corp,DC=local"
```

### 3. Bulk User Creation via PowerShell CSV Import
Instead of creating users manually, a PowerShell script was written to bulk-import users from a CSV file — simulating how user accounts are provisioned in real enterprise environments.

**users.csv:**
```
FirstName,LastName,Username,Password,OU
John,Smith,jsmith,P@ssword123,IT
Jane,Doe,jdoe,P@ssword123,IT
Bob,Johnson,bjohnson,P@ssword123,Sales
Alice,Brown,abrown,P@ssword123,Sales
Mike,Wilson,mwilson,P@ssword123,HR
```

**Import script:**
```powershell
Import-Csv C:\users.csv | ForEach-Object {
    New-ADUser `
        -GivenName $_.FirstName `
        -Surname $_.LastName `
        -SamAccountName $_.Username `
        -UserPrincipalName "$($_.Username)@corp.local" `
        -Name "$($_.FirstName) $($_.LastName)" `
        -Path "OU=$($_.OU),OU=Corp,DC=corp,DC=local" `
        -AccountPassword (ConvertTo-SecureString $_.Password -AsPlainText -Force) `
        -Enabled $true
}
```

### 4. Domain Password Policy
Configured the default domain password policy to enforce security standards across all user accounts.

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "corp.local" `
    -MinPasswordLength 10 `
    -PasswordHistoryCount 5 `
    -MaxPasswordAge 90.00:00:00 `
    -MinPasswordAge 1.00:00:00 `
    -ComplexityEnabled $true
```

| Setting | Value |
|---|---|
| Minimum password length | 10 characters |
| Password history | Last 5 passwords remembered |
| Maximum password age | 90 days |
| Complexity required | Yes |

### 5. Windows 11 Client — Domain Join
- Installed Windows 11 Enterprise (x64) as a second VM on the same internal network
- Assigned a static IP (`192.168.10.20`) and pointed DNS to the DC (`192.168.10.10`)
- Successfully joined the machine to `corp.local`
- Verified domain login using domain user accounts (e.g. `corp\jsmith`)

```powershell
# Set static IP on client
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10

# Join the domain
Add-Computer -DomainName "corp.local" -Credential corp\Administrator -Restart
```

### 6. Group Policy Object — Logon Warning Message
Created and linked a GPO to the Corp OU that displays a legal notice banner to all users on domain-joined machines at login — a standard compliance requirement in corporate environments.

```powershell
# Create and link GPO
New-GPO -Name "Logon Warning Message" | New-GPLink -Target "OU=Corp,DC=corp,DC=local"

# Set registry values via GPO
Set-GPRegistryValue -Name "Logon Warning Message" `
    -Key "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -ValueName "legalnoticecaption" `
    -Type String `
    -Value "CORP - Authorized Access Only"

Set-GPRegistryValue -Name "Logon Warning Message" `
    -Key "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -ValueName "legalnoticetext" `
    -Type String `
    -Value "This system is for authorized users only. All activity is monitored and logged."
```

GPO application was verified using `gpresult /r /scope computer` on the client, confirming the policy was received from `DC01.corp.local`.

---

## Troubleshooting Encountered

Real-world sysadmin work always involves troubleshooting. Here are issues encountered and resolved during this lab:

| Issue | Cause | Fix |
|---|---|---|
| Windows 11 ISO failed to boot | Downloaded ARM64 ISO instead of x64 | Re-downloaded correct x64 ISO |
| Client ping to DC failed | Windows 11 had APIPA address (169.254.x.x) — no DHCP on internal network | Manually assigned static IP in same subnet as DC |
| GPO not applying to client | Computer account was in default `CN=Computers` container, not in Corp OU (GPOs can't link to default containers) | Moved computer account to `OU=Corp` using `Move-ADObject` |

---

## Skills Demonstrated

- Windows Server 2022 installation and configuration (Server Core)
- Active Directory Domain Services (AD DS) setup and forest creation
- DNS configuration integrated with Active Directory
- Organizational Unit (OU) design and management
- Bulk user account provisioning via PowerShell and CSV
- Domain password policy configuration
- Windows 11 domain join and DNS configuration
- Group Policy Object (GPO) creation, linking, and verification
- PowerShell scripting for AD administration
- Network troubleshooting in a virtualized environment
- LDAP Distinguished Name (DN) path structure
- GPO inheritance and troubleshooting with `gpresult`

---

## Tools Used

- Oracle VirtualBox
- Windows Server 2022 Standard Evaluation
- Windows 11 Enterprise Evaluation
- PowerShell (Active Directory module)
- Group Policy Management (via PowerShell cmdlets)
