The integration exposes your training history two ways, both **reusing the 90-day workout list already fetched** - no extra API requests.

## Workouts calendar (`calendar` entity)

A read-only **`calendar`** entity where **every past workout is an event**. Browse your whole history in a Calendar card.

Each event contains:

- **Summary:** activity + distance, e.g. `Cycling - 34.2 km` (activity name from [[Activity Types]]).
- **Description:** duration, average/max HR and TSS where available, e.g. `78 min - HR 142/171 bpm - TSS 89`.
- **Start/End:** the workout's real start and (start + duration) end.

All events are in the past, so the entity has no "current" event (`event` is always `None`). The entity id is typically `calendar.suunto_workouts` (prefix depends on your device name).

### Calendar card

```yaml
type: calendar
title: Workouts
initial_view: dayGridMonth
entities:
  - calendar.suunto_workouts
```

### A link for a coach or a partner (`.ics`)  *(since 1.0.40)*

Turn on **Configure > General settings > Calendar link for others** and the integration makes a private `.ics` link to this calendar: the workouts of the last 90 days, with the same summary and description as above. Someone without a Home Assistant account can add it on their phone or in Google Calendar ("subscribe to a calendar" / "from URL").

- The link is in the diagnostic sensor **Calendar link**, which exists only while the option is on.
- Anyone with the link sees the workouts (sport, distance, duration, heart rate, TSS, PTE), never the route, the start position, the sleep or the readiness. There is no login: the link itself is the key.
- Turning the option off and on again gives a new link, and the old one stops working (it answers "Not found").
- The link uses Home Assistant's external URL when one is set (Settings > System > Network); without one it falls back to the internal address, which only works inside your home network.
- The feed is built from the workouts the integration already has, so a phone checking it (calendar apps poll about once an hour) never makes the integration ask Suunto for anything.

### Copy the workouts into another calendar  *(since 1.0.40)*

The `suunto_app.sync_calendar` action copies your workouts into a calendar of your choice that allows adding events, such as Google Calendar or a Local Calendar, so they show up wherever that calendar does. It keeps the copies in step: a workout edited or deleted in the Suunto app is updated or removed there too, within the last `days` (default 30, at most 90). Events you added by hand are never touched; only copies tagged by this action are. You can limit it to some `sports` and put a `prefix` in front of every title, and `dry_run` reports what would change without changing anything.

```yaml
action: suunto_app.sync_calendar
data:
  calendar: calendar.my_google_calendar
  days: 30
```

The easiest way to keep it running is the **Copy Workouts To A Calendar** blueprint, which calls it after every new workout and once a day (that daily run also picks up edits and deletions). Fields and the response are in [[Automations & Templates]]; the import button is on [[Blueprints]].

---

## Recent workouts (sensor + attribute)

The **`sensor.suunto_workouts_recent`** sensor's **state** is the count, and its **`workouts` attribute** holds the **last 60 sessions** as a list of objects (date, type, distance, duration, HR, TSS). This is meant for a compact list/table card.

### Markdown table card

```yaml
type: markdown
title: Recent workouts
content: |
  | Date | Activity | Dist | Time | HR | TSS |
  |------|----------|------|------|----|-----|
  {% for w in state_attr('sensor.suunto_workouts_recent', 'workouts') %}
  | {{ as_timestamp(w.start) | timestamp_custom('%d.%m') }} | {{ w.activity }} | {{ w.distance_km ~ ' km' if w.distance_km else '-' }} | {{ w.duration_min }} min | {{ w.avg_hr or '-' }} | {{ w.tss or '-' }} |
  {%- endfor %}
```

> Each entry of the `workouts` attribute has these keys (`start`, `activity`, `distance_km`, `duration_min`, `avg_hr`, `max_hr`, `tss`, `pte`, `achievements`, `route_ranking`, `start_lat`, `start_lon`, `cadence_spm`, `stride_length_m`; indoor workouts have no distance). Use **Developer Tools → States** to inspect the attribute on your own data before building a card.

Each entry also carries:

- `start_lat` / `start_lon` - where the workout started, so you can plot more than just the latest one on a map (see [[Dashboard Examples]]). `null` on indoor workouts with no GPS.
- `cadence_spm` and `stride_length_m` - the same running-dynamics figures behind the Cadence/Stride sensors, present only for foot-based activities (running, walking, trekking), `null` otherwise - so a custom card can chart cadence or stride trend across your recent runs.
- `pte`, `achievements` and `route_ranking` (since 1.0.40) - Peak Training Effect, the route achievements as a list of plain strings (e.g. `"Fastest time on this route"`, `null` when there are none) and the route ranking, as used by the cards' What's New card.

For a richer table you can use the custom [flex-table-card](https://github.com/custom-cards/flex-table-card) (HACS) pointed at the same attribute.
