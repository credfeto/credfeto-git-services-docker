# credfeto-git-services-docker

Docker compose for the git services: [workflow-mcp](https://github.com/credfeto/credfeto-workflow-mcp)
and [github-api-proxy](https://github.com/credfeto/credfeto-github-api-proxy), with a `watchtower`
that keeps them on their `latest` images.

| Service            | Image                                       | Host port           |
|--------------------|---------------------------------------------|---------------------|
| `watchtower`       | `nickfedor/watchtower:latest`               | none                |
| `workflow-mcp`     | `ghcr.io/credfeto/workflow-mcp:latest`      | `8091` (HTTPS)      |
| `github-api-proxy` | `ghcr.io/credfeto/github-api-proxy:latest`  | `3000`              |

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
```

`install` installs and starts `credfeto-git-services.timer`, which runs `./update` every five minutes.

## Required local files

- `workflow-mcp/appsettings-local.json`
- `proxy/credentials.json` (copy from `proxy/credentials.example.json`)
- `.env` (copy from `env.example`)

## Watchtower

`watchtower` only updates the containers labelled with its scope, `git-services`, so it can share a
host with other stacks that run their own `watchtower`. `WATCHTOWER_SCHEDULE` in `.env` is a 6-field
cron expression (seconds first); it defaults to `0 * * * * *` (every minute).

## Host firewall (ingress)

`install` and `update` (after `docker compose up`) run `firewall/configure` as root. It loads an
nftables table, `inet git_services_ingress`, through `git-services-ingress-firewall.service`, which
starts before Docker so there is no unfiltered window after a reboot. firewalld cannot filter
Docker-published ports (Docker DNATs them and firewalld accepts DNATed traffic before its own
rules), so the table hooks the forward path ahead of both and matches the original (published)
destination port.

Only the reverse proxies (`192.168.140.250`, `192.168.140.251` and `2a02:8010:61d5:140::250`,
`::251`) may open new connections to the published ports `3000` (github-api-proxy) and `8091`
(workflow-mcp). `update` also opens both ports in firewalld for private networks only.

`GIT_SERVICES_FIREWALL_ENFORCE` in `.env` picks the verdict for anything else:

- `false` (default): observation mode. Unmatched connections are allowed and logged with the prefix
  `git-services-ingress-unmatched:` (`journalctl -k --grep git-services-ingress-unmatched`).
- `true`: unmatched connections are dropped.

Run in observation mode first, check the log for legitimate callers, then set
`GIT_SERVICES_FIREWALL_ENFORCE=true` and run `./update`. `nft list table inet git_services_ingress`
shows the live rules.

## Update flow

Run the `update` script to pull the repo and redeploy containers. During `update`:

- `certs/workflow-mcp.pfx` is created automatically (self-signed, with `openssl`) if it does not
  exist. If it exists as an empty directory, `update` removes it and recreates the file; a non-empty
  directory fails with an explicit error.
- `certs/workflow-mcp.pfx` and `workflow-mcp/appsettings-local.json` have their owner set to
  `1654:1654`, the non-root `app` user the `workflow-mcp` image runs as, so the container can read
  them. Their modes are left unchanged because they may hold secrets.
- `workflow-mcp` serves HTTPS on host port `8091`, mapped to container port `8081`.
- When the pull brings a new commit, `update` re-runs itself, so new steps apply on the same run.

To regenerate the certificate, delete `certs/workflow-mcp.pfx`, run `./update`, then recreate the
container, because a running container's file bind mount keeps pointing at the old certificate:

```bash
sudo docker compose up -d --force-recreate workflow-mcp
```

## Moving from credfeto-notification-bot-docker

These services used to run from `credfeto-notification-bot-docker`. To move them:

1. In the old checkout, stop and remove the two containers, because their names are reused here:
   `sudo docker compose stop workflow-mcp github-api-proxy` then
   `sudo docker compose rm -f workflow-mcp github-api-proxy`.
2. Clone this repository and copy across, from the old checkout:
   - `workflow-mcp/appsettings-local.json`
   - `certs/workflow-mcp.pfx` (optional: `update` makes a new self-signed one if it is missing)
   - `proxy/credentials.json`
   - `.env`, renaming `NOTIFY_FIREWALL_ENFORCE` to `GIT_SERVICES_FIREWALL_ENFORCE`
3. Run `./install`, then `./update`.
4. Check both services answer through the reverse proxies before the old stack drops them.

On a new host, also point the reverse proxies' backends for ports `3000` and `8091` at it.

## Changelog

View [changelog](CHANGELOG.md).

## Contributing

See [contributing guidelines](CONTRIBUTING.md).

## Security

See [security policy](SECURITY.md).

## Licence

This project is licensed under the [MIT Licence](LICENSE).
