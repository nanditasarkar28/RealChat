# RealChat – Real-Time Chat Application

A real-time messaging application built using the MERN stack and Socket.IO.

## Tech Stack
- React.js
- Node.js
- Express.js
- MongoDB
- Socket.IO
- JWT Authentication

## Features
- User authentication
- Real-time messaging using Socket.IO
- REST API integration
- MongoDB database integration
- Persistent state management using Redux Persist

## AWS Deployment

Deployed the RealChat application on **AWS EC2 (Ubuntu Server 24.04)**.

### Deployment Technologies
- AWS EC2 – Cloud hosting
- Nginx – Web server and reverse proxy
- PM2 – Backend process management
- MongoDB Atlas – Cloud database

### Deployment Architecture

```text
AWS EC2 (Ubuntu)
       |
      Nginx
     /     \
Frontend   Backend requests
              |
         PM2 manages
              |
       Node.js + Express
              |
       MongoDB Atlas
```

## Deployment Screenshots

Screenshots and detailed deployment instructions are available in the `docs` folder.

## Deployment Documentation

See [AWS Deployment Guide](docs/AWS-Deployment-Guide.md) for EC2 setup, backend deployment, frontend build, Nginx configuration, and PM2 setup.

## Author

GitHub: [nanditasarkar28](https://github.com/nanditasarkar28)
