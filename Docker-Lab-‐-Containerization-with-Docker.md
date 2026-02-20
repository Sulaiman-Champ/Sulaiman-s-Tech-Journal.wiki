# Docker Lab - Containerization with Docker

## Overview
This lab involved setting up an Ubuntu 24.04 server (docker01-sulaiman) with Docker and Docker Compose, configuring the system with proper networking and security settings, and deploying containerized applications including WordPress.

---

## Part 1: Ubuntu System Configuration

### Configuring Static IP with Netplan

Ubuntu uses **Netplan** for network configuration, which is different from CentOS/Rocky Linux that uses network scripts in `/etc/sysconfig/network-scripts/`.

**Edit the Netplan configuration file:**
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

**Configuration example:**
```yaml
network:
  ethernets:
    ens160:  # Your interface name
      addresses:
        - 10.0.5.12/24
      gateway4: 10.0.5.1
      nameservers:
        addresses:
          - 10.0.5.5
  version: 2
```

**Apply the configuration:**
```bash
sudo netplan apply
```

**Key differences from CentOS/Rocky:**
- Uses YAML format instead of shell-style configuration files
- Single command (`netplan apply`) instead of restarting network services
- Configuration stored in `/etc/netplan/` instead of `/etc/sysconfig/network-scripts/`

---

### Setting Hostname

**Set the hostname:**
```bash
sudo hostnamectl set-hostname docker01-sulaiman
```

**Edit the hosts file:**
```bash
sudo nano /etc/hosts
```

**Add this entry:**
```
10.0.5.12 docker01-sulaiman.yourdomain.local docker01-sulaiman
```

**Update cloud.cfg to preserve hostname:**
```bash
sudo nano /etc/cloud/cloud.cfg
```

**Add or modify:**
```
preserve_hostname: true
```

---

### Creating Sudo Users on Ubuntu

**Key difference from CentOS/Rocky:** Ubuntu uses the `sudo` group instead of the `wheel` group for administrative privileges.

**Create a new user:**
```bash
sudo adduser sulaiman
```

**Add user to sudo group:**
```bash
sudo usermod -aG sudo sulaiman
```

**Verify group membership:**
```bash
id sulaiman
```

Output will show groups including `sudo`.

---

### Disable Root SSH Access

**Edit SSH configuration:**
```bash
sudo nano /etc/ssh/sshd_config
```

**Find and change:**
```
PermitRootLogin no
```

**Restart SSH service:**
```bash
sudo systemctl restart ssh
```

**Note:** Ubuntu uses `ssh` service name, while CentOS/Rocky uses `sshd`.

---

## Part 2: Docker Installation

### Install Docker on Ubuntu 24.04

**Update package index and install prerequisites:**
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
```

**Add Docker's official GPG key:**
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**Set up the Docker repository:**
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**Install Docker Engine:**
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Add user to docker group:**
```bash
sudo usermod -aG docker $USER
```

**Log out and back in for group changes to take effect.**

---

### Verify Docker Installation

**Check Docker service status:**
```bash
systemctl status docker
```

**Check Docker version:**
```bash
docker version
```

---

## Part 3: Docker Basic Usage

### Docker Hello World

**Run the hello-world container:**
```bash
docker run hello-world
```

**What happened:**
When I ran `docker run hello-world`, the Docker client contacted the Docker daemon running in the background. The daemon checked locally for the hello-world image but didn't find it, so it automatically downloaded it from Docker Hub. Once downloaded, the daemon created a new container from that image and ran the program inside it, which printed the welcome message. The daemon then sent this output to my terminal. This demonstrates the basic Docker workflow: download an image, create a container, run it, and display the results.

---

### Docker Compose Installation

Docker Compose is included as a plugin with the Docker installation.

**Verify installation:**
```bash
docker compose version
```

---

### Hello SYS-265

**Run a custom message:**
```bash
docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"
```

**List downloaded images:**
```bash
docker images
```

---

### Understanding Containers vs Virtual Machines

**Check host system information:**
```bash
cat /etc/lsb-release
echo "Current Kernel is: $(uname -a)"
```

**Run Arch Linux container and check kernel:**
```bash
docker run -it archlinux /bin/uname -a
```

**Key observation:** The container uses the **same kernel** as the host system. Containers share the host's kernel, unlike virtual machines which have their own kernel. This is a fundamental difference between containerization and virtualization. The container has an Arch Linux userspace/filesystem, but it runs on Ubuntu's kernel, making containers lighter and faster than VMs.

---

### Docker Web Application

**Run a getting-started web application:**
```bash
docker run -d -P docker/getting-started
```

**Flags explained:**
- **`-d`** (detached mode): Runs the container in the background and prints the container ID
- **`-P`** (publish all): Publishes all exposed ports to random high ports on the host

**Check running containers:**
```bash
docker ps
```

**Configure firewall (Ubuntu uses ufw):**
```bash
sudo ufw allow 22/tcp
sudo ufw allow 32768/tcp  # Use the port shown in docker ps
sudo ufw enable
sudo ufw status
```

**Access from browser:**
```
http://docker01-sulaiman:32768
```

**Stop the container:**
```bash
docker ps  # Get container ID or name
docker stop <container_name_or_id>
```

---

## Part 4: Dockerized WordPress

### Create WordPress Directory
```bash
mkdir ~/wordpress
cd ~/wordpress
```

---

### Create docker-compose.yml File

**Create the file:**
```bash
nano docker-compose.yml
```

**Paste this content:**
```yaml
version: '3.8'

