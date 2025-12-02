# Essential Command Scripts

This repository contains essential bash scripts for common system administration and setup tasks.

## Scripts Overview

### 1. `add_user.txt` - Create Sudo User Script
A bash script to create a new user with sudo privileges and passwordless sudo access.

**Usage:**
```bash
sudo ./add_user.txt
```

**Features:**
- Creates a new user with bash shell
- Adds user to sudo group
- Configures passwordless sudo access
- Sets up user home directory

**Configuration:**
Before running, edit the script and set:
- `USERNAME` - The username to create
- `PASSWORD` - The password for the new user

**Note:** This script must be run as root.

---

### 2. `docker_sh.txt` - Docker & Nginx Installation Script
A comprehensive script to install Docker Engine, Docker Compose, and Nginx on Ubuntu/Debian systems.

**Usage:**
```bash
chmod +x docker_sh.txt
./docker_sh.txt
```

**Features:**
- Installs Docker Engine and Docker Compose plugin
- Adds current user to docker group
- Installs and enables Nginx
- Updates system packages
- Enables Docker and Nginx services

**Post-Installation:**
You may need to logout and login again for the Docker group membership to take effect.

---

### 3. `vitess.txt` - Vitess Installation & Setup Script
A complete setup script for installing and configuring Vitess (a database clustering system for MySQL).

**Usage:**
```bash
chmod +x vitess.txt
./vitess.txt
```

**Features:**
- Detects OS type (Debian/Ubuntu or RHEL/CentOS)
- Installs MySQL, etcd, and required dependencies
- Installs Node.js via NVM (version 22)
- Installs Vitess (v22.0)
- Configures Vitess environment
- Sets up example cluster
- Builds vtadmin-web interface
- Initializes local Vitess cluster

**Configuration:**
Before running, edit the script and set:
- `SERVER_IP` - Your server IP address (default: localhost)

**Access Points:**
- Vitess Admin UI: `http://SERVER_IP:14201`
- Vitess binaries are added to PATH

**Requirements:**
- Root or sudo access
- Internet connection
- Supported OS: Debian/Ubuntu or RHEL/CentOS

---

## General Usage

1. **Make scripts executable:**
   ```bash
   chmod +x *.txt
   ```

2. **Review and configure** each script before running

3. **Run with appropriate permissions** (some require sudo)

## Notes

- All scripts use `set -e` to exit on errors
- Scripts are designed for production use but should be tested first
- Always review scripts before executing them on production systems
- Some scripts modify system configurations - use with caution

## Security Warning

⚠️ **IMPORTANT**: Before using these scripts, especially in a public repository:

1. **Change all placeholder values** in the scripts:
   - `add_user.txt`: Replace `USERNAME="username"` and `PASSWORD="password"` with actual values
   - `vitess.txt`: Replace `SERVER_IP="localhost"` with your actual server IP if needed

2. **Never commit real credentials** to version control

3. **Review all scripts** before execution to ensure no sensitive data is exposed

4. **Use environment variables or secure vaults** for production deployments instead of hardcoding values

The default values in these scripts are placeholders only and should never be used in production environments.

## License

These scripts are provided as-is for convenience. Use at your own risk.

