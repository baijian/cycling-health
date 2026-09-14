# Intervals.icu CLI, Basic Settings, Activity, Sport Settings, Event and Wellness API

This integration follows the official Intervals.icu OpenAPI contract. The
SkillHub `intervals-icu-api` material was used as an endpoint inventory only;
its cached source is guidance rather than a runnable client, and its auth and
snake_case examples do not override the official contract.

Official references:

- <https://www.intervals.icu/features/open-api/>
- <https://intervals.icu/api/v1/docs/swagger-ui/index.html>

## Commands

```bash
# API keys are created in Intervals.icu Settings > Developer Settings.
INTERVALS_ICU_API_KEY=... \
  cycling-health intervals auth --athlete-id i12345 --output json

cycling-health intervals athlete --output json
cycling-health intervals settings get --output json
cycling-health intervals settings update \
  --file basic-settings.json --dry-run --output json
cycling-health intervals settings update \
  --file basic-settings.json --output json
cycling-health intervals settings device \
  --device-class desktop --output json
cycling-health intervals activity list \
  --start 2026-07-01 --end 2026-07-19 --limit 100 --output json
cycling-health intervals activity get \
  --activity-id i123456 --include-intervals --output json
cycling-health intervals activity search \
  --query climb --full --output json
cycling-health intervals activity intervals \
  --activity-id i123456 --output json
cycling-health intervals activity streams \
  --activity-id i123456 --types watts,heartrate,cadence --output json
cycling-health intervals activity best-efforts \
  --activity-id i123456 --stream watts --duration 300 --output json
cycling-health intervals activity data \
  --activity-id i123456 --metric power_curve --output json
cycling-health intervals power curves \
  --curves 42d,1y,all --sport Ride --output json
cycling-health intervals power activities \
  --days 90 --durations 5,60,300,1200,3600 --sport Ride --output json
cycling-health intervals power hr-curve \
  --days 90 --sport Ride --output json
cycling-health intervals power model --sport Ride --output json
cycling-health intervals stats summary --days 30 --output json
cycling-health intervals stats fitness-events --output json
cycling-health intervals sport-settings list --output json
cycling-health intervals sport-settings get \
  --settings-id Ride --output json
cycling-health intervals sport-settings update \
  --settings-id Ride --file ride-settings.json --dry-run --output json
cycling-health intervals sport-settings update \
  --settings-id Ride --file ride-settings.json --output json
cycling-health intervals sport-settings update \
  --file sport-settings.json --recalc-hr-zones --output json
cycling-health intervals event list \
  --start 2026-07-20 --end 2026-12-31 \
  --category RACE_A,RACE_B,RACE_C --output json
cycling-health intervals event get --event-id 123456 --output json
cycling-health intervals event upload \
  --file events.json --dry-run --output json
cycling-health intervals event upload \
  --file events.json --output json
cycling-health intervals event upload \
  --event-id 123456 --file event.json --output json
cycling-health intervals event delete \
  --event-id 123456 --confirm --output json
cycling-health intervals wellness get --date 2026-07-19 --output json
cycling-health intervals wellness get \
  --start 2026-07-01 --end 2026-07-19 \
  --fields sleepSecs,restingHR,hrv --output json
cycling-health intervals wellness sync \
  --source garmin-cn --days 7 --output json
cycling-health intervals wellness sync \
  --source garmin-cn --start 2026-07-13 --end 2026-07-19 \
  --confirm --output json
cycling-health intervals wellness upload \
  --file wellness.json --dry-run --output json
cycling-health intervals wellness upload \
  --file wellness.json --output json
```

Use `--file -` to read upload JSON from stdin. A single Wellness object may
omit `id` when `--date YYYY-MM-DD` is supplied. A Wellness array must include
a unique ISO date in every `id` field. Event JSON can be one object or an
array; each event requires unique `external_id`, `name`, `start_date_local`, and
`category` fields. Sport settings JSON can be one complete object paired with
`--settings-id`, or an array whose records each have a unique positive integer
`id`. Basic settings updates accept one JSON object containing only the
documented CLI whitelist.

Credentials are resolved in this order:

1. `--athlete-id` and `--api-key-file`.
2. `INTERVALS_ICU_ATHLETE_ID` and `INTERVALS_ICU_API_KEY`.
3. Credentials saved by `intervals auth`.

