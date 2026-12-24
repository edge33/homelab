# HolyArrs

```sh
cd holyarrs
cp .env.example .env
chmod 600 .env
mkdir -p config
```

If `.env` exists, edit it instead of copying. Keep `./config` on local disk.
Set `HOLYARRS_DATA_PATH` to an absolute host directory mounted at `/downloads`.
Create the directory and ensure UID/GID `1000:1000` can write to it and
`./config`. The host needs port `6262` available.

When using qBittorrent, set `QBITTORRENT_DOWNLOADS_PATH` to the `torrents`
subdirectory of `HOLYARRS_DATA_PATH` so both containers see downloads at
`/downloads/torrents`.

[Start the stack](../README.md). Web UI: `http://<homelab-ip>:6262`.

See the [HolyArrs documentation](https://docs.holyarrs.com/) for application
setup and the [shared update instructions](../README.md#updates).
