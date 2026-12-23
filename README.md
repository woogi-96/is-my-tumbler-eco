<p align="center">
  <img src="assets/cover-tansomi.png" alt="Is My Tumbler Eco-Friendly? App screens: Tansomi's guide, home dashboard, tumbler log calendar, and tumbler checkup">
</p>

# Is My Tumbler Eco-Friendly? (내 텀블러는 친환경일까?)

**How many more times do you need to use your tumbler before it beats disposable cups on carbon?**
Enter your tumbler and your habits, and this web app works out how many uses are left until you break even. It also logs each day's use as a leaf on a calendar and checks your tumbler's condition from a photo of the inside. The mascot **Tansomi (탄소미)** shows you around the first time you open it.

- Try it: **https://tumbler-carbon-calculator.vercel.app**
- It looks the same on phones and computers, and can be installed on an iPhone or Android home screen like an app.
- There is no sign-up and no server. Your settings, records, and photos are stored **only in the browser on your device**.
- The app's interface is in Korean. This README gives the Korean labels in parentheses.

---

## Contents

1. [Why this exists](#why-this-exists)
2. [Screens and features](#screens-and-features)
3. [How the calculation works](#how-the-calculation-works)
4. [How the photo checkup works](#how-the-photo-checkup-works)
5. [Privacy and storage](#privacy-and-storage)
6. [Installing it as an app](#installing-it-as-an-app)
7. [Repository contents](#repository-contents)
8. [Making changes and deploying](#making-changes-and-deploying)
9. [Security settings](#security-settings)
10. [Limitations](#limitations)

---

## Why this exists

Tumblers are known as an eco-friendly choice, but **making one emits far more carbon than making a disposable cup.** A tumbler only comes out ahead once you have used it often enough, for long enough. Owning several that sit unused can even increase your emissions.

This app answers "how many uses until my tumbler breaks even?" for your own habits, and helps you get there by logging each day's use. Its main point is that **using the tumbler you already own for a long time** matters more than buying another one.

---

## Screens and features

### 1. First-time setup (shown once)

The first time you open the app, you set four things. You can change them at any time on My Page.

| Step | Item | Details |
| --- | --- | --- |
| 1 | Nickname (닉네임) | The name the app calls you (up to 12 characters, stored only on this device) |
| 2 | Your tumblers (가지고 있는 텀블러) | Material (stainless steel, plastic, or glass) and how many you own |
| 3 | Your habits (내 습관) | Uses per week, washing method (cold water, hot water, or dishwasher), the cup you would otherwise get (paper or plastic), how often the tumbler really replaces a disposable cup, and how often you wash it after use |
| 4 | Purchase date and capacity (구매 시기 및 용량) | Year and month of purchase (used to work out how long you have owned it) and capacity (350 ml, 500 ml, 750 ml, or 1 L) |

If the nickname or purchase date is missing, the app tells you what to fill in before you can continue.

### 2. Tansomi's guide (shown once)

<img src="assets/screens/guide.jpg" alt="Tansomi's guide screen" width="260" align="right">

After setup, Tansomi explains the app in five speech bubbles:

1. A greeting, and what breaking even means for a tumbler
2. Home: uses left until break-even, and the graphs
3. Tumbler Log: tap + to log a use and add a leaf to the calendar
4. Tumbler Checkup: check the inside with a photo
5. My Page: changing settings, and where your data is stored

**Start (시작하기)** on the last bubble takes you to Home. The guide appears automatically only once. To see it again, use **View guide (사용법 보기)** on My Page.

<br clear="right">

### 3. Menu

Four tabs stay fixed at the bottom of the screen, in the same order on phones and computers.

#### Home (홈): dashboard

<p>
  <img src="assets/screens/home.jpg" alt="Home screen: uses left until break-even" width="260">
  <img src="assets/screens/dashboard.jpg" alt="Home screen: environmental contribution and monthly log" width="260">
</p>

- **Uses left until break-even** is shown as a large number, with a status based on the probability that you have already reached it: past break-even, borderline, or not there yet.
- The progress bar shows your uses so far (green), uses added from the Tumbler Log (orange), the break-even point (tumbler icon), and the 90% interval (pale band).
- **My environmental contribution (나의 환경 기여)**
  - A ring chart of your progress toward break-even
  - Disposable cups replaced
  - Carbon saved by replacing cups (before subtracting tumbler production)
  - Current carbon balance (after subtracting tumbler production; above 0 means you have broken even)
  - Eco leaves
- **Monthly tumbler log (월별 텀블러기록)**: bars showing how many uses you logged in each of the last six months, and the carbon they saved.
- **Cumulative carbon balance chart**: shows how the balance changes with the number of uses, as a median line with a 90% interval. Tap or hover to read the value at any point.
- **What if I changed my habits? (습관을 바꾸면?)**: compares the break-even point, and the time needed to reach it, if you owned only one tumbler, changed your washing method, replaced a disposable cup every time, or used it twice more per week.

#### Tumbler Log (텀블러기록): leaf calendar

<img src="assets/screens/record.jpg" alt="Tumbler Log screen: calendar and the + menu" width="260" align="right">

- The **+** button at the top right of the calendar opens the logging menu.
  - **Log today (오늘 기록하기)**: log a use without a photo
  - **Take a photo and log / Log with a photo from your album**: log a use with a photo (the same photo cannot be logged twice)
  - **Delete today's last entry (오늘 마지막 기록 지우기)**: undo a mistaken entry (tap twice to confirm)
- Days with an entry show a **leaf**. If you log more than once in a day, the count appears too, such as `×2`.
- Entries are **added to the Home calculation right away.**
- You can move between months. Your eco leaves, level, and logging streak are shown below the calendar.

**Eco leaf rules**: +10 for the first entry of the day, +2 for each extra entry that day (up to 3), and +20 for every 7 days in a row.
**Levels**: Seed (0) → Sprout (50) → Young tree (150) → Big tree (400) → Forest (1000).
Leaves are just for fun and encouragement. They cannot be exchanged for money or goods.

<br clear="right">

#### Tumbler Checkup (텀블러 진단): check the condition from a photo

<img src="assets/screens/check.jpg" alt="Tumbler Checkup screen" width="260" align="right">

- Take a photo of the **inside** of your tumbler, or choose one from your album, then tap **Analyze photo (사진 분석)**.
- The result covers its condition (good, needs care, or replacement recommended), possible problems (rust or heavy staining, staining, black spots, or limescale), how to care for it, an estimate of its remaining life, and whether you can break even within that time.
- Results are kept in order in the **checkup history (진단 기록)**, with a count for each condition. Analyzing the same photo again updates its result instead of adding a new one.
- For the best photo, wash and dry the tumbler, shoot from directly above the opening so that both the bottom and sides are visible, and light the inside with a flashlight.

<br clear="right">

#### My Page (마이페이지): settings and activity

<img src="assets/screens/me.jpg" alt="My Page screen" width="260" align="right">

- Change the **nickname, tumbler, habits, purchase date, and capacity** from setup. Changes are saved automatically and update the Home calculation right away.
- My activity: eco leaves, level, logged uses, streak, photo checkups, estimated carbon saved, last visit, first visit, and total visits
- Activity history (visits, uses, checkups, and deletions), about the app, where data is stored, and how the calculation works
- **View guide (사용법 보기)**: replay Tansomi's guide
- **Delete all records (모든 기록 지우기)**: deletes photos, leaves, and activity history. Settings are kept. This cannot be undone, and you tap twice to confirm.

<br clear="right">

---

## How the calculation works

### Uses needed to break even

```
uses to break even = tumblers owned × production emissions per tumbler
                     ÷ (replacement rate × emissions per disposable cup − wash rate × emissions per wash)
```

- **Production emissions** depend on the material: stainless steel, plastic, or glass.
- **Disposable cup emissions** are for either a paper or a plastic cup.
- **Washing emissions** depend on the method: cold water, hot water, or dishwasher.
- If the denominator is 0 or less, washing emits at least as much carbon as replacing cups saves. The app then reports that there is **no break-even point**.

### Handling uncertainty (Monte Carlo)

Emission factors and assumptions are not single exact numbers, so each one is given a range and the calculation runs on **1,000 random samples**. The figures shown are the **median** of those samples, the pale band is the **90% interval (5th to 95th percentile)**, and the probability of having broken even is the share of samples in which your current uses are past the break-even point.

### Uses so far

```
uses so far = uses per week × months since purchase × (365.25 ÷ 12 ÷ 7) + logged uses
```

Months since purchase are worked out from the year and month you enter (minimum 1, maximum 120).

### Contribution figures on Home

| Figure | Calculation |
| --- | --- |
| Progress toward break-even | Uses so far ÷ median uses to break even, capped at 100% |
| Disposable cups replaced | Uses so far × replacement rate |
| Carbon saved by replacing cups | Median of uses so far × saving per use, where the saving per use is replacement rate × cup emissions − wash rate × washing emissions |
| Current carbon balance | Median of the figure above minus the production emissions of the tumblers you own |

### Data sources

Emission factors come from the Korea Environmental Industry & Technology Institute (KEITI, 한국환경산업기술원): its **evaluation factors for the Environmental Product Declaration (환경성적표지) and its list of certified products**. Product weights, water used for washing, detergent factors, and similar values are assumptions, not measurements. Treat the results as a guide.

---

## How the photo checkup works

On the public site, the photo checkup is a **free analysis that runs inside your browser**. Photos are never sent to a server. The app measures the color and brightness of pixels on your device and looks for:

- Orange areas (possible rust or heavy staining), brown areas (possible staining), small spots darker than their surroundings (possible black spots), and areas whiter than their surroundings (possible limescale)
- How much of each it finds, rated mild, moderate, or severe, with care advice for the material and a range for the remaining life

A photo only shows what is visible. **It cannot detect bacteria, heavy metals, or how well the tumbler keeps its temperature**, and the remaining life is an estimate, not a measurement.

---

## Privacy and storage

- **There is no server.** This repository has no server functions (`api/`), and the page does not send your data anywhere. A security header also blocks connections to other addresses (`connect-src 'self'`).
- Where data is stored:
  - Settings (nickname, tumbler, habits, purchase date, capacity, and whether you have seen the guide): browser `localStorage`
  - Logged uses, photos (as small copies), checkup results, activity history, and visits: browser `IndexedDB`
- As a result, **your records do not appear on other devices or in other browsers**, and clearing your browser data deletes them.
- An app installed on the iPhone home screen has separate storage from Safari, so records made in Safari do not carry over to it.
- On a shared device, delete your records from My Page when you are done.
- In a private or incognito window, records are lost when you close it. The app shows a notice when this applies.

---

## Installing it as an app

This site is a PWA (an installable web app). Once installed, it opens from the Tansomi icon without an address bar, and after the first launch it also opens offline.

- **iPhone and iPad**: open the site in Safari, tap the Share button, then **Add to Home Screen**. If you don't see the Share button, tap `⋯` first.
- **Android, and Chrome or Edge on a computer**: use the **Install app (앱 설치)** button on the page, or the install icon in the address bar.

If you still see an old version, close the app completely and open it again. iOS keeps its own copy of the icon, so to see a new icon you may need to remove the app from the home screen and add it again.

---

## Repository contents

This repository holds only the files of the deployed website.

```
.
├── index.html              # The whole app (screens, styles, calculation, mascot image). Generated, not edited by hand
├── sw.js                   # Service worker: offline use and caching. Its version changes when the page or icons change
├── manifest.webmanifest    # Home screen app details (name, colors, icons)
├── apple-touch-icon.png    # iPhone home screen icon (180×180)
├── icon-192.png            # App icon (192×192)
├── icon-512.png            # App icon (512×512, also used for Android's round icons)
├── vercel.json             # Security headers and cache settings for Vercel
├── assets/
│   ├── cover-tansomi.png   # README cover
│   └── screens/*.jpg       # README screenshots
└── README.md
```

- The Tansomi image is embedded in `index.html`, so there is no separate image file for the app.
- Fonts are **Jua** (headings) and **IBM Plex Sans KR** (body text) from Google Fonts.
- The app uses plain HTML, CSS, and JavaScript with no external libraries.

---

## Making changes and deploying

`index.html` and `sw.js` are generated from a source project (the local `tumbler_breakeven` folder, not included here). To change the app, edit the source and generate the files again instead of editing `index.html` in this repository.

| Source file | Purpose |
| --- | --- |
| `web/calculator.template` | Single source for the screens, styles, calculation, logging, and checkup code |
| `web/sw.template` | Source of the service worker |
| `web/tansomi.webp` | The Tansomi image (`scripts/make_mascot.py` makes it by removing the original's background) |
| `scripts/make_app_icons.py` | Makes the three app icons from the Tansomi image |
| `run_pipeline.py` | Computes the 1,000 samples, embeds them in the page, and writes the generated files in `site/` |
| `tests/` | Checks for the calculation and the page (`pytest`) |

```bash
.venv/bin/python run_pipeline.py      # generates site/index.html and site/sw.js
.venv/bin/python -m pytest -q         # runs the checks
```

When the generated files are uploaded to the `main` branch, **Vercel deploys them automatically** to https://tumbler-carbon-calculator.vercel.app, usually within a minute. No environment variables are needed.

---

## Security settings

`vercel.json` adds these headers to every page.

| Header | What it does |
| --- | --- |
| `Content-Security-Policy` | Limits scripts and connections to this site, allows styles and fonts from Google Fonts, and stops other sites from embedding the page |
| `X-Frame-Options: DENY` | Stops the page from opening inside a frame on another site |
| `X-Content-Type-Options: nosniff` | Stops browsers from guessing file types, which some attacks rely on |
| `Referrer-Policy` | Limits the address information passed to other sites |
| `Permissions-Policy` | Turns off direct access to the camera, microphone, location, and more (photos come only through the file picker) |

**Never commit API keys, passwords, or tokens to this repository.** `.gitignore` excludes `.env` files.

---

## Limitations

- Results are **estimates** based on emission factors and assumptions. Actual values vary with product weight, washing habits, the local power supply, and more.
- Uses so far are estimated from the habits you enter plus the uses you log, so they may differ from your actual use.
- The photo checkup is for reference and does not guarantee hygiene. Consider replacing a tumbler that smells, rusts, or has a peeling coating.
- Records exist only in your browser and do not move to a new device. Safari may delete data for sites you have not visited in a while, so installing the app on your home screen is recommended.
