# Developer Documentation

This guide explains how to set up, build, and develop the Inception project.

## Prerequisites

### Required Software
- **Docker Engine**: 20.10 or higher
- **Docker Compose**: 2.0 or higher (plugin version preferred)
- **GNU Make**: 4.x
- **Git**: 2.x
- **Text Editor**: VS Code, vim, or preferred IDE

### System Requirements
- Linux-based OS (Ubuntu 20.04+, Debian 11+, or similar)
- Minimum 4GB RAM (8GB recommended)
- 10GB free disk space
- sudo/root access for Docker

### Installing Docker
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker

# Verify installation
docker --version
docker compose version
```

## Environment Setup from Scratch

### 1. Clone Repository
```bash
git clone <repository-url>
cd inception
```

### 2. Create Environment File
```bash
cd srcs
cp .env.example .env
```

### 3. Configure Environment Variables
Edit `srcs/.env`:

```bash
# Domain Configuration
DOMAIN_NAME=sel-maaq.42.fr

# MariaDB Configuration
DB_NAME=wordpress
DB_USER=wpuser
DB_PASSWORD=secure_db_password_here
DB_ROOT_PASSWORD=secure_root_password_here

# WordPress Configuration
WP_ADMIN_USER=admin
WP_ADMIN_PASSWORD=secure_admin_password_here
WP_ADMIN_EMAIL=admin@example.com

WP_USER=user
WP_USER_PASSWORD=secure_user_password_here
WP_USER_EMAIL=user@example.com

WP_TITLE=Inception Project
WP_URL=https://sel-maaq.42.fr

# Redis Configuration
REDIS_HOST=redis

# FTP Configuration
FTP_USER=ftpuser
FTP_PASSWORD=secure_ftp_password_here
```

**Security Note**: Use strong passwords (16+ characters) in production. Never commit `.env` to version control.

### 4. Configure Host File
Add domain to `/etc/hosts`:
```bash
echo "127.0.0.1 sel-maaq.42.fr" | sudo tee -a /etc/hosts
```

### 5. Create Data Directories
```bash
mkdir -p /home/sel-maaq/data/{mariadb,wordpress,adminer}
```

## Building the Project

### Using Makefile

**Full Build:**
```bash
make
# Equivalent to: docker compose -f srcs/docker-compose.yml up -d --build
```

**Rebuild from Scratch:**
```bash
make re
# Stops containers, removes everything, rebuilds, and starts
```

**Stop Services:**
```bash
make down
# Stops containers but keeps volumes
```

**Clean Containers:**
```bash
make clean
# Stops and removes containers
```

**Full Cleanup:**
```bash
make fclean
# Removes containers, volumes, networks, and data directories
```

### Manual Docker Compose Commands

**Build all images:**
```bash
docker compose -f srcs/docker-compose.yml build
```

**Build specific service:**
```bash
docker compose -f srcs/docker-compose.yml build nginx
```

**Start services:**
```bash
docker compose -f srcs/docker-compose.yml up -d
```

**View build output:**
```bash
docker compose -f srcs/docker-compose.yml up --build
```

**Stop services:**
```bash
docker compose -f srcs/docker-compose.yml down
```

**Stop and remove volumes:**
```bash
docker compose -f srcs/docker-compose.yml down -v
```

## Container Management

### Inspecting Containers

**List running containers:**
```bash
docker ps
docker compose -f srcs/docker-compose.yml ps
```

**View logs:**
```bash
# All services
docker compose -f srcs/docker-compose.yml logs

# Specific service
docker compose -f srcs/docker-compose.yml logs nginx

# Follow logs in real-time
docker compose -f srcs/docker-compose.yml logs -f

# Last 100 lines
docker compose -f srcs/docker-compose.yml logs --tail=100
```

**Access container shell:**
```bash
docker exec -it srcs-nginx-1 /bin/sh
docker exec -it srcs-wordpress-1 /bin/bash
docker exec -it srcs-mariadb-1 /bin/bash
```

### Service-Specific Commands

**WordPress (WP-CLI):**
```bash
# List users
docker exec srcs-wordpress-1 wp user list --allow-root

# Install plugin
docker exec srcs-wordpress-1 wp plugin install <plugin-name> --activate --allow-root

# Update core
docker exec srcs-wordpress-1 wp core update --allow-root

# Clear cache
docker exec srcs-wordpress-1 wp cache flush --allow-root
```

**MariaDB:**
```bash
# Access MySQL shell
docker exec -it srcs-mariadb-1 mysql -u root -p

# Dump database
docker exec srcs-mariadb-1 mysqldump -u root -p wordpress > backup.sql

