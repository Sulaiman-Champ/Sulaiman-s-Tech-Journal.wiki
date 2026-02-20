# Git and Linux SSH Script Lab

## Lab Overview
This lab covers Git version control operations and SSH hardening through automation. We created a script to automate SSH user setup with key-based authentication.

---

## Part 1: Git Operations

### On docker01

#### Install Git
```bash
sudo apt update
sudo apt install git -y
```

#### Clone Repository
```bash
cd ~
git clone https://github.com/Sulaiman-Champ/Sulaiman-s-Tech-Journal
cd Sulaiman-s-Tech-Journal
```

#### Create Directory Structure
```bash
mkdir -p SYS265/docker01
cd SYS265/docker01
```

#### Create README File
```bash
echo "docker01 configuration" > README.md
cat README.md
```

#### Configure Git Identity
```bash
git config user.email "sulaiman.rasooli@mymail.champlain.edu"
git config user.name "Sulaiman-Champ"
```

#### Add, Commit, and Push Changes
```bash
cd ~/Sulaiman-s-Tech-Journal
git add .
git status
git commit -m "added docker01 directory and README"
git push
```

#### Test Git Checkout (File Recovery)
```bash
cd ~/Sulaiman-s-Tech-Journal/SYS265/docker01
rm README.md
git checkout .
cat README.md
```
**What happened:** The deleted file was restored from the repository.

---

### On mgmt01 (Windows)

#### Install Git for Windows
1. Download from https://git-scm.com/download/win
2. Install 64-bit version with all defaults
3. Open Git Bash from Start menu

#### Clone Repository
```bash
cd ~/Desktop
git clone https://ghp_YOUR_TOKEN@github.com/Sulaiman-Champ/Sulaiman-s-Tech-Journal
cd Sulaiman-s-Tech-Journal
```

#### Create mgmt01 Directory and README (First Attempt - Intentional Mistake)
```bash
cd SYS265
mkdir mgmt01
cd mgmt01
hostname
echo "hostname" > README.md
cat README.md
```
**Note:** This writes the literal word "hostname" (the mistake).

#### Commit and Push
```bash
cd ~/Desktop/Sulaiman-s-Tech-Journal
git add .
git commit -m "mgmt01"
git push
```

#### Fix the README (The "Oops")
```bash
cd ~/Desktop/Sulaiman-s-Tech-Journal/SYS265/mgmt01
hostname > README.md
cat README.md
```
**What changed:** Now it shows the actual hostname "mgmt01-sulaiman".

#### Commit the Fix
```bash
cd ~/Desktop/Sulaiman-s-Tech-Journal
git add .
git commit -m "oops"
git push
```

---

### Back to docker01

#### Pull Changes from GitHub
```bash
cd ~/Sulaiman-s-Tech-Journal
git pull
ls SYS265/
cat SYS265/mgmt01/README.md
```
**What happened:** The mgmt01 directory and updated README were downloaded from GitHub.

---

## Part 2: SSH Hardening and Automation

### On web01

#### Install Git
```bash
sudo apt update
sudo apt install git -y
```

#### Clone Repository
```bash
cd ~
git clone https://ghp_YOUR_TOKEN@github.com/Sulaiman-Champ/Sulaiman-s-Tech-Journal
cd Sulaiman-s-Tech-Journal
```

#### Create Directory Structure for SSH Script
```bash
mkdir -p SYS265/linux/centos7
mkdir -p SYS265/linux/public-keys
cd SYS265/linux/centos7
```

#### Create Initial secure-ssh.sh Script
```bash
nano secure-ssh.sh
```

**Initial placeholder content:**
```bash
#!/bin/bash
#secure-ssh.sh
#author gmcyber
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in
echo "ALL YOUR CODE GOES HERE"
```

#### Make Script Executable
```bash
chmod +x secure-ssh.sh
```

#### Push to GitHub
```bash
cd ~/Sulaiman-s-Tech-Journal
git config user.email "sulaiman.rasooli@mymail.champlain.edu"
git config user.name "Sulaiman-Champ"
git add .
git commit -m "added secure-ssh.sh"
git push
```

#### Generate RSA Keypair
```bash
cd ~/Sulaiman-s-Tech-Journal/SYS265/linux/public-keys
ssh-keygen -t rsa -C "sys265"
```
- Press Enter for default file location
- Press Enter for empty passphrase (twice)

#### Copy Public Key to Repository
```bash
cp ~/.ssh/id_rsa.pub .
ls
cat id_rsa.pub
```

**⚠️ CRITICAL:** Only copy `id_rsa.pub` (public key), NEVER `id_rsa` (private key)!

#### Push Public Key to GitHub
```bash
cd ~/Sulaiman-s-Tech-Journal
git add .
git commit -m "added public key"
git push
```

---

### On docker01

#### Pull Latest Changes
```bash
cd ~/Sulaiman-s-Tech-Journal
git pull
ls SYS265/linux/
ls SYS265/linux/centos7/
ls SYS265/linux/public-keys/
```

#### Manual SSH User Setup (Learning Step)
```bash
sudo useradd -m -d /home/sys265 -s /bin/bash sys265
sudo mkdir /home/sys265/.ssh
sudo cp /home/sulaiman/Sulaiman-s-Tech-Journal/SYS265/Linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh
sudo chmod 600 /home/sys265/.ssh/authorized_keys
sudo chown -R sys265:sys265 /home/sys265/.ssh
```

