<div align="center">

# HourT

**Turn study hours into ranks.** A study tracker with a timer, streaks and an exam countdown.

[![Live](https://img.shields.io/badge/live-hourtime.web.app-6a6ff5)](https://hourtime.web.app)
![Version](https://img.shields.io/badge/version-1.2.1-1fc4c0)
[![Deploy](https://github.com/manu-bhp/HourT/actions/workflows/deploy.yml/badge.svg)](https://github.com/manu-bhp/HourT/actions/workflows/deploy.yml)

### [Open HourT →](https://hourtime.web.app)

<img src="docs/home.png" width="240" alt="Home screen"> <img src="docs/timer.gif" width="240" alt="Timer and focus mode"> <img src="docs/history.png" width="240" alt="Monthly graph and calendar">

<img src="docs/ranks.png" width="240" alt="Rank list"> <img src="docs/light.png" width="240" alt="Light mode">

<sub>Screenshots use sample data.</sub>

</div>

## Why HourT
A big exam takes thousands of hours, and it’s hard to see one day’s work add up. HourT counts every minute, shows how far you are from your goal and rewards you for turning up.

## Features
**Track**
- Study timer with focus mode, or add time on a dial
- Log sessions by subject

**Progress**
- Exam countdown, daily goal and total hour target
- Streaks, with one rest day free each week
- Monthly graph, calendar and reviews by day, week, month or all time

**Rewards**
- XP for every minute, levels and 11 crystal ranks
- Personal best and gold frames on goal days

**Sync**
- Google sign-in and cloud sync across devices
- Backup export and import
- Dark and light mode

## Rank ladder
1 XP = 1 minute of study.

| | Rank | Starts at |
|:-:|---|--:|
| <img src="docs/ranks/0.png" width="56" alt=""> | **Forsaken** | 0 h |
| <img src="docs/ranks/1.png" width="56" alt=""> | **Wanderer** | 50 h |
| <img src="docs/ranks/2.png" width="56" alt=""> | **Reaper** | 150 h |
| <img src="docs/ranks/3.png" width="56" alt=""> | **Wraith** | 300 h |
| <img src="docs/ranks/4.png" width="56" alt=""> | **Phantom** | 550 h |
| <img src="docs/ranks/5.png" width="56" alt=""> | **Dreadborn** | 800 h |
| <img src="docs/ranks/6.png" width="56" alt=""> | **Abyss Walker** | 1,150 h |
| <img src="docs/ranks/7.png" width="56" alt=""> | **Voidkeeper** | 1,550 h |
| <img src="docs/ranks/8.png" width="56" alt=""> | **Dreadlord** | 2,000 h |
| <img src="docs/ranks/9.png" width="56" alt=""> | **Nether King** | 2,500 h |
| <img src="docs/ranks/10.png" width="56" alt=""> | **World Ender** | 2,900 h |

## Getting started
1. Open [hourtime.web.app](https://hourtime.web.app) and sign in with Google.
2. In Settings, set your exam date, daily goal, target hours and subjects.
3. Start the timer and study.

**Add it to your phone:** on iPhone, open it in Safari, tap Share, then **Add to Home Screen**. On Android, open it in Chrome, tap the menu, then **Add to Home screen**.

## Your data
- Sessions and settings are saved on your device and in Cloud Firestore.
- The [security rules](firestore.rules) let each signed-in user read and write only their own data.
- The project owner can access stored data through the Firebase console.
- You can export a backup from Settings at any time.

## Built with
HTML, CSS and JavaScript in one file, with Firebase Authentication, Firestore and Hosting. GitHub Actions deploys every push to `main`.

<details>
<summary><b>Run your own copy</b></summary>

1. Create a Firebase project with Google sign-in, Firestore and Hosting.
2. Replace `FBCFG` in `public/index.html` with your project’s config.
3. Change the site name in `firebase.json` and the project ID in `.firebaserc` and `deploy.yml`.
4. Publish `firestore.rules` to your project.
5. Add a service account key as the repository secret `FIREBASE_KEY`, then push to `main`.

</details>

## Versions
| Version | Changes |
|---|---|
| 1.2.1 | Calendar tap fix, subject required, import frame fix |
| 1.2 | Monthly data records to use less Firebase |
| 1.1 | Round XP numbers, gold goal frames, Instagram links |
| 1.0 | First release with sign-in and cloud sync |

## Connect
- **Manu:** [Instagram](https://www.instagram.com/manu_bhp/) · [GitHub](https://github.com/manu-bhp)
- **Silhouette Labs:** [Instagram](https://www.instagram.com/silhouett_mt/)

## Credits
Built by Manu. Rank symbols from [game-icons.net](https://game-icons.net), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

© 2026 Silhouette Labs. All rights reserved.
