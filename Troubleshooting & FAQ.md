Common issues and questions. If your problem isn't here, check **Settings → System → Logs** for `suunto_app` and open an [issue](https://github.com/MichalZaniewicz/ha-suunto/issues).

## Login & auth

**"Login was rejected."**
Wrong email/password, or **two-factor authentication** on the account is blocking the API login. Double-check the credentials in the Suunto app; if 2FA is the cause, that's a known limitation of this unofficial login path.

**"Could not reach the Suunto/Sports Tracker servers."**
Network/DNS problem from your HA host, or the backend is temporarily down. Retry later.

**"Reauthentication required" keeps appearing.**
The server invalidated your session token. Enter your password once (reauth) to get a fresh token. If it recurs immediately, the account may be rejecting logins (2FA / rate limiting / a Suunto app update that rotated keys - see [[Architecture]]).

**Do I get an email every time it fetches data?**
No. Suunto emails on **login** only. The integration caches the token and reuses it across restarts, so you should see a login email only at first setup and on reauth - not during normal polling. See [[Configuration]].

---

## Data looks wrong or missing

**Light sleep / REM / SpO₂ / HRV show `unknown`.**
Your watch model doesn't report those fields. That's expected - the sensors exist but stay empty.

**Heart rate history has gaps / the live sensor jumps.**
The live `current_hr` sensor only records the value present at poll time and **cannot** backfill. Use the **`suunto_app:hr`** statistic for a gap-free intraday curve with workout peaks. See [[Long-term Statistics]].

**My HR/energy numbers look off by a factor.**
Units are tricky on the backend (HR in Hz in some streams, calories vs kcal). The integration already converts them; if you're reading raw values in templates, see the unit table in **[[Data & Units]]**.

**A weekly count dipped by one then recovered.**
The Sports Tracker workouts list is occasionally **eventually-consistent** - a workout can vanish for one cycle. The integration caches workouts with a 24-hour grace window to absorb this; a single flaky fetch shouldn't move the sensors. See [[Data & Units]] → *eventual consistency*.

**A workout shows as `Activity 81` (a number).**
That `activityId` isn't in the curated name map yet. See **[[Activity Types]]** - open an issue with the id and what the app calls it.

**Stride length is empty for my ride.**
By design - stride length is only computed for foot-based activities. See [[Activity Types]].

**The long-term statistics aren't appearing.**
They are **external statistics**, not entities - find them in a **Statistics Graph** card or **Developer Tools → Statistics**, searching `suunto_app:`. They also require the **Recorder** integration (enabled by default). Give it a history cycle (default 60 min) to import.

**Settings > Repairs says "Suunto watch has not synced".**
No new data has come from your watch for 24 hours, so every sensor still shows the old numbers. Open the Suunto app on your phone with Bluetooth on to sync the watch; the notice clears itself on the next update after that (1.0.37+). The *Last watch sync* sensor shows when data last arrived.

**Settings > Repairs says "Suunto data not coming in: ..."** *(1.0.40+)*
Sleep, recovery, workouts, the 24/7 activity, the lifetime totals, the profile and the workout details are fetched side by side, and one failing does not stop the others: its sensors just keep their last values. When one stream has failed nonstop for 6 hours, this notice names it, with the time it started failing, the last success and the last error. It is usually a short outage at Suunto, and the notice **disappears by itself** after the next successful update of that stream. If it stays for days, download the diagnostics (below) and open an issue.

**Settings > Repairs says "Suunto sport colours: some lines match no sport".** *(1.0.40+)*
A line under Configure > General settings > Sport colours names no sport the integration knows (or has no colon or no colour). The notice lists the lines and the known sports; write the name as the cards show it. It goes away once every line matches. See [[Configuration]].

**A late watch sync - will the missed hours show up?**
Yes, if the sync lands within the **~5-day backfill window**. Older than that won't backfill. See [[Long-term Statistics]].

---

### Daily energy is far below the "calories" in the Suunto app