Saved credentials are profile-isolated at
`~/.local/data/cycling-health-cli/intervals-icu/<profile>/credentials.json`
with file mode `0600`. The API key is not printed in text or JSON output.
Athlete responses are recursively redacted for API-key, token, secret and
password-like fields because the upstream athlete payload can contain them.

## Officially Confirmed API Contract

| CLI operation | HTTP operation | Behavior |
| --- | --- | --- |
| `intervals auth` | `GET /api/v1/athlete/{id}` | Validates athlete ID and API key before saving. |
| `intervals athlete` | `GET /api/v1/athlete/{id}` | Returns the configured athlete. |
| `intervals settings get` | `GET /api/v1/athlete/{id}` | Returns the CLI's curated basic-settings subset from the athlete payload. |
| `intervals settings update` | `PUT /api/v1/athlete/{id}` | Sends allowed basic fields using the official `AthleteUpdateDTO`. |
| `intervals settings device` | `GET /api/v1/athlete/{id}/settings/{deviceClass}` | Returns UI settings for phone, tablet, desktop, or another server-recognized device class. |
| `intervals power curves` | `GET /api/v1/athlete/{id}/power-curves` | Best athlete power curves for relative periods, seasons, all time or explicit ranges. |
| `intervals power activities` | `GET /api/v1/athlete/{id}/activity-power-curves` | Best values at selected durations for every matching activity in a date range. |
| `intervals power hr-curve` | `GET /api/v1/athlete/{id}/power-hr-curve` | Aggregated power versus heart-rate curve for a date range. |
| `intervals power model` | `GET /api/v1/athlete/{id}/mmp-model` | Current MMP model, including critical power, W-prime, P-max and FTP when available. |
| `intervals stats summary` | `GET /api/v1/athlete/{id}/athlete-summary` | Aggregate training statistics and sport-category breakdown. |
| `intervals stats fitness-events` | `GET /api/v1/athlete/{id}/fitness-model-events` | Events that override fitness days, starting fitness/fatigue or eFTP. |
| `intervals sport-settings list` | `GET /api/v1/athlete/{id}/sport-settings` | Lists all sport-setting profiles. |
| `intervals sport-settings get` | `GET /api/v1/athlete/{id}/sport-settings/{settingsId}` | Gets one profile by numeric ID or activity type such as `Ride`. |
| Single sport-settings update | `PUT /api/v1/athlete/{id}/sport-settings/{settingsId}?recalcHrZones={bool}` | Updates one profile from a JSON object. |
| Bulk sport-settings update | `PUT /api/v1/athlete/{id}/sport-settings?recalcHrZones={bool}` | Updates multiple ID-keyed profiles from a JSON array. |
| `intervals event list` | `GET /api/v1/athlete/{id}/events` | Lists calendar events by inclusive local date range and optional category. |
| `intervals event get` | `GET /api/v1/athlete/{id}/events/{eventId}` | Returns one calendar event. |
| New single event | `POST /api/v1/athlete/{id}/events?upsertOnUid=false` | Creates one event after the CLI finds no matching `external_id`. |
| New event array | `POST /api/v1/athlete/{id}/events/bulk?upsert=true&upsertOnUid=false&updatePlanApplied=false` | Creates remaining unmatched events; external-ID upsert is an additional server-side guard. |
| `event upload --event-id` | `PUT /api/v1/athlete/{id}/events/{eventId}` | Explicitly updates one existing event. |
| `event delete --confirm` | `DELETE /api/v1/athlete/{id}/events/{eventId}` | Permanently deletes one event; confirmation is mandatory. |
| `intervals wellness get --date` | `GET /api/v1/athlete/{id}/wellness/{date}` | Returns one local-date record; a missing date is an explicit empty success. |
| `intervals wellness get` | `GET /api/v1/athlete/{id}/wellness` | Uses `oldest`, `newest`, and optional `fields`. |
| `intervals wellness sync` | Garmin health reads + `GET /wellness` + optional `PUT /wellness-bulk` | Preview by default; `--confirm` writes and performs a read-back verification. |
| Single-object upload | `PUT /api/v1/athlete/{id}/wellness/{date}` | Partial update; only supplied fields change. |
| Array upload | `PUT /api/v1/athlete/{id}/wellness-bulk` | Partial bulk update keyed by each record's date. |

Authentication is HTTP Basic with username `API_KEY` and the personal API key
as the password. The client retries transient network failures, HTTP 429, and
HTTP 5xx responses up to two times and honors integer `Retry-After` seconds.

