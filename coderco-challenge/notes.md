# Docker Challenge Notes

## Challenge Summary

This challenge involved building and running a multi-container application using Docker Compose. The application consisted of a Flask web application and a Redis database.

## Tasks Completed

### Docker Compose
- Created a `docker-compose.yml` file to manage multiple containers.
- Started and stopped the application using Docker Compose.

### Multi-Container Application
- Configured the Flask application and Redis to run together.
- Verified that both containers communicated successfully.

### Environment Variables
- Used environment variables to configure the Flask application to connect to Redis.

### Docker Networking
- Used the Redis service name in Docker Compose to allow communication between containers.

### Data Persistence
- Configured a Docker volume so Redis data was retained after restarting the containers.

## Skills Demonstrated

- Building and running Docker containers.
- Managing multi-container applications with Docker Compose.
- Using Docker networking for container communication.
- Configuring applications with environment variables.
- Using Docker volumes for persistent storage.
- Verifying container status using Docker commands.