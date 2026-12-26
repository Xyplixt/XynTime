![XynTime — A day in bloom](banner.svg)

# XynTime for Android

See how much time your screen was active and unlocked. Each hour has a petal. As you spend time on your phone, that petal folds inward. Tap it to see the minutes and pickups behind its shape.

[Download the beta](https://github.com/Xyplixt/XynTime/releases) · [Report an issue](https://github.com/Xyplixt/XynTime/issues/new/choose) · [Privacy](PRIVACY.md)

## Explore your day

- **Home** shows your current session, pickups and hourly activity. The arrow compares today with the same point yesterday.
- **Apps** shows Android foreground time by app. Set a reminder or group several apps under one rule.
- **Garden** lets you browse daily lotuses, see sessions around the Konark wheel and check how often you returned to the phone.

Device time and app time can differ, especially when two apps are visible at once. XynTime measures the screen itself for Home. It does not add up app timers.

## Install

From Releases, choose the APK in the beta's Assets section. The ZIP and tar.gz that GitHub generates contain this documentation. Android may ask you to allow installation from your browser or file manager. Only install a build whose origin you trust.

No account is required. Usage Access enables app totals and helps recover missed events. Accessibility is optional for blocking. It uses window changes for selected apps and can return you to Home. Floating reminders have a separate permission. Some devices allow video playback in a floating window even during a block.

## Moving from the 4.8 preview

Keep the old installation until you verify your history. On Android 8 or later, use **Profile → Settings → Backup & transfer → Encrypted local backup** in 4.8. Store the file and passphrase safely. In the new installation choose **Restore encrypted backup** and include settings. Recreate blocking rules and grant permissions again. Disable the old tracker and its blocking service once the transfer is verified.

## Feedback

If a rule misses a launch, include your phone model, Android version and how you opened the app. Please keep personal details, backups and usage histories out of public issues.

Maintained by [Xyplixt](https://github.com/Xyplixt). This repository hosts Android releases and documentation. See [beta terms](LICENSE) and [credits](NOTICES.md).
