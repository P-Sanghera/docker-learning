# Docker Learning

## Overview

This repository contains the Docker projects I completed as part of my DevOps learning.

## Projects

- hello_flask
- coderco-challenge

---

# What I Built

I built a multi-container Flask application using Docker Compose.

The application consists of:

- Flask web application
- Redis database
- Docker Compose
- Docker volumes
- Environment variables

---

# My Approach

I first created a Flask application.

I then containerised it using Docker before connecting it to Redis using Docker Compose.

Finally, I added persistent storage and environment variables.

---

# What I Learnt

During these projects I learnt:

- Docker Images
- Docker Containers
- Dockerfiles
- Docker Compose
- Multi-container applications
- Redis
- Docker networking
- Docker volumes
- Git and GitHub

---

# Challenges

- Dockerfile syntax errors
- Redis connection issues
- Git authentication using a Personal Access Token
- Resolving Git merge conflicts

---

# Running the Projects

## hello_flask

```bash
docker compose up --build
```

## coderco-challenge

```bash
docker compose up --build
```

Visit:

```
http://localhost:5000
```

Visit counter:

```
http://localhost:5000/count
```