*Daily energy* is **active** energy only. The app's headline figure is active energy plus your basal metabolic rate accrued so far today - that is the *Daily total energy* sensor (1.0.28+).

### Readiness changed although nothing synced

If last night's sleep has not arrived by noon, Readiness stops using the older night and is scored on recovery balance alone (1.0.28+). Check its `sleep_stale` attribute. It returns to normal once the night syncs.

### A workout without heart rate shows a short recovery time

For a workout recorded without HR, Suunto can report exactly 5 days of recovery. The integration treats that as a cap and uses the watch's own summary value instead; the original is in the `reported_recovery_time_hours` attribute (1.0.28+).

### My gear sensor counts rides on another bike

Gear counts all distance of the sport you chose - it cannot tell two bikes or two pairs of shoes apart.

### Daily energy dropped by about 4x after updating to 1.0.14

That is the fix, not a regression. The 24/7 stream sends `energyConsumption` in **joules**; the integration previously read it as calories, inflating every figure by 4.19x. It is **active** energy (above resting), so it is meant to sit well below your total daily burn - idle intervals are exactly 0.

Existing history is not rewritten, so expect a step in the graph. You can clear the old rows in **Developer Tools > Statistics**. See [[Data & Units]].

### Altitude sensors are `unknown` after an indoor workout

Intended. Altitude comes from the barometer/GPS, and an indoor session has neither - the API sends a `0/0` pair. Reporting 0 m would claim you trained at sea level, so the sensors stay empty instead.

### Stride length is empty after a ride

Also intended - it is only computed for foot-based activities. For cycling, cadence is pedal RPM, so a "stride" has no meaning. See [[Activity Types]].

---

## Setup / install

**The integration doesn't appear in "Add Integration".**
Confirm the files are at `custom_components/suunto_app/` and that you **restarted HA** after installing. Check the logs for load errors. See [[Installation]].

**HACS shows "icon not available" for this repo.**
A known HACS-frontend issue unrelated to this integration; the icon shows fine on the integration page in HA. Cosmetic only.

**Which Home Assistant version do I need?**
2024.12.0 or newer. See [[Installation]].

---

## System information

Settings > System > Repairs > (three dots) > **System information** has a Suunto section (since 1.0.39): whether both Sports Tracker servers are reachable, how many accounts are loaded (a lapsed session shows here), whether the last daily and activity updates worked (with the error if not), when the watch last synced, the workouts in the 90-day window, whether the AI is set up and, since 1.0.40, **Data streams with errors** (the streams whose latest fetch failed, e.g. `sleep`, or `none`). It holds no account name or e-mail, so you can paste it into an issue as it is.

## Diagnostics

Settings → Devices & Services → the Suunto entry's **⋮ menu → Download diagnostics** gives a redacted JSON dump of the integration's current state (useful when reporting a bug). Since 1.0.40 it holds:

- the integration and Home Assistant versions;
- your settings (the options under Configure);
- how each coordinator is doing (last update worked or not, interval, last error);
- each data stream's successes and failures since Home Assistant started, with the last success, the last failure and the last error;
- the open Repairs notices of the integration;
- the stored history (when the last deep scan ran, how many workouts were already announced, events held at startup, the sport palette);
- the state of the AI runners (entity, on/off, last error, last run), without the AI's text;
- the data the sensors are built from, including the raw 24/7 sleep export used to build the sleep and nap sensors.

Redacted: the e-mail, the session token, the calendar link's secret, your own notes for the AI, the GPS start coordinates and body data (weight, height, age).

---

## General

**Is this official / will it keep working?**
No, it's unofficial and talks to a private API - a Suunto app update can break it at any time. See **[[Privacy & Disclaimer]]**.

**Can I track someone else's account?**
Use it only for **your own** account/data. See [[Privacy & Disclaimer]].

**How often should I poll?**
Leave the history interval at ~60 min; the backfill makes faster polling pointless and it's an unofficial API. Live can be 5-15 min. See [[Configuration]].
