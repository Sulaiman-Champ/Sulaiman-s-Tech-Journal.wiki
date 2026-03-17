# Certificates, CAs & Windows Admin Center Lab

## Environment
- **AD01** - Windows Server 2022 Core - Domain Controller (AD DS, DNS)
- **MGMT01** - Windows Server 2022 GUI - Management Server
- **WKS01** - Windows 11 Client

---

## Part 1: Installing the Root CA on AD01 (Server Core)

### Remote into AD01 from MGMT01
On MGMGT01, you go into Server Manager, then to AD DS, then you right-click on AD01-SULAIMAN, then you click on Windows PowerShell, and finally it's gonna open up a remote session into AD01-SULAIMAN from MGMT01-SULAIMAN

### Verify AD CS Role is Installed
```powershell
Get-WindowsFeature -Name AD-Certificate
```

### Configure the Root CA
```powershell
Install-AdcsCertificationAuthority -CAType EnterpriseRootCA -CACommonName "Sulaiman Root CA" -KeyLength 4096 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 7 -Force
```

### Verify the CA Service is Running
```powershell
Get-Service certsvc
```

### Find the Root CA Certificate File
```powershell
Get-ChildItem "C:\Windows\System32\CertSrv\CertEnroll\"
```

---

## Part 2: Managing Root CA from MGMT01

### Install RSAT AD CS Management Tools on MGMT01
On MGMT01, open PowerShell as Administrator:
```powershell
Add-WindowsFeature RSAT-ADCS-Mgmt
```

### Open Certification Authority Console
1. Press **Windows + R** → type `certsrv.msc` → Enter
2. Right-click **Certification Authority (Local)** → **Change Target Machine**
3. Type `AD01-sulaiman.sulaiman.local` → OK
4. Expand **Sulaiman Root CA**

### Export the Root CA Certificate (Deliverable 1)
1. Right-click **Sulaiman Root CA** → **Properties**
2. Click **View Certificate**
3. Go to **Details** tab → **Copy to File**
4. Select **DER encoded binary X.509 (.CER)**
5. Save to `C:\RootCA.cer`
6. Click **Finish**

**📸 Deliverable 1: Screenshot of Root CA certificate showing Issued to = Issued by = Sulaiman Root CA (self-signed)**

---

## Part 3: Installing the Subordinate CA on MGMT01

### Install AD CS Role and Web Enrollment on MGMT01
```powershell
Add-WindowsFeature AD-Certificate, ADCS-Web-Enrollment -IncludeManagementTools
```

### Configure the Sub-CA via GUI
1. In Server Manager, click the **yellow warning flag** (top right)
2. Click **Configure Active Directory Certificate Services on the destination server** under **MGMT01-SULAIMAN**
3. Use credentials: `SULAIMAN\sulaiman.rasooli-adm`
4. Check both **Certification Authority** and **Certification Authority Web Enrollment**
5. Select **Enterprise CA**
6. Select **Subordinate CA**
7. Select **Create a new private key**
8. Set Cryptography:
   - Provider: RSA#Microsoft Software Key Storage Provider
   - Key Length: **4096**
   - Hash Algorithm: **SHA512**
9. Set CA Name: `Sulaiman Issuing CA`
10. Certificate Request: Select **Send a certificate request to a parent CA**
    - Click **Select** → choose **Sulaiman Root CA** on AD01
11. Leave Certificate Database locations as default
12. Click **Configure**

### Verify Sub-CA Certificate (Deliverable 2)
1. Open `certsrv.msc` on MGMT01
2. Right-click **Sulaiman Issuing CA** → **Properties**
3. Click **View Certificate**

**📸 Deliverable 2: Screenshot of Sub-CA certificate showing:**
- **Issued to:** Sulaiman Issuing CA
- **Issued by:** Sulaiman Root CA
- **Valid from:** 3/17/2026 to 3/17/2028

---

