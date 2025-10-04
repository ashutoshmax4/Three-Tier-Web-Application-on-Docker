Three-Tier Web Application (Docker Compose)

Project type: Demo three-tier web application (Web / App / DB)
Purpose: Containerize a simple PHP web app using Nginx (web tier), PHP-FPM (app tier), and MySQL (db tier) with Docker Compose. This README uses the repository layout where app code lives in app/code and is mounted inside containers as /app/code.

Table of Contents
Overview
Architecture
Tech Stack
Repository Structure
Files (examples)
Step-by-step Setup & Run
Verify the Setup
Troubleshooting
Push to GitHub
Useful Commands
Next Steps / Improvements
Overview

This project demonstrates a reproducible three-tier architecture:

Nginx serves static files and forwards PHP requests to PHP-FPM,
PHP-FPM runs the PHP application and connects to MySQL,
MySQL stores persistent data in a Docker volume.

Everything can be started with docker compose up --build -d.

Architecture
[Browser] <--> [Nginx container] <--> [PHP-FPM container (app)] <--> [MySQL container (db)]

Communication between containers uses Docker network and service names (app, db, web).
PHP connects to the DB using host db (service name) — not localhost.
Tech Stack
Nginx latest (web server / reverse proxy)
PHP 8.1 FPM (custom image with mysqli + pdo_mysql)
MySQL 5.7/8 (database)
Docker & Docker Compose
Repository Structure (corrected)
threetier/
├─ docker-compose.yml
├─ app/
│  ├─ Dockerfile
│  └─ code/
│     ├─ form.html
│     ├─ submit.php
│     └─ info.php
├─ web/
│  └─ config/
│     └─ default.conf
├─ db/
│  ├─ Dockerfile
│  └─ init.sql
└─ README.md

app/code/ contains the web form and PHP scripts. Both Nginx and PHP-FPM mount this folder as /app/code.
web/config/default.conf must set root /app/code;.
Files (examples) — copy these into your project
app/Dockerfile
FROM php:8.1-fpm

# Install system packages and PHP extensions (mysqli, pdo_mysql)
RUN apt-get update && apt-get install -y --no-install-recommends \
    default-libmysqlclient-dev libzip-dev zip unzip \
 && docker-php-ext-install mysqli pdo pdo_mysql \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app

web/config/default.conf
server {
    listen 80;
    server_name localhost;

    root /app/code;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}

db/Dockerfile (optional — or use image: mysql:5.7)
FROM mysql:5.7
ENV MYSQL_ROOT_PASSWORD=pass@123
ENV MYSQL_DATABASE=facebook
ENV MYSQL_USER=user
ENV MYSQL_PASSWORD=userpass
COPY init.sql /docker-entrypoint-initdb.d/

db/init.sql
CREATE TABLE IF NOT EXISTS users (
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    website VARCHAR(255),
    comment TEXT,
    gender VARCHAR(10)
);

app/code/form.html
<!DOCTYPE html>
<html>
<head><title>Test Form</title></head>
<body>
  <form action="submit.php" method="post">
    Name: <input type="text" name="name"><br>
    Email: <input type="text" name="email"><br>
    Website: <input type="text" name="website"><br>
    Comment: <textarea name="comment"></textarea><br>
    Gender:
      <input type="radio" name="gender" value="male"> Male
      <input type="radio" name="gender" value="female"> Female<br>
    <input type="submit" value="Submit">
  </form>
</body>
</html>

app/code/submit.php
<?php
// Basic safety checks to avoid "undefined index" warnings
$name    = $_POST['name']    ?? '';
$email   = $_POST['email']   ?? '';
$website = $_POST['website'] ?? '';
$comment = $_POST['comment'] ?? '';
$gender  = $_POST['gender']  ?? '';

// Connect to MySQL using service name 'db' defined in docker-compose
$conn = mysqli_connect("db", "root", "pass@123", "facebook");
if (!$conn) {
    die("DB Connection failed: " . mysqli_connect_error());
}

