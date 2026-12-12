Every sensor exposed by the integration. All live under one **Suunto** device. The **Source** column tells you which coordinator updates it - *Live* (your "Live data interval", default 15 min) or *History* (your "History interval", default 60 min). See **[[Configuration]]** for the intervals and **[[Derived Metrics]]** for the maths behind the computed ones.

> **Entity IDs:** Home Assistant builds `entity_id` from your **device name** + the sensor name. If your device is named `Suunto`, the readiness sensor is `sensor.suunto_readiness`; if you renamed the device, the prefix changes (the unique IDs are stable, so renaming the device doesn't break automations that use `entity_id` only if you update them). Examples below use the `sensor.suunto_...` prefix.

> **Entity names follow your Home Assistant language** automatically - English, Polish, German, Portuguese, French, Spanish, Italian, Dutch, Ukrainian, Russian, Finnish, Swedish, Danish, Norwegian Bokmål and Czech are built in (15 languages since 1.0.40). Anything else falls back to English. (Display names only; `entity_id`s never change with your language.)

> **`unknown` values are normal for some sensors** - depending on your watch model and what has synced. E.g. light/REM sleep, SpO₂ or HRV may be absent. See [[Troubleshooting & FAQ]].

> **The device itself shows your real watch model** (e.g. "Suunto 9 Peak Pro") on its own page header, in Settings → Devices & Services → the Suunto entry → the device - not in the sensor list. Read from `SummaryExtension.gear` on your most recent workout; not shown at all until your account has at least one workout. See [[Data & Units]].

---

## Sleep  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Sleep duration | `sensor.suunto_sleep_duration` | h | Total of all fragments of the night. |
| Deep sleep | `sensor.suunto_sleep_deep` | min | |
| Light sleep | `sensor.suunto_sleep_light` | min | May be `unknown` on some watches. |
| REM sleep | `sensor.suunto_sleep_rem` | min | May be `unknown` on some watches. |
| Sleep average heart rate | `sensor.suunto_sleep_avg_hr` | bpm | |
| Sleep minimum heart rate | `sensor.suunto_sleep_min_hr` | bpm | Used as the resting-HR signal. |
| Sleep quality | `sensor.suunto_sleep_quality` | % | |
| Sleep blood oxygen (SpO₂) | `sensor.suunto_sleep_spo2` | % | May be `unknown`. |
| Sleep HRV | `sensor.suunto_sleep_hrv` | ms | Feeds the HRV baseline. |
| Sleep start | `sensor.suunto_sleep_time` | timestamp | When the night began. |
| Wake-up time | `sensor.suunto_wake_time` | timestamp | End of the last sleep fragment (derived - the API has no explicit wake field). |
| Nap duration | `sensor.suunto_nap_duration` | min | Most recent day's total nap time. Naps (`isNap: true`) are grouped by **plain calendar date** (not the noon-to-noon key nights use) and deliberately excluded from `sleep_duration` and the other night sensors, so a nap never inflates a night's numbers. `nap_count` and `date` attributes show how stale the value is - naps are irregular, so it can be several days old. |

> **Stale nights (1.0.28+).** *Sleep duration* carries `night` (the date the night began) and `stale` attributes. While last night's sleep has not arrived (watch not worn, wrong watch clock, not synced), the sleep sensors keep showing the newest night they have with `stale: true`. Since 1.0.42 `stale` turns true as soon as the shown night is not last night (the day turns over at 4:00), not only after noon; the daily brief, the AI insight, Assist and the *Last night's sleep* condition use the same test. Readiness keeps the night before until noon and only then stops using it - see [[Derived Metrics]].

> A night is returned by the API in **multiple fragments** (one per wake). The integration groups them with a **noon-to-noon key** and sums durations / duration-weights the rates, matching what the Suunto app shows. See **[[Data & Units]]**.

---

## Recovery  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Recovery balance | `sensor.suunto_recovery_balance` | % | Suunto's resources/balance metric. |
| Stress state | `sensor.suunto_stress_state` | - | Integer from the watch, sampled every 30 minutes: 1 recovering, 2 active, 3 inactive, 4 stressed (mapped from live data; the same four states as the Suunto app's "Resources" chart). The name is in the `state_name` attribute (1.0.37+). |
| Stress today | `sensor.suunto_stress_today` | min | Minutes stressed today (1.0.37+). Attributes: `recovering_minutes`, `active_minutes`, `inactive_minutes`, `stressed_minutes`, `samples`, `date`, and `yesterday` with the same fields for the last complete day. Each 30-minute sample counts once. Today fills in as the watch syncs. |

---

## Watch sync  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Last watch sync | `sensor.suunto_last_sync` | timestamp | The newest moment any stream has data for (10-minute activity, 30-minute stress, sleep fragment ends, workout ends), i.e. roughly when the watch last synced (1.0.37+). Listed under **Diagnostic** on the device page (1.0.43+). Attributes: `hours_ago`, `stale` (over 24 hours). While it is stale, a notice "Suunto watch has not synced" appears in **Settings > Repairs**; it clears itself after the next sync. Sleep and stress data can arrive a few hours after the steps: Suunto processes them later. |

---

## Daily activity  *(Source: Live)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Current heart rate | `sensor.suunto_current_hr` | bpm | The newest 24/7 reading that has a heart rate (the newest record often has none, e.g. during a workout), at most 60 min behind the newest record. `measured_at` attribute shows when it was taken. |
| Daily steps | `sensor.suunto_daily_steps` | steps | Today's sum; `total_increasing`. `goal` attribute = the daily step goal set in the Suunto app. |
| Daily energy | `sensor.suunto_daily_energy` | kcal | Today's **active** energy; `total_increasing`. `goal` attribute = the active-calorie goal set in the Suunto app. |
| Daily total energy | `sensor.suunto_daily_total_energy` | kcal | Active energy + BMR accrued so far today - the "calories" figure the Suunto app shows. `total_increasing`. |
| Basal metabolic rate | `sensor.suunto_bmr` | kcal/d | From the weight, height, age and sex in your Suunto profile (Mifflin-St Jeor). Attributes: the inputs, plus `goal_weekly_training_hours` and `goal_sleep_hours` from the app. Profile is fetched once a day. |

> The live `current_hr` sensor only records the latest value at poll time - it **cannot** backfill an intraday curve. For a gap-free HR curve with workout peaks, use the **`suunto_app:hr`** statistic (see [[Long-term Statistics]]).

---

## Last workout  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Last activity | `sensor.suunto_last_activity` | - | Activity name (see [[Activity Types]]). |
| Last workout start | `sensor.suunto_last_workout_start` | timestamp | |
| Days since last workout | `sensor.suunto_days_since_last_workout` | d | Whole local days since the last workout started (0 = today). A rest-day counter, handy as an automation trigger. |
| Last workout location | `sensor.suunto_last_workout_location` | - | State = `"lat, lon"`; the `latitude`/`longitude` attributes plot it on a Map card. `unknown` for indoor workouts with no GPS. See [[Dashboard Examples]]. |
| Last workout distance | `sensor.suunto_last_distance` | m | |
| Last workout duration | `sensor.suunto_last_duration` | min | |
| Last workout ascent | `sensor.suunto_last_ascent` | m | |
| Last workout descent | `sensor.suunto_last_descent` | m | |
| Last workout ascent time | `sensor.suunto_last_ascent_time` | min | Time spent climbing. |
| Last workout descent time | `sensor.suunto_last_descent_time` | min | Time spent descending. |
| Last workout min altitude | `sensor.suunto_last_min_altitude` | m | `unknown` indoors - no barometer reading. |
| Last workout max altitude | `sensor.suunto_last_max_altitude` | m | `unknown` indoors - no barometer reading. |
| Workout recovery time | `sensor.suunto_recovery_time` | h | Suunto's recommended recovery. |
| Recovered at | `sensor.suunto_recovery_until` | timestamp | When the recovery countdown ends (workout end + recovery time). |
| Last workout average heart rate | `sensor.suunto_last_avg_hr` | bpm | |
| Last workout max heart rate | `sensor.suunto_last_max_hr` | bpm | |
| Last workout average speed | `sensor.suunto_last_avg_speed` | km/h | |
| Last workout average pace | `sensor.suunto_last_avg_pace` | min/km | |
| Last workout cadence | `sensor.suunto_last_cadence` | rpm | Suunto reports cadence as cycles/min for every sport. On foot-based activities the sensor also carries a `cadence_spm` attribute, the steps/min equivalent, so the state itself never changes and your history isn't rewritten. |
| Last workout training stress (TSS) | `sensor.suunto_last_tss` | - | Drives the training-load model. |
| Peak Training Effect (PTE) | `sensor.suunto_last_pte` | - | Suunto's own **1..5** rating of the session's impact - measured by the watch, not derived here. Also shown in the workouts calendar. |
| Peak EPOC | `sensor.suunto_last_epoc` | ml/kg | The oxygen debt the session built up. PTE is derived from it. |
| Last workout feeling | `sensor.suunto_last_feeling` | - | Your own **1..5** rating. `unknown` unless you actually rated the session on the watch, which is most of the time. |
| Last workout type | `sensor.suunto_last_workout_tags` | - | How Suunto itself classifies the session (`Commute`, `Impact strength`, `Impact long aerobic base`, ...). The **`tags`** attribute holds the full raw list, which is what automations should match on. |
| Time in HR zone 1...5 | `sensor.suunto_last_zone1` ... `_zone5` | min | Five sensors. Each carries that zone's bpm range in the **`lower_limit_bpm`** / **`upper_limit_bpm`** attributes (since 1.0.15). Zone 1 is everything below zone 2, so it has an upper bound only; the top of zone 5 is your max heart rate. |
| Time below HR zone 1 | `sensor.suunto_last_zone0` | min | Time too easy to register in any zone. Usually has no bpm range of its own (Suunto rarely sends a zone 0/1 split). |
| Last workout laps | `sensor.suunto_last_workout_laps` | laps | State = lap count (0 on most workouts); each lap's duration, distance and pace ride in the `laps` attribute. |
| Last workout weather | `sensor.suunto_last_workout_weather` | °C | On-site temperature at the workout. **Outdoor workouts only** - `unknown` indoors, since there's no weather to record. Humidity (`humidity_pct`), wind speed (`wind_speed_kmh`), wind direction (`wind_direction_deg`) and a decoded condition (`condition`, e.g. "Scattered clouds") ride in the attributes. |
| Last workout achievements | `sensor.suunto_last_workout_achievements` | - | State = how many route achievements (e.g. "Fastest time on this route") the workout earned - **0 on most workouts**, since Suunto only awards these on a route you've done before. The raw `achievements` list and the workout's `route_ranking` (if any) are in the attributes. |

> **More attributes on the last-workout sensors:** *TSS* carries `tss_met` (Suunto's MET-based figure) and `has_hr`; *Workout recovery time* and *Recovered at* carry `has_hr` and, when Suunto capped recovery at exactly 5 days on a workout without heart rate, `reported_recovery_time_hours` (the watch's own summary value is used instead). *Cadence* carries `cadence_spm` on foot-based activities; *Last workout type* carries `is_manually_added`; *Last workout location* carries a downsampled `route` with per-point speed (format and recorder note in [[Dashboard Examples]] → *Last workout on a map*).

### Per-workout derived  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| % of max HR | `sensor.suunto_last_pct_hrmax` | % | avg HR / user max HR. |
| Calories per km | `sensor.suunto_last_cal_per_km` | kcal/km | |
| Ascent rate | `sensor.suunto_last_ascent_rate` | m/h | |
| Stride length | `sensor.suunto_last_stride` | m | **Only for foot-based activities** (empty for cycling, where cadence is pedal RPM). See [[Activity Types]]. |

---

## Fitness  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| VO2max | `sensor.suunto_vo2max` | ml/kg/min | As measured by the watch. |
| Estimated VO2max | `sensor.suunto_estimated_vo2max` | ml/kg/min | The watch's own estimate. |
| Fitness age | `sensor.suunto_fitness_age` | years | |

> Suunto derives all three from **runs and walks only** - they are always null on a ride. Each sensor therefore holds its **most recent non-null** reading from the whole fetched history, and carries `measured_at` / `measured_from` attributes so you can see how old it is. On a cycling-heavy account the value can legitimately be months old.

---

## Lifetime totals  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Lifetime distance | `sensor.suunto_lifetime_distance` | km | `total_increasing`. |
| Lifetime training time | `sensor.suunto_lifetime_time` | h | `total_increasing`. |
| Lifetime energy | `sensor.suunto_lifetime_energy` | kcal | `total_increasing`. |
| Lifetime workouts | `sensor.suunto_lifetime_workouts` | workouts | `total_increasing`. |
| Lifetime active days | `sensor.suunto_lifetime_days` | d | `total_increasing`. |
| Lifetime by activity | `sensor.suunto_lifetime_by_activity` | - | State = number of sports; the per-sport totals (distance/time/count/energy) ride in the `activities` attribute. See [[Dashboard Examples]]. Since 1.0.40 it also carries the sport colours for the companion cards: `sport_palette` (each sport's slot 1-12 of the cards' palette, assigned once, most workouts first, and kept), `sport_colors` (your own colours from Configure, by sport) and `sport_colors_unmatched` (the lines of that option that match no sport). See [[Configuration]]. |

---

## This month & this year  *(Source: History)*

Ten sensors: the same five totals for the current calendar month and the current calendar year. They reset on the 1st / on January 1st.

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Distance this month / year | `sensor.suunto_month_distance` / `_year_distance` | km | |
| Training time this month / year | `sensor.suunto_month_time` / `_year_time` | h | |
| Energy this month / year | `sensor.suunto_month_energy` / `_year_energy` | kcal | |
| Workouts this month / year | `sensor.suunto_month_workouts` / `_year_workouts` | workouts | Attributes: the most common activity and its share. |
| Active days this month / year | `sensor.suunto_month_active_days` / `_year_active_days` | d | |

---

## Records, streak & best efforts  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Training records | `sensor.suunto_training_records` | d | State = longest-ever streak of consecutive training days. Attributes: all-time fastest pace, biggest climb, longest, farthest and highest-TSS single workout, each with the workout it happened in. Seeded from your whole history by one deep scan, kept on disk and redone once a week. |
| Training records (this month) | `sensor.suunto_training_records_month` | d | Same five records, scoped to the current month - quietly resets on the 1st. No deep scan needed (a month always fits inside the normal fetch window), so it's always exactly in sync with this month's workouts. |
| Training records (this year) | `sensor.suunto_training_records_year` | d | Same five records, scoped to the current year. Resets on January 1st; like the all-time sensor (and unlike the monthly one) it needs its own deep history scan to pick up January's workouts once they've aged out of the normal fetch window. |
| Current streak | `sensor.suunto_current_streak` | d | Days in a row you have trained right now; back to 0 the moment a day is skipped. |
| Best efforts | `sensor.suunto_best_efforts` | - | State = how many standard distances (1K, 5K, 10K, half, marathon) have a recorded best; each one's time and the workout it happened in ride in attributes. Foot-based activities only, computed from the same detailed GPS/pace data already fetched for the route/lap sensors - the fastest continuous stretch covering at least that distance within a single workout. Tracked from when you install 1.0.25+, not retroactively - a genuine best from before you updated won't be found unless you happen to beat it again. Kept on disk since 1.0.34, so a restart does not lose them. |

---

## Commutes  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Commute distance this month | `sensor.suunto_commute_month` | km | Distance on workouts Suunto tagged as a commute. |
| Commute distance this year | `sensor.suunto_commute_year` | km | Same, for the calendar year. |

Attributes on both: `rides`, `days`, `avg_duration_min`, `fuel_saved_l`, `money_saved`, `co2_saved_kg`, and the `fuel_l_per_100km` / `fuel_price_per_litre` they were computed with (set under Configure). Formula in [[Derived Metrics]].

---

## Gear  *(Source: History)*

One distance sensor per piece of gear you add under **Configure -> Add gear to track** (see [[Configuration]]). These are on top of the 106 sensors; the name is the one you typed.

| Attribute | Meaning |
|-----------|---------|
| *(state)* | km on this gear: what it already had plus every km of the chosen sport since you added it. |
| `activity` | The sport it counts. |
| `interval_km` / `remaining_km` | The service interval and what is left of it. |
| `service_due` | `true` once the interval is reached. |

> It counts **all** distance of the chosen sport, so it suits one bike or one pair of shoes per sport.

The gear also appears in the **Gear service** to-do list, see below.

---

## Weekly volume & counts  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Distance (7 days) | `sensor.suunto_weekly_distance` | km | Rolling 7-day workout distance. |
| Training time (7 days) | `sensor.suunto_weekly_time` | h | Rolling 7-day workout time. |
| Steps (7 days) | `sensor.suunto_weekly_steps` | steps | Rolling 7-day step total, read back from the hourly step statistics. |
| Workouts (7 days) | `sensor.suunto_workouts_7d` | workouts | |
| Workouts (30 days) | `sensor.suunto_workouts_30d` | workouts | Explicitly filtered to 30 days. |
| Recent workouts | `sensor.suunto_workouts_recent` | workouts | State = count; the **last 60 sessions ride in the `workouts` attribute** for a table card. Since 1.0.40 each entry also has `pte`, `achievements` (a list of plain strings such as "Fastest time on this route", `null` when there are none) and `route_ranking`. See [[Workouts Calendar & Recent]]. |

---

## Training load (derived)  *(Source: History)*

| Sensor | Entity (example) | Notes |
|--------|------------------|-------|
| Fitness (CTL) | `sensor.suunto_fitness_ctl` | Chronic Training Load (42-day EWMA of TSS). |
| Fatigue (ATL) | `sensor.suunto_fatigue_atl` | Acute Training Load (7-day EWMA of TSS). |
| Form (TSB) | `sensor.suunto_form_tsb` | CTL - ATL. Positive = fresh, negative = fatigued. |
| Acute:chronic load ratio (ACWR) | `sensor.suunto_acwr` | Safe zone ~0.8-1.3. |
| Training suggestion | `sensor.suunto_training_suggestion` | `rest` / `easy` / `moderate` / `hard` for today, from TSB and ACWR. A heuristic. |
| Form forecast | `sensor.suunto_form_forecast` | Form (TSB) tomorrow if you rest today. Attributes: `peak_tsb`, `peak_date`, `days_to_peak`, `maintenance_tss_week`, and a 28-day `series`. |

Full formulas in **[[Derived Metrics]]**.

---

## Recovery baselines & readiness (derived)  *(Source: History)*

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Readiness | `sensor.suunto_readiness` | % (0-100) | Heuristic blend of sleep, HRV, resting HR, recovery balance. **Not** an official Suunto metric. Attributes `sleep_night` / `sleep_stale` show which night it used. |
| Daily brief | `sensor.suunto_daily_brief` | - | One sentence for today in your Home Assistant language, built from sleep, HRV, readiness, form and the training suggestion - e.g. "Slept 8.0 h, HRV above your norm, readiness 76, form +27: a good day for a hard session." While last night has not synced it says so ("No sleep data for last night") instead of quoting an older night, and leaves out the HRV status. Put it on a dashboard or have a speaker read it. |
| HRV baseline | `sensor.suunto_hrv_baseline` | ms | Mean over the sleep-night HRV series. |
| HRV status | `sensor.suunto_hrv_status` | enum | `low` / `balanced` / `high` vs +/-1 SD. |
| Resting heart rate | `sensor.suunto_resting_hr` | bpm | |
| Resting heart rate baseline | `sensor.suunto_resting_hr_baseline` | bpm | Mean over the night series. |

---

## Patterns in your own history  *(Source: History, since 1.0.32)*

Computed from the 60 nights and 90 days of workouts the integration already downloads - no extra requests.

| Sensor | Entity (example) | Unit | Notes |
|--------|------------------|------|-------|
| Sleep regularity | `sensor.suunto_sleep_regularity` | - (-100..100) | Sleep Regularity Index over the last four weeks: the chance of being asleep or awake at the same minute on two days in a row, computed minute by minute from the sleep fragments (wake-ups count as awake). 100 = identical schedule every day. Attributes: `avg_bedtime`, `avg_wake_time`, `bedtime_sd_min`, `wake_time_sd_min`, `nights`, `pairs`. Needs at least 5 pairs of consecutive nights; a night without the watch costs a pair instead of reading as awake. |
| Social jetlag | `sensor.suunto_social_jetlag` | min | How much later the middle of your sleep sits on Friday and Saturday nights than on work nights. Negative = earlier on weekends. Attributes: `free_midpoint`, `work_midpoint`, `free_nights`, `work_nights`. |
| Aerobic decoupling | `sensor.suunto_aerobic_decoupling` | % | Heart-rate drift against moving speed between the two halves of the newest workout of 40+ minutes (after a 5-minute warm-up, with GPS; stops below 1 m/s are left out). Under ~5 % = solid aerobic base. Attributes: each half's speed and HR, `analyzed_minutes`, `activity`, `start_time`, and `history` (last 10 analysed workouts). Speed, not power, so terrain and wind make a single value rough; watch the trend. Kept on disk, so it survives a restart. |
| Personal insights | `sensor.suunto_personal_insights` | - | The strongest "with vs without" pattern as a sentence in your Home Assistant language (full sentences in English and Polish, a short form in the others). Compares nights after late workouts (ending after 20:00), training days, your hardest days, early bedtimes and Friday/Saturday nights against the rest, for HRV, resting HR and sleep length. Since 1.0.37 it also compares each sport's speed per heartbeat (metres per beat, `metric: efficiency`) in heat (25°C and above, `hot_weather`) or cold (5°C and below, `cold_weather`) against mild weather, from the weather stored with each outdoor workout; those findings count workouts and add `activity`, `threshold_c`, `with_speed_kmh`, `with_hr`, `without_speed_kmh`, `without_hr`. A finding needs at least 4 nights (or workouts) on each side and a clear difference; one finding per condition. `insights` holds up to 7, each with `condition`, `metric`, `with`, `without`, `diff_pct`, `effect_size`, `n_with`, `n_without`, `favorable` and `text`. Correlations in your own data, not proof of cause. |

---

## Binary sensors  *(Source: History)*

Three yes/no states, on the same device. They are **not** part of the sensor count.

| Binary sensor | Entity (example) | Notes |
|---------------|------------------|-------|
| Recovering | `binary_sensor.suunto_is_recovering` | `on` while Suunto's recovery countdown from the last workout is still running (the same deadline as *Recovered at*). |
| Workout today | `binary_sensor.suunto_workout_today` | `on` when the newest workout started today, local time. |
| Unusual recovery | `binary_sensor.suunto_unusual_recovery` | `on` when resting HR is elevated **and** HRV is suppressed versus your own baseline at the same time. `unknown` until there is enough sleep history, and when last night's sleep is missing. A heuristic, not a diagnosis. |

> *Recovering* and *Workout today* flip on their **own clock**, not on the poll: each one schedules a state
> write for the moment its answer changes, so *Recovering* goes `off` the minute
> the countdown ends and *Workout today* goes `off` at midnight, instead of
> waiting up to an hour for the next history update.

---

## AI insight  *(optional, since 1.0.30)*

Only there while the AI daily insight is turned on. **Not** part of the sensor count.

| Entity | Notes |
|--------|-------|
| AI insight (sensor) | State is the AI's headline for today. Attributes: `status` (`good`/`ok`/`caution`/`rest`), `sections` (sleep, recovery, training, activity, each with `status` and `text`), `advice`, `warning`, `generated_at`, `paused` and more. |
| Generate AI insight (button) | Runs the analysis now. |
| Automatic AI insight (switch) | Off pauses the automatic daily runs, so nothing is spent. |
| Weekly AI summary (sensor) | State is the week's headline; same attributes plus `week_start`, `for_date`, `weekday`, `hour`. Since 1.0.38. |
| Generate weekly AI summary (button) | Writes the summary now, for the seven days ending today. |
| Automatic weekly AI summary (switch) | Off pauses the weekly automatic run. |

Setup and behaviour: [[AI Insight]].

---

## Event entities  *(since 1.0.38)*

**Not** part of the sensor count. *Workout* (new workout), *Morning* (woke up) and, with the AI on, *AI report* (daily insight / weekly summary) mirror the bus events; see [[Automations & Templates]].

---

## Icons that follow the state  *(since 1.0.38)*

Icons come from the integration's `icons.json`, and some change with the state: Training suggestion (sofa, walk, run, sprint), HRV status, Readiness (the gauge fills up), Recovery balance (battery level), Stress state (one icon per state), Current streak (a flame that goes out at 0), Days since last workout, Last feeling (sad to happy face), achievements, and the three binary sensors. An icon you set yourself on an entity still wins.

---

## Sync now button  *(since 1.0.32)*

**Not** part of the sensor count. Pressing it fetches everything from Suunto right away (activity, sleep, recovery, workouts and stats) instead of waiting for the next poll, using the stored session, so there is no new login and no login email. It cannot reach the watch itself: sync the watch with the Suunto app first, then press it. If the full night comes in with it, the `suunto_app_woke_up` event and the AI insight follow as usual. A press while a sync is still running is ignored; a failed sync shows an error.

---

## Last workout route (image)  *(since 1.0.40)*

**Not** part of the sensor count. An `image` entity, *Last workout route* (e.g. `image.suunto_last_workout_route`), that draws the route of the last workout as a line coloured by speed (slow to fast), with a dot at the start and the finish, on a plain dark background (no map). Drawn from the GPS track the integration already has, so no request goes to Suunto, and redrawn only when the last workout changes. Empty after an indoor workout. Attributes: `activity`, `has_route`. Use it in a picture card or a notification (its `entity_picture` is a `/api/image_proxy/<entity_id>` address), see [[Automations & Templates]].

---

## Gear service (to-do list)  *(since 1.0.40)*

**Not** part of the sensor count. A `todo` entity, *Gear service*, that exists only while some gear is set up under Configure. One item per piece of gear: *to do* once its service interval is reached, done otherwise, with the distance against the interval (e.g. `1 450 / 1 500 km`) and the sport in the description. Ticking a *to do* item off is the same as **Configure > Mark gear as serviced**: the counter starts again from 0 km. Items cannot be added, renamed or deleted here; the list mirrors the gear under Configure. See [[Configuration]].

---

## Calendar link (diagnostic sensor)  *(since 1.0.40)*

**Not** part of the sensor count. Exists only while **Calendar link for others** is on under Configure > General settings. Its state is the private `.ics` link to the workouts calendar (the last 90 days) for a coach or a partner to subscribe to. Anyone with the link sees the workouts, never the route, the start position, the sleep or the readiness. See [[Configuration]] and [[Workouts Calendar & Recent]].

---

## Not a sensor: the workouts calendar

There is also a **`calendar`** entity (every past workout as an event). It is on the same device but is not in the sensor count. See **[[Workouts Calendar & Recent]]**.

## Not sensors: long-term statistics

The `suunto_app:*` long-term statistics are **external statistics, not entities** - they won't show up in the entity list and don't add to the sensor count. View them in a Statistics Graph card. See **[[Long-term Statistics]]**.
