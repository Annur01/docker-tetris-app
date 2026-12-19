# Docker Tetris App

A simple DevOps learning project focused on containerizing a web-based Tetris application using Docker.

This project started as a fork of [bsord/tetris](https://github.com/bsord/tetris). I used the existing application as a starting point and worked on packaging it into a Docker container.

## Project Objectives

- Understand how to containerize a web application using Docker.
- Learn how to write and configure a Dockerfile.
- Build and tag Docker images.
- Understand how Nginx serves static web application files.
- Practise basic Git and GitHub version control workflows.

## Technologies Used

- **Docker** – Application containerization.
- **Nginx Alpine** – Lightweight web server.
- **HTML5 Canvas & JavaScript** – Tetris application.
- **Git & GitHub** – Version control and project management.

## What I Have Done

1. Forked the original Tetris repository to my GitHub account.
2. Explored the existing application structure and source files.
3. Created and configured a Dockerfile using `nginx:alpine` as the base image.
4. Configured Docker to copy the application files into Nginx's web directory (`/usr/share/nginx/html`).
5. Exposed port 80 for web access.
6. Successfully built a Docker image and tagged it as `annur01/tetris-app:v1.0`.

## Docker Configuration

The Dockerfile:

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

## Docker Image

| Details | Value |
|---|---|
| Image Name | annur01/tetris-app |
| Tag | v1.0 |
| Base Image | nginx:alpine |
| Image Size | Approximately 70.9 MB |
| Exposed Port | 80 |

## What I Learned

Through this project, I gained practical experience with:

- Understanding Dockerfiles and Docker image layers.
- Using Docker to package a web application.
- Working with Nginx inside a container.
- Building and tagging Docker images.
- Using Git and GitHub to manage project files.

## Original Project

This project is based on the original repository:

[bsord/tetris](https://github.com/bsord/tetris)

The original application is retained as the foundation of this learning project, with Docker configuration added as part of my DevOps learning journey.

---

**Author:** Annur01

*This is a hands-on learning project as part of my journey into DevOps, Cloud Engineering and Infrastructure Automation.*
