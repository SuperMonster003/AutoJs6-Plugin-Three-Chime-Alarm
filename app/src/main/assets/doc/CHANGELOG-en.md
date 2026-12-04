******

### Release history

******

# v1.3.3

###### 2026/12/05

* `Fix` When the plugin follows AutoJs6 and AutoJs6's night mode is set to follow the system, the first cold start after the system switched between light and dark still drew the splash screen in the previous night mode and then jumped to the right appearance. The splash screen now changes with the system (Android 12 and later)
* `Improvement` Updated the links to autojs6.com to their GitHub addresses (the domain expires in March 2027)

# v1.3.2

###### 2026/12/01

* `Fix` When the plugin appearance differs from the system (for example a light system with the plugin following a dark AutoJs6), the splash screen of a cold start was drawn in the system's night mode and then jumped to the plugin's. The plugin now tells the system its appearance, so on Android 12 and later, from the second start after installation, the splash screen uses it right away (on Android 11 and earlier the splash screen still follows the system)
* `Improvement` Links on the release history page now show as link text that opens in the browser when tapped, instead of their raw markup

# v1.3.1

###### 2026/11/19

* `Fix` The plugin information in the AutoJs6 Plugin center showed the "Supported ABIs" of this plugin as "Unknown"; it now shows arm64-v8a, armeabi-v7a, x86_64 and x86
* `Improvement` The release history page now expands and collapses by version: a collapsed version shows its date and the number of entries per category, an expanded one names each category once; all versions can be expanded or collapsed at once, and the newest one opens expanded; the page is titled "Release history" (formerly "Version history") with the plugin name as the subtitle, and its entries in the "About" section of the settings and in the update dialog are renamed to match

# v1.3.0

###### 2026/11/14

