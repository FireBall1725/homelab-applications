# DVinyl

Self-hosted physical media (vinyl, games, films) collection manager. Upstream: https://github.com/Kyonew/Dvinyl (MIT).

- URL: https://dvinyl.k8s.firekatt.ca (ingress class `internal`)
- Image: `ghcr.io/kyonew/dvinyl`, tag from `Chart.yaml` `appVersion`, port 3099
- Secret `dvinyl` (SealedSecret): `PASSJWT`, `SESSION_SECRET`, `SETUP_TOKEN`, `DISCOGS_TOKEN`, `BGG_API_KEY`

## Storage

| PVC | Mount | Size | Class | Holds |
|---|---|---|---|---|
| `dvinyl-data` | `/app/data` | 2Gi | `longhorn` | SQLite database (the whole collection) |
| `dvinyl-uploads` | `/app/public/uploads` | 5Gi | `longhorn` | Item images |

DVinyl refuses to start in a container when `/app/data` is not a mount.

## Notes

- Strategy is `Recreate`; both volumes are RWO.
- The first account is created on the setup page and asks for `SETUP_TOKEN`:
  `kubectl get secret dvinyl -n app-media -o jsonpath='{.data.SETUP_TOKEN}' | base64 -d`
- `PROD` is left unset because the ingress also answers on plain HTTP.
- Metadata API keys are optional. Configured: Discogs (music), BoardGameGeek (board games). Not configured: TMDB, Hardcover, IGDB, Rebrickable.
