
### Docker installation
```bash
# Add Docker's official GPG key:
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
### Install docker packages
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
### Deploy Application
```bash
# create destination installation dir
cd ~
mkdir travel-app
cd travel-app
# create a new docker-compose.yml file
nano docker-compose.yml
```

```yaml
# insert the following content to the docker-compose file:
# This docker-compose deploys our whole application stack  
services:  
  postgres:  
    image: postgres:16  
    container_name: postgres_db  
    environment:  
      POSTGRES_USER: myuser  
      POSTGRES_PASSWORD: mypassword  
      POSTGRES_DB: mydatabase  
    ports:  
      - "5432:5432"  
    volumes:  
      - postgres_data:/var/lib/postgresql/data  
    healthcheck:  
      test: [ "CMD-SHELL", "pg_isready -U myuser -d mydatabase" ]  
      interval: 5s  
      timeout: 5s  
      retries: 20  
    restart: unless-stopped  
  backend:  
    image: ghcr.io/leotschritter/cad-backend:latest  
    container_name: backend  
    ports:  
      - "8080:8080"  
    depends_on:  
      postgres:  
        condition: service_healthy # waits for pg to be ready (not just started)  
    environment:  
      QUARKUS_DATASOURCE_JDBC_URL: "jdbc:postgresql://postgres:5432/mydatabase"  
    restart: unless-stopped  
  frontend:  
    image: ghcr.io/leotschritter/cad-frontend:latest  
    container_name: frontend  
    ports:  
      - "5173:8080"  
    restart: unless-stopped  
  
volumes:  
  postgres_data:
```

```bash
# to save and exit nano press CTRL+X and accept with Y + Enter
# Authenticate on our GitHub registry:
echo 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 | docker login ghcr.io/leotschritter/backend -u leotschritter --password-stdin
# Deploy the application stack
sudo docker compose up -d
```
### Reverse Proxy Config with Nginx
```bash
# install nginx
sudo apt install nginx -y
# setup nginx config
sudo nano /etc/nginx/sites-available/travel-app-bermuda.duckdns.org
```

```yaml
# add the following to the config file:
server {
  listen 80;
  listen [::]:80;

  server_name travel-app-bermuda.duckdns.org;

  location / {
    proxy_pass http://localhost:5173;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

```bash
# close nano again like before (CTRL+Y and then approve with 'Y' + Enter)
# check syntax
sudo nginx -t
# enable service config
sudo ln -s /etc/nginx/sites-available/travel-app-bermuda.duckdns.org /etc/nginx/sites-enabled
# restart nginx to activate config
sudo service nginx restart
```
## Allow HTTP/HTTPS in firewall on GCloud

Go To Compute Engine/VM instances
<img width="1080" alt="Pasted image 20251009150104" src="https://github.com/user-attachments/assets/b8c1b6c3-c7cc-4700-9076-01f73c1ae6e3" />

Change Firewall rules here

<img width="1080" alt="Pasted image 20251009145816" src="https://github.com/user-attachments/assets/7059309e-2462-428a-9794-2937c5224b21" />
<img width="1080" alt="Pasted image 20251009145859" src="https://github.com/user-attachments/assets/44c5e41c-1578-4ac8-8da8-64025a27365f" />
<img width="1080" alt="Pasted image 20251009145936" src="https://github.com/user-attachments/assets/b20a626b-aa4d-4975-9aa7-9eb296190288" />

### SSL Setup

Certbot installation

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

NGINX config
```yaml
#Config for nginx 
server {
    listen 443 ssl; # managed by Certbot
    server_name travel-app-bm.duckdns.org;
    ssl_certificate /etc/letsencrypt/live/travel-app-bm.duckdns.org/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/travel-app-bm.duckdns.org/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


  location / {
    proxy_pass http://localhost:5173;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  location /api/ {
    rewrite ^/api/(.*)$ /$1 break;
    proxy_pass http://localhost:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }


}

server {
    if ($host = travel-app-bm.duckdns.org) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


  listen 80;
  server_name travel-app-bm.duckdns.org;
    return 404; # managed by Certbot
}

```


```bash
sudo ln -s /etc/nginx/sites-available/travel-app-bm.duckdns.org /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```


### docker-compose setup

```yaml
# This docker-compose deploys our whole application stack
services:
  postgres:
    image: postgres:16
    container_name: postgres_db
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
      POSTGRES_DB: mydatabase
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U myuser -d mydatabase" ]
      interval: 5s
      timeout: 5s
      retries: 20
    restart: unless-stopped
  backend:
    image: ghcr.io/leotschritter/cad-backend:latest
    container_name: backend
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy # waits for pg to be ready (not just started)
    environment:
      QUARKUS_DATASOURCE_JDBC_URL: "jdbc:postgresql://postgres:5432/mydatabase"
    restart: unless-stopped
  frontend:
    image: ghcr.io/leotschritter/cad-frontend:latest
    container_name: frontend
    ports:
      - "5173:5173"
    restart: unless-stopped

volumes:
  postgres_data:
```
### Setup Frontend

vite.config.ts -> add Server configuration to make container reachable from outsite

```typescript
server: {  
  host: '0.0.0.0',  
  port: 5173,  
}
```

change Vite Base Url to open url 
```.env
VITE_API_BASE_URL=https://travel-app-bm.duckdns.org/api
```

### Activate SSL

```bash
sudo certbot --nginx -d travel-app-bm.duckdns.org
```

### Set public SSH Key in GCloud VM for third party SSH clients

(This was also a requirement for our deployment workflow because it accesses the machine via ssh)

1. generate a public/private key pair
2. copy the public key into the vm instance properties:

<img width="1080" alt="image" src="https://github.com/user-attachments/assets/308b025c-87ea-4062-b01d-83b6f82421d2" />
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/391bd231-f8b7-496f-bed2-23453be7e4c2" />
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/f5a6d02e-d710-4e01-a896-fe521e868063" />

### Set up GitHub Repository Secrets

Set them up here:

<img width="1080" alt="image" src="https://github.com/user-attachments/assets/ac72bbd4-39b0-4042-8c88-7a76ef09afa8" />

The secrets have the following usages:

| Secret          | Description                                                                         |
|-----------------|-------------------------------------------------------------------------------------|
| `GHCR_TOKEN`    | contains the GitHub personal access token for authentication in the GitHub registry |
| `GHCR_USERNAME` | contains the user who owns the personal access token                                |
| `VM_HOST`       | the hostname of the virtual machine where the application is deployed               |
| `VM_USER`       | the user to access the virtual machine where the application is deployed            |
| `VM_SSH_KEY`    | the SSH private key to access the virtual machine where the application is deployed |