* `Hint` Dismiss challenges set on the plugin screens need no AutoJs6; setting them in scripts (the dismiss option of alarms) and the script condition need AutoJs6 6.8.1 (internal build 6641) or later and this plugin 1.3.0 or later; with plugin 1.2.x or earlier, a call with the dismiss option fails with a message asking to update the plugin
* `Hint` An alarm with a dismiss challenge can always be ended: auto stop (at least 30 minutes when not set on the alarm) and emergency dismiss (5 presses of a volume key within 4 seconds on the ringing screen) are always available; emergency dismiss can be turned off on the settings screen, and then only auto stop ends the ringing until the challenge is done
* `Feature` Dismiss challenges: an alarm can require solving math problems (easy, medium or hard, 3 problems by default), shaking the phone (30 shakes by default) or typing a sentence (your own, or a random built-in one) before it can be dismissed, and can allow or forbid snoozing during the challenge; set it in the "Dismiss challenge" row of the edit screen, and the challenge takes the place of the dismiss slider on the ringing screen
* `Feature` While a challenge is in effect, the "Dismiss" button of the notification and dismiss requests from other apps no longer dismiss the alarm directly but open the challenge on the ringing screen; when snoozing is not allowed the notification shows no "Snooze" button; on a device without an accelerometer the shake challenge becomes math problems
* `Feature` Safety valves: when an alarm with a challenge does not set auto stop, auto stop takes the longer of the default on the settings screen and 30 minutes, and the ringing screen shows the time left; 5 presses of a volume key within 4 seconds while the ringing screen is in front (also on the lock screen) dismiss the alarm in an emergency, and during a challenge the volume keys only count presses and do not change the volume; the new "Dismiss challenges" group of the settings screen can turn emergency dismiss off (on by default)
* `Feature` Script condition: set by an AutoJs6 script, the alarm rings until a script dismisses it; when the device has not been unlocked since a reboot, there is no script, AutoJs6 is unavailable, or the scripts failed to start or have ended, the alarm falls back at once to the chosen challenge (a normal dismiss by default), and the reason is recorded in the plugin log
* `Feature` New in the AutoJs6 script module: the dismiss option of alarms (the kind of challenge, the difficulty and number of math problems, the number of shakes, the text to type, the challenge used when no script can run, and whether snoozing is allowed), the challenge in alarms.ringing() and in the ring / dismiss events, and by: 'challenge' in the dismiss event (needs AutoJs6 6.8.1; see the [AutoJs6 documentation](https://supermonster003.github.io/AutoJs6-Documentation/#/alarms))
* `Feature` The plugin tools alarm_add and alarm_update accept the dismiss option and can set the math, shake and type challenges (the script condition excepted)

# v1.2.0

###### 2026/11/13

* `Hint` alarms.holidays, the holidays option of alarms and the beforeRing event in scripts need AutoJs6 6.8.1 (internal build 6641) or later and this plugin 1.2.0 or later; with plugin 1.1.x or earlier, calls fail with a message asking to update the plugin
* `Hint` Holidays and makeup workdays are only as accurate as the upstream data (the open source project python-holidays); years not yet announced are estimated by rule and marked "estimated", and are corrected by a data update once announced
* `Feature` Holidays: alarms get the options "Skip holidays", "Only on holidays" and "Only on workdays" (rings on every workday, makeup workdays included, never on weekends or holidays); holiday data for 250 countries and regions (with more than 600 subdivisions) from 2020 to 2035 is built in, with the makeup workdays of mainland China and Taiwan
* `Feature` The settings screen chooses the default holiday region (first taken from the system region), and each alarm can use its own region; the alarm list shows how many holidays the next ring skips; estimated years are marked "estimated", as days off and makeup workdays may still change
* `Feature` Holiday data is checked for updates every week (can be turned off on the settings screen; metered networks are not used by default) and can be checked by hand on the settings screen; downloaded data is signature checked and the current data stays in use when the check fails; in a year without data an alarm rings by its repeat rule alone and is never silenced for that reason
* `Feature` Decided by a script before the ring (beforeRing): a registered script is started before the ring (60 seconds by default, 15 seconds to 5 minutes) and can skip this ring, or let it ring with a different label, sound, spoken text or vibration this time only; when the script does not decide in time, fails or AutoJs6 is unavailable, the alarm rings as usual
* `Feature` New in the AutoJs6 script module: alarms.holidays (list regions, tell holidays and workdays, list a year's holidays, show and refresh the data), the holidays option of alarms, skip / ring of the beforeRing event, and warnings in alarms.capabilities() about missing data and estimated years (needs AutoJs6 6.8.1; see the [AutoJs6 documentation](https://supermonster003.github.io/AutoJs6-Documentation/#/alarms))
* `Feature` New plugin tool holiday_check tells through the MCP Server plugin or plugins.tools.call whether a day is a holiday or a workday in a region and the holiday's name; alarm_add and alarm_update accept the holidays option

# v1.1.0

###### 2026/11/12

* `Hint` alarms.timers and alarms.stopwatch in scripts need AutoJs6 6.8.1 (internal build 6641) or later and this plugin 1.1.0 or later; with plugin 1.0.x the calls fail with a message asking to update the plugin
* `Feature` Timers: up to 20 timers at once, with a preset length (1 minute to 1 hour) or a custom one (1 second to 100 hours) and an optional label; timers can be paused, resumed, extended by 1 minute and reset, and ring like alarms when they end
* `Feature` A running timer shows its countdown in the notification shade, where it can be paused, extended by 1 minute or cancelled; timers keep counting after a reboot, and a timer that ended while the device was off rings after the boot (if it is more than 5 minutes overdue, only a missed notification is left)
* `Feature` Stopwatch: start, pause, resume and reset, up to 100 laps, with the fastest and the slowest lap marked; while it runs it shows in the notification shade, which can be turned off in the "Timers and stopwatch" group of the settings
* `Feature` The bottom navigation switches between the alarms, timers and stopwatch pages
* `Feature` New alarms.timers and alarms.stopwatch in the AutoJs6 script module (needs AutoJs6 6.8.1): starting, querying, pausing, resuming, adding or removing time, resetting and cancelling timers, scripts registered for a timer to start on ring and other events, and controlling the stopwatch with laps (see [AutoJs6 documentation](https://supermonster003.github.io/AutoJs6-Documentation/#/alarms))
* `Feature` New plugin tools timer_start, timer_list and timer_control to start, list, pause, resume, extend, reset and cancel timers through the MCP Server plugin or plugins.tools.call
* `Feature` System clock: timer requests are handled too; other apps can have the plugin start a timer, open the timers page or dismiss a ringing timer

# v1.0.1

###### 2026/11/08

* `Fix` When another app or an AutoJs6 script sent two alarm requests of the same kind in quick succession (for example two new alarms in a row, or two calls of alarms.system.setAlarm aimed at this plugin) while no plugin screen was open, the second request was ignored without any message and its alarm was never created; every request is now handled; on Android 7.0 - 8.1 this needs the "reorder running apps" permission (granted at install)

# v1.0.0

###### 2026/11/07

* `Hint` Enabling the plugin in the Plugin Center, the plugin tools and the alarms script module need AutoJs6 6.8.1 (internal build 6641) or later; with older AutoJs6 versions (for example 6.8.0) the plugin works only as a standalone alarm clock app
* `Hint` On ColorOS (OPPO, OnePlus, realme), turn on auto launch for the plugin in both the app details and Settings > Apps > Auto launch, otherwise alarms do not ring once the plugin process has been cleaned up (see README > FAQ)
* `Feature` Alarms: one-time or repeating alarms with RFC 5545 calendar rules (weekdays, the nth weekday of a month, the end of a month, day intervals, end dates and counts); dates can be excluded, or only the next ring skipped
* `Feature` Ringing: a system ringtone or imported local audio, spoken text, independent volume with a fade-in, custom vibration, snooze and auto silence, a full screen ringing screen on the lock screen, and alarms due at the same time ringing one after another
* `Feature` Scheduling: alarms are rescheduled after a reboot, a time or time zone change and a plugin update, ring before the first unlock, and a missed alarm rings within 5 minutes or else leaves a notification
* `Feature` Plugin screens: alarm list, edit screen, ringing screen, permissions page and settings; language, night mode and theme color follow AutoJs6 by default, and the launcher icon can be switched
* `Feature` Settings: default ringtone, vibration, snooze and auto silence, time format, automatic update checks, and the optional "Keep running in background" (a silent notification that makes cleanup by the system less likely)
* `Feature` The permissions page checks notifications, exact alarms, full screen alerts, battery optimization, background restrictions and the vendor's auto start one by one, with extra guide rows for the auto launch list and banner notifications on ColorOS
* `Feature` AutoJs6 script module alarms / $alarms (needs AutoJs6 6.8.1, Rhino only): adding, querying, changing and removing alarms, event listeners, scripts registered for AutoJs6 to start when an event happens, and the ringtone list (see [AutoJs6 documentation](https://supermonster003.github.io/AutoJs6-Documentation/#/alarms))
* `Feature` Plugin tools alarm_add, alarm_list, alarm_update, alarm_remove, alarm_set_enabled, alarm_skip_next, alarm_upcoming, alarm_dismiss and alarm_snooze, callable through the MCP Server plugin or plugins.tools.call
* `Feature` System clock: handles the set, show, dismiss and snooze alarm requests of other apps
* `Feature` A single APK for every device, including devices with 16 KB memory pages
* `Dependency` Attach AndroidX Core KTX 1.15.0
* `Dependency` Attach AndroidX Activity Compose 1.12.2
* `Dependency` Attach Jetpack Compose BOM 2026.09.00 (plugin screens)
* `Dependency` Attach Kotlin Coroutines Android 1.11.0
* `Dependency` Attach Material Color Utilities 4.1.1 (theme colors)
* `Dependency` Attach lib-recur 0.17.1 (calculates the repeat rules of alarms)
* `Dependency` Attach Desugar JDK Libs 2.1.5 (date and time zone calculations on Android 7.x)
