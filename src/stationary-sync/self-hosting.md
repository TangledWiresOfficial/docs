# Self hosting

If you don't want to use the official TangledWires Stationary Sync service, you can run your own instance.

We only support running Stationary Sync in production using the Docker image or Helm chart.

## Setup

Before setting up Stationary Sync, you must have an OIDC compatible account service running. This guide assumes you are using [Keycloak](https://www.keycloak.org/), but Sync should work with similar platforms such as [authentik](https://goauthentik.io/) or [Pocket ID](https://pocket-id.org/).

In Keycloak, create a public client:

![Form showing "Client authentication" disabled](./assets/keycloak-public-client.png)

Set the list of valid redirect URIs and the list of web origins to:
- `https://stationary.tangledwires.co.uk/*`
- `stationary://*`
- `http://tauri.localhost/*`
- `http://localhost:1420/*`

![List of valid redirect URIs and web origins](./assets/keycloak-login-settings.png)

Once you have created the client, go to "Client scopes &gt; &lt;client&gt;-dedicated", then press "Configure a new mapper", and choose "Audience".

![List of mappings with "Audience" circled](./assets/keycloak-mapper-list.png)

Set the name to whatever you like, then click "Select client" and choose the client you created earlier.

![Mapper configuration page showing "Name" set to "stationary-sync-aud" and "Included Client Audience" set to "stationary-sync"](./assets/keycloak-mapper-config.png)

When configuring Stationary Sync, the "audience" is the ID of the client you created, and the "issuer" is your account service. For Keycloak, the issuer will be "https://&lt;keycloak-server&gt;/realms/&lt;realm&gt;".

### Docker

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

### Helm

```shell
helm install stationary-sync oci://ghcr.io/tangledwiresofficial/stationary-sync-chart
```

See the full list of values [here](https://github.com/TangledWiresOfficial/stationary-sync/blob/main/chart/values.yaml).

## Usage

In Stationary, go to "Settings &gt; Advanced settings" and enter the URL to your Stationary Sync server, then press save.

![Settings page showing a text input labeled "Custom Stationary Sync server"](./assets/stationary-settings.png)

## Troubleshooting

<details>
<summary>"Your custom sync server is trying to use the official TangledWires account service, which is not allowed for security reasons."</summary>

This error occurs when trying to login to a self-hosted Stationary Sync server and that server has `auth.issuer` (for Helm) or `STATIONARY_SYNC_AUTH_ISSUER` (for Docker) set to `auth.tangledwires.co.uk`. We don't allow this for security reasons, as it could allow an malicious server to steal account tokens.

Solution: In your server config, change `auth.issuer` (for Helm) or `STATIONARY_SYNC_AUTH_ISSUER` (for Docker) to your own account service.
</details>
