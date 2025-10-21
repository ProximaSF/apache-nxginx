# Setting up HTTPS on EC2 with Amazon Linux 2 for Node.js & automatically Run Server

This guide walks through the process of setting up HTTPS on an Amazon EC2 instance running Amazon Linux 2, with a specific focus on configuring it to work with a Node.js application running on port 3000.

## Requirements

- An EC2 instance running Amazon Linux 2
- A registered domain name pointing to EC2 instance public IP address
- A Node.js application running on port 3000

## Step 1: Connect to EC2 Instance

```bash
ssh -i your-key.pem ec2-user@your-instance-ip
```

## Step 2: Update System

```bash
sudo yum update -y
```

## Step 3: Install Apache Web Server

```bash
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

## Step 4: Install SSL Module for Apache

```bash
sudo yum install mod_ssl -y
```

## Step 5: Create a Virtual Host Configuration for Your Domain

Create a configuration file for your domain:

```bash
sudo nano /etc/httpd/conf.d/your-domain.conf
```

Add the following configuration (replace with your domain):

```apache
<VirtualHost *:80>
    ServerName jportfolio.me
    ServerAlias www.jportfolio.me
    DocumentRoot /var/www/html
    
    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog /var/log/httpd/jportfolio.me-error.log
    CustomLog /var/log/httpd/jportfolio.me-access.log combined
</VirtualHost>
```

Save and exit (Ctrl+O, Enter, Ctrl+X)

## Step 6: Install Certbot for Let's Encrypt

```bash
sudo amazon-linux-extras install epel -y
sudo yum install certbot python2-certbot-apache -y
```

## Step 7: Obtain an SSL Certificate

```bash
sudo certbot --apache -d jportfolio.me -d www.jportfolio.me
```

Follow the prompts to complete the certificate setup.

## Step 8: Configure HTTPS to Work with Your Node.js Application

Edit the SSL configuration file created by Certbot:

```bash
sudo nano /etc/httpd/conf.d/jportfolio.me-le-ssl.conf
```

Update or ensure the configuration looks like this:

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName jportfolio.me
    ServerAlias www.jportfolio.me
    DocumentRoot /var/www/html
    
    # Proxy configuration for Node.js
    ProxyRequests Off
    ProxyPreserveHost On
    ProxyPass / http://localhost:3000/
    ProxyPassReverse / http://localhost:3000/
    
    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog /var/log/httpd/jportfolio.me-error.log
    CustomLog /var/log/httpd/jportfolio.me-access.log combined
    
    Include /etc/letsencrypt/options-ssl-apache.conf
    SSLCertificateFile /etc/letsencrypt/live/jportfolio.me/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/jportfolio.me/privkey.pem
</VirtualHost>
</IfModule>
```

## Step 9: Configure HTTP to HTTPS Redirect

Edit your HTTP virtual host configuration:

```bash
sudo nano /etc/httpd/conf.d/jportfolio.me.conf
```

Update it to include a redirect:

```apache
<VirtualHost *:80>
    ServerName jportfolio.me
    ServerAlias www.jportfolio.me
    Redirect permanent / https://jportfolio.me/
</VirtualHost>
```

## Step 10: Test and Apply the Configuration

Check for syntax errors:

```bash
sudo apachectl configtest
```

If everything looks good, restart Apache:

```bash
sudo systemctl restart httpd
```

## Step 11: Set Up Auto-Renewal for SSL Certificate

Add a cron job to automatically renew your certificate:

```bash
echo "0 0,12 * * * root python -c 'import random; import time; time.sleep(random.random() * 3600)' && certbot renew -q" | sudo tee -a /etc/crontab > /dev/null
```

## Step 12: Ensure Node.js Application is Running

Make sure your Node.js application is running on port 3000. Consider using a process manager like PM2 to keep it running:

```bash
# Install PM2
npm install -g pm2

# Start your application with PM2
pm2 start server.js

# Configure PM2 to start on boot
pm2 startup
pm2 save
```

## Verification

Your setup is complete when:

1. Your website is accessible via HTTPS (https://jportfolio.me)
2. HTTP requests are automatically redirected to HTTPS
3. Your Node.js application content is being served

## Troubleshooting

If you encounter issues:

1. Check Apache error logs:

   ```bash
   sudo tail -f /var/log/httpd/error_log
   ```

2. Check your application-specific error logs:

   ```bash
   sudo tail -f /var/log/httpd/jportfolio.me-error.log
   ```

3. Verify your Node.js application is running:

   ```bash
   curl http://localhost:3000
   ```

4. Check AWS security groups to ensure ports 80 and 443 are open



## Stop Server

```bash
# Stop a specific application
pm2 stop server    # if server is the name of your app

# Or if you don't know the name, list all apps first
pm2 list
pm2 stop app_name_or_id

# To stop all applications
pm2 stop all
```



- If you want to completely remove the application from PM2:

```bash
pm2 delete app_name_or_id
# Or
pm2 delete all
```



- If you want to stop the Apache server (which handles your HTTPS):

```bash
sudo systemctl stop httpd
```