# Restore database
docker exec -i srcs-mariadb-1 mysql -u root -p wordpress < backup.sql
```

**Redis:**
```bash
# Access Redis CLI
docker exec -it srcs-redis-1 redis-cli

# Test connection
docker exec srcs-redis-1 redis-cli ping

# View cache statistics
docker exec srcs-redis-1 redis-cli INFO stats

# Clear cache
docker exec srcs-redis-1 redis-cli FLUSHALL
```

**NGINX:**
```bash
# Test configuration
docker exec srcs-nginx-1 nginx -t

# Reload configuration
docker exec srcs-nginx-1 nginx -s reload

# View access logs
docker exec srcs-nginx-1 tail -f /var/log/nginx/access.log
```

## Volume Management

### Listing Volumes
```bash
docker volume ls
```

### Inspecting Volume
```bash
docker volume inspect srcs_db_data
```

### Backing Up Volumes
```bash
# Backup MariaDB data
sudo tar -czf db-backup-$(date +%F).tar.gz /home/sel-maaq/data/mariadb

# Backup WordPress data
sudo tar -czf wp-backup-$(date +%F).tar.gz /home/sel-maaq/data/wordpress
```

### Restoring Volumes
```bash
# Stop services first
make down

# Restore data
sudo tar -xzf db-backup-YYYY-MM-DD.tar.gz -C /home/sel-maaq/data/
sudo tar -xzf wp-backup-YYYY-MM-DD.tar.gz -C /home/sel-maaq/data/

# Restart services
make
```

## Data Persistence

### Storage Locations

**Bind Mounts (Host → Container):**

| Service | Host Path | Container Path | Purpose |
|---------|-----------|----------------|---------|
| MariaDB | `/home/sel-maaq/data/mariadb` | `/var/lib/mysql` | Database files |
| WordPress | `/home/sel-maaq/data/wordpress` | `/var/www/html` | WordPress files |
| Adminer | `/home/sel-maaq/data/adminer` | `/var/www/html` | Adminer sessions |

**Why Bind Mounts?**
- Direct host access for backups
- Easy file editing without container access
- Project requirement compliance

### Data Lifecycle

**Initial Build:**
1. Docker creates containers
2. Entrypoint scripts initialize services
3. Data written to host directories via bind mounts

**Restart:**
1. Containers stop but data persists on host
2. New containers mount existing data
3. Services resume with previous state

**Cleanup:**
- `make down`: Stops containers, keeps data
- `make clean`: Removes containers, keeps data
- `make fclean`: Removes everything including data

## Network Architecture

### Network Configuration
```yaml
networks:
  inception:
    driver: bridge
```

**Bridge Network Characteristics:**
- Isolated from host network by default
- Automatic DNS resolution (container name → IP)
- Controlled port exposure via `ports` directive

### Service Communication

**Internal (Container to Container):**
- WordPress → MariaDB: `mariadb:3306`
- WordPress → Redis: `redis:6379`
- NGINX → WordPress: `wordpress:9000`

No port mapping needed for internal communication.

**External (Host to Container):**
- Host:443 → NGINX:443
- Host:8443 → Website:443
- Host:8090 → cAdvisor:8080
- Host:21 → FTP:21

### Network Debugging

**List networks:**
```bash
docker network ls
```

**Inspect network:**
```bash
docker network inspect srcs_inception
```

**Test connectivity:**
```bash
# From WordPress to MariaDB
docker exec srcs-wordpress-1 ping mariadb

# From WordPress to Redis
docker exec srcs-wordpress-1 nc -zv redis 6379
```

## Development Workflow

### Making Changes

1. **Edit Dockerfile:**
   ```bash
   nano srcs/requirements/nginx/Dockerfile
   ```

2. **Rebuild specific service:**
   ```bash
   docker compose -f srcs/docker-compose.yml up -d --build nginx
   ```

3. **Test changes:**
   ```bash
   docker logs srcs-nginx-1
   curl -k https://sel-maaq.42.fr -I
   ```

### Adding New Services

1. **Create service directory:**
   ```bash
   mkdir -p srcs/requirements/bonus/newservice
   ```

2. **Create Dockerfile:**
   ```dockerfile
   FROM debian:bookworm
   RUN apt-get update && apt-get install -y package-name
   CMD ["command"]
   ```

3. **Add to docker-compose.yml:**
   ```yaml
   newservice:
     build: requirements/bonus/newservice
     container_name: srcs-newservice-1
     networks:
       - inception
     restart: always
   ```

4. **Build and test:**
   ```bash
   docker compose -f srcs/docker-compose.yml up -d --build newservice
   ```

### Debugging Containers

**Container won't start:**
```bash
# Check build logs
docker compose -f srcs/docker-compose.yml build nginx

