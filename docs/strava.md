# Strava personal read-only adapter

`cycling-health strava` uses Strava's official OAuth 2.0 and API v3 endpoints.
It is intentionally limited to the authenticated user's personal, read-only
queries. It does not create, update, delete, upload, synchronize, compare, or
analyze Strava data, and it does not persist API responses.

## Configure the Strava application

In the Strava API application settings:

1. Set **Authorization Callback Domain** to `localhost`.
2. Keep the client secret private. Do not commit it or pass it as a command-line
   argument.
3. Supply the numeric client ID through `--client-id` or `STRAVA_CLIENT_ID`.
4. Supply the secret through `--client-secret-file` or
   `STRAVA_CLIENT_SECRET`. A mode `0600` secret file is preferable to a shell
   history entry.

The default callback is `http://localhost:8765/callback`. Use
`--callback-port 0` when port 8765 is occupied; the CLI will select an
available local port and print the exact authorization URL.

## Authorize

Minimal public activity access:

```bash
cycling-health strava \
  --client-id <CLIENT_ID> \
  --client-secret-file <CLIENT_SECRET_FILE> \
  auth login \
  --scope read,activity:read \
  --output json
```

Full personal read access needed by private activities, zones, routes, and
gear:

```bash
cycling-health strava \
  --client-id <CLIENT_ID> \
  --client-secret-file <CLIENT_SECRET_FILE> \
  auth login \
  --scope read,read_all,profile:read_all,activity:read_all \
  --force-consent \
  --output json
```

Only these read-only scopes are accepted: `read`, `read_all`,
`profile:read_all`, `activity:read`, and `activity:read_all`. The adapter
rejects `profile:write`, `activity:write`, and unknown scopes before opening a
browser or making a network request.

The browser redirect is protected by a random OAuth `state` value. Access
tokens are refreshed automatically before expiration, and rotated refresh
tokens are saved atomically.

## Credential storage

Credentials are isolated by the global `--profile` value:

```text
~/.local/data/cycling-health-cli/strava/<profile>/credentials.json
```

The directory is created with mode `0700` and the credential file with mode
`0600`. The file contains the app client ID, client secret, access token,
refresh token, token expiration, athlete ID, and granted scopes. Command output
never includes these secrets.

Check or revoke authorization:

```bash
cycling-health strava auth status --output json
cycling-health strava auth revoke --output json
cycling-health strava auth revoke --confirm --output json
```

The first revoke command is a preview. `--confirm` deauthorizes the app at
Strava and removes the local credential file.

## Queries

```bash
cycling-health strava athlete get --output json
cycling-health strava athlete zones --output json

cycling-health strava activity list --start 2026-07-01 --end 2026-07-31 --per-page 100 --output json
cycling-health strava activity get --activity-id <ACTIVITY_ID> --output json
cycling-health strava activity laps --activity-id <ACTIVITY_ID> --output json
cycling-health strava activity streams --activity-id <ACTIVITY_ID> --keys time,distance,heartrate,cadence,watts --output json

cycling-health strava route list --per-page 100 --output json
cycling-health strava route get --route-id <ROUTE_ID> --output json
cycling-health strava route streams --route-id <ROUTE_ID> --output json
cycling-health strava route download \
  --route-id <ROUTE_ID> --format gpx \
  --path ~/Downloads/strava-route.gpx --output json
cycling-health strava gear get --gear-id <GEAR_ID> --output json
cycling-health strava rate-limit --output json
```

Every API result includes the rate-limit headers observed on that request.
`rate-limit` uses a `HEAD` request so it does not download a response body.

`route download` uses Strava's documented route export endpoints and supports
`gpx` and `tcx`. Private routes require the `read_all` scope. The destination
is created with owner-only permissions and is not replaced unless
`--overwrite` is explicitly supplied. A downloaded file is parsed and must
contain at least two route points before it is reported as saved.

## Compliance boundary

This adapter is designed around the current Strava API Agreement and brand
guidelines:

- Query only the authenticated user's data through documented API endpoints.
- Do not scrape Strava pages or perform bulk extraction.
- Do not build a persistent index or long-term archive of JSON API responses.
- Treat a route export as an explicit user-requested file download, not an API
  response cache or background bulk extraction.
- Keep Strava branding separate from the application name and icon.

The CLI therefore exposes no Strava write, sync, statistics, comparison, or
analysis commands. See the official [API Agreement](https://www.strava.com/legal/api_policy),
[OAuth documentation](https://developers.strava.com/docs/authentication/),
[API reference](https://developers.strava.com/docs/reference/), and
[rate-limit documentation](https://developers.strava.com/docs/rate-limits/).

The current base URL is `https://www.strava.com/api/v3`. Strava has announced
`https://api-v3.strava.com` as the replacement base URL beginning January 4,
2027; update the client before that migration deadline.