services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: Burhan258bb@
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: Burhan258bb@

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: Burhan258bb@
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data:
```

**Important notes about YAML:**
- Never use tabs - only spaces for indentation
- Indentation must be consistent (2 or 4 spaces)
- Be careful with colons and spacing
- Use right-click or Shift+Insert to paste into nano

**Save the file:** Ctrl+X, then Y, then Enter

---

### Start WordPress with Docker Compose
```bash
docker compose up -d
```

This command:
- Downloads MySQL 5.7 and WordPress latest images
- Creates a network for the containers to communicate
- Creates a persistent volume for the database
- Starts both containers in the background

**Verify containers are running:**
```bash
docker compose ps
```

---

### Configure Firewall
```bash
sudo ufw allow 8000/tcp
sudo ufw reload
```

---

### Access WordPress

**From browser on mgmt01:**
```
http://docker01-sulaiman:8000
```

**Complete WordPress installation:**
1. Select language (English)
2. Fill in site information:
   - **Site Title:** SYS265 Docker Lab - Sulaiman
   - **Username:** sulaiman
   - **Password:** (choose a strong password)
   - **Email:** your email address
3. Click "Install WordPress"
4. Log in and verify installation

---

## Part 5: Docker Commands Reference

### Basic Docker Commands

| Command | Description |
|---------|-------------|
| `docker run <image>` | Run a container from an image |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker images` | List downloaded images |
| `docker stop <container>` | Stop a running container |
| `docker start <container>` | Start a stopped container |
| `docker rm <container>` | Remove a container |
| `docker rmi <image>` | Remove an image |
| `docker logs <container>` | View container logs |
| `docker exec -it <container> <command>` | Execute command in running container |
| `docker version` | Show Docker version information |

---

### Important Docker Flags

| Flag | Description |
|------|-------------|
| `-d` | Detached mode - run container in background |
| `-P` | Publish all exposed ports to random host ports |
| `-p <host>:<container>` | Map specific port (e.g., `-p 8000:80`) |
| `-it` | Interactive terminal - run container with interactive shell |
| `--rm` | Automatically remove container when it stops |
| `--name <name>` | Assign a name to the container |
| `-v <host>:<container>` | Mount a volume |

---

### Docker Compose Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d` | Start services defined in docker-compose.yml in background |
| `docker compose down` | Stop and remove containers |
| `docker compose down -v` | Stop, remove containers AND volumes (deletes data) |
| `docker compose ps` | List containers in the compose project |
| `docker compose logs` | View logs from all services |
| `docker compose logs <service>` | View logs from specific service |
| `docker compose logs -f` | Follow logs in real-time |
| `docker compose restart` | Restart services |
| `docker compose stop` | Stop services without removing them |
| `docker compose start` | Start previously stopped services |

---

## Key Concepts Learned

### Containers vs Virtual Machines

**Containers:**
- Share the host operating system kernel
- Lighter weight and faster to start
- Use less resources (CPU, memory, disk)
- Provide process-level isolation
- Example: Arch Linux container running on Ubuntu kernel

**Virtual Machines:**
- Have their own complete operating system and kernel
- Heavier and slower to start
- Use more resources
- Provide hardware-level isolation
- Complete separation from host

### Docker Networking

Docker automatically configures **packet forwarding** on the host OS. Traffic destined for a host port is forwarded to the containerized application.

**Example:**
- Host port 8000 → Container port 80
- Browser connects to `docker01-sulaiman:8000`
- Docker forwards traffic to WordPress container on port 80

### Docker Volumes

Volumes provide persistent storage for containers. When a container is removed, volumes can persist the data.

**Example in docker-compose.yml:**
```yaml
volumes:
  - db_data:/var/lib/mysql
```

This ensures MySQL database data persists even if the container is recreated.

---

## Reflection

### What I Learned

1. **Ubuntu differs from CentOS/Rocky in key ways:**
   - Netplan vs network scripts
   - `sudo` group vs `wheel` group
   - `apt` vs `yum`/`dnf`
   - `ufw` vs `firewalld`

2. **Docker fundamentals:**
   - Images are templates, containers are running instances
   - Containers are ephemeral but volumes provide persistence
   - Container orchestration with docker-compose simplifies multi-container applications

3. **YAML configuration:**
   - Strict formatting requirements (spaces, no tabs)
   - Used extensively in modern DevOps tools
   - Proper indentation is critical

### Challenges Faced

1. **Database connection errors** - Required ensuring all environment variables matched exactly between the MySQL and WordPress services
2. **YAML formatting** - Required careful attention to spacing and indentation
3. **Understanding container networking** - Learning how Docker maps ports and creates networks between containers

### Practical Applications

**Docker is valuable for:**
- **Consistent environments** - Same configuration across development, testing, and production
- **Easy deployment** - Package applications with all dependencies
- **Scalability** - Quickly spin up multiple instances
- **Isolation** - Run multiple applications without conflicts
- **Portability** - Run anywhere Docker is installed
- **Microservices architecture** - Each service in its own container

**Real-world use cases:**
- Web application deployment (like WordPress)
- Development environments
- CI/CD pipelines
- Testing different software versions
- Running legacy applications

---
## Conclusion

This lab provided hands-on experience with Docker containerization on Ubuntu Linux. I learned how to configure Ubuntu systems, install and use Docker, understand the differences between containers and virtual machines, and deploy multi-container applications using Docker Compose. The skills gained are directly applicable to modern DevOps practices and cloud-native application deployment.