# Self hosting

If you don't want to use the official TangledWires Stationary Sync service, you can run your own instance.

We only support running Stationary Sync in production using the Docker image or Helm chart.

## Docker

Example Docker Compose file:

```yaml
# compose.yaml
services:
  app:
    image: ghcr.io/tangledwiresofficial/stationary-sync:latest
    ports:
      - 8080:80
    volumes:
      # If you decide to use a bind mount, the directory must be readable and writable by user 1000
      - stationary_sync_storage:/rails/storage
    environment:
      # Generate the value for this using 'openssl rand -hex 64'
      - SECRET_KEY_BASE=460edb626998093abbdf7e218b9587ca2f46a4d2b678daf7033dc8dabbc1df4815b6481098034f85e31fb73d63af3cbca5a9eb8766b90b2270039dd2f26d06b0
      - STATIONARY_SYNC_AUTH_AUDIENCE=stationary-sync
      - STATIONARY_SYNC_AUTH_ISSUER=https://auth.example.com
      # OPTIONAL: Set this to a comma separated list of reverse proxies/load balancers/other proxies between users and the app
      # - STATIONARY_SYNC_TRUSTED_PROXIES=127.0.0.1,127.0.0.2

volumes:
  stationary_sync_storage:
```

## Helm

```shell
helm install stationary-sync oci://ghcr.io/tangledwiresofficial/stationary-sync-chart
```

See the full list of values [here](https://github.com/TangledWiresOfficial/stationary-sync/blob/main/chart/values.yaml).
