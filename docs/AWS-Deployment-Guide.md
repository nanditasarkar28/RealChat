# RealChat – Complete AWS EC2 Deployment Guide

This guide explains how to deploy the RealChat MERN application on a fresh AWS EC2 Ubuntu server, from instance creation to accessing the live application.

## 1. Project Overview

RealChat is a real-time messaging application built using the MERN stack and Socket.IO.

The application is deployed on AWS EC2 using Ubuntu Server, Nginx, and PM2.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Node.js | Backend runtime |
| Express.js | REST API |
| MongoDB Atlas | Cloud database |
| Socket.IO | Real-time communication |
| AWS EC2 | Cloud hosting |
| Ubuntu 24.04 | Operating system |
| Nginx | Web server and reverse proxy |
| PM2 | Backend process management |
| NVM | Node.js version management |

## 3. Create an AWS EC2 Instance

1. Log in to the AWS Management Console.
2. Open the EC2 service.
3. Select Launch Instance.
4. Configure the instance:

| Configuration | Value |
|---|---|
| Name | Chat-server |
| AMI | Ubuntu Server 24.04 LTS |
| Architecture | 64-bit (x86) |
| Instance type | t3.micro |
| Region | Mumbai (ap-south-1) |

5. Create or select an SSH key pair and download the `.pem` file.
6. Configure network settings and enable public IP assignment.
7. Create a security group with these inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere IPv4 (0.0.0.0/0) |

8. Configure storage and launch the instance.

**Important:** Keep the `.pem` private key secure. Never upload it to GitHub.

## 4. Connect to the EC2 Instance

Open Windows PowerShell on your local computer.

Navigate to the folder containing your downloaded `.pem` file.

Connect using:

```bash
ssh -i ".\\chitchat-key.pem" ubuntu@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the public IPv4 address shown in the EC2 console.

After successful connection, the Ubuntu terminal will be available.

## 5. Update Ubuntu and Install Basic Dependencies

Update the package list:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

Install Git, curl, and build tools:

```bash
sudo apt install git curl build-essential -y
```

Verify Git:

```bash
git --version
```

Verify curl:

```bash
curl --version
```

## 6. Install NVM and Node.js

NVM (Node Version Manager) allows multiple Node.js versions to be installed and managed.

Download and execute the NVM installation script:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Load NVM into the current terminal:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Verify NVM:

```bash
nvm --version
```

Install Node.js 24:

```bash
nvm install 24
```

Set Node.js 24 as the default version:

```bash
nvm alias default 24
```

Verify Node.js and npm:

```bash
node -v
npm -v
```

## 7. Install PM2 and Nginx

Install PM2 globally:

```bash
npm install -g pm2
```

Verify PM2:

```bash
pm2 --version
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable Nginx to start automatically after reboot:

```bash
sudo systemctl enable nginx
```

Verify Nginx:

```bash
sudo systemctl status nginx
```

## 8. Configure Swap Memory

### Problem encountered

The EC2 t3.micro instance provides only 1 GiB RAM.

During the React production build, the available memory was insufficient, and the initial build attempt encountered memory limitations.

### Solution

Configured an additional 2 GB swap file.

Swap uses disk space as virtual memory when RAM is under pressure.

Create a 2 GB swap file:

```bash
sudo fallocate -l 2G /swapfile
```

Set secure permissions:

```bash
sudo chmod 600 /swapfile
```

Format the swap file:

```bash
sudo mkswap /swapfile
```

Enable swap:

```bash
sudo swapon /swapfile
```

Make swap persistent across reboots:

