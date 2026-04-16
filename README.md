HNG DevOps Stage 1 – Personal API
Project Overview

This project is a simple REST API built as part of the HNG DevOps Stage 1 task. The API provides basic endpoints to simulate a running backend service and is deployed on a VPS with Nginx acting as a reverse proxy.

The goal of this project is to demonstrate:

Basic API development
Deployment of a backend service
Reverse proxy configuration using Nginx
Process management for persistent uptime

Live URL

https://hnggeorge.duckdns.org

Tech Stack
Node.js
Express.js
Nginx (Reverse Proxy)
PM2 (Process Manager)
Ubuntu (VPS)

How to Run Locally
Clone the repository
git clone https://github.com/yourusername/hng-api.git
cd hng-api

Install dependencies
npm install

Run the application
node index.js

Access locally
http://localhost:3000

API Endpoints
GET /

Returns:

{
  "message": "API is running"
}
GET /health
Returns:

{
  "message": "healthy"
}
GET /me
Returns:

{
  "name": "George Adaba",
  "email": "adaba.george001@gmail.com",
  "github": "https://github.com/yourusername"
}

Deployment Details

The application runs on a private port (3000)
Nginx is configured as a reverse proxy to route traffic from port 80 to the application
PM2 is used to ensure the application runs continuously and restarts automatically if it crashes

Reverse Proxy Configuration (Nginx)
server {
    listen 80;
    server_name hnggeorge.duckdns.org;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

Performance & Requirements

All endpoints return:
HTTP Status: 200
Content-Type: application/json
Response time: under 500ms
No HTML or plain text responses

Notes
The application is designed to be minimal and efficient
The focus of this project is on deployment and DevOps practices rather than complex backend logic

Author

George Adaba
adaba.george001@gmail.com
https://github.com/George-Adaba


License

This project is for educational purposes as part of the HNG Internship.
