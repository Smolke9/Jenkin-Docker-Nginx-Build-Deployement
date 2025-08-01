
# 🚀 NGINX + Docker + Jenkins on AWS EC2

This guide helps you deploy a static site using NGINX with Docker and Jenkins on an AWS EC2 (Ubuntu) instance.

## ✅ Step-by-Step Overview

1. Create project with `index.html` in a `site/` folder.
2. Add `Dockerfile` with `COPY site /usr/share/nginx/html`.
3. Build Docker image with `docker build -t nginxapp .`.
4. Run container with `docker run -d -p 80:80 nginxapp`.
5. Use Jenkins Pipeline to automate build and deployment.

See `Jenkinsfile` and `Dockerfile` for full automation steps.