## Part 4: Configuring the Custom Certificate Template

### Open Certificate Templates Console
1. In `certsrv.msc` on MGMT01
2. Right-click **Certificate Templates** → **Manage**

### Duplicate and Configure the User Template
1. Right-click **User** template → **Duplicate Template**
2. **General tab:** Name it `Champ Lab User`
3. **Extensions tab:**
   - Select **Application Policies** → **Edit**
   - Click **Add** → select **Smart Card Logon** → OK
4. **Subject Name tab:**
   - Uncheck all email references
5. **Security tab:**
   - Select **Authenticated Users**
   - Check **Allow** for: **Read**, **Enroll**, **Autoenroll**
6. Click **OK**

### Issue the New Certificate Template
1. In `certsrv.msc`, right-click **Certificate Templates** → **New** → **Certificate Template to Issue**
2. Select **Champ Lab User** → **OK**

---

## Part 5: GPO for Auto-Enrollment

### Create the GPO
1. Open `gpmc.msc` on MGMT01
2. Right-click **sulaiman.local** → **Create a GPO in this domain**
3. Name it `Champ Lab Users` → **OK**

### Configure Auto-Enrollment Settings
1. Right-click **Champ Lab Users** → **Edit**
2. Navigate to:
   **User Configuration → Policies → Windows Settings → Security Settings → Public Key Policies**
3. Double-click **Certificate Services Client - Auto-Enrollment**
4. Set **Configuration Model** to **Enabled**
5. Check both boxes:
   - ✅ Renew expired certificates, update pending certificates, and remove revoked certificates
   - ✅ Update certificates that use certificate templates
6. Click **OK**

---

## Part 6: Testing on WKS01

### Force GPO Update
On WKS01, open PowerShell as Administrator:
```powershell
gpupdate /force
```

### Verify GPO Applied (Deliverable 3)
```powershell
gpresult /r
```
Confirm **Champ Lab Users** appears under **Applied Group Policy Objects** in the USER SETTINGS section.

**📸 Deliverable 3: Screenshot of gpresult /r showing Champ Lab Users GPO applied**

### View Auto-Enrolled Certificate (Deliverable 4)
```powershell
mmc
```
1. File → **Add/Remove Snap-in**
2. Select **Certificates** → **Add** → **My user account** → **Finish** → **OK**
3. Navigate to: **Certificates - Current User → Personal → Certificates**

**📸 Deliverable 4: Screenshot showing:**
- **Issued To:** Sulaiman-adm
- **Issued By:** Sulaiman Issuing CA
- **Intended Purposes:** Smart Card Logon, Client Authentication
- **Certificate Template:** Champ Lab User

---

## Part 7: Windows Admin Center

### Installation
1. Download Windows Admin Center from `https://aka.ms/WACDownload`
2. Run the installer:
   - Select **Required diagnostic data**
   - Select **Express** setup
   - Generate a **self-signed certificate**
   - Disable automatic updates
3. WAC opens automatically in the browser at `https://mgmt01-sulaiman.sulaiman.local`

### Login
- Username: `SULAIMAN\sulaiman.rasooli-adm`
- Password: your adm password

### Add Hosts
1. Click **+ Add**
2. Under **Servers** → Add `ad01-sulaiman.sulaiman.local`
3. Under **Windows PCs** → Add `wks01-sulaiman.sulaiman.local`

**📸 Deliverable 5: Screenshot showing all 3 hosts:**
- ad01-sulaiman (Server)
- mgmt01-sulaiman (Server/Gateway)
- wks01-sulaiman (Windows PC)

### Manage Extensions
Go to **Settings → Extensions → Installed Extensions**:

**Uninstall:**
- Azure Backup
- Azure File Sync
- Azure hybrid center
- Cluster Manager

**Verify Already Installed:**
- Active Directory ✅
- DNS ✅

**Disable Auto-Updates:**
- Toggle **Automatically update extensions** to **Off**

---