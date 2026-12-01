# Prayer Timer

A simple prayer times app for Malaysia. It has no ads and no clutter, only two tabs: **Waktu Solat** and **Qiblat**.

**Open the app:** https://fhmmz.github.io/Prayer-Timer-app/

## Features
- **Sekarang and Seterusnya:** shows the current prayer and the next one, with a live countdown.
- **Daily times:** Subuh, Syuruk, Zohor, Asar, Maghrib and Isyak.
- **Qiblat compass:** uses your phone's sensors to point towards the Kaabah.
- **Location-based:** picks the JAKIM zone from your GPS location.
- **Works offline:** keeps the last downloaded month on your phone.

## Install
- **Android (APK):** download it from the [Releases](../../releases) page, then allow installs from unknown sources.
- **Any phone:** open the link above in your browser and choose **Add to Home screen**.

## Where the times come from
The times are the official JAKIM e-Solat times, fetched from the [Waktu Solat API](https://api.waktusolat.app/docs). If the app is offline and has no saved month, it calculates the times itself (Subuh 18°, Isyak 18°, Asar Syafie), and those can differ by a minute or two.

This app is not affiliated with JAKIM. For anything important, check the official timetable.

## Notes
- The compass needs a phone with a magnetometer. Hold the phone flat and keep it away from magnets.
- The location prompt needs GPS turned on.
- The app is only for phone, no tablets.

## About this project
This is a vibe-coded app. The HTML was written by Claude (Anthropic), and I tested it, fixed problems and packaged it as an APK.

## Credits
- Prayer time data: JAKIM e-Solat, via the Waktu Solat API
- Hosting: GitHub Pages
- Claude (Not Claude Code im too broke for that)
