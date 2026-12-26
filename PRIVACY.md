# XynTime privacy policy

Maintained by Xyplixt. For support use the XynTime GitHub issue tracker. Never post private backups or usage history.
XynTime stores screen sessions and preferences, including an optional profile
name, on your device. Android backup and device transfer settings may apply.
The app has no internet permission. Exported databases contain session history.

All Insights stores extension counts and a local log of session start, extension time, duration requested and expiry status. Each new addition prunes older records and retains at most 1,500 entries from today and the preceding 28 days. These details are excluded from manual encrypted backups. If you open Session details with Usage Access enabled, app names and times during overruns are calculated in memory.

Blocking history saves the app package, time and whether a pass was granted on this device. Each update keeps up to 3,000 entries from the last 30 days. Use All Insights → Blocking history → Clear history to remove them without changing rules.

Earlier betas may have saved performance reports locally. This version no longer records performance tests.

Protected hours are saved locally and included in encrypted backups. Moon calculations use the same optional coordinates as sunrise and sunset. The automatic launcher icon can reveal roughly how far you are through your daily budget.

## Permissions

### Optional app limits

With your consent, the XynTime App limits Accessibility service listens for window changes for selected packages. It uses package names and local Usage Access events to confirm the active app and compute daily usage and visit length. When a blocking rule applies, it opens a separate break activity. If the screen is unconfirmed and the selected app remains in front, it can request Android’s Home action and try again. While unlocked with active rules, it also periodically checks Usage Access events for returns to restricted apps. Selected app intervals, opening counts and pickup times are processed in memory. The service does not request window content retrieval. Disable it in Android Accessibility at any time.

Rule names and settings, package identifiers, cooldown deadlines, temporary access, the latest blocking status and timestamp, and daily extension counters stay in local preferences. A separate local log records extension times and minutes granted, pruning entries older than 90 days when a new extension is added. These settings and logs are excluded from manual exports. Removing a rule does not erase the aggregate extension history. Clear app storage to erase all local data.

### SYSTEM_ALERT_WINDOW

Optional for floating session and app reminders on Android 8 or newer. Each panel appears on expiry or on a manual preview. It only receives touches within the panel and does not read the contents of other apps. Disable the panels independently in Settings or revoke Display over other apps in Android settings.

### [FOREGROUND_SERVICE][FOREGROUND_SERVICE]

Used to show the persistent notification and reduce the risk of termination
by the system.

### [POST_NOTIFICATIONS][POST_NOTIFICATIONS]

Required from Android 13+ to post notifications.

### PACKAGE_USAGE_STATS

Optional for the Apps tab on Android 5 and later. With access, XynTime
can prepare today's foreground totals while Home is open. The dashboard
caches up to eight day summaries and 32 app metadata entries in memory,
including labels and icons. These caches are not written to disk or
included in exports. The Apps tab checks permission before showing results.

On Android 9 and later, with usage access enabled in Android settings,
this app reads screen and lock events to record device screen time, including
when its service was interrupted. App reminders use recent foreground activity events to time each visit. The running visit and any minutes added to it stay in memory. Configured app identifiers, labels and limits are stored locally.

Encrypted backups include session history and selected preferences, including app reminders and dial appearance preferences. They exclude the profile name and sunrise coordinates. Keep the passphrase private. The separate raw database export has no encryption.

The optional live wallpaper can reveal screen activity to anyone who can see the selected screen. Turn off its time counter or switch wallpapers in Android to limit visibility.

### [RECEIVE_BOOT_COMPLETED][RECEIVE_BOOT_COMPLETED]

Required to automatically restart after a boot.

[FOREGROUND_SERVICE]: https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE
[POST_NOTIFICATIONS]: https://developer.android.com/reference/android/Manifest.permission#POST_NOTIFICATIONS
[RECEIVE_BOOT_COMPLETED]: https://developer.android.com/reference/android/Manifest.permission#RECEIVE_BOOT_COMPLETED


### Optional session timer

XynTime uses system notifications for the background countdown. It checks its own notification permissions and queries Xiaomi SystemUI for its own Focus access on compatible devices. It does not inspect other apps’ notifications. The countdown itself works independently of the optional floating panels.

The optional automatic theme uses the same locally stored sky coordinates as the Garden. If no coordinates are saved it uses local clock time. The artwork and glass highlights are rendered on the device.
