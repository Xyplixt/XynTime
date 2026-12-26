<p align="center">
  <img src="media/header.png" width="100%" alt="XynTime for Android · One petal for every hour. Fully offline, no account, no ads.">
</p>

<p align="center">
  <strong><a href="https://github.com/Xyplixt/XynTime/releases">Download the Android beta ↓</a></strong> &nbsp; · &nbsp;
  <a href="#install-and-update">Installation</a> &nbsp; · &nbsp;
  <a href="PRIVACY.md">Privacy</a> &nbsp; · &nbsp;
  <a href="https://github.com/Xyplixt/XynTime/issues/new/choose">Report a bug</a>
</p>

XynTime measures how long your phone is **active and unlocked**. Spend ten minutes with two apps side by side and Home counts ten minutes. The Apps tab shows Android’s separate breakdown by app.

## A day in the Garden

Each day starts with 24 open petals. As you use your phone, the petal for that hour folds inward. Tap it to see how many minutes you spent there and how often you picked up your phone.

<p align="center">
  <img src="media/lotus.gif" width="32%" alt="Lotus animation showing individual hours and pickup counts">
  <img src="media/konark.webp" width="32%" alt="Konark wheel with active sessions marked around the outer ring">
  <img src="media/fragment.webp" width="32%" alt="Fragment showing quick returns clustered after midnight">
</p>

| Lotus | Konark | Fragment |
| --- | --- | --- |
| Which hours stayed quiet? Browse the calendar to compare blooms. | When did you use your phone? Zoom into the wheel to follow a session. | Was it one long visit or lots of quick checks? See where short sessions cluster. |

## From the first pickup to bedtime

<p align="center">
  <img src="media/home.webp" width="32%" alt="Home showing the live session, six pickups and hourly activity">
  <img src="media/rules.webp" width="32%" alt="Apps showing a Bedtime rule and its on or off control">
  <img src="media/sleep.webp" width="32%" alt="Sleep protection showing the night's activity under a moonlit landscape">
</p>

- **Home** shows your current session, pickups and remaining budget. The arrow compares today with the same time yesterday.
- **Apps → Rules** lets you give several apps one shared limit or block them during quiet hours. For a softer limit, set a reminder and choose whether to extend it.
- **Sleep protection** shows screen activity during your chosen hours across seven nights. It doesn’t estimate how long you slept.
- **Profile → All Insights** compares 7 or 28 days and shows short checks, busy hours and session extensions.

## Offline by design

XynTime has **no Android Internet permission**. There’s no sign-in, cloud sync or in-app update check. You can export an encrypted backup under **Profile → Settings → Backup & transfer**. Keep your passphrase somewhere safe. Android’s own backup and device transfer settings may also apply.

<details>
<summary><strong>Which permissions do I need?</strong></summary>

Choose during setup or revisit **Profile → Settings → Permissions**.

- **Usage access** provides app totals and helps recover missed screen events.
- **Accessibility** is optional for app blocking. It identifies selected app windows and can return you to Home. XynTime doesn’t request screen contents.
- **Notifications and live updates** show reminders and countdowns on supported devices.
- **Display over other apps** shows floating reminder buttons.
- **Unrestricted battery** can help if your phone interrupts tracking.

Blocking and picture-in-picture behavior can vary by device. See the [privacy policy](PRIVACY.md) for details.

</details>

## Install and update

1. Open [GitHub Releases](https://github.com/Xyplixt/XynTime/releases) and select the newest published beta.
2. Under **Assets**, download the file ending in **.apk**. The ZIP and tar.gz archives contain this repository’s documentation.
3. Open the APK on Android. For an update, install over the existing version to keep your history.

**Updates are manual.** Return to Releases when you want a new version. If there’s no APK listed, that release isn’t available yet.

### Moving from the 4.8 preview

The 4.8 preview uses a different Android package. On Android 8 or later, create an encrypted local backup in 4.8 and restore it with settings in the new app. Recreate blocking rules and grant permissions again. Verify your history before removing the preview.

---

[Xyplixt](https://github.com/Xyplixt) &nbsp; · &nbsp; [Beta license](LICENSE) &nbsp; · &nbsp; [Credits](NOTICES.md) &nbsp; · &nbsp; [Privacy](PRIVACY.md)
