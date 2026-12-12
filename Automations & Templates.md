Ideas and snippets for using the sensors in automations, template sensors and notifications. Adjust the `sensor.suunto_...` prefix to your device (see [[Sensors]]).

> The integration only reads your Suunto data: nothing it offers changes anything in your Suunto account. These examples use its triggers, conditions, actions, sensors and events.

---

## Suunto triggers and conditions  *(since 1.0.39, Home Assistant 2025.12 or newer)*

In the automation editor, **Add trigger** and **Add condition** list Suunto's own entries. Pick one and fill in the fields: no event names and no templates.

| Trigger | Fields |
|---------|--------|
| **New workout** | Sport (one or more), minimum distance, minimum duration, commutes (include / only / exclude), only with a route record |
| **New personal record** | Record (one or more of farthest / longest / hardest workout, biggest climb, fastest pace, longest streak, best time over a distance), sport (1.0.43+) |
| **Woke up** | Slept less than, slept more than, readiness below |
| **AI report ready** | Daily insight, weekly summary, or either |

| Condition | Fields |
|-----------|--------|
| **Recovering** | The recovery time of the last workout is still running |
| **Workout today** | Optionally only some sports |
| **Readiness** | Above and/or below a value; unknown readiness does not pass |
| **Training suggestion** | One of rest / easy / moderate / hard |
| **Last night's sleep** | Longer and/or shorter than; a night not synced yet does not pass, and neither does the night before it (1.0.42+) |

Each one has an optional **Account** field for setups with more than one Suunto account (empty = any account). The triggers listen to the bus events below, so the event data is in `trigger.data` (and, as with an event trigger, in `trigger.event.data`).

In YAML:

```yaml
triggers:
  - trigger: suunto_app.new_workout
    options:
      activity: [Cycling, Mountain biking]
      min_distance_km: 20
      commute: exclude
conditions:
  - condition: suunto_app.readiness
    options:
      above: 60
actions:
  - action: notify.notify
    data:
      message: >-
        {{ trigger.data.activity }}: {{ (trigger.data.distance_meters / 1000) | round(1) }} km
```

## Actions that return data  *(since 1.0.39)*

Eight read-only actions return the same answers Assist gets from its Suunto tools (see [[Ask Assist]]): `suunto_app.get_readiness`, `get_sleep`, `get_workouts`, `get_training_load`, `get_today`, `get_totals`, `get_records` and `get_insights`. Call them with `response_variable`. They use data already in Home Assistant: no request to Suunto, nothing changed. Dates and times are ISO 8601 in local time.

| Action | Optional fields |
|--------|-----------------|
| `get_workouts` | `start_date`, `end_date`, `days` (default 7), `activity`, `limit` (default 20) |
| `get_sleep` | `nights` (default 7) |
| `get_training_load` | `weeks` (default 4) |
| `get_totals` | `period`: `last_7_days`, `month`, `year`, `lifetime` or `gear` |
| all of them | `config_entry_id` (one account; empty = every account) |

```yaml
- action: suunto_app.get_workouts
  data:
    days: 7
    activity: Cycling
  response_variable: rides
- action: notify.notify
  data:
    message: >-
      {{ rides.totals.workouts }} rides, {{ rides.totals.distance_km }} km this week
```

## Copy workouts to a calendar (`suunto_app.sync_calendar`)  *(since 1.0.40)*

Copies your workouts into a calendar of your choice (Google Calendar, a Local Calendar) and keeps the copies in step: a workout edited or deleted in the Suunto app is updated or removed there too. This is the one action that writes anything, and only to the calendar you name; nothing changes in your Suunto account, and nothing is fetched from Suunto.

| Field | Notes |
|-------|-------|
| `calendar` | Required. The calendar to copy into; it must allow adding events. |
| `days` | How many recent days to keep in step (default 30, at most 90). |
| `sports` | Only these sports, comma-separated as the cards show them, e.g. `Cycling, Running`. Empty copies every sport. |
| `prefix` | Put in front of every copied title, e.g. an emoji or a name. |
| `dry_run` | Only report what would change, without changing anything. |
| `config_entry_id` | One account; empty = every account. |

Each copy carries a tag like `[suunto-sync:3f9a1c:<workout id>]` at the end of its description. Only events with this account's tag are ever updated or deleted: events added by hand, or another account's copies, are never touched, so two accounts can share one calendar. Copies older than the `days` window are left alone. A calendar that cannot update events (Google Calendar) gets the old copy deleted and a new one added instead.

