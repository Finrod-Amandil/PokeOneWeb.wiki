# Infrastructure Overview
![Infrastructure_Diagram drawio](https://user-images.githubusercontent.com/61281321/169212108-f5d2ce6c-73a1-4e8d-9e73-c12acfb771ee.png)
Die Webseiten für Dev-, Stage- und Produktivumgebung werden alle auf dem gleichen virtuellen Server betrieben. Es wird ein Apache HTTP Server verwendet, für welchen eine Konfiguration mit mehreren Vhosts aufgebaut wurde um die verschiedenen Deployment-Environments abzubilden.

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

### Configure PokeOneWeb.Api Service

#### /etc/systemd/system/p1backend.service

```
[Unit]
Description=PokeOneWeb.Api

[Service]
WorkingDirectory=/opt/PokeOneWeb.Api
ExecStart=/opt/PokeOneWeb.Api/PokeOneWeb.WebApi
Restart=always
# Restart service after 10 seconds if the dotnet service crashes:
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=p1backend
User=p1backend
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false
EnvironmentFile=/etc/PokeOneWeb.Api/.env

[Install]
WantedBy=multi-user.target
```

#### /etc/PokeOneWeb.Api/.env

**NOTE:** _This file contains sensitive data -> access permissions should be correctly set, e.g. 400_

```
ConnectionStrings__DefaultConnection=Data Source=localhost,1433;Database=PokeOneWeb;MultipleActiveResultSets=true;User Id=p1backend;Password=xxxx;
ConnectionStrings__ReadModelConnection=Data Source=localhost,1433;Database=PokeOneWebReadModel;MultipleActiveResultSets=true;User Id=p1backend;Password=xxxx;
```

#### Enable and start service

```
sudo useradd -r -s /sbin/nologin p1backend
sudo systemctl enable p1backend
sudo systemctl start p1backend
sudo systemctl status p1backend
```
