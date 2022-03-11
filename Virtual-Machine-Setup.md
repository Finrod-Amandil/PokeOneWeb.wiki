# Virtual Machine Setup

### Installation and configuration
```shell
# Passwort ändern von Linuxuser
passwd

# Update Packages
sudo apt update
sudo apt upgrade -y

# Install nettools
sudo apt install net-tools

# Install apache2 webserver
sudo apt install apache2
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_html
sudo a2enmod proxy_http 

# Install certbot (for Let's Encrypt certificates)
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Request SSL-Certificates
sudo certbot --apache

# Install SQL-Server
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
sudo add-apt-repository "$(wget -qO- https://packages.microsoft.com/config/ubuntu/20.04/mssql-server-2019.list)"

sudo apt-get update
sudo apt-get install -y mssql-server

# Configure SQL-Server
sudo /opt/mssql/bin/mssql-conf setup

# Install dotnet runtime
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y aspnetcore-runtime-6.0
```

### Configure apache2
```
<VirtualHost *:443>
        ...
        <Directory "/opt/PokeOneWeb.WebApp">
            RewriteEngine On
            RewriteBase /
            RewriteRule ^index\.html$ - [L]
            RewriteCond %{REQUEST_FILENAME} !-f
            RewriteCond %{REQUEST_FILENAME} !-d
            RewriteRule . /index.html [L]
            Options Indexes FollowSymLinks
            AllowOverride None
            Require all granted
         </Directory>

         ProxyRequests Off
         <Proxy *>
              Order deny,allow
              Allow from all
         </Proxy>
         ProxyPass /api http://127.0.0.1:5000/api
         ProxyPassReverse /api http://127.0.0.1:5000/api
         ...
</VirtualHost>
```