```yaml
- action: suunto_app.sync_calendar
  data:
    calendar: calendar.training
    days: 30
    sports: Cycling, Running
    prefix: "Suunto:"
  response_variable: copied
- action: notify.notify
  data:
    message: >-
      {{ copied.created }} added, {{ copied.updated }} updated,
      {{ copied.deleted }} removed
```

The response (optional) has:

| Key | Meaning |
|-----|---------|
| `account` | The Suunto account. |
| `workouts` | Workouts in the window that should be in the calendar. |
| `created`, `updated`, `deleted`, `unchanged` | What happened to the copies. |
| `not_removable` | Copies that should go but the calendar does not allow deleting. |
| `errors` | Changes the calendar refused (also logged as a warning). |
| `planned` | With `dry_run` only: the changes it would make, each `action` (create / update / delete) and `summary`. |

With more than one account and no `config_entry_id`, the response is `accounts`: a list with one such entry per account. The *Copy Workouts To A Calendar* blueprint runs this after every new workout and once a day, see [[Blueprints]].

## Logbook and System information  *(since 1.0.39)*

New workouts, new personal records, wake-ups and AI reports appear in the logbook as one readable line in your server language, for example *new workout: Cycling, 32.4 km, 1:12 h, TSS 85* or *new personal record: Cycling: farthest workout 84.2 km (was 80.1 km)*. Settings > System > Repairs > (three dots) > **System information** has a Suunto section; see [[Troubleshooting & FAQ]].

---

## React to a new workout (the `suunto_app_new_workout` event)

Since **1.0.15** the integration fires an event when a workout first reaches Home Assistant - that is, after your watch has synced to the Suunto app. This is the cleanest trigger for "I just finished training": no polling a sensor, no waiting for a state change that may look identical to the previous one.

```yaml
alias: Suunto - new workout notification
triggers:
  - trigger: event
    event_type: suunto_app_new_workout
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "{{ trigger.event.data.activity }} logged"
      message: >
        {{ (trigger.event.data.distance_meters | float(0) / 1000) | round(1) }} km
        in {{ trigger.event.data.duration_minutes }} min,
        avg HR {{ trigger.event.data.avg_hr_bpm }},
        TSS {{ trigger.event.data.tss }}, PTE {{ trigger.event.data.pte }}.
        Recovery {{ trigger.event.data.recovery_time_hours }} h.
```

The event data:

| Field | Notes |
|-------|-------|
| `key` | Suunto's workout id. |
| `activity`, `activity_id` | e.g. `Cycling` / `2` (see [[Activity Types]]). |
| `start_time` | ISO timestamp, UTC. |
| `duration_minutes`, `distance_meters` | |
| `avg_hr_bpm`, `max_hr_bpm` | |
| `tss`, `pte` | Training stress and Peak Training Effect. |
| `recovery_time_hours` | |
| `tags` | Suunto's own classification, e.g. `["IMPACT_LONG_AEROBIC_BASE", "COMMUTE"]`. |
| `entry_id` | The config entry, if you run more than one account. |

Filter on the classification when you only care about real training:

```yaml
conditions:
  - condition: template
    value_template: "{{ 'COMMUTE' not in (trigger.event.data.tags or []) }}"
```

> **It will not spam you, and it will not miss one.** The very first poll after installing only takes stock of the workouts that already exist, a failed fetch is not mistaken for an empty account, and a workout that surfaces more than a week after it happened is recorded silently. Since 1.0.38 the integration remembers what it has announced across restarts, so a workout that synced while Home Assistant was off still fires after the restart; events found while Home Assistant is still starting wait until it has started (automations armed) and then fire in order.

### Add the route to the notification  *(since 1.0.40)*

The *Last workout route* image entity draws the last workout's route, coloured by speed. Its `entity_picture` attribute is a `/api/image_proxy/<entity_id>` address, which the Companion app can show in a notification. After an indoor workout the image is empty (`has_route` attribute is `false`). The event fires just before the entities take the new workout, hence the short delay below.

```yaml
actions:
  - delay: "00:00:05"  # the event fires just before the entities update
  - action: notify.mobile_app_your_phone
    data:
      title: "{{ trigger.event.data.activity }} logged"
      message: "{{ (trigger.event.data.distance_meters | float(0) / 1000) | round(1) }} km"
      data:
        image: /api/image_proxy/image.suunto_last_workout_route
```

---