// Simple insert (for demo only — escape inputs properly in production)
$sql = "INSERT INTO users (name, email, website, comment, gender)
        VALUES ('" . mysqli_real_escape_string($conn,$name) . "',
                '" . mysqli_real_escape_string($conn,$email) . "',
                '" . mysqli_real_escape_string($conn,$website) . "',
                '" . mysqli_real_escape_string($conn,$comment) . "',
                '" . mysqli_real_escape_string($conn,$gender) . "')";
if (mysqli_query($conn, $sql)) {
    echo "New record created successfully";
} else {
    echo "Error: " . mysqli_error($conn);
}
mysqli_close($conn);
?>

app/code/info.php
<?php phpinfo(); ?>

Step-by-step Setup & Run

Place files as per repository structure above.

(Optional) Inspect and adjust ports / credentials in docker-compose.yml (example below).

Bring down any old stack (removes containers & volumes):

docker compose down -v

Build & run everything:
docker compose up --build -d

--build ensures app is built from app/Dockerfile (with mysqli).
-d runs detached.
Check containers:
docker compose ps


You should see web, app, and db with status Up.

Example docker-compose.yml (use this)
version: "3.8"

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./app/code:/app/code
      - ./web/config:/etc/nginx/conf.d
    networks:
      - webnet
    depends_on:
      - app
      - db

  app:
    build: ./app
    volumes:
      - ./app/code:/app/code
    networks:
      - webnet
      - dbnet

  db:
    build: ./db
    environment:
      MYSQL_ROOT_PASSWORD: pass@123
      MYSQL_DATABASE: facebook
      MYSQL_USER: user
      MYSQL_PASSWORD: userpass
    volumes:
      - myvolume:/var/lib/mysql
    networks:
      - dbnet

volumes:
  myvolume:

networks:
  webnet:
  dbnet:

Verify the Setup
Show files visible to Nginx:
docker compose exec web ls -l /app/code
# Expect: form.html submit.php info.php

Confirm mysqli extension in PHP:
docker compose exec app php -m | grep -E 'mysqli|pdo_mysql'

Test pages:
http://localhost/form.html — shows form.
http://localhost/info.php — PHP info page (search for mysqli).
Submit the form and verify DB:
docker compose exec db mysql -uroot -ppass@123 -e "USE facebook; SELECT COUNT(*) FROM users;"

Troubleshooting (quick)
404 but files exist: check root /app/code; in Nginx config and docker compose exec web nginx -t then reload: docker compose exec web nginx -s reload.
mysqli_connect() undefined: rebuild app image using docker compose build --no-cache app and docker compose up -d.
DB "No such file or directory": connect to db (service name), not localhost.
Permission denied connecting to Docker: add your user to docker group:
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

Git safe.directory error on EC2:
git config --global --add safe.directory /home/ec2-user/threetier

File permissions: ensure readable by container: chmod -R 755 ./app/code.
Push to GitHub (quick steps)
Create a repo on GitHub (e.g., threetier).
From project root:
git init
git add .
git commit -m "Initial commit - three-tier Docker Compose"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/threetier.git   # or https URL
git push -u origin main

If on EC2 and you get safe.directory warning, run the safe.directory command above.
Useful Commands
Build app only:
docker compose build app

Recreate & remove volumes:
docker compose down -v && docker compose up -d --build

Tail logs:
docker compose logs -f web
docker compose logs -f app
docker compose logs -f db

Shell into container:
docker compose exec app bash
docker compose exec web bash

Inspect DB:
docker compose exec db mysql -uroot -ppass@123 -e "SELECT * FROM users LIMIT 10;"

Next Steps / Improvements
Move secrets to .env and reference in docker-compose.yml.
Add input validation and prepared statements in PHP (prevent SQL injection).
Add logging & monitoring (Prometheus / Grafana).
CI: add GitHub Actions to build images and run tests.
Consider Kubernetes for production-level scaling.

If you want, I can:

generate a ZIP of this repo structure with all example files ready to download, or
run the commands to push to a GitHub repo if you provide the repo URL/access instructions.
