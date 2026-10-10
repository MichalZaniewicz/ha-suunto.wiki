Reference for the backend fields and - importantly - their **units**, which are non-obvious and have bitten this project before. These are confirmed against a live account. If you build templates or debug values, trust this page.

## Backends

Two Sports Tracker hosts (the same backend the Suunto app uses):

| Host | Carries | Notes |
|------|---------|-------|
| `api.sports-tracker.com/apiserver/v1/` | Workouts, lifetime stats | ASKO envelope `{error, metadata, payload}`. Auth header `STTAuthorization: <sessionkey>`. |
| `247.sports-tracker.com/` | 24/7 wellness streams (sleep, recovery, activity) | gzipped NDJSON, often **without** a `Content-Encoding` header (detected by the `1f 8b` magic and gunzipped). Paths: `v1/{sleep\|recovery\|activity\|sleepstages}/export?since=<ms>`. |

See **[[Architecture]]** for how these feed the two coordinators.

---

## Units cheat-sheet (the gotchas)

| Domain | Field | Stored as | Convert |
|--------|-------|-----------|---------|
| **Sleep** | `hrAvg`, `hrMin` | **Hz** | x60 → bpm |
| | `quality`, `maxSpo2` | **0..1** | x100 → % |
| | `avgHrv` | ms | - |
| | `duration`, `deepSleepDuration`, ... | seconds | /60 → min, /3600 → h |
| **Recovery** | `balance` | **0..1** | x100 → % |
| | `stressState` | enum int | not a fraction |
| **Activity (24/7)** | `hr` | **Hz** | x60 → bpm |
| | `energyConsumption` | **joules** | /4186.8 → kcal. **Active** energy (above rest), so idle intervals are exactly 0. |
| | `stepCount` | steps | sum today |
| **Workouts** | `avgSpeed`, `maxSpeed` | m/s | x3.6 → km/h |
| | `avgPace` | **already min/km** | - |
| | `hrdata.workoutAvgHR/MaxHR/userMaxHR` | **already bpm** | no Hz here! |
| | `timeInZone0..5` | **centiseconds** | /6000 → min |
| | `totalDistance`, `totalAscent`, `totalDescent` | m | |
| | `minAltitude`, `maxAltitude` | **decimetres** | /10 → m. Unlike ascent/descent, which really are metres. `0/0` means no barometer reading (indoor). |
| | `extensions[].SummaryExtension.pte` | 1..5 | Peak Training Effect, Suunto's own session-impact rating. |
| | `extensions[].SummaryExtension.peakEpoc` | ml/kg | Peak EPOC; PTE is derived from it. |
| | `extensions[].SummaryExtension.feeling` | 1..5 | The rating you set on the watch. Absent on most workouts. |
| | `extensions[].SummaryExtension.ascentTime`/`descentTime` | s | /60 → min |
| | `extensions[].IntensityExtension.zones.heartRate.zoneN.lowerLimit` | bpm | Zone thresholds. **Zone 1 has none** - it is everything below zone 2 - so that zone gets an upper bound only; the top of zone 5 comes from `hrdata.userMaxHR`. |
| | `extensions[].SummaryExtension.gear.displayName`/`.name`/`.manufacturer` | - | Watch model. Powers the **device's own `model`/`manufacturer` fields** (not a sensor) - see [[Sensors]]. Present on effectively every workout. |
| | `extensions[].WeatherExtension.temperature` | **Kelvin** | -273.15 → °C. **Outdoor workouts only** (absent indoors). Do NOT confuse with `SummaryExtension.min/avg/maxTemperature`, which stays unused - one workout had min > avg > max, so it's SUSPECT. |
| | `extensions[].WeatherExtension.humidity` | **already %** | - |
| | `extensions[].WeatherExtension.windSpeed` | m/s | x3.6 → km/h |
| | `extensions[].WeatherExtension.windDirection` | degrees | - |
| | `extensions[].WeatherExtension.weatherIcon` | OpenWeather-style code | e.g. `"03d"` - the 2-digit prefix maps to a condition (day/night suffix ignored); `01` clear, `02` few clouds, `03` scattered clouds, `04` broken clouds, `09` shower rain, `10` rain, `11` thunderstorm, `13` snow, `50` mist. |
| | `achievements` | list | Route achievements (e.g. "Fastest time on this route") - passed through as-is. Per-item shape was never confirmed live, only the field name and an aggregate count (48 across a ~490-workout history), so the sensor exposes it raw rather than a parsed structure. |
| | `rankings.totalTimeOnRouteRanking` | int | This workout's rank on its route, if Suunto tracked one. |
| | `suuntoTags` | - | Suunto's own classification, e.g. `IMPACT_LONG_AEROBIC_BASE`, `COMMUTE`. |
| | `totalTime` | s | |
| | `energyConsumption` | **kcal** (per workout) | - |
| | `recoveryTime` | s | /3600 → h |
| **Lifetime stats** | `totalDistanceSum` | m | |
| | `totalTimeSum` | s | |
| | `totalEnergyConsumptionSum` | kcal | |

