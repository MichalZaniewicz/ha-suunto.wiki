Ask Home Assistant's Assist about your training, by voice or in the chat, with the AI model you already use. Available since **1.0.36**.

- *"How did I sleep?"*
- *"Can I train hard today?"*
- *"How far did I ride this month?"*
- *"Compare my last four weeks."*
- *"What is my best 5K?"*
- *"What helps me sleep better?"*

## How to turn it on

You need a conversation agent backed by an AI model: Google Gemini, OpenAI, Anthropic, Ollama or any other integration whose agent has a **Control Home Assistant** (LLM API) option. The built-in "Home Assistant" agent without an AI model cannot use it.

1. **Settings -> Voice assistants**, open your assistant and click the gear next to its conversation agent (or **Settings -> Devices & Services**, the AI integration, then the agent's settings).
2. Under **Control Home Assistant**, tick **Suunto** next to *Assist* (keep Assist ticked too, so the agent still controls your home).
3. Save, and ask.

The option appears once the Suunto integration is loaded. Nothing else has to be configured, and no API key goes into this integration.

## What the model can look up

Eight read-only tools. The model picks the ones it needs for a question.

| Tool | What it answers from |
| --- | --- |
| `suunto_get_readiness` | Readiness score, the training suggestion (rest / easy / moderate / hard), last night's HRV and resting heart rate against your baselines, the unusual-recovery flag, recovery balance, form (TSB), ACWR, and whether the last workout's recovery time is still running. |
| `suunto_get_sleep` | Last night in detail (fell asleep, woke up, hours, deep / light / REM, quality, heart rate, HRV, SpO2), naps, averages and a night-by-night list for up to 60 nights, your sleep goal, sleep regularity and social jetlag. If last night has not synced yet, `last_night` says `not_synced_yet` and the newest night there is comes under `newest_synced_night`, so Assist does not present it as last night; `suunto_get_readiness` then leaves out last night's sleep, HRV and resting heart rate (1.0.42+). |
| `suunto_get_workouts` | Workouts in a date range, optionally one sport, with totals for the range: duration, distance, speed or pace, heart rate and time in zones, TSS, Peak Training Effect, calories, ascent, weather, Suunto's own tags (commute, long aerobic base...), and lap splits for the newest workout. |
| `suunto_get_training_load` | Fitness, fatigue and form (CTL / ATL / TSB), ACWR, what form does with full rest, the last 7 days against your weekly training goal, the current streak, and a week-by-week table (Monday to Sunday) for up to 12 weeks. |
| `suunto_get_today` | Today's steps and active calories against your daily goals, total calories including the basal rate, the latest heart rate, yesterday's complete day, today's workouts, minutes recovering / active / inactive / stressed today and yesterday, and when the watch last synced. |
| `suunto_get_totals` | Last 7 days, this month, this year and lifetime (lifetime also per sport), commutes with the fuel and money saved, and the distance on each piece of gear. |
| `suunto_get_records` | All-time, yearly and monthly records, best efforts from 1K to the marathon, VO2max and fitness age. |
| `suunto_get_insights` | Your personal patterns, aerobic decoupling of recent long workouts, sleep regularity, social jetlag, the daily brief, today's [[AI Insight]] and the last weekly AI summary if they were generated ("How was my week?"). |

## Good to know

- **No extra Suunto requests.** Every answer comes from data the integration has already downloaded, so asking does not log you in again or poll Suunto more often.
- **Read-only.** The tools only read; nothing is changed on your Suunto account or sent anywhere except to the AI model your agent already uses.
- **How far back.** Single workouts go back 90 days and sleep 60 nights. Older periods are answered from the totals and records (this year, lifetime, all-time records).
- **Best efforts** are tracked since the integration was installed, from runs and walks with GPS, not from your whole history.
- **Heuristics.** Readiness, the training suggestion and unusual recovery are computed by this integration (see [[Derived Metrics]]), not official Suunto metrics. Nothing here is medical advice.
- **Several Suunto accounts.** The tools take an optional account name; without one they answer for every account.
- **Answers follow your agent's prompt.** If your agent is told to answer briefly for a voice speaker, that is how it will talk about your training too.
