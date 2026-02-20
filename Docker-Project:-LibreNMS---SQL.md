# Docker Project: LibreNMS + SQL

This project demonstrates multi-container Docker orchestration by deploying LibreNMS, a professional network monitoring system. The setup monitors multiple servers across different operating systems (Ubuntu and Windows Server) using SNMP and ping monitoring.

### What This Project Accomplishes

- Multi-container Docker application with database backend
- Network monitoring of heterogeneous systems
- Real-time performance metrics and graphing
- Cross-platform monitoring (Linux and Windows)
- Persistent data storage using Docker volumes

---

### Monitored Devices

1. **docker01-sulaiman** (10.0.5.12) - Ubuntu VM running Docker
2. **mgmt01-sulaiman** (10.0.5.10) - Windows Server (Active Directory)
3. **ad01-sulaiman** - Windows Server Core

---

## Part 1: LibreNMS Docker Deployment

### Step 1: Create Project Directory
```bash
cd ~
mkdir network-monitor
cd network-monitor
```

---

### Step 2: Create docker-compose.yml
```bash
nano docker-compose.yml
```

**Configuration with two containers:**
```yaml
version: '3.8'

services:
  # LibreNMS - Network Monitoring System
  librenms:
    image: librenms/librenms:latest
    container_name: network-monitor
    hostname: librenms
    ports:
      - "8080:8000"
    environment:
      - TZ=America/New_York
      - PUID=1000
      - PGID=1000
      - DB_HOST=database
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=LibreNMS2024!
      - DB_TIMEOUT=60
    volumes:
      - librenms_data:/data
    depends_on:
      - database
    restart: always

  # MySQL Database for LibreNMS
  database:
    image: mariadb:10.11
    container_name: librenms-db
    environment:
      - TZ=America/New_York
      - MYSQL_ROOT_PASSWORD=RootPass2024!
      - MYSQL_DATABASE=librenms
      - MYSQL_USER=librenms
      - MYSQL_PASSWORD=LibreNMS2024!
    volumes:
      - db_data:/var/lib/mysql
    restart: always

volumes:
  librenms_data:
  db_data:
```

**Save:** Ctrl+X, Y, Enter

---

### Step 3: Deploy the Stack
```bash
# Start all containers
docker compose up -d
```

**This will:**
- Download LibreNMS and MariaDB
- Create a network for container communication
- Create persistent volumes for data storage
- Start all three services in the background

---

### Step 4: Verify Containers are Running
```bash
docker compose ps
```

**Expected output:**
```
NAME                IMAGE                    STATUS
librenms-db         mariadb:10.11           Up
network-monitor     librenms/librenms       Up
```

---

### Step 5: Monitor Initialization

LibreNMS needs 3-5 minutes to initialize the database.
```bash
# Watch the logs
docker compose logs -f librenms
```

**Look for:**
- "Database is ready"
- "ready to handle connections"

**Press Ctrl+C to stop watching logs.**

---

### Step 6: Configure Firewall
```bash
sudo ufw allow 8080/tcp
sudo ufw reload
sudo ufw status
```

---

### Step 7: Access LibreNMS Web Interface

**From mgmt01 browser:**
```
http://docker01-sulaiman:8080
```

**Complete the setup wizard:**
1. Database is pre-configured (verify settings match docker-compose.yml)
2. Create admin user:
   - Username: `admin`
   - Password: `admin` (change after first login)
   - Email: your email address
3. Click "Finish Install"

---

## Part 2: Adding Devices to LibreNMS

### Device 1: docker01-sulaiman (Ubuntu 22.04 - Docker Host)

This is the Ubuntu server running Docker itself. We'll configure SNMP so LibreNMS can monitor CPU, memory, disk, and network metrics.

#### Step 1: Install SNMP on docker01
```bash
sudo apt update
sudo apt install -y snmpd snmp
```

---

#### Step 2: Configure SNMP
```bash
sudo nano /etc/snmp/snmpd.conf
```

**Find and change these lines:**

**Change the listening address:**

Find:
```
agentAddress  udp:127.0.0.1:161
```

Change to:
```
agentAddress  udp:161
```

**Change the community string access:**

Find:
```
rocommunity  public default -V systemonly
```