**Verify setup:**
```bash
sudo ls -la /home/sys265/.ssh/
```

---

### On web01

#### Test Passwordless SSH Login
```bash
ssh sys265@docker01-sulaiman
```
**Result:** Logged in without password!

Exit to return to web01:
```bash
exit
```

---

### Back to docker01

#### Create the Automated secure-ssh.sh Script
```bash
cd ~/Sulaiman-s-Tech-Journal/SYS265/linux/centos7
nano secure-ssh.sh
```

**Final script content:**
```bash
#!/bin/bash
#secure-ssh.sh
#author Sulaiman
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes roots ability to ssh in

# Check if username parameter is provided
if [ -z "$1" ]; then
    echo "Usage: $0 <username>"
    exit 1
fi

username=$1

# Create user
sudo useradd -m -d /home/$username -s /bin/bash $username

# Create .ssh directory
sudo mkdir -p /home/$username/.ssh

# Copy public key from repo to authorized_keys
repo_path="/Sulaiman-s-Tech-Journal/SYS265/Linux/public-keys/id_rsa.pub"
sudo cp $repo_path /home/$username/.ssh/authorized_keys

# Set proper permissions
sudo chmod 700 /home/$username/.ssh
sudo chmod 600 /home/$username/.ssh/authorized_keys
sudo chown -R $username:$username /home/$username/.ssh

echo "User $username created with SSH key authentication"
```

#### Test the Script
```bash
./secure-ssh.sh testuser1376
```

---

### On web01

#### Test Automated User Login
```bash
ssh testuser1376@docker01-sulaiman
```
**Result:** Passwordless login successful!

---

### Final Push to GitHub

On docker01:
```bash
cd ~/Sulaiman-s-Tech-Journal
git add .
git commit -m "completed secure-ssh.sh script"
git push
```

---

## Key Concepts Learned

### Git Operations

**Clone:** Downloads a complete copy of a repository
```bash
git clone <url>
```

**Add:** Stages files for commit
```bash
git add .  # Add all changes
git add file.txt  # Add specific file
```

**Commit:** Saves staged changes with a message
```bash
git commit -m "description of changes"
```

**Push:** Uploads local commits to GitHub
```bash
git push
```

**Pull:** Downloads changes from GitHub
```bash
git pull
```

**Checkout:** Restores files from repository
```bash
git checkout .  # Restore all files
```

### SSH Key Authentication

**Public Key (id_rsa.pub):**
- Safe to share
- Goes on the server in `~/.ssh/authorized_keys`
- Anyone with the matching private key can authenticate

**Private Key (id_rsa):**
- NEVER share this
- Stays only on the client machine
- Must be kept secure (permissions 600)

**How It Works:**
1. Client initiates SSH connection
2. Server checks if client's public key exists in `authorized_keys`
3. Server sends encrypted challenge using public key
4. Client decrypts with private key and responds
5. If successful, access is granted - no password needed

**Required Permissions:**
- `.ssh` directory: `700` (drwx------)
- `authorized_keys` file: `600` (-rw-------)
- Owner must be the user account

### The secure-ssh.sh Script Explained

**Purpose:** Automates creation of SSH users with key-based authentication

**How to use:**
```bash
./secure-ssh.sh <username>
```

**What it does:**
1. Checks if username parameter was provided
2. Creates a new user with home directory and bash shell
3. Creates `.ssh` directory in user's home
4. Copies public key from repository to `authorized_keys`
5. Sets correct permissions (700 for directory, 600 for file)
6. Sets correct ownership

**Why proper permissions matter:**
- SSH refuses to use keys if permissions are too open
- `700` means only the owner can read/write/execute
- `600` means only the owner can read/write
- This prevents other users from accessing private authentication data

### Security Best Practices

1. **Never commit private keys to repositories**
2. **Use SSH keys instead of passwords when possible**
3. **Keep private keys secure with proper permissions**
4. **Use strong, unique keys for different systems**
5. **Disable root SSH login on production systems**

---

## Challenges Faced

### Permission Issues
- Initial attempts using `sudo` caused permission conflicts
- Solution: Use `chown` to fix ownership after accidental `sudo` usage

### Path Issues
- Directory capitalization mattered (`linux` vs `Linux`)
- `$HOME` variable expansion in sudo context
- Solution: Used absolute paths in the final script

### Git Configuration
- Had to configure user email and name on each machine
- Token authentication required for private repositories

---

## Commands Summary Cheat Sheet
```bash
# Git basics
git clone <url>
git add .
git commit -m "message"
git push
git pull
git status
git checkout .

# SSH key generation
ssh-keygen -t rsa -C "comment"

# SSH user setup
sudo useradd -m -d /home/<user> -s /bin/bash <user>
sudo mkdir -p /home/<user>/.ssh
sudo cp <pubkey> /home/<user>/.ssh/authorized_keys
sudo chmod 700 /home/<user>/.ssh
sudo chmod 600 /home/<user>/.ssh/authorized_keys
sudo chown -R <user>:<user> /home/<user>/.ssh

# SSH connection
ssh <user>@<hostname>
```

---

## Conclusion

This lab taught me how important it is to use Git for tracking changes and SSH keys for secure logins. Git makes it easy to save different versions of my work and share it between computers. SSH keys let me log into servers without typing passwords every time, which is both more secure and more convenient. Writing a script to automate user creation saved time and made sure I did the same steps correctly every time.