## React to a new personal record (the `suunto_app_new_record` event)  *(since 1.0.43)*

Fired once per record when a workout that started in the last 7 days beats one of your records. Only an improvement on a record that was already known counts: a fresh install, a first best time over a distance, or an older workout found by the weekly history scan announce nothing. The `suunto_app_new_workout` event of that workout also lists the records it broke, under `records` (for example `["farthest_workout", "best_effort_5k"]`).

| Field | Meaning |
|-------|---------|
| `record` | `farthest_workout`, `longest_workout`, `hardest_workout`, `biggest_climb`, `fastest_pace`, `longest_streak` or `best_effort` |
| `value`, `previous` | The new and the old record, in `unit` |
| `unit` | `m` (distance, climb), `min` (duration), `TSS`, `min/km` (pace), `d` (streak days), `s` (best time) |
| `distance` | Best time only: `1k`, `5k`, `10k`, `half_marathon` or `marathon` |
| `key`, `activity`, `start_time` | The workout that set it (for a streak: the newest recent workout) |
| `entry_id` | The Suunto account |

```yaml
triggers:
  - trigger: suunto_app.new_record
    options:
      record: [farthest_workout, best_effort]
actions:
  - action: notify.notify
    data:
      message: "New record: {{ trigger.data.record }} {{ trigger.data.value }} {{ trigger.data.unit }}"
```

The [[Blueprints]] page has a ready one with a nicely formatted line.

## React to waking up (the `suunto_app_woke_up` event)

Fired once when a new sleep night first reaches the integration, i.e. after your morning watch sync plus up to one poll - not at the moment you wake. The night already announced is remembered across restarts (since 1.0.38), so a morning that synced while Home Assistant was off is still announced; an out-of-date night never is. The watch also syncs during the night, so a night only counts once its last part ends at 4:00 or later the next morning; a fragment that arrives at 2 a.m. waits for the rest of the night (since 1.0.31).

Event data: `night`, `wake_time`, `sleep_hours`, `sleep_quality_pct`, `hrv_ms`, `hrv_status`, `resting_hr_bpm`, `readiness`.

```yaml
triggers:
  - trigger: event
    event_type: suunto_app_woke_up
actions:
  - action: notify.persistent_notification
    data:
      message: >-
        Slept {{ trigger.event.data.sleep_hours }} h,
        readiness {{ trigger.event.data.readiness }}
```

---

## React to a new AI insight (the `suunto_app_ai_insight` event)

Fired after every successful AI daily insight run (see [[AI Insight]]). The event carries `headline`, `status`, `sections`, `advice`, `warning`, `manual` (true when it came from the button) and `labels` (section and status names in your Home Assistant language). The *AI Insight Report* blueprint below builds a ready notification from it; use `{{ title }}` and `{{ message }}` in its action.

## React to a new weekly AI summary (the `suunto_app_ai_weekly_summary` event)

