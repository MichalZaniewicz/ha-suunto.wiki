Twelve ready-to-import automation blueprints ship in the repo under [`blueprints/automation/suunto_app/`](https://github.com/MichalZaniewicz/ha-suunto/tree/main/blueprints/automation/suunto_app). They wrap the events and sensors described in [[Automations & Templates]], so you don't have to write the YAML yourself - each just asks for an *action* (e.g. "Send a notification") and the entities/thresholds it needs.

Click a badge to open the import dialog in your own Home Assistant, or see [Import manually](#import-manually) at the bottom.

---

## [New Workout Notification](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/new_workout_notification.yaml)

Runs your action with a one-line workout summary whenever `suunto_app_new_workout` fires.

[![Open your Home Assistant instance and show the blueprint import dialog with the new-workout-notification blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fnew_workout_notification.yaml)

## [New Personal Record](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/new_record_notification.yaml)

Runs your action when a workout from the last 7 days beats one of your records (`suunto_app_new_record`): the farthest, longest or hardest workout, the biggest climb, the fastest pace, the longest streak, or a best time over 1 km, 5 km, 10 km, a half or a full marathon. Pick only some records, or leave it empty for all. Use `{{ record_summary }}` in your action for a ready line such as *New record! Farthest workout: 84.2 km (was 80.1 km), Cycling*. Only an improvement on a record that was already known counts. Since 1.0.43.

[![Open your Home Assistant instance and show the blueprint import dialog with the new-personal-record blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fnew_record_notification.yaml)

## [Low Readiness Alert](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/low_readiness_alert.yaml)

Runs your action once when the Readiness sensor drops below a threshold you set.

[![Open your Home Assistant instance and show the blueprint import dialog with the low-readiness-alert blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Flow_readiness_alert.yaml)

## [Unusual Recovery Alert](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/unusual_recovery_alert.yaml)

Runs your action the moment the Unusual recovery sensor turns on.

[![Open your Home Assistant instance and show the blueprint import dialog with the unusual-recovery-alert blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Funusual_recovery_alert.yaml)

## [Weekly Training Digest](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/weekly_digest.yaml)

Runs your action with a weekly summary (workouts, distance, time, form) on the day(s)/time you pick.

[![Open your Home Assistant instance and show the blueprint import dialog with the weekly-digest blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fweekly_digest.yaml)

## [Good Morning Routine](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/good_morning.yaml)

Runs one action after a good night and another after a rough one (readiness threshold you set) when `suunto_app_woke_up` fires.

[![Open your Home Assistant instance and show the blueprint import dialog with the good-morning blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fgood_morning.yaml)

## [After a Long Workout](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/long_workout_finished.yaml)

Runs your action when a new workout at least as long as your threshold syncs in.

[![Open your Home Assistant instance and show the blueprint import dialog with the long-workout-finished blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Flong_workout_finished.yaml)

## [Gear Service Reminder](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/gear_service_reminder.yaml)

Runs your action once when a tracked piece of gear reaches its service interval. Gear is added under the integration's **Configure** menu, see [[Configuration]].

[![Open your Home Assistant instance and show the blueprint import dialog with the gear-service-reminder blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fgear_service_reminder.yaml)

## [AI Insight Report](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/ai_insight_report.yaml)

Sends the daily AI insight when it is generated: short (headline, section statuses, warning, advice) or full, for the sections and days you pick. Needs the AI insight turned on, see [[AI Insight]].

[![Open your Home Assistant instance and show the blueprint import dialog with the ai-insight-report blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fai_insight_report.yaml)

## [AI Weekly Summary Report](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/ai_weekly_summary_report.yaml)

Sends the weekly AI summary when it is generated: short (headline, section statuses, warning, plan for next week) or full, for the sections and week statuses you pick. Needs the AI turned on, see [[AI Insight]]. Since 1.0.38.

[![Open your Home Assistant instance and show the blueprint import dialog with the ai-weekly-summary-report blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fai_weekly_summary_report.yaml)


## [Bedtime Reminder](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/bedtime_reminder.yaml)

Counts back from the next alarm on your phone (the Companion app's "Next alarm" sensor, Android) by your sleep goal plus the time you need to fall asleep, and runs your action a bit earlier so there is time to wind down: a notification, dimmed lights, or both. Your sleep goal from the Suunto app is the `goal_sleep_hours` attribute of the Basal metabolic rate sensor. Since 1.0.39.

[![Open your Home Assistant instance and show the blueprint import dialog with the bedtime-reminder blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fbedtime_reminder.yaml)

## [Good Weather For A Workout](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/good_weather_workout.yaml)

At the hour you pick, checks a weather entity's forecast for today or tomorrow and runs your action when the temperature, the chance of rain and the wind are within your limits and your training suggestion and readiness agree. Readiness and the suggestion are today's values. Since 1.0.39.

[![Open your Home Assistant instance and show the blueprint import dialog with the good-weather-workout blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fgood_weather_workout.yaml)

## [Copy Workouts To A Calendar](https://github.com/MichalZaniewicz/ha-suunto/blob/main/blueprints/automation/suunto_app/copy_workouts_to_calendar.yaml)

Copies your workouts into a calendar of your choice (Google Calendar, a Local Calendar) with the `suunto_app.sync_calendar` action, after every new workout and once a day at the time you pick (default 03:00), which also picks up a workout edited or deleted in the Suunto app. Inputs: the calendar, an optional account, the days to keep in step (default 30, at most 90), only some sports, and a title prefix. Only copies made by this action are ever changed or removed; events you added by hand stay. Needs a calendar that allows adding events. Details in [[Workouts Calendar & Recent]]. Since 1.0.40.

[![Open your Home Assistant instance and show the blueprint import dialog with the copy-workouts-to-calendar blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FMichalZaniewicz%2Fha-suunto%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsuunto_app%2Fcopy_workouts_to_calendar.yaml)

---

> **Saving failed with "expected dictionary at 'actions[1]'"?** Six blueprints (new workout, low readiness, unusual recovery, weekly digest, long workout, gear service) had that bug before 1.0.38: the automation editor stores an action as a list and they put it inside their own list of actions. Re-import them (or update them under Settings > Blueprints) to get the fixed version.

## Import manually

Settings -> Automations & Scenes -> Blueprints -> **Import Blueprint**, and paste a blueprint's GitHub URL (the title links above).
