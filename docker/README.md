# testWare Docker deployment

The `thermocontrol/testware` image contains the application and Apache/PHP 8.5. PostgreSQL is a separate service. The image serves HTTP on port 80 by default; it contains no certificate or private key.

Create `app.env` and `db.env` beside the Compose file. Use the same database name, username and password in both files, and replace every example value:

`app.env`:

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://testware.example.org
DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=testware
DB_USERNAME=testWareDbUser
DB_PASSWORD=replace-with-a-unique-secret
```

`db.env`:

```dotenv
POSTGRES_DB=testware
POSTGRES_USER=testWareDbUser
POSTGRES_PASSWORD=replace-with-the-same-unique-secret
```

Do not commit these files. Protect them on the host and use your deployment platform's secret store where available.

## Recommended: terminate TLS at a reverse proxy

Use the same image for internet-facing and closed-network deployments. The reverse proxy forwards HTTP to the app container and owns the TLS configuration.

- Internet-connected system: use a public certificate, for example through Certbot on the reverse proxy.
- Closed network: use a certificate issued by the organization's internal CA. This does not require WAN access.
- If no CA is available, a per-installation self-signed certificate can be used, but clients must explicitly trust it.

Do not publish the app container's port 80 or 443 directly to the internet when a reverse proxy is in front of it. Connect the proxy and app to a private Docker network instead.

Example Compose setup; replace `reverse-proxy` with the network used by your proxy:

```yaml
services:
  app:
    image: thermocontrol/testware:1.82.29
    restart: unless-stopped
    env_file: app.env
    expose:
      - "80"
    volumes:
      - testware-files:/var/www/html/storage/app
    depends_on:
      db:
        condition: service_healthy
    networks:
      - reverse-proxy
      - backend

  db:
    image: postgres:14
    restart: unless-stopped
    env_file: db.env
    volumes:
      - testware-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

volumes:
  testware-files:
  testware-db-data:

networks:
  reverse-proxy:
    external: true
    name: reverse-proxy
  backend:
    internal: true
```

The external network must already exist and the reverse-proxy container must also join it. For example, create it with `docker network create reverse-proxy` if your proxy has not created it already.

Set `APP_URL` to the public HTTPS URL in `app.env`, and set the matching database credentials in `app.env` and `db.env`. Keep these files outside the image and restrict their filesystem permissions. Configure the reverse proxy to forward the original `Host` and `X-Forwarded-*` headers.

## Optional: Apache terminates TLS directly

If no reverse proxy is available, Apache can serve HTTPS directly. This is a runtime option; it does not require a separate image or build argument.

1. Obtain a certificate and private key from an internal CA. In an isolated network, a self-signed certificate must be distributed and trusted by client devices.
2. Copy [`docker/configs/testware-ssl.conf.example`](https://raw.githubusercontent.com/daniel-koertvelyessy/testware/main/docker/configs/testware-ssl.conf.example) to a host-side `tls/testware-ssl.conf`. Set `ServerName` to the hostname clients use.
3. Add the following mounts and port mapping to the app service from the previous Compose example:

```yaml
services:
  app:
    image: thermocontrol/testware:1.82.29
    ports:
      - "443:443"
    volumes:
      - ./tls/testware-ssl.conf:/etc/apache2/tls-enabled/testware-ssl.conf:ro
      - ./tls/fullchain.pem:/run/secrets/testware-fullchain.pem:ro
      - ./tls/privkey.pem:/run/secrets/testware-privkey.pem:ro
```

If there is no reverse proxy, remove the app's `reverse-proxy` network entry from the Compose example; keep its `backend` network so it can still reach PostgreSQL. Set `APP_URL` to the HTTPS hostname in `app.env`.

Apache runs as `www-data` (UID/GID 33), so both files must be readable by that user. On Linux, one option is to set the private key to group 33 with mode `0440`; keep the Compose mounts read-only. Do not make the private key world-readable. Verify permissions with `docker compose exec app test -r /run/secrets/testware-privkey.pem`.

Port 443 has no TLS virtual host unless the configuration file is mounted. Do not publish port 443 in the reverse-proxy setup above.

For stable deployments, pin `image` to a published version tag instead of `latest`.

## Start and install

Start the services with `docker compose up -d`. Initialize a fresh database and create the first administrator with:

```bash
docker compose exec app php artisan testware:install
```

The Dockerfile and `docker/README.md` are also the source material for the Docker Hub description.
