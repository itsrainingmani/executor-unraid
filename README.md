# Executor for Unraid

This repository holds a community-maintained Unraid DockerMan template for [Executor](https://executor.sh/). The template runs the upstream self-host image. It needs no custom image, Docker socket, privileged mode, or separate database.

[itsrainingmani](https://github.com/itsrainingmani) maintains this template. Report issues in [this repository](https://github.com/itsrainingmani/executor-unraid/issues).

## Install with Tailscale

1. Enable HTTPS for your tailnet, and confirm Tailscale runs on the Unraid host.
2. Copy `templates/executor.xml` to `/boot/config/plugins/dockerMan/templates-user/my-executor.xml`.
3. Open the Docker tab, select Add Container, and pick the Executor user template.
4. Pick a persistent appdata path on an SSD-backed share. Set External origin to your exact Tailscale HTTPS origin, such as `https://your-server.your-tailnet.ts.net:4443`.
5. Apply the template. It publishes container port 4400 on host `127.0.0.1:4400` via Extra Parameters. If another service uses port 4400, change the host port in Extra Parameters and in the Serve command below.
6. Restrict access to your own devices in your tailnet policy before starting Serve, because the first setup creates the owner account. On the Unraid host, run:

```sh
tailscale serve --bg --https=4443 http://127.0.0.1:4400
tailscale serve status
```

7. Open your External origin in a browser and finish owner setup. Allow your other devices to reach the server. Point your MCP clients at `<external-origin>/mcp` and complete Executor authentication.

This template omits the Docker WebUI shortcut because External origin differs per host and the loopback port is unreachable from other devices. Bookmark your External origin instead.

## Verify

```sh
docker inspect Executor --format '{{.State.Health.Status}}'
curl --fail http://127.0.0.1:4400/health
```

Wait for HTTP 200 and `{"status":"ok"}`. From another tailnet device, open `/health` over HTTPS, sign in, and run an authenticated MCP read. Restart the container and confirm your apps remain.

## Updates and backups

The template pins release `2.0.0-beta.79`. Review upstream release notes before changing the image tag. Stop the container and back up all of `/app/data`, including the database and encryption keys, before upgrading. Restrict access to those backups because they contain account data and keys. Keep the appdata directory when replacing the container.

Do not set PUID or PGID. Upstream does not document support for them, and the container runs as its default user.

## Sources

- https://executor.sh/docs/run/self-host
- https://executor.sh/docs/run/self-host/deploy#private-access-with-tailscale
- https://ca.unraid.net/submit/help
- https://ca.unraid.net/submit/help/xml-field-reference

The MIT license covers this template and documentation, not upstream Executor or its trademarks.