## Basic And Device Settings

The official API does not expose a separately named "basic settings" object.
Those values are part of the athlete returned by `GET /athlete/{id}` and are
updated with `PUT /athlete/{id}` using `AthleteUpdateDTO`. The DTO also contains
administrative, subscription, password, API-key and third-party connection
fields, so the CLI intentionally exposes only this basic subset:

| Group | Allowed fields |
| --- | --- |
| Identity and profile | `name`, `firstname`, `lastname`, `email`, `sex`, `bio`, `website`, `icu_date_of_birth` |
| Body | `weight`, `height`, `height_units` |
| Location and language | `city`, `state`, `country`, `countries`, `languages`, `timezone`, `locale`, `currency` |
| Units and formats | `measurement_preference`, `weight_pref_lb`, `fahrenheit`, `wind_speed`, `rain`, `date_format`, `time_format` |
| Visibility and prompts | `visibility`, `icu_form_as_percent`, `icu_mmp_days`, `icu_wellness_prompt`, `activity_rpe_prompt` |

`settings get` filters the larger athlete response to these fields. `settings
update` accepts one non-empty JSON object, rejects unknown or incorrectly typed
fields before loading credentials, normalizes documented enum values to upper
case, and supports `--dry-run`. Only supplied keys are sent; the OpenAPI schema
does not explicitly promise partial-merge semantics, so prefer narrow updates.
API-key, password, plan, administrator and integration fields cannot be changed
through this command, and update responses are recursively redacted.

`settings device --device-class` uses the separate read-only endpoint for UI
state. The OpenAPI summary names phone, tablet and desktop but does not declare
an enum or an update method, so the CLI passes the requested class through and
does not expose a device-settings write command.

## Activity Queries

All current activity commands are read-only.

| CLI operation | Official HTTP operation | Purpose |
| --- | --- | --- |
| `activity list` | `GET /api/v1/athlete/{id}/activities` | Date-range list in descending date order; supports `limit` and `fields`. |
| `activity get` | `GET /api/v1/activity/{id}` | Full activity detail; `--include-intervals` requests embedded intervals. |
| `activity search` | `GET /api/v1/athlete/{id}/activities/search[-full]` | Search by activity name or tag. |
| `activity intervals` | `GET /api/v1/activity/{id}/intervals` | Structured activity intervals. |
| `activity streams` | `GET /api/v1/activity/{id}/streams` | Selected or default streams. |
| `activity best-efforts` | `GET /api/v1/activity/{id}/best-efforts` | Best efforts for a stream, duration or distance. |
| `activity data` | Multiple activity analysis GET endpoints | Curves, histograms, map, weather and model data. |

Activity list `--fields` values follow the official Activity schema and are
mostly snake_case, for example `id,name,start_date_local,distance,elapsed_time`.
This differs from the camelCase Wellness schema.

Embedded intervals are returned in the activity's `icu_intervals` field.
Streams can contain thousands of points, so prefer `--types` to request only
the streams needed by the caller.

`activity data --metric` supports:

| Metric | Official endpoint suffix | Relevant optional flags |
| --- | --- | --- |
| `weather` | `/weather-summary` | `--start-index`, `--end-index` |
| `time_at_hr` | `/time-at-hr` | None |
| `segments` | `/segments` | None |
| `power_curve` | `/power-curve` | `--fatigue` |
| `hr_curve` | `/hr-curve` | None |
| `pace_curve` | `/pace-curve` | `--gap` |
| `power_vs_hr` | `/power-vs-hr` | None |
| `power_histogram`, `hr_histogram` | `/power-histogram`, `/hr-histogram` | `--bucket-size` |
| `pace_histogram`, `gap_histogram` | `/pace-histogram`, `/gap-histogram` | None |
| `map` | `/map` | `--bounds`, `--bounds-only`, `--weather` |
| `hr_load_model` | `/hr-load-model` | None |
| `power_spike_model` | `/power-spike-model` | None |
| `interval_stats` | `/interval-stats` | Required `--start-index` and `--end-index` |

List/search/stream endpoints normalize a null or missing collection to an
explicit empty array with `count: 0` in CLI JSON output.

## Power And Statistics

The existing `activity data --metric power_curve` and `activity best-efforts`
commands analyze one activity. The `power` family operates at athlete or
cross-activity scope:

