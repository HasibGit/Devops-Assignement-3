# Nginx Web Server with HTTPS, SSL & Reverse Proxy

## Part 1: Basic Setup

#### 1. Install Nginx & OpenSSL

After getting access to the remote server, we first the "sudo apt update" command,

![alt text](image.png)

Next, we install "nginx" and "openssl" via linux package manager.

![alt text](image-1.png)

Next, we run two commands to start the nginx server.

- sudo systemctl start nginx
- sudo systemctl enable nginx (Will automatically start nginx server everytime system boots up)

![alt text](image-2.png)

#### 2. Create Project Directory & Add HTML File

Inside the "var" folder, we prepare a static html file which we will serve via the nginx server.

![alt text](image-3.png)

![alt text](image-4.png)

![alt text](image-5.png)

#### 3. Set Permissions

Next, we run two commands so that nginx has the necessary permission to serve the html file.

![alt text](image-6.png)

Nginx runs as the "www-data" user.

Using the first command, we are giving complete ownership of all files inside the /var/www/secure-app folder to "www-data" user.

Using the second command, we are giving specific permission using the "755" code for /var/www/secure-app folder and all contents inside it.

| Role   | Permission | Meaning                |
| ------ | ---------- | ---------------------- |
| Owner  | 7          | read + write + execute |
| Group  | 5          | read + execute         |
| Others | 5          | read + execute         |

# Part 2: SSL

#### 1. Create SSL Directory

![alt text](image-7.png)

#### 2. Generate Self-Signed Certificate (365 days)

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/secure-app.key -out /etc/nginx/ssl/secure-app.crt`

![alt text](image-8.png)

# Part 3: Nginx Configuration

We first create a nginx configuration file for our secure-app

![alt text](image-9.png)

![alt text](image-10.png)

This configuration is serving 3 purpose:

- Redirects HTTP → HTTPS
- Serves a secure website over HTTPS
- Sends API requests to a backend (reverse proxy)

#### HTTP → HTTPS Redirect Block

```
server {
    listen 80;
    server_name _;

    return 301 https://$host$request_uri;
}
```

- listen 80; → listens on HTTP port
- server*name *; → means “accept all domains/IPs”
- return 301 ... → permanently redirect

#### Serve website

```
root /var/www/secure-app;
index index.html;
```

Defines our website files.

- root → folder where your website lives
- index.html → default file shown when user opens site

So, when someone visits:

```
https://our-ip/
```

Nginx serves:

```
/var/www/secure-app/index.html
```

#### Static file handling

```
location / {
    try_files $uri $uri/ =404;
}
```

Controls how files are served.

- $uri → exact file requested
- $uri/ → folder check
- =404 → if not found, show error

#### Reverse Proxy Block

```
location /api/ {
    proxy_pass http://localhost:3000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Sends API requests to a backend server running on port 3000.

Any request like:

```
https://our-ip.com/api/
```

proxy_pass forwards request to backend app.

"proxy_set_header Host $host;" Passes original domain name

"proxy_set_header X-Real-IP $remote_addr;" Sends real user IP to backend

Next, we remove the default nginx configuration and enable the newly created configuration for secure-app

![alt text](image-11.png)

It basically enables the site configuration named secure-app by linking it into the active sites folder.

# Part 4: Reverse Proxy Backend

For this task, we will create a simple backend server using node.js

Install Node.js

![alt text](image-12.png)

![alt text](image-13.png)

Next, we create a folder for our backend app and write our backend server code.

![alt text](image-14.png)

![alt text](image-16.png)

![alt text](image-17.png)

Next, we start our backend server using "node server.js" command

![alt text](image-18.png)

# Part 5: Testing

#### 1. Test Nginx Config

![alt text](image-19.png)

#### 2. Reload Nginx

![alt text](image-20.png)

#### 3. Test in Browser

![alt text](image-21.png)

Entering this url: http://18.143.187.135/
We automatically get redirected to: https://18.143.187.135/

![alt text](image-22.png)

Reverse Proxy:

![alt text](image-23.png)
