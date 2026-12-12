> **Suunto → Home Assistant** - bring your Suunto watch data (sleep, recovery, 24/7 activity, workouts, training load) into Home Assistant via the Suunto app's **Sports Tracker** backend. Email + password only. No Docker, no partner keys.

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/MichalZaniewicz/ha-suunto) ![version](https://img.shields.io/badge/version-1.0.43-blue.svg)

```
Suunto watch ──▶ Suunto app / Sports Tracker ──▶ Home Assistant
```

> ⚠️ **Unofficial integration** - not affiliated with or endorsed by Suunto / Amer Sports / Sports-Tracker. It signs in with *your own* account and talks to a private, undocumented API that can change or break at any time. Use your own account, at your own risk. See **[[Privacy & Disclaimer]]**.

---

## What you get

One **Suunto** device exposing:

- **106 live sensors + 3 binary sensors** - sleep, recovery, daily activity (including total energy and BMR), last workout (weather, route achievements, lap splits, HR zones), this-month and this-year totals, personal records and best efforts, lifetime totals, weekly volume, commute savings, and locally-computed training-load + recovery metrics (form forecast, training suggestion, readiness, a one-sentence daily brief).
- **Patterns in your own history** - sleep regularity, social jetlag, aerobic decoupling (heart-rate drift on long workouts) and personal insights (what goes with better or worse nights for you, and how heat and cold change your efficiency). See [[Sensors]].
- **A nudge to sync** - the time of the newest data from your watch, and a notice in Settings > Repairs when the watch has not synced for 24 hours. See [[Sensors]].
- **A notice when Suunto data stops coming in** - if one data stream (sleep, recovery, workouts, the 24/7 activity...) fails nonstop for 6 hours, Settings > Repairs names it; the notice clears itself after the next success. See [[Troubleshooting & FAQ]].
- **A Sync now button** that fetches everything from Suunto right away instead of waiting for the next poll.
- **AI daily insight and weekly summary (optional)** - once a day an AI model of your choice (Gemini, OpenAI, Anthropic, Ollama, through Home Assistant's AI Task) reviews your sleep, recovery, training and activity, with advice and a status for the day; once a week it reviews the whole training week against the one before and plans the next. In the language you pick. See [[AI Insight]].
- **Ask Assist** - ask your voice assistant or the Assist chat "how did I sleep?", "can I train hard today?" or "how far did I ride this month?"; eight read-only tools answer from data already downloaded. See [[Ask Assist]].
- **Gear tracking** - add a chain, tyres or shoes under Configure and each becomes its own distance sensor with a service interval, plus a **Gear service** to-do list where a due item is ticked off once serviced. See [[Configuration]].
- **The last workout's route as an image** - drawn and coloured by speed, for a notification or a picture card. See [[Sensors]].
- **Sport colours** - every sport keeps its own colour in every companion card, and you can set your own under Configure. See [[Configuration]].
- **Your actual watch model** on the device card itself (e.g. "Suunto 9 Peak Pro"), read from your most recent workout instead of a generic label.
- **Five events** on the Home Assistant bus - `suunto_app_new_workout`, `suunto_app_new_record`, `suunto_app_woke_up`, `suunto_app_ai_insight` and `suunto_app_ai_weekly_summary` - also as **event entities** for the automation editor and the logbook, plus **thirteen ready-to-import automation blueprints**. A workout or a night that synced while Home Assistant was off is still announced after the restart. See [[Automations & Templates]] and [[Blueprints]].
- **Built into the automation editor** - Suunto's own triggers (new workout with sport, distance and commute filters, woke up, AI report ready) and conditions (recovering, workout today, readiness, training suggestion, last night's sleep), eight read-only actions that return data to scripts, readable logbook entries and a Suunto section on the System information page. See [[Automations & Templates]].
- **19 long-term statistics** (`suunto_app:*`) - hourly heart-rate / steps / energy / recovery curves and daily sleep / readiness / fitness trends, **backfilled retroactively** when your watch syncs late.
- **A workouts calendar** + a **recent-workouts** list - your whole training history, browsable.
- **A calendar link for others** (optional) - a private `.ics` link to your workouts for a coach or a partner to subscribe to, without a Home Assistant account. See [[Workouts Calendar & Recent]].
- **Copy workouts to a calendar** - the `suunto_app.sync_calendar` action (and a blueprint) copies your workouts into Google Calendar or a Local Calendar and keeps the copies in step. See [[Workouts Calendar & Recent]].
- **68 ready-made Lovelace cards** in the companion repo [Suunto Cards](https://github.com/MichalZaniewicz/ha-suunto-cards) - zero-config for one Suunto account. Each card auto-detects your Suunto device (zero YAML for the common case), themes with your Home Assistant theme automatically, and follows your HA language.
- **Entity names in 15 languages** (English, Polish, German, Portuguese, French, Spanish, Italian, Dutch, Ukrainian, Russian, Finnish, Swedish, Danish, Norwegian Bokmål, Czech).

See the full breakdown in **[[Sensors]]**, **[[Derived Metrics]]**, **[[Long-term Statistics]]** and **[[Workouts Calendar & Recent]]**.

---

## Quick start

1. **[[Installation]]** - add the repo to HACS and restart.
2. **[[Configuration]]** - add the integration, log in with your Suunto email + password, tune the poll intervals, fuel figures, calendar link, sport colours and gear.
3. **[Suunto Cards](https://github.com/MichalZaniewicz/ha-suunto-cards)** for a ready-made dashboard (Settings > Dashboards > Add dashboard > **Suunto**, since cards 0.24.0), or **[[Dashboard Examples]]** for copy-paste YAML with built-in cards.

---

## Documentation map

| Page | What's inside |
|------|---------------|
| **[[Installation]]** | HACS (custom repo) + manual install, requirements |
| **[[Configuration]]** | Login, options (poll intervals, fuel figures, calendar link, sport colours, gear), reauth, credential model |
| **[[Sensors]]** | Every sensor: name, unit, source, meaning |
| **[[Derived Metrics]]** | CTL / ATL / TSB, ACWR, form forecast, training suggestion, HRV/RHR baselines, Readiness, BMR, commute savings - with formulas |
| **[[Long-term Statistics]]** | The `suunto_app:*` hourly/daily stats + how to chart them |
| **[[Workouts Calendar & Recent]]** | Calendar entity, the `.ics` link, copying into another calendar, recent-workouts list card |
| **[[Activity Types]]** | `activityId → name` mapping + caveats |
| **[[Data & Units]]** | Backend fields, units and the gotchas (Hz, calories, centiseconds) |
| **[[Architecture]]** | Backends, the two coordinators, auth pipeline, data flow |
| **[[Dashboard Examples]]** | Copy-paste Lovelace YAML (gauges, charts, calendar, tables) |
| **[[Blueprints]]** | The thirteen automation blueprints, with import buttons |
| **[[Automations & Templates]]** | Suunto triggers, conditions and actions (including `sync_calendar`), the five events and their event entities, the thirteen blueprints, example automations + template snippets |
| **[[Troubleshooting & FAQ]]** | Common issues and answers, Repairs notices, System information, diagnostics |
| **[[Privacy & Disclaimer]]** | ToS, data handling, security model |
| **[[Development & Releasing]]** | Repo layout, validation, release / beta workflow |
| **[[Changelog]]** | Version history |

---

## Credits

Login pipeline ported from [`tajchert/suuntool`](https://github.com/tajchert/suuntool). Built for the Home Assistant community as an experimental hobby project.
