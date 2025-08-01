
# 🚀 Deploy NGINX Static Site using Docker and Jenkins on AWS EC2

This guide will help you deploy a static website using NGINX, Docker, and Jenkins on an Ubuntu-based AWS EC2 instance.

---

## ✅ Project Overview

- **Stack**: NGINX + Docker + Jenkins + GitHub + Ubuntu
- **Outcome**: Serve static HTML via Dockerized NGINX, automated by Jenkins

---

## 📁 Folder Structure

```
nginx-docker/
├── site/
│   └── index.html
├── Dockerfile
├── Jenkinsfile
└── README.md
```

---

## 🧩 Step-by-Step Instructions

### 📁 1. Create Project & Static HTML Page

```bash
mkdir nginx-docker
cd nginx-docker
mkdir site
cd site
nano index.html
```

Paste this HTML:

```html
<!DOCTYPE html>
<html>
<head><title>Welcome</title></head>
<body>
<h1>Hello from NGINX Docker App!</h1>
</body>
</html>
```

---

### 🐳 2. Create Dockerfile

```bash
cd ..
nano Dockerfile
```

Paste this:

```Dockerfile
FROM nginx:latest
COPY site /usr/share/nginx/html
EXPOSE 80
```

---

### 🔧 3. Initialize Git & Push to GitHub

```bash
git init
git remote add origin https://github.com/Smolke9/Jenkin-Docker-NGINX-Build-Deployement.git
git add .
git commit -m "initial commit"
git branch -M main
git push -u origin main
```

---

### 🐧 4. Install Docker on Ubuntu EC2 (if not installed)

```bash
sudo apt update
sudo apt install docker.io -y
docker --version
```

---

### 👷 5. Add Jenkins to Docker Group

```bash
sudo usermod -aG docker jenkins
sudo service jenkins restart
```

> You may need to reboot the instance for permissions to apply.

---

### ⚙️ 6. Configure Jenkins Job

#### Option A: **Freestyle Job**
In Build → Execute Shell:
```bash
docker build -t nginxapp .
docker run -d -p 80:80 nginxapp
```

#### Option B: **Pipeline Job**

Create a file called `Jenkinsfile`:

```groovy
pipeline {
  agent any
  stages {
    stage('Clone Repo') {
      steps {
        git 'https://github.com/Smolke9/Jenkin-Docker-NGINX-Build-Deployement.git'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t nginxapp .'
      }
    }
    stage('Run Docker Container') {
      steps {
        sh 'docker run -d -p 80:80 nginxapp'
      }
    }
  }
}
```

In Jenkins:
- Create **New Item → Pipeline**
- Set **Pipeline script from SCM**
- SCM: Git
- Repo: `https://github.com/Smolke9/Jenkin-Docker-NGINX-Build-Deployement.git`
- Script Path: `Jenkinsfile`

---

### 🌐 7. Access Deployed Site

Open browser:
```
http://<your-ec2-public-ip>
```

You should see your static HTML served by NGINX.

---

### 📦 8. Check Docker Images

```bash
docker images
```

---

## ✅ Done!

You've successfully built and deployed an NGINX static site using Docker and Jenkins on AWS EC2.

