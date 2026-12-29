# credfeto-git-services-docker

Docker compose for the git services: [workflow-mcp](https://github.com/credfeto/credfeto-workflow-mcp)
and [github-api-proxy](https://github.com/credfeto/credfeto-github-api-proxy).
`git-services-update.timer` keeps them on their `latest` images (see
[Scheduled updates](#scheduled-updates)).

| Service            | Image                                       | Host port           |
|--------------------|---------------------------------------------|---------------------|
| `workflow-mcp`     | `ghcr.io/credfeto/workflow-mcp:latest`      | `8091` (HTTPS)      |
| `github-api-proxy` | `ghcr.io/credfeto/github-api-proxy:latest`  | `3000`              |

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
```

`update` installs and starts `git-services-update.timer`, which runs `./update` once an hour (see
[Scheduled updates](#scheduled-updates)). `install` removes the old `credfeto-git-services.timer`,
which ran `./update` every five minutes. `reset` stops and removes the containers, prunes Docker,
runs `install`, then starts the stack again (`docker compose up -d --wait`).

## Required local files

- `workflow-mcp/appsettings-local.json`
- `proxy/credentials.json` (copy from `proxy/credentials.example.json`)
- `.env` (copy from `env.example`)

## Scheduled updates

`update` installs and enables `git-services-update.timer`, which runs `update` as root through
`git-services-update.service` once an hour, at a fixed minute with no random delay. Nothing else
updates the containers.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new
   `update` once.
2. When run by hand, or when the pull brought new commits, runs `install` (certificate, mounted
   file owners, firewalld rules, ingress firewall). A scheduled run with nothing new skips it, so
   the firewall is not reloaded every hour.
3. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`,
   which recreates only the containers whose image or config changed, then removes dangling
   images (`docker image prune -f`). A run with nothing new recreates nothing.
4. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/git-services-update.lock`, so they never overlap: a
manual run while the timer's run is active stops with an error, and a timer run while a manual one
is active is skipped. As root, `update` runs git as the checkout's owner, so the scheduled pull
leaves no root-owned files in the checkout.

| Variable        | Required | Default                              | Description                                                                 |
|-----------------|----------|--------------------------------------|-----------------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `0` | Minute past each hour (`0`-`59`) at which `git-services-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old
`WATCHTOWER_SCHEDULE` still in `.env` (`0 22 * * * *` or `22 * * * *` gives minute `22`), so a host
keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour.
A schedule whose minute is not a single number (such as the old default `0 * * * * *`, every
minute) stops `update` before it changes anything: set `UPDATE_MINUTE` instead. git-01 and git-02
must never update in the same minute, so give each its own (`:22` and `:57`). After changing
`UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers git-services-update.timer
journalctl -u git-services-update.service --since -1d
```

## Host firewall (ingress)

`install` (so a manual `update`, or one that pulled new commits) runs `firewall/configure` as root. It loads an
nftables table, `inet git_services_ingress`, through `git-services-ingress-firewall.service`, which
starts before Docker so there is no unfiltered window after a reboot. firewalld cannot filter
Docker-published ports (Docker DNATs them and firewalld accepts DNATed traffic before its own
rules), so the table hooks the forward path ahead of both and matches the original (published)
destination port.

Only the reverse proxies (`192.168.140.250`, `192.168.140.251` and `2a02:8010:61d5:140::250`,
`::251`) may open new connections to the published ports `3000` (github-api-proxy) and `8091`
(workflow-mcp). `install` also opens both ports in firewalld for private networks only.

`GIT_SERVICES_FIREWALL_ENFORCE` in `.env` picks the verdict for anything else:

- `false` (default): observation mode. Unmatched connections are allowed and logged with the prefix
  `git-services-ingress-unmatched:` (`journalctl -k --grep git-services-ingress-unmatched`).
- `true`: unmatched connections are dropped.

Run in observation mode first, check the log for legitimate callers, then set
`GIT_SERVICES_FIREWALL_ENFORCE=true` and run `./update`. `nft list table inet git_services_ingress`
shows the live rules.

## Update flow

Run the `update` script to pull the repo and redeploy containers (the timer runs it hourly). During
`install`, which a manual `update` runs:

- `certs/workflow-mcp.pfx` is created automatically (self-signed, with `openssl`) if it does not
  exist. If it exists as an empty directory, `install` removes it and recreates the file; a non-empty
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
