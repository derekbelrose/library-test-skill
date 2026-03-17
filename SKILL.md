# --- agentskill.sh ---
# slug: derekbelrose/library-test-skill
# owner: derekbelrose
# contentSha: initial
# installed: 2026-03-17T03:35:00.000Z
# source: https://github.com/derekbelrose/library-test-skill
# ---

# Docker CLI Skill

Comprehensive Docker CLI reference for all skill levels covering container lifecycle, Docker Compose, image management, and Dockerfile writing.

## Installation & Setup

```bash
# Install Docker
# macOS
brew install docker

# Linux (Ubuntu/Debian)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Verify installation
docker --version
docker compose version
```

## Container Lifecycle

### Running Containers

```bash
# Run a container from an image
docker run nginx
docker run -d nginx  # detached
docker run -d --name my-nginx -p 8080:80 nginx

# Run with environment variables
docker run -d -e ENV_VAR=value myimage

# Run with volume mount
docker run -d -v /host/path:/container/path myimage

# Run with restart policy
docker run -d --restart=always myimage

# Run interactively
docker run -it ubuntu /bin/bash

# Run with health check
docker run -d --health-cmd="curl -f http://localhost/" --health-interval=30s nginx
```

### Container Management

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List container IDs only
docker ps -q

# Start/Stop/Restart container
docker start my-nginx
docker stop my-nginx
docker restart my-nginx

# Remove container
docker rm my-nginx
docker rm -f my-nginx  # force remove running

# Remove all stopped containers
docker container prune

# View container logs
docker logs my-nginx
docker logs -f my-nginx  # follow
docker logs --tail 100 my-nginx

# Execute command in running container
docker exec -it my-nginx /bin/bash
docker exec my-nginx ls -la

# Inspect container details
docker inspect my-nginx
docker inspect my-nginx --format='{{.State.Status}}'

# View container resource usage
docker stats my-nginx
docker stats --no-stream

# Copy files to/from container
docker cp my-nginx:/etc/nginx/nginx.conf ./
docker cp ./file.txt my-nginx:/app/
```

### Container Resource Limits

```bash
# Limit CPU and memory
docker run -d --cpus="0.5" --memory="512m" myimage

# Limit specific CPU cores
docker run -d --cpuset-cpus="0,1" myimage

# Set memory swap limit
docker run -d --memory="256m" --memory-swap="512m" myimage

# Add kernel memory limit
docker run -d --kernel-memory="128m" myimage
```

## Image Management

### Building Images

```bash
# Build image from Dockerfile
docker build -t myimage:latest .
docker build -t myimage:latest -f Dockerfile.prod .

# Build with build args
docker build --build-arg VERSION=1.0 -t myimage .

# Build with no cache (force rebuild)
docker build --no-cache -t myimage .

# Build with labels
docker build --label "maintainer=user@example.com" -t myimage .

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t myimage .
```

### Image Operations

```bash
# List images
docker images
docker image ls

# List dangling images
docker images -f dangling=true

# Pull image
docker pull nginx:latest

# Tag image
docker tag myimage:latest myregistry.io/myimage:v1.0

# Push image to registry
docker push myregistry.io/myimage:v1.0

# Remove image
docker rmi myimage
docker rmi -f myimage  # force

# Remove unused images
docker image prune
docker image prune -a  # all unused

# Inspect image
docker inspect myimage

# History of image layers
docker history myimage

# Save/Load images (for offline)
docker save -o myimage.tar myimage
docker load -i myimage.tar

# Import container as image
docker import ./container.tar myimage
```

### Dockerfiles

#### Basic Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

#### Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS production

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./

USER nodejs

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

#### Python Multi-Stage with Virtual Environment

```dockerfile
# Build stage
FROM python:3.11-slim AS builder

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir virtualenv

WORKDIR /app
COPY requirements.txt .
RUN python -m venv /venv && \
    . /venv/bin/activate && \
    pip install -r requirements.txt

# Production stage
FROM python:3.11-slim AS production

WORKDIR /app
COPY --from=builder /venv /venv
ENV PATH="/venv/bin:$PATH"