| Command | Main options | Returned data |
| --- | --- | --- |
| `power curves` | `--curves`, `--sport`, `--newest`, `--as-of`, `--include-ranks`, `--sub-max-efforts`, `--model` | Curve periods with seconds, watts, source activity IDs and optional ranks/submaximal efforts. |
| `power activities` | `--start`, `--end`, `--days`, `--durations`, `--sport`, `--fatigue` | One best-power vector per matching activity. |
| `power hr-curve` | `--start`, `--end`, `--days`, `--sport` | Watt buckets with average BPM, cadence, minutes, LTHR, max HR and FTP. |
| `power model` | `--sport` | MMP model type, critical power, W-prime, P-max and FTP. |

`power curves --curves` accepts official period expressions such as `42d`,
`1y`, `s0`, `all`, and `r.2026-01-01.2026-06-30`. Add `-kj0` or `-kj1` to a
curve period for predefined fatigued curves. `--model` accepts `MS_2P`,
`MORTON_3P`, `FFT_CURVES`, or `ECP`.

`stats summary` returns the official `SummaryWithCats` payload: activity count,
time, moving and elapsed time, calories, elevation gain, training load, sRPE,
distance, eFTP, eFTP/kg, fitness, fatigue, form, ramp rate, weight, time in
zones, and the same totals grouped by sport category. `stats` also has the
alias `statistics`. These are server-calculated Intervals.icu values; the CLI
does not recompute them locally.

## Sport Settings

`sport-settings list` returns every profile and normalizes an upstream `null`
collection to `data: []` with `count: 0`. `sport-settings get --settings-id`
accepts either the numeric settings ID or an official activity type such as
`Ride`, `Run`, or `Swim`.

The official update endpoints use `PUT` with the full `SportSettings` schema
and do not document field-level partial-update behavior. Start from the `data`
returned by `get` or `list`, edit that complete object, preview it with
`--dry-run`, and then submit it. A single object requires `--settings-id`; an
array uses the bulk endpoint and each object must contain a unique positive
integer `id`.

`--recalc-hr-zones` maps to the required `recalcHrZones` query parameter and is
`false` unless explicitly enabled. The CLI does not expose the sport-settings
create, delete, or `/apply` endpoints; in particular, it will not apply a
settings profile across matching historical activities.

## Calendar Events

`event list` defaults to today through the next 365 days. `--start`, `--end`,
and `--days` control the inclusive local-date range; `--category` accepts a
comma-separated subset of the official categories:

`WORKOUT`, `RACE_A`, `RACE_B`, `RACE_C`, `NOTE`, `PLAN`, `HOLIDAY`, `SICK`,
`INJURED`, `SET_EFTP`, `FITNESS_DAYS`, `SEASON_START`, `TARGET`, and
`SET_FITNESS`.

Every upload is previewable with `--dry-run`. Live uploads first list all
events across the input date range and match on `external_id`. One match is
updated by event ID, no match is created, and multiple matches stop the upload
for explicit duplicate cleanup. Bulk input rejects duplicate external IDs
before any network request. POST creation does not retry after network, 429,
or 5xx failures because a lost successful response could otherwise duplicate
an event; rerunning the command performs the external-ID precheck again.
Intervals.icu only accepts `sub_type` on `WORKOUT` events; the CLI rejects it
for race and note categories before upload.
Live personal-API-key verification showed that Intervals.icu replaces supplied
`uid` values with its own generated UUID and repeated `upsertOnUid=true` POSTs
created duplicates. The CLI therefore treats `uid` as server-managed, rejects
it in upload JSON, and uses source-owned `external_id` values for reconciliation.

Minimal race event JSON:

```json
{
  "external_id": "garmin-cn-event:699901",
  "start_date_local": "2026-07-26T06:00:00",
  "category": "RACE_A",
  "name": "Race name",
  "type": "Ride",
  "distance_target": 114900,
  "tags": ["Garmin CN", "Race"]
}
```

The low-level event commands do not implement `event sync-garmin`. Garmin CN
event query output must currently be mapped to event JSON explicitly, reviewed
with `--dry-run`, and then uploaded.

The official `Wellness` schema currently exposes these field groups:

