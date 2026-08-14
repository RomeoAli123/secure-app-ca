# Secure Public-Facing Application Platform

This project is a small security-focused application platform created for the Enterprise Security CA. It runs on Ubuntu Server LTS using Docker Compose.

## Architecture

The platform contains three services:

- **Reverse proxy:** Nginx is the only service that publishes a host port.
- **Public application:** Available through the reverse proxy at `/`.
- **Protected admin service:** Available through the reverse proxy at `/admin/` and requires authentication.

Two Docker networks separate the services:

- `public_net` connects the reverse proxy and public application.
- `protected_net` connects the reverse proxy and admin service.

The application and admin containers do not publish host ports. This prevents users from bypassing the reverse proxy.

## Requirements

- Ubuntu Server LTS
- Docker Engine
- Docker Compose plugin
- `apache2-utils` for creating the local authentication file

Install the authentication utility if required:

```bash
sudo apt update
sudo apt install apache2-utils
```

## Local Configuration

Copy the safe example environment file:

```bash
cp .env.example .env
```

Create the local password file:

```bash
htpasswd -c proxy/.htpasswd caadmin
chmod 644 proxy/.htpasswd
```

The command securely prompts for a password. Do not place the password in the Compose file, README, screenshots or Git repository.

The real `.env` and `proxy/.htpasswd` files are excluded by `.gitignore`.

## Start the Platform

Build and start all services:

```bash
docker compose up -d --build
```

Check their status:

```bash
docker compose ps
```

All three services should show as running and healthy.

## Access the Platform

Public application:

```text
http://localhost:8080/
```

Protected admin service:

```text
http://localhost:8080/admin/
```

The admin route should reject unauthenticated requests and allow requests containing valid credentials.

## Useful Tests

Test the public application:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080/
```

Test blocked admin access:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080/admin/
```

Test authenticated admin access without placing the password in terminal history:

```bash
curl -s -u caadmin -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080/admin/
```

View reverse-proxy logs:

```bash
docker compose logs --tail=50 reverse-proxy
```

Detailed test outcomes are recorded in `evidence/test-results/tests.md`.

## Stop the Platform

```bash
docker compose down
```

## Security Notes

- Only the reverse proxy publishes a host port.
- Backend services are separated using Docker networks.
- The admin route requires authentication.
- Real secrets are excluded from the repository.
- Nginx and Docker logs provide operational evidence.
- This is an educational prototype, not a production deployment.
- A production version should use HTTPS, stronger centralised identity, vulnerability scanning, rate limiting, monitoring and secure secret management.

