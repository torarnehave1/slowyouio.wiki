Here is a Markdown formatted summary of the commands used on a Linux server, organized by functionality:

```markdown
# Linux Server Command Summary

## System Installation and Updates

### Package Management
- **Install and update packages**: 
  - `sudo apt install nginx`
  - `sudo apt update`
  - `sudo apt upgrade`
  - `sudo apt-get install nodejs -y`
  - `sudo apt-get install certbot python3-certbot-nginx`
  - `sudo apt-get install mongodb-org`
  - `sudo apt-get install gnupg`

### System Operations
- **System reboot and service management**: 
  - `sudo restart`
  - `sudo reboot`
  - `sudo systemctl restart nginx`
  - `sudo systemctl reload nginx`
  - `sudo systemctl status nginx`
  - `sudo systemctl restart cron`
  - `sudo systemctl reload cron`

## File and Directory Management

### Navigation and Listing
- **Navigate and list directory contents**: 
  - `cd ..`, `cd /var/www/`, `cd nginx`, `cd sites-available`, `cd CSSFramework`, `cd /opt/scripts/`
  - `ls`, `dir`

### File Editing and Removal
- **Modify and remove files and directories**: 
  - `sudo nano sites-available/default`
  - `vim default`
  - `rm index.html`, `sudo rm -r public`, `sudo rm -r node_modules`, `sudo rm -r CSSFramework`
  - `mkdir scripts`, `mkdir slowyouio`
  - `del histories.text`, `rm -r histories.txt`

## Networking and Security

### SSL and Security
- **Manage SSL certificates with Certbot**: 
  - `sudo certbot --nginx`
  - `sudo certbot --nginx -v`
  - `sudo certbot --expand -d slowyou.io -d www.slowyou.io -d maiken.slowyou.io`

### DNS and Domain Management
- **Domain name system operations**: 
  - `dig +noall +answer maiken.slowyou.io A`
  - `nslookup -type=A maiken.slowyou.io`

## Development and Deployment

### Git and Version Control
- **Manage application versions with Git**: 
  - `git pull`
  - `git clone https://github.com/torarnehave1/Myfirstwebsite`
  - `git clone https://github.com/torarnehave1/site2`

### Node.js and PM2
- **Node.js setup and process management with PM2**: 
  - `npm install -g npm@latest`, `sudo npm install pm2@latest -g`
  - `pm2 start server.js --name "my-site2"`, `pm2 stop my-site2`, `pm2 list`

## Script Execution

### Custom Scripts
- **Execute custom scripts for automation and setup**: 
  - `sudo /opt/scripts/script.sh`
  - `sudo chmod +x /opt/scripts/script.sh`

## System Logging and Monitoring

### Log Management
- **Monitor and manage system logs**: 
  - `sudo tail -n 20 /var/log/syslog`
  - `history >> histories.txt`, `history >> var/histories/histories.txt`
```

This summary provides a structured overview of common Linux commands related to system maintenance, file management, security, development, and logging. Each section highlights a different aspect of server management, helping to understand the purpose and usage of each command within the server's operational context.