| Group | Official field names |
| --- | --- |
| Date and state | `id`, `updated`, `locked` |
| Training load | `ctl`, `atl`, `rampRate`, `ctlLoad`, `atlLoad`, `sportInfo` |
| Body | `weight`, `bodyFat`, `abdomen`, `tempWeight` |
| Heart and HRV | `restingHR`, `hrv`, `hrvSDNN`, `avgSleepingHR`, `baevskySI`, `tempRestingHR` |
| Sleep and recovery | `sleepSecs`, `sleepScore`, `sleepQuality`, `readiness` |
| Subjective state | `soreness`, `fatigue`, `stress`, `mood`, `motivation`, `injury`, `comments` |
| Vitals | `spO2`, `respiration`, `systolic`, `diastolic`, `bloodGlucose`, `lactate` |
| Nutrition and hydration | `kcalConsumed`, `hydration`, `hydrationVolume`, `carbohydrates`, `protein`, `fatTotal` |
| Other | `steps`, `vo2max`, `menstrualPhase`, `menstrualPhasePredicted` |

The OpenAPI update endpoints accept the `Wellness` schema and state that only
provided fields change. It does not document which accepted fields feed each
Intervals.icu chart or algorithm. That behavior still requires live-account
verification.

## Garmin Mapping Boundary

The `intervals wellness sync` command implements the supported subset in this
table for both `--source garmin-cn` and `--source garmin-global`.

| Garmin value | Intervals.icu field | Status | Notes |
| --- | --- | --- | --- |
| Daily date | `id` | Direct | Convert to local `YYYY-MM-DD`. |
| Total sleep duration | `sleepSecs` | Direct | Upload seconds. |
| Sleep score | `sleepScore` | Direct | Confirm account display after upload. |
| Sleep stages | None | Unsupported | No structured stage fields in Wellness. |
| Resting heart rate | `restingHR` | Direct | Daily bpm. |
| Overnight average HRV | `hrv` | Direct | Uses Garmin `hrvSummary.lastNightAvg`, with the sleep response as fallback. |
| HRV SDNN | `hrvSDNN` | Not synced | Add only when Garmin returns a verified SDNN value. |
| Average sleeping HR | `avgSleepingHR` | Direct | Daily bpm when available. |
| Stress | `stress` | Needs conversion | Garmin device stress and subjective wellness stress are not assumed equivalent. |
| Body Battery | None | Unsupported | Do not reinterpret it as `readiness` without an explicit policy. |
| Training readiness | `readiness` | Needs validation | Confirm scales and whether uploaded values affect recovery analysis. |
| Respiration | `respiration` | Direct | Uses average sleeping respiration in breaths per minute. |
| Pulse oxygen | `spO2` | Direct | Uses Garmin daily average SpO2. |
| Weight | `weight` | Not synced | Direct mapping is possible after live write verification. |
| Body fat | `bodyFat` | Not synced | Direct mapping is possible after live write verification. |
| Steps | `steps` | Direct | Daily total. |
| Hydration | `hydrationVolume` | Needs conversion | Confirm Intervals.icu unit before upload. |
| Garmin calories burned | None | Unsupported | `kcalConsumed` is intake, not expenditure. |
| Garmin training load | None | Do not sync | Preserve Intervals.icu's own CTL/ATL calculations. |

## Still Requiring Live API Verification

- Whether all schema fields accepted by PUT are editable for the current
  account and which are server-calculated.
- Unit and scale semantics for `weight`, `hydrationVolume`, `hrv`, `stress`,
  `sleepQuality`, and `readiness`.
- Whether uploaded values are consumed by readiness, recovery, and coaching
  features rather than only displayed.
- Conflict behavior when Intervals.icu already imported overlapping Garmin
  Global wellness values.
- Practical rate limits; the official OpenAPI does not publish fixed quotas.

The sync command reads the current Intervals.icu records first and emits a
field-level diff. It fills missing fields by default and reports differing
non-empty target values as conflicts. `--overwrite` turns those conflicts into
updates. No request is sent without `--confirm`; confirmed writes use the bulk
endpoint and are read back before the command reports success. Re-running the
same range is idempotent because unchanged fields are excluded from the upload.

Current automatic fields are `sleepSecs`, `sleepScore`, `avgSleepingHR`, `hrv`,
`restingHR`, `spO2`, `respiration`, and `steps`. Missing Garmin values and
expected 404 no-data responses are omitted rather than uploaded as zero or
`null`. Garmin stress, Body Battery, training readiness, calories burned, and
training load remain excluded because their target semantics are ambiguous or
incompatible.
