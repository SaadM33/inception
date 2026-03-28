# Inception

*This project has been created as part of the 42 curriculum by sel-maaq.*

## Description

Inception is a system administration project focused on containerization and orchestration using Docker. The goal is to build a small infrastructure composed of multiple services running in isolated Docker containers, managed through Docker Compose. The project emphasizes understanding container technology, networking, data persistence, and secure configuration management.

The infrastructure includes a WordPress website served through NGINX with TLS encryption, backed by a MariaDB database. Five bonus services extend the functionality: Redis caching, Adminer database management, a static website, an FTP server, and cAdvisor for container monitoring.

## Instructions

### Prerequisites
- Docker Engine (20.10+)
- Docker Compose (2.0+)
- GNU Make
- sudo privileges

### Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd inception
   ```

2. Create environment file from template:
   ```bash
   cp srcs/.env.example srcs/.env
   ```

3. Edit `srcs/.env` with your configuration:
   - Set domain name (must be `<login>.42.fr` format)
   - Configure database credentials
   - Set WordPress admin credentials

4. Add domain to `/etc/hosts`:
   ```bash
   echo "127.0.0.1 sel-maaq.42.fr" | sudo tee -a /etc/hosts
   ```

### Build and Run
```bash
make        # Build and start all services
make re     # Rebuild everything from scratch
make down   # Stop services
make clean  # Stop and remove containers
make fclean # Full cleanup including volumes
```

### Access Points
- **WordPress**: https://sel-maaq.42.fr
- **Adminer**: https://sel-maaq.42.fr/adminer
- **Static Site**: https://localhost:8443
- **cAdvisor**: http://localhost:8090
- **FTP**: Port 21 (passive ports 21000-21010)

## Resources

### Documentation
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Specification](https://docs.docker.com/compose/compose-file/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [WordPress CLI](https://wp-cli.org/)
- [MariaDB Knowledge Base](https://mariadb.com/kb/en/)
- [Redis Documentation](https://redis.io/docs/)

### AI Usage
AI assistance (GitHub Copilot) was used for:
- **Debugging**: Identifying permission issues in NGINX configurations and FTP chroot setup
- **Configuration**: Generating baseline Docker Compose service definitions and NGINX conf templates
- **Documentation**: Structuring README files and explaining technical concepts
- **Code Review**: Suggesting optimizations in shell scripts (WordPress entrypoint, Redis integration)

All generated code was reviewed, tested, and adapted to project requirements. Core architectural decisions and implementation logic were human-designed.

## Project Description

### Docker Architecture

This project uses **Docker** to create isolated, reproducible environments for each service. Each component (NGINX, WordPress, MariaDB, Redis, etc.) runs in its own container with specific resource constraints and networking rules.

**Why Docker?**
- Isolation: Each service runs independently with its own filesystem and process space
- Portability: The entire stack runs identically across different systems
- Efficiency: Containers share the host OS kernel, using fewer resources than VMs
- Version Control: Infrastructure is defined as code in Dockerfiles and docker-compose.yml

### Sources and Design Choices

**Base Images**: All containers use official Debian Bookworm or Alpine Linux images as base layers.

**Custom Builds**: Every Dockerfile builds from scratch without using pre-built application images (e.g., no `wordpress:latest`), ensuring full control and transparency.

**Network Design**: All services communicate through a custom Docker bridge network (`inception`), isolated from the host while allowing controlled port exposure.

**SSL/TLS**: Self-signed certificates are generated during build for HTTPS on ports 443 and 8443.

**Data Persistence**: WordPress files and database data persist through bind mounts to `/home/sel-maaq/data/`.

### Technical Comparisons

#### Virtual Machines vs Docker

| Aspect | Virtual Machines | Docker Containers |
|--------|-----------------|-------------------|
| **Architecture** | Full OS virtualization with hypervisor | OS-level virtualization sharing kernel |
| **Startup Time** | Minutes (boot full OS) | Seconds (start process) |
| **Resource Usage** | Heavy (GB RAM, full OS overhead) | Lightweight (MB RAM, minimal overhead) |
| **Isolation** | Complete hardware isolation | Process and namespace isolation |
| **Use Case** | Running different OS kernels | Microservices and application deployment |

**Choice**: Docker is ideal for this project because services share the same Linux kernel and need quick deployment/scaling.

#### Secrets vs Environment Variables

| Aspect | Docker Secrets | Environment Variables |
|--------|----------------|----------------------|
| **Storage** | Encrypted at rest, in-memory in containers | Plain text in .env files and container config |
| **Security** | Designed for sensitive data (passwords, keys) | Visible in `docker inspect`, process lists |
| **Scope** | Docker Swarm required | Available in Compose and standalone |
| **Access** | Mounted as files in `/run/secrets/` | Loaded into process environment |

**Choice**: Environment variables are used here due to project constraints (Compose only, no Swarm). In production, secrets should use Docker Secrets or external vaults (HashiCorp Vault, AWS Secrets Manager).

#### Docker Network vs Host Network

| Aspect | Docker Bridge Network | Host Network |
|--------|----------------------|--------------|
| **Isolation** | Containers isolated, controlled exposure | Direct host network access, no isolation |
| **Port Mapping** | Map container ports to host (3306→3306) | Container uses host ports directly |
| **Security** | Services hidden by default, explicit exposure | All container ports exposed on host |
| **DNS** | Automatic service discovery by container name | Manual host IP configuration |

**Choice**: Custom bridge network (`inception`) provides isolation while enabling service-to-service communication via hostnames (e.g., `wordpress` connects to `mariadb:3306`).

#### Docker Volumes vs Bind Mounts

| Aspect | Docker Volumes | Bind Mounts |
|--------|----------------|-------------|
| **Management** | Managed by Docker CLI (`docker volume`) | Direct host path references |
| **Location** | Stored in Docker's storage area | User-specified host directory |
| **Portability** | Platform-independent path | Requires specific host paths |
| **Backup** | Requires Docker commands | Standard filesystem tools |

**Choice**: Bind mounts to `/home/sel-maaq/data/` are used per project requirements, allowing easy access for backups and direct file manipulation. Docker volumes would be preferred in production for better abstraction.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         Host System                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Docker Network: inception (bridge)         │   │
│  │                                                       │   │
│  │  ┌──────┐  ┌───────────┐  ┌────────┐  ┌──────┐     │   │
│  │  │NGINX │→ │ WordPress │→ │MariaDB │  │Redis │     │   │
│  │  │:443  │  │  +PHP-FPM │  │ :3306  │  │      │     │   │
│  │  └──┬───┘  └─────┬─────┘  └───┬────┘  └──┬───┘     │   │
│  │     │            │            │           │          │   │
│  │     ↓            ↓            ↓           ↓          │   │
│  │  [SSL]    [wp_data volume] [db_data] [cache]       │   │
│  │                                                       │   │
│  │  ┌────────┐  ┌────────┐  ┌─────┐  ┌─────────┐      │   │
│  │  │Adminer │  │Website │  │ FTP │  │cAdvisor │      │   │
│  │  │/adminer│  │ :8443  │  │ :21 │  │  :8090  │      │   │
│  │  └────────┘  └────────┘  └─────┘  └─────────┘      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Features

**Mandatory Services:**
- ✅ NGINX with TLSv1.2/1.3
- ✅ WordPress + PHP-FPM
- ✅ MariaDB

**Bonus Services:**
- ✅ Redis cache (WordPress Object Cache)
- ✅ Adminer (database management UI)
- ✅ Static website (separate NGINX instance)
- ✅ FTP server (vsftpd with passive mode)
- ✅ cAdvisor (container monitoring)

## Project Structure

```
inception/
├── Makefile                    # Build automation
├── srcs/
│   ├── docker-compose.yml      # Service orchestration
│   ├── .env                    # Configuration (not in git)
│   └── requirements/
│       ├── mariadb/            # Database container
│       ├── nginx/              # Reverse proxy + SSL
│       ├── wordpress/          # Application server
│       └── bonus/              # 5 bonus services
└── README.md                   # This file
```

## Troubleshooting

**Cannot connect to WordPress:**
- Verify domain in `/etc/hosts`: `127.0.0.1 sel-maaq.42.fr`
- Check NGINX logs: `docker logs srcs-nginx-1`

**Database connection errors:**
- Ensure MariaDB is healthy: `docker ps`
- Check credentials in `srcs/.env`

**Permission denied errors:**
- Verify data directory ownership: `sudo chown -R $(id -u):$(id -g) ~/data/`

**Port conflicts:**
- Check if ports 443, 8443, 21, 8090 are available
- Stop conflicting services: `sudo systemctl stop apache2`

## License

This project is part of the 42 School curriculum and follows its academic policies.