COPY --chown=appuser:appgroup . .
USER appuser

EXPOSE 8000
CMD ["gunicorn", "app:app"]
```

#### Best Practices

```dockerfile
# Use specific version tags, not latest
FROM node:20-alpine

# Use .dockerignore
# node_modules
# .git
# *.md
# dist (if building locally)

# Order by change frequency (optimize cache)
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./    # Less frequent
RUN npm ci
COPY . ./                 # More frequent

# Combine RUN commands to reduce layers
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Use multi-stage builds (see above)
# Don't run as root
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs
```

## Docker Compose

### Basic docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
    volumes:
      - ./data:/app/data

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Advanced docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://user:password@db:5432/myapp
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - frontend
      - backend

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    networks:
      - backend

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - web
    networks:
      - frontend

volumes:
  postgres_data:
  redis_data:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

### Compose Commands

```bash
# Start services
docker compose up
docker compose up -d  # detached

# Start with specific file
docker compose -f docker-compose.prod.yml up -d

# Stop services
docker compose stop
docker compose down

# Remove containers and networks (keep volumes)
docker compose down

# Remove everything including volumes
docker compose down -v

# Rebuild services
docker compose build
docker compose up --build

# View logs
docker compose logs
docker compose logs -f web
docker compose logs --tail=100

# List services
docker compose ps

# Execute command in service
docker compose exec web ls -la
docker compose exec -T web cat file.txt

# Scale service
docker compose up -d --scale web=3

# Run one-off command
docker compose run web npm test

# Pull images
docker compose pull

# Config validation
docker compose config
docker compose config --quiet
```

### Development with Compose

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  web:
    build:
      context: .
      target: development
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DEBUG=true
    command: npm run dev
    ports:
      - "3000:3000"
    stdin_open: true
    tty: true
```

```bash
# Start dev environment
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

## Debugging

### Logs & Monitoring

```bash
# View container logs
docker logs mycontainer
docker logs -f mycontainer  # follow
docker logs --tail 100 mycontainer
docker logs --since 1h mycontainer

# Docker daemon logs (Linux)
sudo journalctl -u docker -f

# Resource usage
docker stats
docker stats mycontainer
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# Events
docker events
docker events --since '1h'
```

### Container Inspection

```bash
# Inspect container
docker inspect mycontainer
docker inspect mycontainer --format='{{.NetworkSettings.IPAddress}}'

# View processes
docker top mycontainer

# Compare container with image
docker diff mycontainer

# Port mappings
docker port mycontainer
```

### Networking Debugging

```bash
# List networks
docker network ls

# Inspect network
docker network inspect bridge

# Create network
docker network create mynetwork

# Connect container to network
docker network connect mynetwork mycontainer

# DNS resolution
docker exec mycontainer nslookup other-container
```

### Shell Access

```bash
# Interactive shell
docker exec -it mycontainer /bin/sh
docker exec -it mycontainer /bin/bash

# One-off commands
docker exec mycontainer ls /app
docker exec -w /app mycontainer npm test
```

### Troubleshooting Commands

```bash
# Check why container exited
docker inspect mycontainer --format='{{.State.ExitCode}}'
docker inspect mycontainer --format='{{.State.Error}}'

# Check container health
docker inspect --format='{{.State.Health.Status}}' mycontainer

# Copy files for analysis
docker cp mycontainer:/app/logs ./logs

# Run debug image
docker run --rm -it --privileged --pid=host mycontainer nsenter -t 1 -m -u -i -n sh
```

## Tips & Best Practices

1. **Always tag images**: Use meaningful tags, not `latest`
2. **Use `.dockerignore`**: Exclude unnecessary files
3. **Multi-stage builds**: Reduce final image size
4. **Don't run as root**: Use USER directive
5. **Health checks**: Add for production containers
6. **Log rotation**: Configure in daemon.json
7. **Security scanning**: Scan images for vulnerabilities
8. **Use Compose for multi-container**: Easier than manual linking

```json
# /etc/docker/daemon.json for log rotation
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```
