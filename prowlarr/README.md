# Prowlarr

```sh
cd prowlarr
mkdir -p config
```

Ensure UID/GID `1000:1000` can write to `./config` or adjust `PUID` and `PGID`
in Compose. The host needs port `9696` available.

[Start the stack](../README.md). Open `http://<homelab-ip>:9696`.

See the [container guide](https://docs.linuxserver.io/images/docker-prowlarr/)
and [Prowlarr quick start](https://wiki.servarr.com/prowlarr/quick-start-guide)
for adding indexers and syncing them with [Radarr](../radarr/README.md).
See [shared update instructions](../README.md#updates).
