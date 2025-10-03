# CICD Project - Docker + Jenkins (WSL Version)

## Included Files
- `index.html` → static web page (served by Nginx).
- `Dockerfile` → builds Docker image with nginx serving the page.
- `Jenkinsfile` → Jenkins pipeline for build, push to DockerHub, and deploy locally on WSL.

## Setup Instructions

### 1. Jenkins Credentials
Add credentials in Jenkins:
- **ID:** `dockerhub-creds`
- **Type:** Username with password
- **Username:** `marwan226`
- **Password:** (your DockerHub password or token)

### 2. Pipeline
- Create a Pipeline job in Jenkins.
- Use SCM pointing to this repo (with Jenkinsfile).
- Run the pipeline.

### 3. What Pipeline Does
1. Build Docker image from Dockerfile.
2. Push image to DockerHub (`marwan226/cicd-nginx:latest`).
3. Stop/remove any old container.
4. Run new container locally on WSL (port 8080).

### 4. Verify
Open browser at:
```
http://localhost:8080
```
You should see the custom Nginx page.

### Notes
- No EC2 required. Everything runs locally on WSL.
- You can change port in Jenkinsfile by editing `APP_PORT` variable.