```bash
grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Verify memory and swap:

```bash
free -h
```

**Outcome:** The additional swap space helped the EC2 instance complete the React production build successfully.

Note: Swap is slower than physical RAM and does not replace actual memory.

## 9. Clone the GitHub Repository

Clone the project:

```bash
git clone https://github.com/nanditasarkar28/RealChat.git
```

Navigate to the project:

```bash
cd RealChat
```

Check project folders:

```bash
ls
```

The project contains separate `backend` and `frontend` directories.

## 10. Backend Deployment

Navigate to the backend:

```bash
cd ~/RealChat/backend
```

Install backend dependencies:

```bash
npm install
```

### Configure Environment Variables

Create the `.env` file:

```bash
nano .env
```

Add the following configuration:

```env
MONGO_URI=<YOUR-MONGODB-URI>
JWT_SECRET_KEY=<YOUR-STRONG-JWT-SECRET>
PORT=5000
```

Save the file and exit Nano.

Set secure file permissions:

```bash
chmod 600 .env
```

### Configure MongoDB Atlas

1. Open MongoDB Atlas.
2. Navigate to Network Access.
3. Add the EC2 server's public IPv4 address to the IP access list.
4. Ensure the MongoDB connection string in `.env` is correct.

Never commit `.env` to GitHub.

### Test the Backend

Start the backend:

```bash
npm start
```

Verify that the terminal shows:

- Server listening on port 5000.
- Database connected.

Stop the foreground process using `Ctrl + C` after successful verification.

### Run Backend Using PM2

Start the backend in the background:

```bash
pm2 start index.js --name realchat-backend
```

Check its status:

```bash
pm2 status
```

Save the current PM2 process list:

```bash
pm2 save
```

Configure PM2 to start automatically after reboot:

```bash
pm2 startup
```

PM2 will display a command. Copy and execute the exact command printed by your terminal.

Run `pm2 save` again:

```bash
pm2 save
```

## 11. Frontend Deployment

Navigate to the frontend directory:

```bash
cd ~/RealChat/frontend
```

Install frontend dependencies:

```bash
npm install
```

### Configure API Base URL

Open:

```bash
nano src/index.js
```

Update the API base URL:

```javascript
export const BASE_URL = window.location.origin;
```

Ensure the file imports React if the project uses `React.StrictMode` and the build reports `React is not defined`:

```javascript
import React from 'react';
```

Save the changes.

### Create Production Build

Run:

```bash
npm run build
```

The production build is generated inside:

```text
frontend/build/
```

The build output should indicate that the production build is ready.

## 12. Configure Nginx

Nginx serves the React production files and forwards backend requests to the Node.js server.

### Create Web Directory

```bash
sudo mkdir -p /var/www/realchat
```

### Copy Frontend Build

```bash
sudo cp -r build/* /var/www/realchat/
```

### Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/realchat
```

Add the following configuration:

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/realchat;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /socket.io/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

Save the configuration.

### Enable Nginx Site

```bash
sudo ln -s /etc/nginx/sites-available/realchat /etc/nginx/sites-enabled/
```

Remove the default site to avoid conflicting server names:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Verify that Nginx is running:

```bash
sudo systemctl status nginx
```

## 13. Deployment Architecture

```text
                 User Browser
                      |
                      | HTTP (Port 80)
                      v
                  AWS EC2
               Ubuntu Server
                      |
                    Nginx
                  /       \
                 v         v
           React Build   API + Socket.IO
                              |
                              v
                       Node.js + Express
                              |
                        Managed by PM2
                              |
                              v
                         MongoDB Atlas
```

PM2 manages the backend process in the background and can restore it after server restarts.

## 14. Verify Deployment

Open the application in a browser:

```text
http://<EC2-PUBLIC-IP>
```

Verify the following:

- React frontend loads successfully.
- Users can log in.
- Backend APIs respond correctly.
- MongoDB connection works.
- Socket.IO establishes a connection.
- Real-time messages are exchanged successfully.

Useful server verification commands:

```bash
pm2 status
```

```bash
sudo systemctl status nginx
```

```bash
curl -I http://localhost
```

## 15. Stop and Restart EC2

To avoid unnecessary compute charges when the application is not needed:

1. Open AWS EC2 Console.
2. Navigate to Instances.
3. Select Chat-server.
4. Choose Instance State → Stop Instance.

To restart:

1. Select the stopped instance.
2. Choose Instance State → Start Instance.
3. Wait for the instance to become running and pass its status checks.
4. Check the new public IPv4 address.
5. Open the application using the new IP.

PM2 startup configuration and the enabled Nginx service allow the backend and web server to start after reboot.

**Billing note:** Stopping EC2 stops compute charges, but EBS storage, snapshots, and other applicable AWS resources may still incur charges. An automatically assigned public IPv4 address may also change after stopping and restarting.

## 16. Deployment Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited EC2 RAM during React build | Configured 2 GB swap memory |
| Backend should run in background | Used PM2 process manager |
| Frontend and backend routing | Configured Nginx reverse proxy |
| Real-time communication through Nginx | Configured Socket.IO WebSocket proxy |
| Public application access | Configured HTTP inbound rule on port 80 |
| Database connection from EC2 | Added EC2 public IP to MongoDB Atlas Network Access |

## 17. Learning Outcomes

Through this deployment, I gained practical experience with:

- Creating and configuring AWS EC2 instances.
- Connecting to Linux servers using SSH.
- Installing and managing Node.js using NVM.
- Deploying MERN applications on cloud infrastructure.
- Configuring swap memory to handle limited RAM.
- Managing backend processes using PM2.
- Creating React production builds.
- Configuring Nginx as a reverse proxy.
- Connecting cloud-hosted applications to MongoDB Atlas.
- Deploying real-time communication using Socket.IO.
- Managing EC2 instance costs by stopping unused instances.