> ⚠️ Four traps, all found the hard way:
>
> - **HR is represented two ways**: 24/7 and sleep HR are in **Hz** (x60), workout HR is **already bpm**.
> - **Energy is joules** in the 24/7 activity stream (/4186.8 → kcal) but **kcal** per workout. Reading the stream as calories inflated every figure by 4.19x (fixed in 1.0.14).
> - **Altitude is decimetres** (`minAltitude`/`maxAltitude`, /10) while ascent and descent are metres. Reading it as metres turned an alpine hike into "26788 m" (fixed in 1.0.14).
> - **Workout weather is Kelvin** (`WeatherExtension.temperature`, -273.15 → °C), and there's a similarly-named but SUSPECT field (`SummaryExtension.min/avg/maxTemperature`) that is deliberately left unused.
>
> Zone times are **centiseconds** (/6000 → min, and they sum to roughly `totalTime`).

---

## Sleep night aggregation

A single night is returned as **multiple fragments** - one per wake-up. The Suunto app shows their **sum**. The integration reproduces that:

- Fragments are grouped by a **noon-to-noon key**: `(local_timestamp - 12h).date()`. This keeps a night that crosses midnight together and splits consecutive nights correctly.
- **Durations are summed**; **rates (HR, HRV, SpO₂) are duration-weighted** across the fragments.
- **Wake-up time** is derived as the end of the **last** fragment (the API has no explicit wake field).

Some fields (light/REM sleep, SpO₂, HRV) are **absent on some watch models** - the corresponding sensors then read `unknown`.

---

## Sample cadences (probed live)

| Stream | Cadence |
|--------|---------|
| 24/7 `activity` (HR / steps / energy) | every **~10 min** |
| `recovery` (balance / stress) | every **~30 min** |
| Workout HR (`workouts/{key}/data` → `heartrates`) | **~25 s** (`{t, hr, d}`) |
| Workout FIT export (`workout/exportFit/{key}`) | ~1 s (binary; **not** used - no FIT dependency) |
| `sleepstages` | empty on some watches |

These cadences are why the [[Long-term Statistics]] are bucketed **hourly** - that's the granularity HA supports for backdated ingestion, and it's plenty for these sources.

---

## Workout list eventual consistency

The Sports Tracker workouts list is occasionally **eventually-consistent**: a whole workout can vanish from one response and reappear the next cycle, which would wobble every workout-derived sensor (counts, weekly volume, CTL/ATL/TSB, statistics). The integration keeps a **per-key cache with a 24-hour grace window** and re-adds a transiently-missing workout, so a single flaky fetch can't drop it. A genuinely deleted workout falls out after the grace window. (Trade-off: a real deletion/edit takes up to ~24 h to reflect.)

---

## Lifetime stats per activity (`allStats[]`)

The lifetime-stats payload carries a top-level total **plus** an `allStats[]` list with one entry per sport. Its keys **differ** from the top-level `*Sum` fields (confirmed live):

| Field | Meaning |
|-------|---------|
| `_id` | the `activityId` (see [[Activity Types]]) |
| `totalDistance` | metres |
| `totalTime` | seconds |
| `energyConsumption` | kcal |
| `numberOfWorkouts` | count |
| `maxDepth` | metres (diving) |

This feeds the **Lifetime by activity** sensor: state = number of sports, per-sport totals in the `activities` attribute.

## Workout stop / recovery fields

Each workout carries `stopTime` (epoch ms) and `recoveryTime` (seconds). The **Recovered-at** sensor is derived as `stopTime + recoveryTime` - the moment Suunto's recovery countdown finishes.

## Profile (`user/settings`)

Fetched once a day for BMR and goals. Units worth knowing:

| Field | Unit |
|-------|------|
| `weight` | **grams** (80000 = 80 kg) |
| `height` | cm |
| `birthdate` | epoch ms |
| `gender` | `MALE` / `FEMALE` |
| `goals.dailySteps` | steps |
| `goals.dailyCalorieConsumption` | **active** kcal (same quantity as *Daily energy*) |
| `goals.weeklyTrainingDuration` | seconds |
| `goals.dailySleepGoal.duration` | seconds |

## Workout `totalTime` excludes pauses

`totalTime` is recorded time without pauses, not `stopTime - startTime`. A ride with a forgotten stop can span hours between start and stop while `totalTime` stays at the minutes actually ridden - all duration sensors use `totalTime`.

## Commutes

A commute is any workout whose `suuntoTags` contains `COMMUTE` - Suunto's own classification, not a guess from the route or time of day.
