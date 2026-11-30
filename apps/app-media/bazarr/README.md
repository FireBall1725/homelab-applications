# Bazarr

> Subtitle manager for Sonarr and Radarr

## Overview

Bazarr watches the series and movies Sonarr and Radarr already track, finds the ones missing subtitles in your languages, downloads them from the configured providers, and saves them next to the media file. Sonarr and Radarr are connected in the web UI after first start.

## Chart Details

| | |
|---|---|
| **Upstream Project** | [Bazarr](https://github.com/morpheus65535/bazarr) |
| **Helm Chart** | `common` ([FireLabs Helm Common](https://github.com/FireBall1725/firelabs-helm-common)) |
| **Chart Version** | `1.0.0` |
| **App Version** | `1.6.2` |
| **Common Library** | [FireLabs Helm Common](https://github.com/FireBall1725/firelabs-helm-common) `v5.0.3` |

## Ingress

| Host | Description |
|------|-------------|
| `bazarr.k8s.firekatt.ca` | Bazarr web UI (port 6767) |

## Persistence

| Volume | Size | Storage Class | Notes |
|--------|------|---------------|-------|
| `config` | `2Gi` | `longhorn` | Application configuration and SQLite database |
| `media` | — | NFS | Shared NFS media storage; Bazarr writes subtitle files into `/media/tv` and `/media/movies` |

## Secrets

No secrets required. The Sonarr and Radarr API keys are entered in the web UI and stored in the config volume.

## Notes

- Same `/media` NFS mount as Radarr and Sonarr, so Bazarr sees the paths they report and needs no path mapping in its settings.
- Connect it in the UI at Settings, Sonarr and Settings, Radarr, using the in-cluster addresses `http://sonarr:8989` and `http://radarr:7878`.
- The homepage dashboard already has a Bazarr tile and an `apikey_bazarr` entry in the `media` secret. Both point at the old `bazarr.k3s.firekatt.ca` host and need updating to `bazarr.k8s.firekatt.ca` once the API key exists.
