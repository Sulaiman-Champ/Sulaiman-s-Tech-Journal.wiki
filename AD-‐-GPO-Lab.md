# AD Group Policy & SW Deployment Lab

## Overview
This lab covers setting up a Group Policy Object (GPO) in Active Directory and deploying software (PuTTY) across the domain.

---

## Phase 1: Prepare the OU Structure

### Create "Test OU" via GUI
On **MGMT01**, opened Active Directory Users & Computers, right-clicked the domain → New → Organizational Unit → named it "Test OU".

### Create "Software Deploy" OU via PowerShell
On **MGMT01**, opened PowerShell as Administrator and ran:
```powershell
Import-Module ActiveDirectory
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=sulaiman,DC=local"
```

### Find Distinguished Names
Before moving objects, found their distinguished names:
```powershell
Get-ADComputer -Identity "wks01-sulaiman" | Select-Object DistinguishedName
Get-ADUser -Identity "sulaiman.rasooli-reg" | Select-Object DistinguishedName
```

### Move WKS01 into "Software Deploy"
```powershell
Move-ADObject -Identity "CN=wks01-sulaiman,CN=Computers,DC=sulaiman,DC=local" -TargetPath "OU=Software Deploy,DC=sulaiman,DC=local"
```

### Move Regular User Account into "Software Deploy"
Note: The `-Identity` must use the CN (display name), not the username. Used the distinguished name returned from `Get-ADUser`:
```powershell
Move-ADObject -Identity "CN=Sulaiman Rasooli,CN=Users,DC=sulaiman,DC=local" -TargetPath "OU=Software Deploy,DC=sulaiman,DC=local"
```

### Delete the "Test OU"
OUs created via GUI have accidental deletion protection enabled by default. Had to disable it first before deleting:
```powershell
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=sulaiman,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=sulaiman,DC=local" -Confirm:$false
```

---

## Phase 2: Set Up the Software Share

### Create the Software Folder on MGMT01
On **MGMT01**:
```powershell
New-Item -Path "C:\Software" -ItemType Directory
```

### Download PuTTY MSI
On **MGMT01**, downloaded the 64-bit Windows Installer (.msi) from:
```
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
```
File downloaded: `putty-64bit-0.83-installer.msi`

### Copy PuTTY MSI to Software Folder
```powershell
Copy-Item -Path "C:\Users\sulaiman.rasooli-adm\Downloads\putty-64bit-0.83-installer.msi" -Destination "C:\Software"
```

### Create the SMB Share
```powershell
New-SmbShare -Name "Software" -Path "C:\Software" -FullAccess "Everyone"
```

### Verify the Share was Created
```powershell
Get-SmbShare -Name "Software"
```

### Verify PuTTY MSI is in the Folder
```powershell
Get-ChildItem -Path "C:\Software"
```

### Verify Share via GUI
On **MGMT01**, opened Server Manager → File and Storage Services → Shares → confirmed Software share pointing to C:\Software was listed under mgmt01-sulaiman.

### Test the Share from WKS01
On **WKS01** logged in as regular account (`sulaiman.rasooli-reg`), opened File Explorer and navigated to:
```
\\mgmt01-sulaiman\Software
```
Confirmed PuTTY .msi was visible.

---

## Phase 3: Create and Configure the GPO

### Install Group Policy Management on MGMT01
First verified it was not installed:
```powershell
Get-WindowsFeature -Name GPMC
```

Output showed `Available` so installed it:
```powershell
Install-WindowsFeature -Name GPMC
```

### Create the "Deploy SW" GPO
On **MGMT01**, opened Group Policy Management (gpmc.msc):
1. Expanded Forest → Domains → sulaiman.local
2. Right-clicked **Software Deploy** OU
3. Selected "Create a GPO in this domain, and Link it here..."
4. Named it **Deploy SW**

### Edit the GPO to Assign PuTTY
1. Right-clicked **Deploy SW** → Edit
2. Navigated to: `Computer Configuration → Policies → Software Settings → Software installation`
3. Right-clicked **Software installation** → New → Package
4. In the file browser typed the UNC path: `\\mgmt01-sulaiman\Software`
5. Selected `putty-64bit-0.83-installer.msi`
6. Selected **Assigned** → clicked OK
7. Confirmed PuTTY release 0.83 (64-bit) appeared as Assigned with source `\\mgmt01-sulaiman\Software\...`
8. Closed the Group Policy Management Editor

---

## Phase 4: Deploy and Verify

### Force GPO Update on WKS01
On **WKS01** as Administrator:
```cmd
gpupdate /force
```

Received warning that software installation changes must be processed before startup — this is expected behavior. Typed `Y` to restart.

### Verify PuTTY Installed via PowerShell
After reboot, logged back in as `sulaiman.rasooli-reg` on **WKS01**:
```powershell
Get-Package -Name "*PuTTY*"
```

Output confirmed: `PuTTY release 0.83 (64-bit)` version `0.83.0.0` installed via msi.

---

## Phase 5: Check Event Logs (Deliverable 3)

### Event Viewer GUI
On **WKS01**:
1. Opened Event Viewer → Windows Logs → System
2. Clicked Filter Current Log
3. Selected **Application Management Group Policy** as the event source
4. Located **Event ID 302** which contained the message:
   `The install of application PuTTY release 0.83 (64-bit) from policy Deploy SW succeeded.`

### PowerShell Event Log Query
On **WKS01**:
```powershell
Get-WinEvent -FilterHashtable @{LogName = 'System'; ProviderName = 'Application Management Group Policy'; Id = 302} | Format-List
```

Output confirmed the single success event for PuTTY installation from policy Deploy SW.

---

## Key Lessons Learned

- When using `Move-ADObject`, always use the exact CN from `Get-ADUser` or `Get-ADComputer` output — the CN is the display name, not the username.
- OUs created via GUI have **accidental deletion protection** enabled by default. Must run `Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false` before deleting.
- GPO software deployment requires the **.msi file path to be a UNC network path** (e.g. `\\server\share`) not a local path (e.g. `C:\Software`), so client machines can reach it over the network.
- Software installation via GPO is processed at **computer startup**, not just at `gpupdate /force` — a reboot is required.
- `Import-Module ActiveDirectory` requires either the AD DS role installed on the machine or RSAT installed. Must be run on the correct machine (MGMT01, not AD01).