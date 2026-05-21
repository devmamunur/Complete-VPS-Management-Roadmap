# 🚀 Complete VPS Management Roadmap - From Zero to Production

> A comprehensive guide to manage VPS hosting from initial setup to Dockerized multi-domain deployments

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Phase 1: Linux Fundamentals](#phase-1-linux-fundamentals)
3. [Phase 2: VPS Initial Setup & Security](#phase-2-vps-initial-setup--security)
4. [Phase 3: Docker Fundamentals](#phase-3-docker-fundamentals)
5. [Phase 4: Docker Compose & Multi-Container Apps](#phase-4-docker-compose--multi-container-apps)
6. [Phase 5: Web Server & Reverse Proxy](#phase-5-web-server--reverse-proxy)
7. [Phase 6: Multi-Domain & SSL Setup](#phase-6-multi-domain--ssl-setup)
8. [Phase 7: CI/CD & Automation](#phase-7-cicd--automation)
9. [Phase 8: Monitoring & Maintenance](#phase-8-monitoring--maintenance)
10. [Bonus Resources](#bonus-resources)

---

## Prerequisites

### What You Need:
- A computer with internet connection
- Basic command line knowledge (helpful but not required)
- A VPS provider account (DigitalOcean, AWS, Vultr, Linode, Hetzner)
- A domain name (optional for learning, required for production)
- Text editor (VS Code recommended)

### Estimated Time:
- **Total Learning Time:** 40-60 hours
- **Practice Time:** 20-30 hours
- **Complete Roadmap:** 2-3 months (learning + practice)

---

## Phase 1: Linux Fundamentals

### 📚 Topics to Learn:
- [ ] Linux file system structure
- [ ] Basic commands (cd, ls, mkdir, rm, cp, mv)
- [ ] File permissions and ownership (chmod, chown)
- [ ] Text editors (nano, vim)
- [ ] Package management (apt, apt-get)
- [ ] Process management (ps, top, kill)
- [ ] User management
- [ ] Environment variables

### 🎓 Learning Resources:

**Video Courses:**
- [Linux for Beginners - freeCodeCamp (5 hours)](https://www.youtube.com/watch?v=sWbUDq4S6Y8)
- [Linux Crash Course - Traversy Media (1.5 hours)](https://www.youtube.com/watch?v=ROjZy1WbCIA)
- [Linux Tutorial for Beginners - ProgrammingKnowledge](https://www.youtube.com/playlist?list=PLS1QulWo1RIb9WVQGJ_vh-RQusbZgO_As)

**Written Guides:**
- [The Linux Command Line for Beginners - Ubuntu](https://ubuntu.com/tutorials/command-line-for-beginners)
- [Learn Linux Basics - DigitalOcean](https://www.digitalocean.com/community/tutorial_series/getting-started-with-linux)

### ✅ Practice Tasks:
```bash
# Create directory structure
mkdir -p ~/projects/website/{html,css,js}

# Navigate and create files
cd ~/projects/website
touch index.html style.css script.js

# Change permissions
chmod 755 index.html

# Check disk space
df -h

# Check system resources
top
htop  # if installed
```

---

## Phase 2: VPS Initial Setup & Security

### 📚 Topics to Learn:
- [ ] SSH key generation and setup
- [ ] Connecting to VPS via SSH
- [ ] Creating non-root user with sudo privileges
- [ ] Disabling root login
- [ ] Configuring SSH for security
- [ ] Setting up firewall (UFW)
- [ ] Fail2ban installation
- [ ] System updates and upgrades
- [ ] Timezone configuration

### 🎓 Learning Resources:

**Video Courses:**
- [DigitalOcean Tutorial for Beginners - Bizanosa](https://youtu.be/JSXsb6czs6M)
- [VPS Setup Guide - NetworkChuck (Security Focus)](https://www.youtube.com/watch?v=ZsjK4VDopiE)

**Written Guides:**
- [Initial Server Setup with Ubuntu - DigitalOcean](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-22-04)
- [How To Set Up SSH Keys - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-22-04)
- [UFW Essentials - DigitalOcean](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands)

### ✅ Practice Tasks:

**1. Generate SSH Keys (Local Machine):**
```bash
# Generate SSH key pair
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy public key to VPS
ssh-copy-id username@your_vps_ip
```

**2. Initial VPS Configuration:**
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Create new user
sudo adduser deployuser
sudo usermod -aG sudo deployuser

# Switch to new user
su - deployuser
```

**3. SSH Security Configuration:**
```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Change these settings:
# PermitRootLogin no
# PasswordAuthentication no
# PubkeyAuthentication yes
# Port 2222  # Optional: Change default port

# Restart SSH
sudo systemctl restart sshd
```

**4. Setup Firewall:**
```bash
# Enable UFW
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp  # SSH (if you changed port)
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw enable
sudo ufw status
```

**5. Install Fail2ban:**
```bash
# Install fail2ban
sudo apt install fail2ban -y

# Configure fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

---

## Phase 3: Docker Fundamentals

### 📚 Topics to Learn:
- [ ] What is Docker and containerization
- [ ] Docker architecture (images, containers, volumes)
- [ ] Docker Hub and registries
- [ ] Docker commands (run, ps, stop, rm, images, rmi)
- [ ] Creating Dockerfile
- [ ] Building custom images
- [ ] Docker volumes and data persistence
- [ ] Docker networking basics
- [ ] Container logs and debugging

### 🎓 Learning Resources:

**Video Courses (Choose One):**
- [Docker Tutorial for Beginners - TechWorld with Nana (3 hours)](https://www.youtube.com/watch?v=3c-iBn73dDE) ⭐ **HIGHLY RECOMMENDED**
- [Docker Crash Course - Traversy Media (1 hour)](https://www.youtube.com/watch?v=31ieHmcTUOk)
- [Learn Docker in 7 Easy Steps - Fireship (8 minutes quick overview)](https://www.youtube.com/watch?v=gAkwW2tuIqE)
- [Docker Full Course - Edureka (4.5 hours)](https://www.youtube.com/watch?v=3c-iBn73dDE)

**Interactive Learning:**
- [Docker for Beginners - KodeKloud (Free)](https://kodekloud.com/courses/docker-for-the-absolute-beginner/)
- [Play with Docker - Online Playground](https://labs.play-with-docker.com/)

**Written Guides:**
- [Get Started with Docker - Official Docs](https://docs.docker.com/get-started/)
- [Docker Tutorial - DigitalOcean](https://www.digitalocean.com/community/tutorial_collections/how-to-install-and-use-docker)

### ✅ Practice Tasks:

**1. Install Docker on VPS:**
```bash
# Remove old versions (if any)
sudo apt remove docker docker-engine docker.io containerd runc

# Install dependencies
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release -y

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Verify installation
docker --version
docker run hello-world
```

**2. Essential Docker Commands:**
```bash
# Pull an image
docker pull nginx
docker pull node:18

# List images
docker images

# Run a container
docker run -d --name my-nginx -p 8080:80 nginx

# List running containers
docker ps

# List all containers
docker ps -a

# Stop container
docker stop my-nginx

# Start container
docker start my-nginx

# Remove container
docker rm my-nginx

# Remove image
docker rmi nginx

# View logs
docker logs my-nginx
docker logs -f my-nginx  # Follow logs

# Execute command in container
docker exec -it my-nginx bash

# View container stats
docker stats
```

**3. Create Your First Dockerfile:**
```dockerfile
# Create a project directory
mkdir ~/my-first-app
cd ~/my-first-app

# Create index.html
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>My First Docker App</title>
</head>
<body>
    <h1>Hello from Docker!</h1>
    <p>This is my first containerized application.</p>
</body>
</html>
EOF

# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
EOF

# Build image
docker build -t my-first-app:1.0 .

# Run container
docker run -d --name my-app -p 8080:80 my-first-app:1.0

# Test it
curl http://localhost:8080
```

**4. Docker Volumes Practice:**
```bash
# Create a volume
docker volume create my-data

# Run container with volume
docker run -d --name my-db \
  -v my-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secretpass \
  mysql:8.0

# List volumes
docker volume ls

# Inspect volume
docker volume inspect my-data
```

---

## Phase 4: Docker Compose & Multi-Container Apps

### 📚 Topics to Learn:
- [ ] What is Docker Compose
- [ ] YAML syntax basics
- [ ] Writing docker-compose.yml files
- [ ] Services, networks, and volumes in Compose
- [ ] Environment variables in Compose
- [ ] Docker Compose commands
- [ ] Multi-container application architecture
- [ ] Container dependencies and startup order

### 🎓 Learning Resources:

**Video Courses:**
- [Docker Compose Tutorial - TechWorld with Nana (1 hour)](https://www.youtube.com/watch?v=SXwC9fSwct8) ⭐ **HIGHLY RECOMMENDED**
- [Docker Compose Tutorial - NetworkChuck (30 minutes)](https://www.youtube.com/watch?v=DM65_JyGxCo)

**Written Guides:**
- [Docker Compose Overview - Official Docs](https://docs.docker.com/compose/)
- [Docker Compose Tutorial - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-22-04)

### ✅ Practice Tasks:

**1. Install Docker Compose:**
```bash
# Docker Compose is included with Docker installation
# Verify
docker compose version
```

**2. Simple WordPress + MySQL Stack:**
```yaml
# Create project directory
mkdir ~/wordpress-docker
cd ~/wordpress-docker

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  db:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    networks:
      - wp-network

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8080:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    networks:
      - wp-network

volumes:
  db_data:
  wp_data:

networks:
  wp-network:
    driver: bridge
EOF

# Start services
docker compose up -d

# View logs
docker compose logs -f

# Stop services
docker compose down

# Remove everything including volumes
docker compose down -v
```

**3. Node.js + MongoDB + Redis Stack:**
```yaml
# Create project directory
mkdir ~/node-app
cd ~/node-app

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  app:
    image: node:18-alpine
    working_dir: /app
    volumes:
      - ./app:/app
    ports:
      - "3000:3000"
    environment:
      - MONGODB_URI=mongodb://mongo:27017/myapp
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - mongo
      - redis
    command: sh -c "npm install && npm start"
    networks:
      - app-network

  mongo:
    image: mongo:6
    volumes:
      - mongo_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: secretpass
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    networks:
      - app-network

volumes:
  mongo_data:

networks:
  app-network:
    driver: bridge
EOF
```

**4. Essential Docker Compose Commands:**
```bash
# Start services
docker compose up -d

# View running services
docker compose ps

# View logs
docker compose logs
docker compose logs -f service_name

# Stop services
docker compose stop

# Start stopped services
docker compose start

# Restart services
docker compose restart

# Remove services
docker compose down

# Remove with volumes
docker compose down -v

# Build images
docker compose build

# Pull images
docker compose pull

# Execute command in service
docker compose exec service_name sh
```

---

## Phase 5: Web Server & Reverse Proxy

### 📚 Topics to Learn:
- [ ] What is a web server
- [ ] Nginx basics and configuration
- [ ] Virtual hosts / Server blocks
- [ ] Reverse proxy concept
- [ ] Load balancing basics
- [ ] Nginx as reverse proxy for Docker
- [ ] Proxy headers and settings
- [ ] Static file serving

### 🎓 Learning Resources:

**Video Courses:**
- [Nginx Crash Course - Traversy Media (1 hour)](https://www.youtube.com/watch?v=7VAI73roXaY)
- [Nginx Fundamentals - Amigoscode (45 minutes)](https://www.youtube.com/watch?v=hcw-NjOh8r0)

**Written Guides:**
- [How To Install Nginx on Ubuntu - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04)
- [Understanding Nginx Server and Location Block - DigitalOcean](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms)

### ✅ Practice Tasks:

**1. Install Nginx:**
```bash
# Install Nginx
sudo apt update
sudo apt install nginx -y

# Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Check status
sudo systemctl status nginx

# Allow through firewall
sudo ufw allow 'Nginx Full'

# Test - visit http://your_vps_ip
```

**2. Basic Nginx Configuration:**
```nginx
# Create a simple site configuration
sudo nano /etc/nginx/sites-available/myapp

# Add this configuration:
server {
    listen 80;
    server_name myapp.example.com;

    location / {
        root /var/www/myapp;
        index index.html;
        try_files $uri $uri/ =404;
    }
}

# Create document root
sudo mkdir -p /var/www/myapp

# Create index.html
sudo nano /var/www/myapp/index.html
# Add simple HTML content

# Enable site
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

**3. Nginx as Reverse Proxy for Docker:**
```nginx
# Configuration for proxying to Docker container
sudo nano /etc/nginx/sites-available/docker-app

# Add:
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Enable and reload
sudo ln -s /etc/nginx/sites-available/docker-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## Phase 6: Multi-Domain & SSL Setup

### 📚 Topics to Learn:
- [ ] DNS basics and A records
- [ ] Nginx virtual hosts for multiple domains
- [ ] SSL/TLS certificates
- [ ] Let's Encrypt and Certbot
- [ ] Automatic SSL renewal
- [ ] Nginx SSL configuration
- [ ] HTTP to HTTPS redirect
- [ ] Docker networks for isolation
- [ ] nginx-proxy for automatic configuration

### 🎓 Learning Resources:

**Video Courses:**
- [Let's Encrypt SSL Tutorial - NetworkChuck (15 minutes)](https://www.youtube.com/watch?v=GC5ESH2RCiE)
- [Multiple Websites on One Server - Wolfgang's Channel (20 minutes)](https://www.youtube.com/watch?v=1nU0mmF0nkQ)

**Written Guides:**
- [How To Secure Nginx with Let's Encrypt - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-22-04)
- [Host Multiple Websites with Docker and Nginx](https://www.ssdnodes.com/blog/host-multiple-websites-docker-nginx/)
- [Nginx Reverse Proxy for Multiple Docker Containers](https://vps.do/how-to-set-up-a-reverse-proxy-with-nginx-for-multiple-docker-containers/)

### ✅ Practice Tasks:

**1. Setup DNS Records:**
```bash
# For each domain/subdomain, create A record pointing to your VPS IP:
# example.com         A    your_vps_ip
# www.example.com     A    your_vps_ip
# app.example.com     A    your_vps_ip
# blog.example.com    A    your_vps_ip
```

**2. Install Certbot:**
```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx -y

# Obtain SSL certificate
sudo certbot --nginx -d example.com -d www.example.com

# Test automatic renewal
sudo certbot renew --dry-run

# Certbot adds automatic renewal cron job
```

**3. Complete Multi-Domain Setup with Docker:**

```yaml
# Create nginx-proxy setup
mkdir ~/nginx-proxy
cd ~/nginx-proxy

# Create docker-compose.yml for nginx-proxy
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - ./certs:/etc/nginx/certs:ro
      - ./vhost:/etc/nginx/vhost.d
      - ./html:/usr/share/nginx/html
    labels:
      - "com.github.jrcs.letsencrypt_nginx_proxy_companion.nginx_proxy"
    networks:
      - proxy-network

  letsencrypt:
    image: nginxproxy/acme-companion
    container_name: letsencrypt
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./certs:/etc/nginx/certs:rw
      - ./vhost:/etc/nginx/vhost.d
      - ./html:/usr/share/nginx/html
      - ./acme:/etc/acme.sh
    environment:
      - DEFAULT_EMAIL=your-email@example.com
      - NGINX_PROXY_CONTAINER=nginx-proxy
    depends_on:
      - nginx-proxy
    networks:
      - proxy-network

networks:
  proxy-network:
    name: nginx-proxy
    driver: bridge
EOF

# Start nginx-proxy
docker compose up -d
```

**4. Deploy Multiple Apps:**

```yaml
# App 1: Blog
mkdir ~/blog
cd ~/blog

cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  blog:
    image: ghost:latest
    environment:
      - VIRTUAL_HOST=blog.example.com
      - LETSENCRYPT_HOST=blog.example.com
      - LETSENCRYPT_EMAIL=your-email@example.com
      - url=https://blog.example.com
    volumes:
      - blog_data:/var/lib/ghost/content
    networks:
      - nginx-proxy

volumes:
  blog_data:

networks:
  nginx-proxy:
    external: true
EOF

docker compose up -d
```

```yaml
# App 2: Portfolio
mkdir ~/portfolio
cd ~/portfolio

cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  portfolio:
    image: nginx:alpine
    environment:
      - VIRTUAL_HOST=portfolio.example.com
      - LETSENCRYPT_HOST=portfolio.example.com
      - LETSENCRYPT_EMAIL=your-email@example.com
    volumes:
      - ./html:/usr/share/nginx/html:ro
    networks:
      - nginx-proxy

networks:
  nginx-proxy:
    external: true
EOF

# Create HTML content
mkdir html
echo "<h1>My Portfolio</h1>" > html/index.html

docker compose up -d
```

**5. Manual Nginx Configuration for Multiple Domains:**

```nginx
# Site 1: blog.example.com
sudo nano /etc/nginx/sites-available/blog.example.com

server {
    server_name blog.example.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = blog.example.com) {
        return 301 https://$host$request_uri;
    }

    listen 80;
    server_name blog.example.com;
    return 404;
}
```

---

## Phase 7: CI/CD & Automation

### 📚 Topics to Learn:
- [ ] What is CI/CD
- [ ] Git and GitHub basics
- [ ] GitHub Actions
- [ ] Automated deployments
- [ ] Environment variables management
- [ ] Docker image building in CI
- [ ] Deployment strategies (blue-green, rolling)
- [ ] Webhooks for auto-deployment

### 🎓 Learning Resources:

**Video Courses:**
- [GitHub Actions Tutorial - TechWorld with Nana (1 hour)](https://www.youtube.com/watch?v=R8_veQiYBjI)
- [DevOps CI/CD Explained - Fireship (6 minutes)](https://www.youtube.com/watch?v=scEDHsr3APg)

**Written Guides:**
- [Understanding GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)
- [Deploy with GitHub Actions - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-continuous-integration-pipelines-with-github-actions-on-ubuntu-22-04)

### ✅ Practice Tasks:

**1. Setup GitHub Repository:**
```bash
# On your VPS, generate deploy key
ssh-keygen -t ed25519 -C "github-deploy" -f ~/.ssh/github_deploy
cat ~/.ssh/github_deploy.pub  # Add this to GitHub repo's Deploy Keys

# In your GitHub repo settings:
# Settings → Secrets and variables → Actions
# Add secrets:
# - SSH_PRIVATE_KEY: (content of github_deploy private key)
# - SSH_HOST: your_vps_ip
# - SSH_USER: your_username
```

**2. Create GitHub Actions Workflow:**

```yaml
# In your repository, create .github/workflows/deploy.yml

name: Deploy to VPS

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Deploy to VPS
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SSH_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd ~/my-app
          git pull origin main
          docker compose down
          docker compose up -d --build
          docker system prune -af
```

**3. Build and Push Docker Images:**

```yaml
# .github/workflows/build-deploy.yml

name: Build and Deploy

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: username/app:latest
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to VPS
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SSH_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd ~/my-app
          docker compose pull
          docker compose up -d
          docker system prune -af
```

**4. Webhook-based Deployment:**

```bash
# Install webhook listener on VPS
sudo apt install webhook -y

# Create webhook script
mkdir ~/webhooks
cat > ~/webhooks/deploy.sh << 'EOF'
#!/bin/bash
cd ~/my-app
git pull origin main
docker compose down
docker compose up -d --build
docker system prune -af
echo "Deployment completed at $(date)"
EOF

chmod +x ~/webhooks/deploy.sh

# Create webhook configuration
cat > ~/webhooks/hooks.json << 'EOF'
[
  {
    "id": "deploy-app",
    "execute-command": "/home/username/webhooks/deploy.sh",
    "command-working-directory": "/home/username",
    "response-message": "Deploying application...",
    "trigger-rule": {
      "match": {
        "type": "payload-hash-sha1",
        "secret": "your-secret-key",
        "parameter": {
          "source": "header",
          "name": "X-Hub-Signature"
        }
      }
    }
  }
]
EOF

# Run webhook service
webhook -hooks ~/webhooks/hooks.json -verbose
```

---

## Phase 8: Monitoring & Maintenance

### 📚 Topics to Learn:
- [ ] Server monitoring basics
- [ ] Container health checks
- [ ] Log management
- [ ] Resource monitoring (CPU, RAM, Disk)
- [ ] Backup strategies
- [ ] Database backups
- [ ] Volume backups
- [ ] Automated backups
- [ ] Disaster recovery

### 🎓 Learning Resources:

**Video Courses:**
- [Server Monitoring with Grafana and Prometheus - TechWorld with Nana](https://www.youtube.com/watch?v=h4Sl21AKiDg)
- [Docker Monitoring - Amigoscode (30 minutes)](https://www.youtube.com/watch?v=pzQjFU5KKXE)

**Written Guides:**
- [Monitoring with Docker - Docker Docs](https://docs.docker.com/config/containers/runmetrics/)
- [Server Monitoring Best Practices - DigitalOcean](https://www.digitalocean.com/community/tutorials/an-introduction-to-metrics-monitoring-and-alerting)

### ✅ Practice Tasks:

**1. Setup Basic Monitoring:**

```yaml
# Create monitoring stack
mkdir ~/monitoring
cd ~/monitoring

cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
EOF

# Create Prometheus config
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
EOF

docker compose up -d
```

**2. Setup Container Health Checks:**

```yaml
# Add health checks to your docker-compose.yml
services:
  app:
    image: myapp:latest
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

**3. Automated Backup Script:**

```bash
# Create backup script
cat > ~/backup.sh << 'EOF'
#!/bin/bash

# Configuration
BACKUP_DIR="/home/username/backups"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=7

# Create backup directory
mkdir -p $BACKUP_DIR

# Backup Docker volumes
echo "Backing up Docker volumes..."
docker run --rm \
  -v /var/lib/docker/volumes:/volumes \
  -v $BACKUP_DIR:/backup \
  alpine \
  tar czf /backup/volumes_$DATE.tar.gz -C /volumes .

# Backup databases (example for MySQL)
docker exec mysql-container \
  mysqldump -u root -p$MYSQL_ROOT_PASSWORD --all-databases \
  > $BACKUP_DIR/mysql_$DATE.sql

# Backup configurations
tar czf $BACKUP_DIR/configs_$DATE.tar.gz \
  ~/nginx-proxy \
  ~/my-app \
  /etc/nginx

# Remove old backups
find $BACKUP_DIR -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete
find $BACKUP_DIR -name "*.sql" -mtime +$RETENTION_DAYS -delete

echo "Backup completed: $DATE"
EOF

chmod +x ~/backup.sh

# Schedule with cron
crontab -e
# Add: 0 2 * * * /home/username/backup.sh >> /home/username/backup.log 2>&1
```

**4. Log Rotation:**

```bash
# Create log rotation config
sudo nano /etc/logrotate.d/docker-containers

/var/lib/docker/containers/*/*.log {
    rotate 7
    daily
    compress
    size=10M
    missingok
    delaycompress
    copytruncate
}
```

**5. System Monitoring Commands:**

```bash
# Check disk usage
df -h
du -sh /var/lib/docker

# Check memory usage
free -h

# Check Docker resources
docker stats

# View container logs
docker compose logs -f --tail=100

# Check Docker disk usage
docker system df

# Clean up unused resources
docker system prune -a --volumes

# Check specific container health
docker inspect --format='{{.State.Health.Status}}' container_name
```

---

## Bonus Resources

### 📱 Communities & Forums:
- [r/docker - Reddit](https://www.reddit.com/r/docker/)
- [r/selfhosted - Reddit](https://www.reddit.com/r/selfhosted/)
- [Docker Community Forums](https://forums.docker.com/)
- [DigitalOcean Community](https://www.digitalocean.com/community)
- [DevOps Discord Servers](https://discord.gg/devops)

### 📚 Documentation:
- [Docker Official Documentation](https://docs.docker.com/)
- [Nginx Official Documentation](https://nginx.org/en/docs/)
- [Ubuntu Server Guide](https://ubuntu.com/server/docs)
- [DigitalOcean Tutorials](https://www.digitalocean.com/community/tutorials)

### 🛠️ Useful Tools:
- [Portainer - Docker GUI](https://www.portainer.io/)
- [Watchtower - Auto-update containers](https://containrrr.dev/watchtower/)
- [Traefik - Modern reverse proxy](https://traefik.io/)
- [ctop - Top-like interface for containers](https://github.com/bcicen/ctop)
- [lazydocker - Terminal UI for Docker](https://github.com/jesseduffield/lazydocker)

### 📖 Books (Free):
- [The Docker Handbook - freeCodeCamp](https://www.freecodecamp.org/news/the-docker-handbook/)
- [Docker Deep Dive - Nigel Poulton (Sample chapters)](https://www.oreilly.com/library/view/docker-deep-dive/9781800565135/)
- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/)

### 🎯 Practice Projects:
1. **Personal Blog** - Ghost CMS with Docker
2. **Portfolio Website** - Static site with Nginx
3. **API Backend** - Node.js/Python API with database
4. **Full Stack App** - React + API + Database
5. **Multiple Services** - Microservices architecture
6. **CI/CD Pipeline** - Automated deployment setup

---

## 🗓️ Suggested Learning Schedule

### Week 1-2: Foundations
- Linux basics (20 hours)
- VPS setup and security (10 hours)

### Week 3-4: Containerization
- Docker fundamentals (15 hours)
- Docker Compose (10 hours)

### Week 5-6: Web Infrastructure
- Nginx basics (10 hours)
- Reverse proxy setup (10 hours)

### Week 7-8: Production Setup
- Multi-domain configuration (10 hours)
- SSL and security (10 hours)

### Week 9-10: Automation & Monitoring
- CI/CD setup (15 hours)
- Monitoring and backups (10 hours)

### Week 11-12: Practice & Projects
- Build and deploy real applications (30 hours)
- Troubleshooting and optimization (10 hours)

---

## ✅ Final Checklist

### Basic Setup:
- [ ] VPS created and accessible
- [ ] SSH keys configured
- [ ] Firewall enabled and configured
- [ ] Non-root user with sudo created
- [ ] System updated and secured

### Docker Setup:
- [ ] Docker installed and running
- [ ] Docker Compose working
- [ ] Test containers deployed
- [ ] Docker networks configured
- [ ] Volume management understood

### Web Server Setup:
- [ ] Nginx installed and running
- [ ] Reverse proxy configured
- [ ] Multiple domains working
- [ ] SSL certificates installed
- [ ] Auto-renewal configured

### Automation:
- [ ] GitHub Actions working
- [ ] Automated deployments successful
- [ ] Backup script configured
- [ ] Monitoring setup complete

### Production Ready:
- [ ] All services running
- [ ] Logs accessible
- [ ] Backups automated
- [ ] Health checks configured
- [ ] Documentation created

---

## 🆘 Troubleshooting Common Issues

### Docker Issues:
```bash
# Permission denied
sudo usermod -aG docker $USER
newgrp docker

# Port already in use
docker ps  # Find and stop conflicting container
sudo lsof -i :80  # Find process using port

# Container won't start
docker logs container_name
docker inspect container_name

# Out of disk space
docker system prune -a --volumes
```

### Nginx Issues:
```bash
# Configuration test failed
sudo nginx -t

# Can't bind to port 80
sudo lsof -i :80
sudo systemctl stop apache2  # If Apache is running

# SSL certificate issues
sudo certbot renew --dry-run
sudo systemctl restart nginx
```

### General VPS Issues:
```bash
# Can't connect via SSH
# Check firewall: sudo ufw status
# Check SSH service: sudo systemctl status sshd

# Out of memory
free -h
docker stats
# Restart containers with memory limits

# Disk full
df -h
du -sh /* | sort -h
docker system prune -a --volumes
```

---

## 📝 Notes

- Always test configurations before applying to production
- Keep backups before making major changes
- Document your setup and configurations
- Use strong passwords and keep them secure
- Regularly update your system and containers
- Monitor resource usage and scale as needed
- Join communities for help and learning

---

## 🎓 Certificate Your Skills

After completing this roadmap, consider:
- Building a portfolio project
- Contributing to open-source Docker projects
- Getting Docker Certified Associate certification
- Sharing your knowledge through blog posts
- Helping others in communities

---

**Last Updated:** May 2026

**Created by:** VPS Management Roadmap Community

**License:** Free to use and share

---

Good luck with your VPS management journey! 🚀

Remember: The best way to learn is by doing. Start with small projects and gradually increase complexity. Don't be afraid to break things in your development environment - that's how you learn!

For questions or contributions, feel free to open an issue or submit a pull request.
