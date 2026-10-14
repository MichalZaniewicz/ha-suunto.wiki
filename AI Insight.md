Once a day an AI model of your choice reads your sleep, recovery and training data and writes a review you can act on. Optional, available since **1.0.30**.

![AI Insight card](https://raw.githubusercontent.com/MichalZaniewicz/ha-suunto-cards/master/docs/screenshots/ai-insight-activity-dark.png)

## What you get

- A **headline** and an overall call for the day: `good`, `ok`, `caution` or `rest`.
- Four **sections** of two paragraphs each, every one with its own status: **sleep**, **health and recovery**, **training** and **daily activity**.
- A few concrete pieces of **advice**, and a **warning** only when something needs attention (for example ACWR above 1.5).

Where the daily brief restates the other sensors, this one connects them and looks at the trend over the last nights and workouts. It is written in your Home Assistant language.

## How to turn it on

You need Home Assistant **2025.8 or newer**.

1. Add an AI provider as a normal integration if you have none yet: **Settings -> Devices & Services -> Add Integration** -> Google Gemini (has a free tier), OpenAI, Anthropic, Ollama (runs locally), or any other one that offers an *AI Task* entity.
2. Open the Suunto integration's **Configure -> AI daily insight** and pick that AI Task entity. Optionally add notes for the model ("Preparing for a marathon on 12 April") and the fallback hour. Save.
3. Optional: add the **AI Insight** card from [Suunto Cards](https://github.com/MichalZaniewicz/ha-suunto-cards), and import the **AI Insight Report** blueprint to get the review as a notification (see below).

**No API key goes into this integration.** It uses Home Assistant's own [AI Task](https://www.home-assistant.io/integrations/ai_task/), so the key stays with the provider integration from step 1. To turn the feature off, clear the entity in the same Configure screen.

## How it works

- **Once a day, after your morning sync.** The analysis starts when your watch sync brings in last night's sleep. If no new night has arrived by the fallback hour (10:00 by default), it runs anyway and once more when the night shows up. If only the start of last night has synced by then (you are still asleep), the fallback hour waits until you are up and the full night is in, at most 3 hours (since 1.0.36). A night counts only once its last part ends at 4:00 or later, so a fragment the watch syncs at 2 a.m. does not trigger a run; a run that saw only part of the night is redone when the rest arrives (since 1.0.31).
- **Stored, not repeated.** The result survives restarts, so a restart never pays for the same analysis twice. A failed run (provider down, quota) is retried at most 3 times a day.
- **Yesterday for activity.** In the morning today has barely started, so the daily activity section judges yesterday's complete day against your goals; today's figures are mentioned only as "so far".
- **Small and cheap.** Only numbers the integration has already computed are sent, about 1-3k tokens per run. That is a cent or less per day on cloud models, and within Gemini's free tier. Nothing extra is fetched from Suunto.

## Entities

Only there while the AI insight is turned on:

| Entity | What it does |
| --- | --- |
| **AI insight** sensor | State is the headline. Attributes are listed below. |
| **Generate AI insight** button | Runs the analysis now, even if today's is already done. |
| **Automatic AI insight** switch | Off pauses every automatic run, so nothing is spent. The button still works and the last result stays. Turning it on after the fallback hour with nothing generated today runs today's analysis right away. |

The switch is a normal entity, so automations can flip it too, for example off for a holiday.

## The AI insight sensor

The state is the headline. Attributes:

| Attribute | Meaning |
| --- | --- |
| `status` | The overall call for today: `good` / `ok` / `caution` / `rest`. |
| `sections` | The review split by topic, see below. |
| `advice` | A list of concrete pieces of advice. |
| `warning` | Only set when something needs attention. |
| `for_date` | The day the review is for. |
| `generated_at` | When it was generated. |
| `sleep_night` / `sleep_stale` | Which night it was based on. |
| `ai_task_entity` | The AI Task entity that wrote it. |
| `generating` | `true` while a run is in progress. |
| `error` | The last failure, if any. |
| `paused` | `true` while the *Automatic AI insight* switch is off. |

The long text is kept out of the recorder.

`sections` splits the review by topic, always in this order, each with its own `status` (`good` / `ok` / `caution`) and `text` (two paragraphs, separated by a blank line); a section with no data is left out:

| Key | Covers |
| --- | --- |
| `sleep` | last night's duration, deep/REM and quality, consistency over the last nights, the sleep goal |
| `recovery` | HRV and resting HR against your baselines, readiness, recovery balance, stress |
| `training` | the last 14 days of workouts, CTL/ATL/TSB/ACWR, weekly volume, the form forecast |
| `activity` | yesterday's complete steps and active calories against your goals (today so far only as a partial figure), the streak |

Read one section in a template (adjust the `sensor.suunto_...` prefix to your device, see [[Sensors]]):

```yaml
{{ state_attr('sensor.suunto_ai_insight', 'sections').sleep.text }}
```

## What is sent to the model

A compact summary of numbers the integration has already computed:

- last night's sleep
- 14 nights of HRV and resting HR, and their baselines
- readiness
- CTL/ATL/TSB/ACWR and the form forecast
- the last 14 days of workouts
- yesterday's and today's steps and active calories
- your Suunto app goals
- the patterns from your own history (see [[Sensors]])
- your own notes from the Configure screen, if you wrote any

That is roughly 1-3k tokens. Nothing extra is fetched from Suunto, and the answer is in your Home Assistant language.

## Get it as a notification

Every successful run fires a `suunto_app_ai_insight` event with the whole review. The **AI Insight Report** blueprint turns it into a notification:

- **Short**: the headline, one status line per section, the warning and the advice. Fits a phone notification.
- **Full**: adds every section's text. Good for Pushbullet, e-mail or a persistent notification.
- Pick the sections, choose to hear from it only on Caution / Rest days, and decide whether runs from the button count too.

[![Open your Home Assistant instance and show the blueprint import dialog with the ai-insight-report blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fai_insight_report.yaml)

More on the event in [[Automations & Templates]]. All eight blueprints are on [[Blueprints]].

## Privacy

> ⚠️ Your health data goes to whichever AI provider you pick. Use a local model (Ollama) if it should stay at home. The insight is written by a language model: it can be wrong, and it is not medical advice.