# Check runtime logs
docker logs srcs-nginx-1

# Inspect container
docker inspect srcs-nginx-1
```

**Service not responding:**
```bash
# Check if process is running
docker exec srcs-nginx-1 ps aux

# Check port binding
docker port srcs-nginx-1

# Test from inside container
docker exec srcs-nginx-1 curl localhost:443
```

**Permission errors:**
```bash
# Check file ownership
docker exec srcs-wordpress-1 ls -la /var/www/html

# Fix permissions
docker exec srcs-wordpress-1 chown -R www-data:www-data /var/www/html
```

## Project Structure Details

```
inception/
├── Makefile                                    # Build automation
├── README.md                                   # Project documentation
├── USER_DOC.md                                 # User guide
├── DEV_DOC.md                                  # This file
├── srcs/
│   ├── docker-compose.yml                      # Service orchestration
│   ├── .env                                    # Environment variables (gitignored)
│   ├── .env.example                            # Environment template
│   └── requirements/
│       ├── mariadb/
│       │   ├── Dockerfile                      # MariaDB image definition
│       │   └── tools/
│       │       └── entrypoint.sh               # Database initialization
│       ├── nginx/
│       │   ├── Dockerfile                      # NGINX + SSL setup
│       │   └── conf/
│       │       └── nginx.conf                  # Server configuration
│       ├── wordpress/
│       │   ├── Dockerfile                      # WordPress + PHP-FPM
│       │   └── tools/
│       │       └── entrypoint.sh               # WordPress + Redis setup
│       └── bonus/
│           ├── redis/
│           │   └── Dockerfile                  # Redis cache
│           ├── adminer/
│           │   └── Dockerfile                  # Database UI
│           ├── website/
│           │   ├── Dockerfile                  # Static site
│           │   └── conf/
│           │       ├── nginx.conf
│           │       └── html/                   # Static files
│           ├── ftp/
│           │   ├── Dockerfile                  # FTP server
│           │   ├── conf/
│           │   │   └── vsftpd.conf
│           │   └── tools/
│           │       └── entrypoint.sh
│           └── cadvisor/
│               └── Dockerfile                  # Container monitoring
```

## CI/CD Considerations

### Pre-Deployment Checklist
- [ ] All `.env` variables configured
- [ ] SSL certificates valid (or Let's Encrypt configured)
- [ ] Firewall rules allow ports 443, 8443, 21, 8090
- [ ] Domain DNS points to server IP
- [ ] Backup strategy in place
- [ ] Monitoring configured (cAdvisor)

### Automated Testing
```bash
# Health check script
#!/bin/bash
services=(nginx wordpress mariadb redis adminer website ftp cadvisor)
for service in "${services[@]}"; do
    if docker ps | grep -q "srcs-$service-1"; then
        echo "✓ $service is running"
    else
        echo "✗ $service is down"
        exit 1
    fi
done
```

## Common Issues

### Build Failures
**Symptom**: `ERROR [internal] load metadata`
**Fix**: Check Dockerfile syntax, ensure base image exists

### Network Conflicts
**Symptom**: `Error starting userland proxy: listen tcp4 0.0.0.0:443: bind: address already in use`
**Fix**: Stop conflicting service using port (`sudo systemctl stop apache2`)

### Volume Permission Issues
**Symptom**: `Permission denied` in container logs
**Fix**: Ensure data directories owned by correct user:
```bash
sudo chown -R 999:999 /home/sel-maaq/data/mariadb
sudo chown -R www-data:www-data /home/sel-maaq/data/wordpress
```

### DNS Resolution Failures
**Symptom**: `Could not resolve host: mariadb`
**Fix**: Ensure all services on same network in docker-compose.yml

## Performance Optimization

### Redis Cache Tuning
Edit `requirements/bonus/redis/Dockerfile`:
```dockerfile
# Increase memory limit
RUN echo "maxmemory 512mb" >> /etc/redis/redis.conf
```

### NGINX Worker Optimization
Edit `requirements/nginx/conf/nginx.conf`:
```nginx
worker_processes auto;
worker_connections 1024;
```

### MariaDB Query Cache
```bash
docker exec srcs-mariadb-1 mysql -u root -p -e "SHOW VARIABLES LIKE 'query_cache%';"
```

## Additional Resources

- [Docker Compose File Reference](https://docs.docker.com/compose/compose-file/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [NGINX Configuration Guide](https://nginx.org/en/docs/beginners_guide.html)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [MariaDB Documentation](https://mariadb.com/kb/en/documentation/)
