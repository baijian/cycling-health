# cycling-health

Public downloads for the `cycling-health` command-line tool.

This repository hosts release artifacts only. The published binary contains
Garmin China to Global activity sync, Garmin activity file parsing,
Garmin CN/Global cycling health queries, Intervals.icu integration, personal
Strava read-only queries, iGPSPORT CN activity/FIT queries, and official
Xingzhe route-book queries and GPX downloads.

## Install

Download the archive that matches your OS and CPU from
[Releases](https://github.com/baijian/cycling-health/releases):

- macOS Apple Silicon: `cycling-health_<version>_darwin_arm64.tar.gz`
- macOS Intel: `cycling-health_<version>_darwin_amd64.tar.gz`
- Linux x86_64: `cycling-health_<version>_linux_amd64.tar.gz`
- Linux ARM64: `cycling-health_<version>_linux_arm64.tar.gz`
- Windows x86_64: `cycling-health_<version>_windows_amd64.tar.gz`

The same archives are mirrored under
`https://onegoing.oss-cn-beijing.aliyuncs.com/cycling-health/releases/<version>/`.

For macOS or Linux:

```bash
tar -xzf cycling-health_<version>_<os>_<arch>.tar.gz
chmod +x cycling-health_<version>_<os>_<arch>/cycling-health
```

Move the extracted binary to a directory on your `PATH` if you want to run it
from anywhere.

For Windows, extract the archive and run `cycling-health.exe`.

## Verify

Each release includes `checksums.txt`.

```bash
shasum -a 256 -c checksums.txt
```

On Linux, `sha256sum -c checksums.txt` can also be used.

## Integration setup guides

Each release archive includes the integration guides needed to configure local
credentials, OAuth applications, account profiles, and authentication:

- [Intervals.icu setup and API guide](docs/intervals-icu.md)
- [Strava OAuth and read-only adapter guide](docs/strava.md)
- [iGPSPORT account and authentication guide](docs/igpsport.md)
- [Xingzhe OAuth and route-book guide](docs/xingzhe.md)

Read the relevant guide before running its first authentication command. These
relative links work directly from the extracted release directory.

## Usage

```bash
cycling-health version
cycling-health doctor --output json
cycling-health upgrade --output json
cycling-health upgrade --dry-run --output json
cycling-health intervals --help
INTERVALS_ICU_API_KEY=... cycling-health intervals auth --athlete-id i12345 --output json
cycling-health intervals athlete --output json
cycling-health intervals settings get --output json
cycling-health intervals settings update --file basic-settings.json --dry-run --output json
cycling-health intervals settings update --file basic-settings.json --output json
cycling-health intervals settings device --device-class desktop --output json
cycling-health intervals activity list --days 30 --output json
cycling-health intervals activity get --activity-id i123456 --include-intervals --output json
cycling-health intervals activity search --query climb --output json
cycling-health intervals activity streams --activity-id i123456 --types watts,heartrate,cadence --output json
cycling-health intervals activity best-efforts --activity-id i123456 --stream watts --duration 300 --output json
cycling-health intervals activity data --activity-id i123456 --metric power_curve --output json
cycling-health intervals power curves --curves 42d,1y,all --sport Ride --output json
cycling-health intervals power activities --days 90 --durations 5,60,300,1200,3600 --sport Ride --output json
cycling-health intervals power hr-curve --days 90 --sport Ride --output json
cycling-health intervals power model --sport Ride --output json
cycling-health intervals stats summary --days 30 --output json
cycling-health intervals stats fitness-events --output json
cycling-health intervals sport-settings list --output json
cycling-health intervals sport-settings get --settings-id Ride --output json
cycling-health intervals sport-settings update --settings-id Ride --file ride-settings.json --dry-run --output json
cycling-health intervals sport-settings update --settings-id Ride --file ride-settings.json --output json
cycling-health intervals event list --days 365 --category RACE_A,RACE_B,RACE_C --output json
cycling-health intervals event get --event-id 123456 --output json
cycling-health intervals event upload --file events.json --dry-run --output json
cycling-health intervals event upload --file events.json --output json
cycling-health intervals event upload --event-id 123456 --file event.json --output json
cycling-health intervals event delete --event-id 123456 --confirm --output json
cycling-health intervals wellness get --days 7 --output json
cycling-health intervals wellness get --date 2026-07-19 --output json
cycling-health intervals wellness sync --source garmin-cn --days 7 --output json
cycling-health intervals wellness sync --source garmin-cn --start 2026-07-13 --end 2026-07-19 --confirm --output json
cycling-health intervals wellness upload --file wellness.json --dry-run --output json
cycling-health intervals wellness upload --file wellness.json --output json
cycling-health strava --help
cycling-health strava --client-id <CLIENT_ID> --client-secret-file <CLIENT_SECRET_FILE> auth login --scope read,activity:read --output json
cycling-health strava auth status --output json
cycling-health strava athlete get --output json
cycling-health strava athlete zones --output json
cycling-health strava activity list --start 2026-07-01 --end 2026-07-31 --output json
cycling-health strava activity get --activity-id <ACTIVITY_ID> --output json
cycling-health strava activity streams --activity-id <ACTIVITY_ID> --keys time,distance,heartrate,cadence,watts --output json
cycling-health strava activity laps --activity-id <ACTIVITY_ID> --output json
cycling-health strava route list --output json
cycling-health strava route get --route-id <ROUTE_ID> --output json
cycling-health strava route streams --route-id <ROUTE_ID> --output json
cycling-health strava route download --route-id <ROUTE_ID> --format gpx --path ~/Downloads/strava-route.gpx --output json
cycling-health strava gear get --gear-id <GEAR_ID> --output json
cycling-health strava rate-limit --output json
cycling-health igpsport --help
cycling-health igpsport auth login --username <USERNAME> --description "Default account"
cycling-health --profile child igpsport auth login --username <USERNAME> --description "Child bike computer"
cycling-health igpsport account list --output json
cycling-health --profile child igpsport activity list --start 2026-07-01 --end 2026-07-31 --output json
cycling-health --profile child igpsport activity analyze --activity-id <RIDE_ID> --output json
cycling-health --profile child igpsport activity streams --activity-id <RIDE_ID> --channels speed,heart_rate,cadence,elevation,power --output json
cycling-health igpsport route list --page 1 --per-page 20 --output json
cycling-health igpsport route download --route-id <ROUTE_ID> --format gpx --path ~/Downloads/igpsport-route.gpx --output json
cycling-health xingzhe --help
cycling-health xingzhe --client-id <CLIENT_ID> --client-secret-file <CLIENT_SECRET_FILE> auth login --output json
cycling-health xingzhe auth status --output json
cycling-health xingzhe route list --collection mine --offset 0 --limit 20 --output json
cycling-health xingzhe route list --collection collects --offset 0 --limit 20 --output json
cycling-health xingzhe route get --route-id <ROUTE_ID> --output json
cycling-health xingzhe route download --route-id <ROUTE_ID> --path ~/Downloads/route.gpx --output json
# Preview the local GPX before an explicitly authorized Garmin write.
cycling-health garmin course import --region cn --path ~/Downloads/route.gpx --name "COURSE_NAME" --type road_biking --output json
cycling-health garmin course import --region cn --path ~/Downloads/route.gpx --name "COURSE_NAME" --type road_biking --confirm --output json
cycling-health garmin --help
cycling-health garmin lifestyle get --date 2026-06-21 --output json
cycling-health garmin event upcoming --days 365 --output json
cycling-health garmin event search --latitude 30.2741 --longitude 120.1551 --radius-km 100 --output json
cycling-health garmin course list --output json
cycling-health garmin course get --course-id COURSE_ID --output json
cycling-health garmin course download --region cn --course-id COURSE_ID --format gpx --path ~/Downloads/garmin-course.gpx --output json
cycling-health garmin course import --path route.gpx --name "COURSE_NAME" --type road_biking --output json
# Rerun with --confirm only after reviewing the local preview.
cycling-health garmin course import --path route.gpx --name "COURSE_NAME" --type road_biking --confirm --output json
cycling-health garmin training get --metric cycling_ftp --output json
cycling-health garmin training get --metric lactate_threshold --output json
cycling-health garmin training get --metric race_predictions --output json
cycling-health garmin trend get --metric weekly_steps --weeks 52 --output json
cycling-health garmin achievement records --output json
cycling-health garmin achievement badges --status earned --output json
cycling-health garmin activity count --output json
cycling-health garmin activity extended --activity-id ACTIVITY_ID --output json
cycling-health garmin account settings --kind all --output json
cycling-health garmin nutrition get --metric food_logs --date 2026-06-21 --output json
cycling-health garmin health get --start 2026-06-21 --end 2026-06-21 --metrics bb_events --output json
cycling-health garmin activity progress --days 30 --metric elevation_gain --output json
cycling-health garmin gear list --output json
cycling-health garmin workout list --output json
cycling-health garmin workout scheduled --year 2026 --month 7 --output json
cycling-health garmin training-plan get --plan-id PLAN_ID --type adaptive --output json
```

`cycling-health upgrade` checks Alibaba Cloud OSS first and falls back to
GitHub Releases when the OSS release manifest is unavailable or invalid. The
selected archive is verified with SHA-256 before installation.

Intervals.icu API keys are read from `INTERVALS_ICU_API_KEY`,
`--api-key-file`, or profile-isolated saved credentials. `intervals auth`
validates the credentials before saving them. Wellness uploads use partial,
date-keyed updates; fields omitted from the JSON request are not changed.
Basic-settings updates use a restricted field whitelist and support dry-run;
device UI settings are read-only because the official API only documents GET.
Intervals.icu activity commands are read-only and cover activity lists,
details, search, intervals, streams, best efforts and analysis data.
Power commands provide athlete-level and cross-activity power analysis;
statistics commands provide aggregate training and fitness-model data.
Sport-settings commands list and get complete sport profiles and update one
profile or an ID-keyed JSON array; updates support `--dry-run` and optional
heart-rate-zone recalculation.
Intervals.icu event commands list calendar entries, get one event, and upload
one or many JSON events. Uploads reconcile on unique `external_id` values;
`--event-id` updates one existing event and deletion requires `--confirm`.
Wellness sync reads Garmin China or Global health data, previews field-level
changes by default, writes only with `--confirm`, and requires `--overwrite`
before replacing differing non-empty Intervals.icu values. See the
[Intervals.icu setup and API guide](docs/intervals-icu.md) for authentication,
supported endpoints, field mappings, and write safeguards.

Strava commands use official OAuth and API v3 for the authenticated user's
read-only queries and explicitly requested GPX/TCX route exports. The CLI does
not cache JSON API responses and exposes no Strava write, sync, statistics,
comparison, or analysis commands. Configure
the Strava application callback domain as `localhost`; credentials are stored
per profile in a mode `0600` local file. See the
[Strava OAuth and adapter guide](docs/strava.md) for application setup, scopes,
credential storage, and policy details.

iGPSPORT commands use the unsupported China private web API for personal
read-only activity metadata, FIT downloads and local analysis, route-book
lists, and explicitly requested route exports. The global `--profile` selects
an isolated account, description, token, and FIT cache; omitting it selects
`default`. Passwords are not stored. See the
[iGPSPORT account and authentication guide](docs/igpsport.md) for login,
multi-account profiles, commands, and data boundaries.

Xingzhe commands use the official OAuth 2.0 and route API with `read` scope.
The CLI lists personal or collected route books, returns navigation JSON, and
downloads GPX files for later Garmin import. Configure the application callback
domain as `localhost`; credentials are stored per profile in a mode `0600`
local file. See the [Xingzhe OAuth and route-book guide](docs/xingzhe.md) for
application setup, authorization, route queries, and endpoint mappings.

Garmin data query commands accept `--region cn|global` and default to `cn`.
Login state and returned account data are isolated by region. `garmin sync`
remains directional from China to Global.

FIT uploads use a separate two-minute total timeout; read requests retain their
existing timeout. Override the upload limit with
`cycling-health garmin sync --upload-timeout 3m`. Text output preserves the
failure stage and error reason; `--output json` includes an `errors` array with
`activityId`, `stage`, `retry`, `message`, and applicable `httpStatus`, `timeout`,
and `outcomeUnknown` fields. Server response excerpts are bounded and known
credentials are redacted.

An upload timeout does not prove the activity was rejected. The next sync checks
Global for existing activities before retrying. Pending uploads are recorded
before sending, and failed retries remain queued until success or confirmation
that the activity already exists. `--new-only` filters new candidates but still
processes the retry queue. Sync failures do not trigger an immediate automatic
re-upload or switch to a different import endpoint.

An HTTP 409 with Garmin's explicit `202 / Duplicate Activity` message and a
valid existing activity ID is counted as already present, not as a failed or
new upload. Other conflicts remain errors. The CLI saves confirmed CN-to-Global
activity IDs in the private `sync_activity_links.json` file in the Garmin data
directory, because the two regions can expose different start-time seconds.
A saved link skips a later upload only while the source comparison key is
unchanged and the linked Global ID is present in the current destination list.
No fuzzy time matching is used. JSON summaries expose `duplicatesConfirmed`
alongside `skippedExisting`.

With the built-in HTTP transport, FIT uploads use a separate HTTP/1.1 connection
to avoid an observed HTTP/2 request-body stall. Reads retain their existing
protocol negotiation, and proxy settings are unchanged. Upload bodies cannot
be replayed and upload redirects are not followed. After an uncertain write,
query Global before explicitly retrying; a timeout while awaiting headers can
also occur before the request body has finished sending.