Change to:
```
rocommunity  SYS265 default
```

**Save:** Ctrl+X, Y, Enter

---

#### Step 3: Restart SNMP Service
```bash
sudo systemctl restart snmpd
sudo systemctl enable snmpd
```

---

#### Step 4: Open Firewall for SNMP
```bash
sudo ufw allow 161/udp
sudo ufw reload
```

---

#### Step 5: Test SNMP Locally
```bash
snmpwalk -v2c -c public localhost system
```

**You should see system information output like:**
```
SNMPv2-MIB::sysDescr.0 = STRING: Linux docker01-sulaiman...
SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10
SNMPv2-MIB::sysUpTime.0 = Timeticks: (...)
```

---

#### Step 6: Add to LibreNMS

**In LibreNMS web interface:**

1. Click **"Devices"** in the top menu
2. Click **"Add Device"**
3. Fill in:
   - **Hostname:** `10.0.5.12` (or `docker01-sulaiman`)
   - **SNMP Version:** `v2c`
   - **Community:** `public`
   - **Port:** `161`
   - Make sure **SNMP toggle is ON**
4. Click **"Add Device"**

LibreNMS will discover the device and start polling.

---

#### Step 7: Verify Device is Being Monitored

**Wait 2-3 minutes for polling to complete, then:**

1. Go to **Devices** page
2. You should see docker01-sulaiman with:
   - Green status bar
   - Platform: Generic x86 64-bit
   - Operating System: Linux
   - Metrics count

3. **Click on the device name** to see:
   - Overview page with system information
   - CPU, Memory, Storage statistics

4. **Click "Graphs" tab** to see:
   - CPU usage over time
   - Memory usage
   - Network traffic
   - System load

---

#### Step 8: Force Discovery (Optional)

To immediately poll the device instead of waiting for automatic polling:
```bash
docker exec -it network-monitor /opt/librenms/discovery.php -h all
```

---

### Device 2: mgmt01 (Windows Server - Active Directory)

This is a Windows Server with Active Directory. We'll install SNMP using GUI methods.

#### Step 1: Install SNMP Service via Server Manager

**On mgmt01 Windows Server:**

1. **Open Server Manager**
   - Should open automatically on login
   - Or click Start → Server Manager

2. **Click "Manage"** (top right corner)

3. **Click "Add Roles and Features"**

4. **Click "Next"** through the wizard until you reach **"Features"**

5. **On the Features page:**
   - Scroll down and find **"SNMP Service"**
   - ✅ Check the box next to **"SNMP Service"**
   - A popup will appear asking to add required features
   - Click **"Add Features"**

6. **Click "Next"** and then **"Install"**

7. **Wait for installation to complete** (1-2 minutes)

8. **Click "Close"**

---

#### Step 2: Configure SNMP Service

**Open Services console:**

1. Press **Windows Key + R**
2. Type: `services.msc`
3. Press **Enter**

**Configure SNMP:**

1. Find **"SNMP Service"** in the list
2. **Right-click** → **"Properties"**

**In the Security tab:**

1. **Click the "Security" tab**

2. **Add Community String:**
   - In "Accepted community names" section
   - Click **"Add"**
   - **Community rights:** Select **"READ ONLY"**
   - **Community name:** Type `SYS265`
   - Click **"Add"**

3. **Configure allowed hosts:**
   - In "Accept SNMP packets from these hosts" section
   - Click **"Add"**
   - Type: `10.0.5.12` (docker01 IP address)
   - Click **"Add"**

4. **Click "Apply"**

**Restart the service:**

1. Still in SNMP Service Properties
2. Click **"Stop"** button
3. Wait a few seconds
4. Click **"Start"** button
5. Click **"OK"**

---

#### Step 5: Add to LibreNMS

**In LibreNMS web interface:**

1. Click **"Devices"** → **"Add Device"**
2. Fill in:
   - **Hostname:** `10.0.5.10` (or `mgmt01`)
   - **SNMP Version:** `v2c`
   - **Community:** `SYS265`
   - **Port:** `161`
   - Make sure **SNMP toggle is ON**
3. Click **"Add Device"**

---

#### Step 6: Verify Windows Server Monitoring

**After a few minutes:**

