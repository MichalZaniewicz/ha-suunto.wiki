Setting up the integration after **[[Installation]]**: logging in, the two poll intervals, reauth, and how your credentials are handled.

## Add the integration

1. **Settings → Devices & Services → Add Integration**.
2. Search **"Suunto App (unofficial)"**.
3. Enter the **email** and **password** of your Suunto app account.
4. Submit. On success you get one **device named after your Suunto account** (your username/handle), with all sensors, the statistics and the workouts calendar attached.

The integration logs in **once**, exchanges your password for a **session token**, and stores only the email + token. See *Credential model* below.

### Login errors

| Message | Cause |
|---------|-------|
| *"Login was rejected..."* | Wrong email/password, or account 2FA blocking the call. |
| *"Could not reach the Suunto/Sports Tracker servers."* | Network/DNS issue or the backend is down. |
| *"This Suunto account is already configured."* | You already added this account (it is de-duplicated by your user key). |

---

## Options

Press **Configure** on the integration. Since 1.0.29 it opens a small menu: **General settings** (called *Intervals and fuel figures* before 1.0.40), **AI daily insight and weekly summary** (since 1.0.30, the weekly summary and the AI language since 1.0.38, see [[AI Insight]]), **Add gear to track**, and (once you have gear) **Mark gear as serviced** and **Remove gear**.

### Poll intervals

Under *General settings* you set two independent refresh cadences. They are split deliberately: live values should be fresh, but re-fetching ~90 days of history every few minutes would be wasteful (and hard on an unofficial API).

| Option | Default | Min | Max | Feeds |
|--------|---------|-----|-----|-------|
| **Live data interval** | 15 min | 5 | 120 | Current heart rate, daily steps, daily energy (the *fast* coordinator). |
| **History interval** | 60 min | 15 | 1440 | Sleep, recovery, workouts, training load, baselines, **and** the hourly long-term statistics (the *daily* coordinator). |

> **Fewer requests (1.0.43+).** The hourly cycle fetches only the last 7 days of workouts; the whole 90-day window comes every 6 hours, after a start and when you press **Sync now**. The lifetime totals are fetched when a new workout arrives, otherwise every 6 hours. Between 23:00 and 4:00 the live poll runs at most once an hour and the history poll at most every 3 hours; the first poll after midnight always runs, and **Sync now** always fetches. **Download diagnostics** shows how many requests went to Suunto since the start, per endpoint, with an estimate per day.

> Keep the **History interval** modest. Hourly is plenty - the statistics backfill means a late watch sync is still captured retroactively, so a faster poll buys you almost nothing while hammering a private API. See **[[Architecture]]** for why there are two coordinators.

### Fuel figures (commute savings)

The same screen holds two numbers used only for the commute sensors' savings:

| Option | Default | Used for |
|--------|---------|----------|
| **Car fuel consumption** | 7 l/100 km | The fuel your car would have burned on the commuted distance. |
| **Fuel price per litre** | 6.5 | The money saved, in your own currency. |

### Calendar link for others  *(since 1.0.40)*

Off by default. When you turn it on, the integration makes a private `.ics` link to the workouts calendar (the last 90 days) that a coach or a partner can subscribe to on their phone or in Google Calendar, without a Home Assistant account. The link shows up in a new diagnostic sensor, **Calendar link**, which exists only while the option is on.

- **What it shares:** each workout's sport, distance, duration, heart rate, TSS and PTE, the same text as the workouts calendar entity.
- **What it never shares:** the route, the start position, the sleep, the readiness or anything else.
- The link itself is the key (there is no login), so share it only with people you trust. Turning the option **off and on again gives a new link** and the old one stops working.
- The feed is built from the workouts the integration already has, so a phone checking it never makes the integration ask Suunto for more.
- The link uses Home Assistant's external URL when one is set (Settings > System > Network); without one it falls back to the internal address, which only works inside your home network.

More in [[Workouts Calendar & Recent]].

### Sport colours  *(since 1.0.40)*

Every sport already has its own colour, the same in every companion card (from Suunto Cards 0.25.0): each sport gets a slot 1-12 of the cards' palette once, most workouts first, and keeps it, so a sport does not change colour when another one overtakes it. To pick your own, write one sport a line in **Sport colours**:

```
Cycling: #2e7e9e
Running: orange
```

- Write the sport's name as the cards show it (upper or lower case does not matter), then a colon and a colour. The colour is passed to the cards as written, so any CSS colour works.
- Empty means automatic colours.
- A line that matches no sport, or has no colon or no colour, is listed in the *Lifetime by activity* sensor's `sport_colors_unmatched` attribute and in a Settings > Repairs notice ("Suunto sport colours: some lines match no sport") that names the known sports. The notice goes away once every line matches.

### Gear tracking

**Add gear to track** asks for a name, the sport it wears with (e.g. Cycling for a chain), the distance it already has, and a service interval (0 for none). Each piece of gear becomes its own distance sensor that counts every kilometre of that sport from then on - no history scan, it uses the per-sport lifetime totals already fetched.

- **Mark gear as serviced** resets it to 0 km.
- A **Gear service** to-do list (since 1.0.40, only while some gear is set up) has one item per piece of gear: *to do* once its service interval is reached, with the distance against the interval. Ticking a due item off is the same as **Mark gear as serviced**. Items cannot be added, renamed or deleted there; the list mirrors this menu.
- **Remove gear** deletes it and its sensor.
- It counts **all** distance of the chosen sport, so it cannot tell two bikes apart.
- The *Gear Service Reminder* blueprint notifies you when the interval is reached - see [[Automations & Templates]].

---

## Reauthentication

If the stored session token is ever invalidated by the server, the coordinator raises an auth failure and HA shows **"Reauthentication required"** on the integration. Click it and **enter your password again** - a fresh session token is obtained and stored. The password is still **not** kept between times.

There is **no silent re-login with a stored password** by design (there is no stored password). This means: a revoked/expired session always surfaces as an explicit reauth prompt.

---

## Credential model (how your password is handled)

- Your **password is used once** - at setup, and again only if you go through reauth.
- It is immediately exchanged for a **session token** and then **discarded**. It is **never written to disk.**
- HA's `.storage` holds only your **email** and the **revocable session token**.
- Rationale: a revocable token is safer to persist than a reusable password. (HA `.storage` is plaintext - a HA limitation; a token limits the blast radius.)

### "New login" emails

Suunto sends a *new login* notification email on **every** login call. To minimise these, the integration **caches the session token and reuses it across restarts** - during normal data fetching it does **not** log in and does **not** trigger emails. You should only see a login email on first setup and on reauth.

More detail in **[[Privacy & Disclaimer]]**.