Fired after every successful weekly AI summary (since 1.0.38, see [[AI Insight]]). Same fields as the daily event plus `week_start` and `for_date` (the week's last day); `labels.title` and `labels.advice` are the weekly ones ("AI weekly summary", "Next week"). The *AI Weekly Summary Report* blueprint builds a notification from it.

---

## Event entities  *(since 1.0.38)*

Every event above is also an **event entity** on the Suunto device, so you can build an automation from the UI without typing an event type (*Entity > Workout > event fired*) and find each one in the logbook. The event data becomes the entity's attributes; the bus events are unchanged.

| Event entity | Event types | Mirrors |
|--------------|-------------|---------|
| Workout | `new_workout` | `suunto_app_new_workout` |
| Personal record (1.0.43+) | `new_record` | `suunto_app_new_record` |
| Morning | `woke_up` | `suunto_app_woke_up` |
| AI report (only with the AI on) | `daily_insight`, `weekly_summary` | `suunto_app_ai_insight`, `suunto_app_ai_weekly_summary` |

```yaml
triggers:
  - trigger: state
    entity_id: event.suunto_workout
    not_from: unavailable
actions:
  - action: notify.persistent_notification
    data:
      message: "{{ state_attr('event.suunto_workout', 'activity') }} synced"
```

---

## Blueprints

Thirteen ready-to-import blueprints ship in the repo under `blueprints/automation/suunto_app/`. Each asks for an *action* (e.g. "Send a notification") and the entities/thresholds it needs. Import buttons for all thirteen are on [[Blueprints]].

| Blueprint | What it does |
|-----------|--------------|
| New Workout Notification | Runs your action with a one-line workout summary on `suunto_app_new_workout`. |
| New Personal Record | Runs your action with a one-line summary on `suunto_app_new_record`, for all records or only the ones you pick. |
| Low Readiness Alert | Runs your action once when Readiness drops below your threshold. |
| Unusual Recovery Alert | Runs your action when the *Unusual recovery* binary sensor turns on. |
| Weekly Training Digest | Runs your action with a weekly summary on the day(s)/time you pick. |
| Good Morning Routine | On `suunto_app_woke_up`: one action after a good night, another after a rough one (readiness threshold you set). |
| After a Long Workout | Runs your action when a new workout at least as long as your threshold syncs in. |
| Gear Service Reminder | Runs your action once when a tracked piece of gear reaches its service interval. |
| AI Insight Report | On `suunto_app_ai_insight`: sends the daily AI review, short or full, for the sections and day statuses you pick. |
| AI Weekly Summary Report | On `suunto_app_ai_weekly_summary`: sends the weekly AI review, short or full, with the plan for the next week. |
| Bedtime Reminder | Reminds you to go to bed in time for your sleep goal before the next alarm on your phone. |
| Good Weather For A Workout | At the hour you pick: runs your action when the forecast for today or tomorrow and your readiness both say yes. |
| Copy Workouts To A Calendar | After every new workout and once a day: copies your workouts into a calendar you pick with `suunto_app.sync_calendar`. |

---

## Notify when readiness is low

```yaml
alias: Suunto - low readiness in the morning
triggers:
  - trigger: time
    at: "07:30:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.suunto_readiness
    below: 40
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Take it easy today"
      message: >
        Readiness {{ states('sensor.suunto_readiness') }} -
        HRV {{ states('sensor.suunto_sleep_hrv') }} ms,
        slept {{ states('sensor.suunto_sleep_duration') }} h.
```

## Warn on a spiking ACWR (injury-risk zone)

```yaml
alias: Suunto - ACWR high
triggers:
  - trigger: numeric_state
    entity_id: sensor.suunto_acwr
    above: 1.5
actions:
  - action: persistent_notification.create
    data:
      title: "Training load spiking"
      message: >
        Acute:chronic load ratio is {{ states('sensor.suunto_acwr') }}
        (sweet spot ~0.8-1.3). Consider an easier day.
```

## Announce a freshly-synced workout

`last_workout_start` is a timestamp; fire when it changes to a new value.

```yaml
alias: Suunto - new workout synced
triggers:
  - trigger: state
    entity_id: sensor.suunto_last_workout_start
conditions:
  - "{{ trigger.from_state.state not in ['unknown', 'unavailable'] }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      message: >
        New {{ states('sensor.suunto_last_activity') }}:
        {{ (states('sensor.suunto_last_distance') | float(0) / 1000) | round(1) }} km,
        {{ states('sensor.suunto_last_duration') }} min,
        TSS {{ states('sensor.suunto_last_tss') }}.
```

---

## Template sensors

### Form (TSB) label

```yaml
template:
  - sensor:
      - name: Suunto form label
        state: >
          {% set tsb = states('sensor.suunto_form_tsb') | float(0) %}
          {% if tsb > 15 %}Fresh / tapered
          {% elif tsb > 5 %}Fresh
          {% elif tsb > -10 %}Neutral
          {% elif tsb > -30 %}Fatigued
          {% else %}Very fatigued{% endif %}
```

### Sleep efficiency (deep+REM as % of total)

```yaml
template:
  - sensor:
      - name: Suunto restorative sleep
        unit_of_measurement: "%"
        state: >
          {% set deep = states('sensor.suunto_sleep_deep') | float(0) %}
          {% set rem  = states('sensor.suunto_sleep_rem')  | float(0) %}
          {% set dur  = states('sensor.suunto_sleep_duration') | float(0) * 60 %}
          {{ ((deep + rem) / dur * 100) | round(0) if dur > 0 else none }}
```

---

## Reading the recent-workouts attribute

`sensor.suunto_workouts_recent` carries the last 60 sessions in its `workouts` attribute. Iterate it in templates (also used by the table card in [[Workouts Calendar & Recent]]):

```jinja
{% for w in state_attr('sensor.suunto_workouts_recent', 'workouts') %}
{{ w.activity }} - {{ w.distance_km or 0 }} km
{% endfor %}
```

> Inspect the real attribute shape in **Developer Tools → States** before relying on a specific key.
