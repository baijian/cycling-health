# Xingzhe adapter

I usual use xingzhe to search route book to plan my cycling. So I created this adapter to help me to search route book.

The adapter is based on the official Xingzhe OAuth 2.0 and OpenAPI. The adapter requests only the `read` scope and is limited to route-book queries and GPX downloads.

`cycling-health xingzhe` uses the official Xingzhe OAuth 2.0 and OpenAPI. The
adapter requests only the `read` scope and is limited to route-book queries and
GPX downloads.

Official documentation:

- [Xingzhe OpenAPI quick start](https://developer.imxingzhe.com/docs/intro/)
- [Xingzhe route API](https://developer.imxingzhe.com/docs/openapi/routes/)

## Configure an application

1. Sign in to Xingzhe and create an application at
   `https://www.imxingzhe.com/home/#/settings/api`.
2. Set the application's authorization callback domain to `localhost`.
3. Put the application secret in a local mode `0600` file. Do not commit it or
   pass it as a command-line value.
4. Supply the client ID through `--client-id` or `XINGZHE_CLIENT_ID`.
5. Supply the secret through `--client-secret-file` or
   `XINGZHE_CLIENT_SECRET`.

The default callback is `http://localhost:8766/callback`. Use
`--callback-port 0` when that port is occupied; the CLI selects an available
local port and prints the exact authorization URL.

## Authorize

```bash
cycling-health xingzhe \
  --client-id <CLIENT_ID> \
  --client-secret-file <CLIENT_SECRET_FILE> \
  auth login \
  --output json

cycling-health xingzhe auth status --output json
```

The browser callback is protected by a random OAuth `state`. Access tokens are
refreshed automatically before expiration, and rotated refresh tokens are
saved atomically.

Credentials are isolated by the global `--profile` value:

```text
~/.local/data/cycling-health-cli/xingzhe/<profile>/credentials.json
```

The profile directory is mode `0700` and the credential file is mode `0600`.
Command output never includes the client secret, access token, or refresh
token. Local credential deletion is previewed unless `--confirm` is supplied:

```bash
cycling-health xingzhe auth logout --output json
cycling-health xingzhe auth logout --confirm --output json
```

## Query route books

List routes created by the authenticated user:

```bash
cycling-health xingzhe route list \
  --collection mine \
  --offset 0 \
  --limit 20 \
  --output json
```

List routes collected by the authenticated user:

```bash
cycling-health xingzhe route list \
  --collection collects \
  --offset 0 \
  --limit 20 \
  --output json
```

The official API limits each page to 20 records. List results include route ID,
title, description, sport, distance, creation time, and modification time.

Get navigation data for one route, including the fields returned by Xingzhe
such as elevation, polyline, waypoint, POI, turn instruction, and climb data:

```bash
cycling-health xingzhe route get \
  --route-id <ROUTE_ID> \
  --output json
```

## Download GPX

```bash
cycling-health xingzhe route download \
  --route-id <ROUTE_ID> \
  --path ~/Downloads/xingzhe-route.gpx \
  --output json
```

The destination path is required. An existing file is not replaced unless
`--overwrite` is supplied. Failed or empty downloads are removed instead of
leaving a partial GPX file.

`xingzhe route download` only writes the local GPX. Use the separate Garmin
command below when the user also wants to create a Garmin Connect course.

## Import the downloaded GPX into Garmin

First preview the GPX locally. This validates the file and reports its name,
point count, distance and elevation coverage without loading Garmin tokens or
making a remote request:

```bash
cycling-health garmin course import \
  --region cn \
  --path ~/Downloads/xingzhe-route.gpx \
  --name "COURSE_NAME" \
  --description "Imported from Xingzhe route #ROUTE_ID" \
  --type road_biking \
  --output json
```

After reviewing the preview, rerun the same command with `--confirm` only when
the remote write is explicitly authorized:

```bash
cycling-health garmin course import \
  --region cn \
  --path ~/Downloads/xingzhe-route.gpx \
  --name "COURSE_NAME" \
  --description "Imported from Xingzhe route #ROUTE_ID" \
  --type road_biking \
  --confirm \
  --output json
```

`garmin course upload` is an alias of `garmin course import`. Confirmed imports
check the selected Garmin region for an exact-name duplicate, create the
course, and read it back by course ID. An ambiguous write is reconciled by an
exact-name lookup and is never replayed automatically. Importing the course
into Garmin Connect does not prove it has synchronized to a physical device.

## API mapping and boundary

| CLI command | Official endpoint |
|---|---|
| `route list --collection mine` | `GET /openapi/v1/routes/mine/` |
| `route list --collection collects` | `GET /openapi/v1/routes/collects/` |
| `route get` | `GET /openapi/v1/routes/<id>/raw/` |
| `route download` | `GET /openapi/v1/routes/<id>/gpx/` |

The Xingzhe adapter does not create route books, upload GPX files, upload
activities, or request Xingzhe's `write` scope. API responses are not cached;
only OAuth credentials and explicitly downloaded GPX files are written
locally. Garmin course import is a separate Garmin-authenticated operation.
