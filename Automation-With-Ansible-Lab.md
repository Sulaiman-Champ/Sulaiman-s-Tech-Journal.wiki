# SYS265 - Automation with Ansible Lab Journal

## Overview

In this lab we set up an Ansible control environment on Ubuntu (controller-sulaiman) and used it to automate configuration and software deployment across Linux (ansible01-sulaiman, ansible02-sulaiman) and Windows (mgmt01-sulaiman, wks01-sulaiman) hosts.

---

## Environment

| Host | IP | OS |
|------|----|----|
| controller-sulaiman | 10.0.5.90 | Ubuntu |
| ansible01-sulaiman | 10.0.5.91 | Ubuntu |
| ansible02-sulaiman | 10.0.5.92 | Rocky Linux |
| mgmt01-sulaiman | 10.0.5.10 | Windows |
| wks01-sulaiman | 10.0.5.150 | Windows |

---

## Phase 1: Flight Check (Deliverables 1 & 2)

### SSH from mgmt01 to controller
```bash
ssh sulaiman@controller-sulaiman
```

### DNS Lookup and Pings
```bash
nslookup controller-sulaiman ad01-sulaiman
ping -c1 ansible01-sulaiman
ping -c1 ansible02-sulaiman
ping -c1 champlain.edu
```

### Switch to Deployer User
```bash
sudo su - deployer
sudo -i
```

---

## Phase 2: Creating User Accounts

### On controller-sulaiman
```bash
sudo adduser sulaiman
sudo usermod -aG sudo sulaiman
sudo adduser deployer
sudo usermod -aG sudo deployer
```

> **Note:** Always use `adduser` instead of `useradd`. The `adduser` command automatically creates the home directory and copies default profile files like `.bashrc` which gives the proper shell prompt.

> **Note:** The syntax for `usermod` is `usermod -aG [GROUP] [USER]` — group first, then user.

### On ansible01-sulaiman and ansible02-sulaiman
```bash
sudo adduser deployer
sudo usermod -aG sudo deployer
```

---

## Phase 3: Installing Ansible (Deliverable 3)
```bash
sudo apt install ansible sshpass python3-paramiko -y
ansible --version
```

---

## Phase 4: Configure Passwordless Sudo

Created `/etc/sudoers.d/sys265` on all three Linux machines:
```bash
sudo nano /etc/sudoers.d/sys265
```

Added this single line:
```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

---

## Phase 5: SSH Key-Based Authentication (Deliverable 4)
```bash
sudo su - deployer
ssh-keygen -t rsa
ssh-copy-id deployer@ansible01-sulaiman
ssh-copy-id deployer@ansible02-sulaiman
eval $(ssh-agent)
ssh-add -t 14400
```

### Test passwordless SSH
```bash
ssh deployer@ansible01-sulaiman
sudo -i
exit
exit
ssh deployer@ansible02-sulaiman
sudo -i
exit
exit
```

---

## Phase 6: First Ansible Run (Deliverable 5)
```bash
mkdir -p ~/ansible/roles
cd ~/ansible
echo "ansible01-sulaiman" >> inventory.txt
echo "ansible02-sulaiman" >> inventory.txt
ansible all -m ping -i inventory.txt
ansible all -a "uptime" -i inventory.txt
```

---

## Phase 7: Inventory Groups
```bash
nano ~/ansible/inventory.txt
```
```
ansible01-sulaiman

[webmin]
ansible02-sulaiman
```
```bash
ansible webmin -m ping -i inventory.txt
```

---

## Phase 8: Webmin Installation (Deliverable 6)
```bash
ansible-galaxy install semuadmin.webmin -p roles/
nano ~/ansible/roles/webmin.yml
```
```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
    - semuadmin.webmin
  tasks:
    - name: add firewall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
```
```bash
cd ~/ansible
ansible-playbook -i inventory.txt roles/webmin.yml
```

### Open firewall port on ansible02
```bash
ssh deployer@ansible02-sulaiman
sudo firewall-cmd --add-port=10000/tcp --permanent
sudo firewall-cmd --reload
```

Access Webmin at `https://10.0.5.92:10000` and log in as root.

---

## Phase 9: Deploy a Different Role to ansible01 (Deliverables 7 & 8)
```bash
ansible-galaxy install geerlingguy.git -p roles/
nano ~/ansible/roles/git.yml
```
```yaml
---
- name: install git on ansible1
  hosts: ansible01-sulaiman
  become: true
  roles:
    - geerlingguy.git
```
```bash
ansible-playbook -i inventory.txt roles/git.yml
ssh deployer@ansible01-sulaiman
git --version
```

---

## Phase 10: Windows Automation - OpenSSH Setup

On each Windows machine in PowerShell as Administrator:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### wks01 required an additional firewall rule
```powershell
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

### Test SSH from controller to mgmt01 (Deliverable 9)
```bash
ssh sulaiman.rasooli-adm@mgmt01-sulaiman
```

---

## Phase 11: Windows Inventory and win_ping (Deliverables 10 & 11)
```bash
nano ~/ansible/inventory.txt
```
```
ansible01-sulaiman

[webmin]
ansible02-sulaiman

[windows]
mgmt01-sulaiman ansible_user=sulaiman.rasooli-adm@sulaiman.local
wks01-sulaiman ansible_user=sulaiman-loc-adm

[windows:vars]
ansible_shell_type=powershell
```
```bash
ansible windows -i inventory.txt -m win_ping --ask-pass
```

---

## Phase 12: Windows Software Deployment (Deliverables 12 & 13)
```bash
nano ~/ansible/roles/windows_software.yml
```
```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip and Notepadplusplus
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```
```bash
ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass
```

### Verify on mgmt01
```powershell
C:\ProgramData\chocolatey\bin\choco.exe list
```

---