# PHP API Docker

Lightweight PHP 8.2 + Apache container with MySQL/MariaDB support. Designed for offline/air-gapped environments.

## Includes

- PHP 8.2
- Apache web server
- `mysqli` extension
- `pdo` + `pdo_mysql` extensions
- `mod_rewrite` enabled

## Quick Start (Online)

```bash
docker compose up -d --build
```

Access: `http://localhost:8089`

## Offline Deployment

### On a PC with internet:

```bash
# Build and export image
docker build -t php-apache-mysql .
docker save php-apache-mysql -o php-apache-mysql.tar
```

### On offline PC:

```bash
# 1. Copy php-apache-mysql.tar and this project to the offline PC

# 2. Load image
docker load -i php-apache-mysql.tar

# 3. Put your PHP files in html/ folder
cp your-api.php html/

# 4. Start
docker compose up -d

# 5. Access
# http://PC-IP:8089/your-api.php
```

## Configuration

### Change port
Edit `docker-compose.yml`, change `8089:80` to your preferred port.

### Add PHP files
Put all PHP files in the `html/` folder. They are mounted into the container at `/var/www/html`.

### Connect to database
In your PHP code:
```php
$conn = new mysqli("DB_HOST", "DB_USER", "DB_PASS", "DB_NAME");
```

- If database is on the same machine: use the host machine's IP (not `localhost`)
- If database is in another Docker container on the same network: use the container name

## Pre-built Image

Download `php-apache-mysql.tar` from [Releases](https://github.com/minh0607/php-api-docker/releases) — no internet needed on the target PC.

## License

MIT
