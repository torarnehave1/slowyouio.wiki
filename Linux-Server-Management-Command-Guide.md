Here's a Markdown-formatted summary organized by the functionality of the Linux server commands that you can copy and paste into your GitHub wiki:

```markdown
# Linux Server Command Summary

## Package Management

### Installation and Updates
- Install nginx and other packages: `sudo apt install nginx`, `sudo apt install certbot python3-certbot-nginx`, `sudo apt install mongodb-org`
- Update package lists and upgrade packages: `sudo apt update`, `sudo apt upgrade`, `apt upgrade`

### Node.js and npm
- Install Node.js and npm: `curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -`, `apt-get install nodejs -y`, `sudo npm install -g npm@latest`, `sudo npm install pm2@latest -g`

## Navigation and File Management

### Directory Navigation
- Change directories: `cd ..`, `cd etc`, `cd nginx`, `cd var`, `cd www`, `cd html`, `cd slowyouio`
- List directory contents: `ls`, `dir`

### File Editing and Removal
- Edit files with nano or vim: `sudo nano sites-available/default`, `vim default`
- Remove files and directories: `rm index.html`, `sudo rm -r node_modules`, `sudo rm -r public`, `sudo rm -r CSSFramework`

## System Status and Management

### Nginx and System Services
- Check and manage the status of nginx: `sudo systemctl status nginx`, `sudo systemctl restart nginx`, `sudo systemctl reload nginx`
- Manage other services: `sudo systemctl status cron`, `sudo systemctl restart cron`

### Log Files
- View syslog: `sudo tail -n 20 /var/log/syslog`

## Version Control

### Git Operations
- Clone repositories and pull updates: `git clone https://github.com/torarnehave1/Myfirstwebsite`, `git pull`

## Security and Certificates

### Secure Certificates
- Manage SSL certificates with Certbot: `sudo certbot --nginx`, `sudo certbot --expand -d slowyou.io -d www.slowyou.io`

## Script Execution

### Running Scripts
- Execute custom scripts: `sudo /opt/scripts/script.sh`

## Database Management

### MongoDB
- Install MongoDB: `wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -`, `echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-archive-keyring.gpg] http://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`

```

This summary should help provide a quick reference to the various Linux commands used for managing packages, navigating and managing files, handling system services, managing version control, and handling databases and security on a server.