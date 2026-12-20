# Logs: kept 14 days, then deleted

A privacy policy should say how long the server keeps its logs, and the server should then actually delete them.
By default Docker keeps each container's log in a file next to the container, trimmed by size only (or not at
all), and on Ubuntu a copy also lands in `/var/log/syslog`, which is kept for weeks. This recipe sends every
container's log to the server's journal (systemd's log store) and tells the journal to delete entries after 14
days.

Two parts: a setting in [../server-stack/docker-compose.yml](../server-stack/docker-compose.yml) (already there),
and a one-time step on the server.

## 1. The containers log to the journal (already in the compose file)

```yaml
x-logging: &logging
  driver: journald
  options:
    tag: "app-{{.Name}}"
    cache-disabled: "true"

services:
  postgres:
    ...
    logging: *logging
```

- **`driver: journald`:** each line goes to the journal instead of a file beside the container.
- **`tag`:** names each line after its container, so `journalctl` can tell them apart.
- **`cache-disabled`:** otherwise Docker also keeps its own copy per container for `docker compose logs`, trimmed
  only by size. Without it, `docker compose logs` still works: it reads from the journal.
- **Every service** needs `logging: *logging`; one without it keeps logging the old way.

> **Snag: the first deploy with this setting recreates every container,** the database too (a few seconds'
> break). Their old log files go with the old containers. Do it at a quiet time.

## 2. The journal deletes entries after 14 days (server, once)

Do this **before** a privacy policy that promises it goes live:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nMaxRetentionSec=14day\nMaxFileSec=1day\nForwardToSyslog=no\n' | sudo tee /etc/systemd/journald.conf.d/zz-app.conf
sudo systemctl restart systemd-journald
systemd-analyze cat-config systemd/journald.conf | tail -6
```

The last command should end with:

```
# /etc/systemd/journald.conf.d/zz-app.conf
[Journal]
MaxRetentionSec=14day
MaxFileSec=1day
ForwardToSyslog=no
```

Restarting the journal doesn't touch the containers: nothing goes down.

- **`MaxRetentionSec=14day`:** the journal deletes whole files once their newest entry is that old.
- **`MaxFileSec=1day`:** a new file each day, so a file's newest entry is never far from its oldest, and nothing
  stays much past 15 days. Without it, one file can hold weeks and lives until all of it is old enough.
- **`ForwardToSyslog=no`:** stops the copy into `/var/log/syslog`.
- This applies to everything in the server's journal, not just your app.

> **Snag (seen for real): name the file `zz-…`.** The first try used `peekry.conf`, and the check printed
> `ForwardToSyslog=yes` from another file. Ubuntu ships `/usr/lib/systemd/journald.conf.d/syslog.conf` with
> `ForwardToSyslog=yes`; drop-in files are read in name order and the last one wins, so `syslog.conf` beat
> `peekry.conf`. A name starting with `zz-` sorts after it. If the check's last file isn't yours, rename it:
> `sudo mv /etc/systemd/journald.conf.d/<old>.conf /etc/systemd/journald.conf.d/zz-app.conf`, restart the journal,
> check again.

## Checking it

```bash
docker compose logs app --since 1h                  # still works, read from the journal
journalctl -t app-<container-name> --since today    # the same lines, straight from the journal
journalctl --disk-usage                             # how much the journal holds
sudo grep -c app- /var/log/syslog                   # should stay the same after a deploy (0 on a fresh log)
```
