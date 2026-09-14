# iGPSPORT CN personal read-only adapter

`cycling-health igpsport` queries a personal iGPSPORT China account through
the private web API used by current third-party clients. It does not require an
official developer application or callback URL, and it does not write remote
iGPSPORT data.

This is an unsupported integration. iGPSPORT can change authentication,
request signing, response fields, or download behavior without notice.

## Login and account profiles

The global `--profile` flag selects an account configuration. Omitting it uses
`default`.

```bash
# Interactive password prompt; creates the default profile after login succeeds.
cycling-health igpsport auth login \
  --username <IGPSPORT_USERNAME> \
  --description "Default iGPSPORT account"

# A second account configuration with an independent token and FIT cache.
cycling-health --profile child igpsport auth login \
  --username <IGPSPORT_USERNAME> \
  --description "Child bike computer"

cycling-health igpsport auth status --output json
cycling-health --profile child igpsport auth status --output json
```

The password is never stored. For non-interactive login, provide it through
`IGPSPORT_PASSWORD` or standard input instead of a command-line value:

```bash
printf '%s' "$IGPSPORT_PASSWORD" | \
  cycling-health --profile child igpsport auth login \
    --username "$IGPSPORT_USERNAME" \
    --password-stdin
```

The access token is reused until it expires. Run `auth login` again when the
CLI reports an expired token. `auth logout --confirm` removes only the local
tokens and retains the account description.

## Account descriptions

```bash
cycling-health igpsport account list
cycling-health --profile child igpsport account get
cycling-health --profile child igpsport account update \
  --description "Daily rides and races"
```

Account output contains only a masked username. Profile names must be single
safe path components because they are also used as local directory names.

## Activity queries and FIT analysis

```bash
cycling-health --profile child igpsport activity list \
  --start 2026-07-01 --end 2026-07-31 --output json

cycling-health --profile child igpsport activity get \
  --activity-id <RIDE_ID> --output json

cycling-health --profile child igpsport activity export \
  --activity-id <RIDE_ID> --format fit --path activity.fit

cycling-health --profile child igpsport activity analyze \
  --activity-id <RIDE_ID> --output json

cycling-health --profile child igpsport activity streams \
  --activity-id <RIDE_ID> \
  --channels speed,heart_rate,cadence,elevation,power,gps \
  --resolution 10s --output json
```

The activity detail endpoint supplies metadata such as distance, duration,
speed, total ascent, and device name. Heart rate, cadence, altitude points,
power, GPS, temperature, laps, and sessions are read from the downloaded FIT
file. A channel is available only when the bike computer or a paired sensor
recorded it.

Downloaded FIT files are cached per profile. Use `--refresh` on `export`,
`analyze`, or `streams` to download a fresh copy.

## Route-book queries and downloads

The same selected account can list personal route books and download one route
in GPX, TCX, FIT, or iGPSPORT CNX format. The examples below omit `--profile`,
so they use the `default` profile; pass `--profile <name>` for another account.

```bash
cycling-health igpsport route list \
  --page 1 --per-page 20 --output json

cycling-health igpsport route download \
  --route-id <ROUTE_ID> --format gpx \
  --path ~/Downloads/igpsport-route.gpx --output json
```

These commands wrap the private `RouteListForWeb` and `ExportRoutesWeb`
endpoints observed in current third-party clients. They are not part of a
stable official OpenAPI contract. GPX, TCX, and FIT downloads are validated
before success is reported. Existing destination files are not replaced unless
`--overwrite` is explicitly supplied; replacement uses a temporary file in the
same directory.

## Local storage

```text
~/.local/data/cycling-health-cli/igpsport/
  default/
    account.json
    credentials.json
    activities/<RIDE_ID>.fit
  <profile>/
    account.json
    credentials.json
    activities/<RIDE_ID>.fit
```

Account and credential JSON files and cached FIT files are written with
owner-only permissions. `--data-dir` replaces the iGPSPORT root directory;
the selected profile is still appended underneath it.