1. Go to **Devices** page
2. You should see mgmt01 with:
   - Green status
   - Platform: Windows
   - Operating System details

3. **Click on the device** to see:
   - Windows version
   - CPU and memory stats
   - Network interfaces

4. **View Graphs:**
   - CPU usage
   - Memory usage
   - Network traffic
   - Disk I/O

---

### Device 3: ad01 (Windows Server Core - No GUI)

Windows Server Core doesn't have a GUI, so we configure SNMP entirely via PowerShell.

#### Step 1: Check if SNMP is Already Installed

**SSH or PowerShell into ad01:**
```powershell
Get-WindowsFeature | Where-Object {$_.Name -like "*SNMP*"}
```

**Check service status:**
```powershell
Get-Service -Name "SNMP*"
```

---

#### Step 2: Install SNMP Service (if not installed)
```powershell
Install-WindowsFeature -Name SNMP-Service,RSAT-SNMP -IncludeManagementTools
```

---

#### Step 3: Check Current SNMP Configuration

**Check community strings:**
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities"
```

**Check permitted managers:**
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers"
```

---

#### Step 4: Configure SNMP via PowerShell

**Set community string to "SYS265":**
```powershell
# Create/set the community string
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" -Name "SYS265" -Value 4 -PropertyType DWord -Force
```

**Allow LibreNMS (docker01) to query:**
```powershell
# Allow docker01 to query SNMP
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" -Name "1" -Value "10.0.5.12" -PropertyType String -Force
```

---

#### Step 5: Restart SNMP Service
```powershell
Restart-Service SNMP
```

**Verify it's running:**
```powershell
Get-Service SNMP
```

**Should show "Running" status.**

---

#### Step 6: Configure Windows Firewall
```powershell
# Create firewall rule for SNMP
New-NetFirewallRule -DisplayName "SNMP (UDP-In)" -Direction Inbound -Protocol UDP -LocalPort 161 -Action Allow
```

**Verify the rule:**
```powershell
Get-NetFirewallRule -DisplayName "SNMP*"
```

---

#### Step 8: Add to LibreNMS

**In LibreNMS web interface:**

1. Click **"Devices"** → **"Add Device"**
2. Fill in:
   - **Hostname:** `10.0.5.5`
   - **SNMP Version:** `v2c`
   - **Community:** `SYS265`
   - **Port:** `161`
3. Click **"Add Device"**

—

#### Step 9: Creating alerts on LibreNMS

**In LibreNMS web interface:**

1. First navigate to the **(!)** -> **alert rules** -> **Create new Alert Rule**
2. Set the rule name to “IsDown”, then from the dropdown select “devices.status”, then select “not equal to”, then select “1”, then set the “Severity” to “Critical”, and then add the device/devices that you want the alert to apply to.
3. After the alert has been created, just turn off one of the devices that the alert applies to and then run the **“docker exec -it network-monitor lnms device:poll 10.0.5.200”** command instead of waiting 5-10 minutes for it to refresh. Then, the alert is gonna pop up after running that command and refreshing the page.

---

## Part 3: Viewing and Managing Monitored Devices

### Main Dashboard

**Access:** Click the **home icon** in LibreNMS

**Shows:**
- Total device count
- Devices up/down
- Recent alerts
- System status overview

---

### Device List

**Access:** Click **"Devices"** in top menu

**Shows:**
- All monitored devices
- Status (green = up, red = down)
- Platform and OS information
- Metrics being collected
- Up/Down time

---

### Individual Device View

**Access:** Click on any device name

**Tabs available:**
- **Overview:** System information, uptime, location
- **Graphs:** Performance metrics over time
  - CPU usage
  - Memory consumption
  - Disk usage
  - Network traffic
  - Interface statistics
- **Health:** Real-time health metrics
- **Ports:** Network interface details
- **Logs:** Event logs and alerts

---

### Viewing Performance Graphs

1. Click on a device
2. Click **"Graphs"** tab at the top
3. Select graph type from menu:
   - **CPU** - Processor usage over time
   - **Memory** - RAM usage and availability
   - **Storage** - Disk space usage
   - **Load** - System load average
   - **Uptime** - System uptime
   - **Ping** - Response time

---