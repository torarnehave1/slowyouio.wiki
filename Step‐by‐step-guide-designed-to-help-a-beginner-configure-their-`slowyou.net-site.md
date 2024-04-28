Step-by-step guide designed to help a beginner configure their `slowyou.net` site to efficiently serve static files from a `public` directory and dynamically handle requests using a Node.js application via Nginx. This guide assumes you are using a Linux-based server with Nginx and Node.js installed.

### Step 1: Install Nginx and Node.js

**Nginx Installation**:
- Nginx is a powerful web server used for serving static files and as a reverse proxy. Install Nginx on Ubuntu with the following command:
  ```bash
  sudo apt update
  sudo apt install nginx
  ```
- After installation, start and enable Nginx to run on boot:
  ```bash
  sudo systemctl start nginx
  sudo systemctl enable nginx
  ```

**Node.js Installation**:
- Install Node.js using Node Version Manager (NVM) for easier management:
  ```bash
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
  source ~/.bashrc
  nvm install node
  ```

### Step 2: Set Up Your Node.js Application

- Ensure your Node.js application is placed in the appropriate directory. For this example, use `/var/www/html/slowyou.net`. Your application should have a `server.js` file (or another entry point) and a `public` subdirectory for static assets:
  ```bash
  mkdir -p /var/www/html/slowyou.net/public
  ```

### Step 3: Configure Nginx to Serve Static Files and Proxy Requests

- Open the Nginx configuration file for editing. This file will control how your domain responds to web traffic:
  ```bash
  sudo nano /etc/nginx/sites-available/slowyou.net
  ```

- Add the following configuration to the file:

  ```nginx
  server {
      listen 80;
      listen [::]:80;
      server_name slowyou.net www.slowyou.net;

      return 301 https://$host$request_uri;  # Redirect all HTTP to HTTPS
  }

  server {
      listen 443 ssl http2;
      listen [::]:443 ssl http2;
      server_name slowyou.net www.slowyou.net;

      ssl_certificate /etc/letsencrypt/live/slowyou.net/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/slowyou.net/privkey.pem;
      include /etc/letsencrypt/options-ssl-nginx.conf;
      ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

      root /var/www/html/slowyou.net;
      index index.html index.htm index.php;

      location / {
          try_files $uri $uri/ /public/$uri /public/$uri/ @nodejs;
      }

      location @nodejs {
          proxy_pass http://localhost:3000;
          include /etc/nginx/proxy_params;
      }

      location ~ /\.ht {
          deny all;
      }
  }
  ```

  **Explanation**:
  - **HTTP Server Block**: Redirects all HTTP traffic to HTTPS to ensure security.
  - **HTTPS Server Block**: Listens on port 443 and serves content over SSL.
  - **Root and Index**: Defines the root directory and default files to serve.
  - **Location /**: Tries to serve files directly from the public folder or passes the request to Node.js.
  - **@nodejs Location**: Acts as a reverse proxy for Node.js.
  - **Security**: Blocks access to `.htaccess` files.

- Enable your Nginx site configuration by linking it to the `sites-enabled` directory:
  ```bash
  sudo ln -s /etc/nginx/sites-available/slowyou.net /etc/nginx/sites-enabled/
  ```

### Step 4: Obtain an SSL Certificate

- Use Certbot to obtain an SSL certificate from Let's Encrypt:
  ```bash
  sudo apt install python3-certbot-nginx
  sudo certbot --nginx -d slowyou.net -d www.slowyou.net
  ```
- Follow the prompts to configure your SSL settings. Certbot will automatically adjust your Nginx configuration to use the obtained SSL certificate.

### Step 5: Test and Reload Nginx

- Check your Nginx configuration for errors:
  ```bash
  sudo nginx -t
  ```
- If the test is successful, reload Nginx to apply your changes:
  ```bash
  sudo systemctl reload nginx
  ```

### Step 6: Launch Your Node.js Application

- Start your Node.js application using PM2:
  ```bash
  cd /var/www/html/slowyou.net
  pm2 start server.js --name "slowyou-app"
  pm2 save
  ```
- This command starts your application and ensures it will restart automatically upon server reboots.

### Conclusion



You now have a fully configured Nginx server to serve static files efficiently and securely proxy requests to a Node.js application. This setup enhances performance, improves security, and ensures your application can handle both static and dynamic content effectively.