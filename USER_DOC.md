# User Documentation

This guide explains how to use the Inception infrastructure as an end user or system administrator.

## Services Overview

The infrastructure provides the following services:

### Core Services
- **WordPress Website**: Content management system for creating and managing web content
- **NGINX Web Server**: Handles HTTPS requests and serves the WordPress site
- **MariaDB Database**: Stores WordPress content, users, and configuration

### Additional Services
- **Redis Cache**: Speeds up WordPress by caching database queries in memory
- **Adminer**: Web-based database management tool (similar to phpMyAdmin)
- **Static Website**: Separate portfolio/showcase site
- **FTP Server**: File transfer service for uploading/downloading WordPress files
- **cAdvisor**: Real-time monitoring dashboard for container performance

## Starting and Stopping

### Start All Services
```bash
cd /home/sel-maaq/1337/inception
make
```

Services will start in the background. Wait 30-60 seconds for full initialization.

### Stop All Services
```bash
make down
```

This stops containers but preserves data.

### Check Service Status
```bash
docker ps
```

Look for containers with "Up" status. All 8 services should be running.

### Restart Services
```bash
make re
```

This performs a full rebuild and restart.

## Accessing Services

### WordPress Website
- **URL**: https://sel-maaq.42.fr
- **Default Admin**: Username from `.env` file
- **Login Page**: https://sel-maaq.42.fr/wp-admin

Your browser will show a security warning (self-signed certificate). Click "Advanced" → "Proceed to site".

### Adminer (Database Management)
- **URL**: https://sel-maaq.42.fr/adminer
- **Server**: mariadb
- **Username**: Value of `DB_USER` from `.env`
- **Password**: Value of `DB_PASSWORD` from `.env`
- **Database**: Value of `DB_NAME` from `.env`

Use Adminer to:
- Browse database tables
- Execute SQL queries
- Export/import database backups
- Modify user permissions

### Static Website
- **URL**: https://localhost:8443
- No login required (public static content)

### Container Monitor (cAdvisor)
- **URL**: http://localhost:8090
- No authentication required
- Shows CPU, memory, network usage per container

### FTP Server
**Connection Details:**
- **Host**: sel-maaq.42.fr (or localhost)
- **Port**: 21
- **Username**: Value of `FTP_USER` from `.env`
- **Password**: Value of `FTP_PASSWORD` from `.env`
- **Protocol**: FTP (not SFTP)

**Using Command Line:**
```bash
ftp sel-maaq.42.fr
# Enter username and password
# Use 'passive' mode if behind NAT
```

**Using FileZilla:**
1. Host: `ftp://sel-maaq.42.fr`
2. Username: From `.env`
3. Password: From `.env`
4. Port: 21
5. Enable "Passive mode" in Transfer Settings

## Managing Credentials

### Locating Credentials
All credentials are stored in:
```
/home/sel-maaq/1337/inception/srcs/.env
```

### Credential Types

**Database Access:**
- `DB_NAME`: Database name (e.g., wordpress)
- `DB_USER`: Database username
- `DB_PASSWORD`: Database password
- `DB_ROOT_PASSWORD`: MariaDB root password

**WordPress Admin:**
- `WP_ADMIN_USER`: WordPress administrator username
- `WP_ADMIN_PASSWORD`: WordPress admin password
- `WP_ADMIN_EMAIL`: Admin email address

**WordPress User:**
- `WP_USER`: Regular WordPress user
- `WP_USER_PASSWORD`: User password
- `WP_USER_EMAIL`: User email

**FTP Access:**
- `FTP_USER`: FTP username
- `FTP_PASSWORD`: FTP password

### Changing Credentials

**⚠️ Warning**: Changing credentials requires rebuilding containers.

1. Edit `srcs/.env`:
   ```bash
   nano srcs/.env
   ```

2. Modify desired values

3. Rebuild and restart:
   ```bash
   make fclean  # Remove old data
   make         # Rebuild with new credentials
   ```

**Important**: `make fclean` deletes all data including WordPress posts and database content.

## Verifying Services

### Quick Health Check
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

All containers should show "Up" status.

### Detailed Service Tests

**Test WordPress:**
```bash
curl -k https://sel-maaq.42.fr -I
```
Expected: `HTTP/2 200` or `HTTP/2 301`

**Test Database:**
```bash
docker exec srcs-mariadb-1 mysqladmin ping -p<DB_ROOT_PASSWORD>
```
Expected: `mysqld is alive`

**Test Redis:**
```bash
docker exec srcs-redis-1 redis-cli ping
```
Expected: `PONG`

**Test FTP:**
```bash
nc -zv localhost 21
```
Expected: `Connection to localhost 21 port [tcp/ftp] succeeded!`

### View Service Logs

**NGINX logs:**
```bash
docker logs srcs-nginx-1
```

**WordPress logs:**
```bash
docker logs srcs-wordpress-1
```

**MariaDB logs:**
```bash
docker logs srcs-mariadb-1
```

**All logs combined:**
```bash
docker-compose -f srcs/docker-compose.yml logs -f
```
(Press Ctrl+C to exit)

## Common Tasks

### Backup WordPress Data
```bash
# Backup uploads and themes
sudo tar -czf wordpress-backup-$(date +%F).tar.gz /home/sel-maaq/data/wordpress

# Backup database
docker exec srcs-mariadb-1 mysqldump -u root -p<DB_ROOT_PASSWORD> wordpress > db-backup-$(date +%F).sql
```

### Restore from Backup
```bash
# Restore files
sudo tar -xzf wordpress-backup-YYYY-MM-DD.tar.gz -C /

# Restore database
docker exec -i srcs-mariadb-1 mysql -u root -p<DB_ROOT_PASSWORD> wordpress < db-backup-YYYY-MM-DD.sql
```

### Clear WordPress Cache
```bash
docker exec srcs-wordpress-1 wp cache flush --allow-root
docker exec srcs-redis-1 redis-cli FLUSHALL
```

### Update WordPress Core
```bash
docker exec srcs-wordpress-1 wp core update --allow-root
```

### Reset Admin Password
```bash
docker exec srcs-wordpress-1 wp user update admin --user_pass=newpassword123 --allow-root
```

## Troubleshooting

### "Connection Refused" Errors
- Check if services are running: `docker ps`
- Verify `/etc/hosts` contains: `127.0.0.1 sel-maaq.42.fr`
- Check firewall rules: `sudo ufw status`

### "502 Bad Gateway"
- WordPress container may be starting: wait 30 seconds and retry
- Check logs: `docker logs srcs-wordpress-1`

### "Access Denied" in Adminer
- Verify database credentials in `srcs/.env`
- Use `mariadb` as server name (not `localhost`)
- Check MariaDB is running: `docker ps | grep mariadb`

### FTP "Connection Timeout"
- Ensure passive mode is enabled in FTP client
- Check ports 21 and 21000-21010 are not blocked
- Verify FTP container is running: `docker ps | grep ftp`

### SSL Certificate Warnings
This is expected behavior with self-signed certificates. For production:
1. Obtain certificates from Let's Encrypt
2. Replace certificate files in NGINX container
3. Update NGINX configuration

## Data Locations

Persistent data is stored on the host at:
- **WordPress files**: `/home/sel-maaq/data/wordpress/`
- **Database data**: `/home/sel-maaq/data/mariadb/`
- **Adminer sessions**: `/home/sel-maaq/data/adminer/`

These directories are mounted into containers as volumes. Direct file edits will reflect immediately in running services.
