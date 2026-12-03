# Executor for Unraid

Community-maintained DockerMan template for [Executor](https://executor.sh/).
Uses the upstream self-host image. No custom image, Docker socket, privileged mode, or separate database is required.

Status: tested on Unraid (DockerMan template parsing, container health, restart persistence, loopback isolation, Tailscale Serve HTTPS, owner setup, app deployment, and OAuth MCP). Not yet submitted to Community Applications.

Maintained by [itsrainingmani](https://github.com/itsrainingmani). Report template issues in [this repository](https://github.com/itsrainingmani/executor-unraid/issues). The template references Executor's hosted icon (`https://executor.sh/favicon-192.png`).

## Install privately with Tailscale

1. Enable HTTPS for your tailnet. Confirm Tailscale runs on the Unraid host.
2. Copy `templates/executor.xml` to `/boot/config/plugins/dockerMan/templates-user/my-executor.xml`.
3. Open **Docker > Add Container** and select the Executor user template.
4. Choose persistent appdata, preferably on an SSD-backed share. Set **External origin** to your exact Tailscale HTTPS origin, such as `https://your-server.your-tailnet.ts.net:4443`.
5. Apply the template. It publishes container port 4400 only on host `127.0.0.1:4400`. The fixed binding is in **Extra Parameters**. If that host port is occupied, change it there and in the proxy command below.
6. Before enabling Serve, restrict access to your own devices with your tailnet policy. The first successful setup creates the owner. On the Unraid host, run:

```sh
tailscale serve --bg --https=4443 http://127.0.0.1:4400
tailscale serve status
```

7. Open the exact external origin and finish owner setup. Then allow your intended devices to access it. Use `<external-origin>/mcp` in your MCP clients and complete Executor authentication.

The Docker WebUI shortcut is intentionally omitted: the external origin is user-specific and the loopback port cannot be opened directly from another device. Bookmark your configured HTTPS origin.

## Verify

```sh
docker inspect Executor --format '{{.State.Health.Status}}'
curl --fail http://127.0.0.1:4400/health
```

Wait for HTTP 200 and `{"status":"ok"}`. From another tailnet device, check the same `/health` path over HTTPS, sign in, and make an authenticated MCP read. Test a restart and confirm stored apps remain.

## Updates and backups

The template pins the documented release `2.0.0-beta.79` for reproducible installs. Update the image tag deliberately after reviewing upstream release notes. Back up all of `/app/data` before upgrading, including the database and generated encryption keys. Stop the container for a consistent filesystem backup. Keep backup access restricted because it contains account data and keys. Do not delete appdata when replacing the container.

Do not set PUID/PGID: this template makes no claim that upstream supports them. The container runs with its upstream default user.

## Limitations

Tailscale Serve keeps the endpoint private. Every MCP client host must reach the tailnet. External webhook senders cannot reach it. Executor app web pages require a separate wildcard domain configuration. Skills-only apps work through MCP without that app domain.

Existing Desktop Local data is separate. Copy apps such as `my-skills` and reconnect provider accounts through supported migration flows; do not copy an unrelated live desktop database into this container.

## Community Applications publication

Before submission:

- [x] Confirm the public repository URLs and icon (`https://executor.sh/favicon-192.png`) are reachable. The repository is `itsrainingmani/executor-unraid`.
- [x] Test installation through DockerMan on Unraid, persistence after restart, HTTPS login, app deployment, and OAuth MCP access from another device.
- [ ] Run the Community Applications portal's Validate and Scan, resolve any findings, then submit for moderation.

Local XML parsing does not replace CA validation or an Unraid installation test.

## Sources

- https://executor.sh/docs/run/self-host
- https://executor.sh/docs/run/self-host/deploy#private-access-with-tailscale
- https://ca.unraid.net/submit/help
- https://ca.unraid.net/submit/help/xml-field-reference

The MIT license in this repository covers this template and documentation, not upstream Executor or its trademarks.
