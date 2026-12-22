# unraid-templates

Unraid Community Applications templates for a handful of self-built tools —
[claude-code](https://github.com/louij2/claude-code),
[ado-exporter](https://github.com/louij2/ado-exporter),
[cloud-billing-exporter](https://github.com/louij2/cloud-billing-exporter),
[semaphore-exporter](https://github.com/louij2/semaphore-exporter),
[patchmon-exporter](https://github.com/louij2/patchmon-exporter),
[docker-mcp](https://github.com/louij2/docker-mcp),
[filesystem-mcp](https://github.com/louij2/filesystem-mcp),
[hass-mcp](https://github.com/louij2/hass-mcp),
[tailscale-mcp](https://github.com/louij2/tailscale-mcp),
[ios-backup](https://github.com/louij2/ios-backup),
[android-backup](https://github.com/louij2/android-backup), and
[homelab-runbooks](https://github.com/louij2/homelab-runbooks) (a generic
MkDocs Material docs-site template — bring your own docs repo).

[Watch Party for Plex](https://github.com/louij2/watchparty-for-plex) is Watch Together for
your own Plex server: one expiring link, synced play/pause/seek, host controls. It needs
an HTTPS reverse proxy in front (a SWAG vhost is in its repo).

[PullLog](https://github.com/louij2/pulllog) checks car tuning datalogs (knock,
lambda, fuel, boost) and feeds Grafana. It needs a PostgreSQL database first:
the three SQL lines are in its README.

Also a four-container [PatchMon](https://github.com/PatchMon/PatchMon) stack
(Linux patch monitoring, no other CA template exists): `patchmon-database`,
`patchmon-redis`, `patchmon-guacd` and `patchmon-server`. Create the network once
with `docker network create patchmon`, then install them in that order. The
containers find each other by the aliases `database`, `redis` and `guacd`.

## Add this repo to your own Unraid

**Apps** tab → **Settings** (top right) → **Template repositories** → add:

    https://github.com/louij2/unraid-templates

Save, then these show up alongside everything else when you search **Apps**
on your server. Each app's own repo has the Dockerfile/source and a README
with full config details — start there for anything beyond what the
template's own field descriptions cover.
