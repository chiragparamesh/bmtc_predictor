# BMTC Delay Predictor

> Compare the timetable with estimated delays on 12 Bengaluru bus routes.

[![Build APK](https://github.com/chiragparamesh/bmtc_predictor/actions/workflows/build-apk.yml/badge.svg)](https://github.com/chiragparamesh/bmtc_predictor/actions/workflows/build-apk.yml)

## Problem

BMTC bus arrival times in Bengaluru are unreliable. The timetable says 8:30; the bus shows up at 8:52, or after a heavy shower, much later. Commuters on Silk Board, the Outer Ring Road and Majestic routes plan around guesswork.

Search a stop to compare scheduled and estimated arrivals. The app works from a bundled timetable and a small model. It has no live bus positions. Rider reports stay on the device unless you export them.

## Features

| Feature | Status |
|---|---|
| Bundled timetable for 12 busy routes (Silk Board, ORR, Majestic, airport): 406 stops, 2,625 trips | ✅ Built |
| Stop search in English and Kannada (ಕನ್ನಡ), recent and popular stops | ✅ Built |
| Upcoming buses per stop with scheduled times (peak-hour running times from GTFS) | ✅ Built |
| Predicted delay per stop from a small model trained in Colab (median + 90% quantile) | ✅ Built |
| “90% by” estimate from the model’s upper quantile | ✅ Built |
| Bus timeline: delay building up stop by stop | ✅ Built |
| Rain mode toggle | ✅ Built |
| "Bus arrived" reports stored on the phone | ✅ Built |
| On-device correction from your reports (per-route shrinkage) | ✅ Built |
| Model scorecard on your reports + CSV export for Colab retraining | ✅ Built |
| Plan for a later time | ✅ Built |
| Kannada stop names toggle | ✅ Built |
| Live rainfall from Open-Meteo | 🕓 Planned |
| XGBoost baseline on collected reports | 🕓 Planned |
| Graph neural network over the stop network (delay propagation) | 🕓 Planned |
| Crowd levels | 🕓 Planned |
| "Best time to leave" suggestion | 🕓 Planned |
| Full Kannada UI | 🕓 Planned |

## Architecture

```mermaid
flowchart LR
    subgraph Colab[Google Colab]
        G[BMTC GTFS<br/>Vonter/bmtc-gtfs] --> S[Subset builder<br/>12 routes]
        P[Traffic prior<br/>peak · corridor · rain] --> T[Train MLP<br/>pinball loss q50/q90]
        R[Rider reports CSV] --> T
        T --> M[delay_model.json]
    end
    subgraph App[Flutter app]
        N[network.json] --> A[Stop search<br/>EN / ಕನ್ನಡ]
        A --> B[Scheduled arrivals]
        B --> F[Feature builder]
        W[Rain mode] --> F
        F --> D[Dart MLP<br/>q50 + q90]
        D --> C[Correction from<br/>your reports]
        C --> U[Expected · 90% by]
        U --> X[Bus arrived] --> L[(Reports on phone)]
        L --> C
    end
    S --> N
    M --> D
    L -. export CSV .-> R
```

Full design and roadmap: [docs/architecture.md](docs/architecture.md). Training: [ml/README.md](ml/README.md).

## The model

* **Inputs (11):** hour of day (sin/cos), weekend, progress along the trip, minutes since the trip started, corridor flags (ORR, Silk Board, Majestic, airport), AC Vajra, rain intensity.
* **Outputs:** median delay (q50) and the 90th percentile (q90), trained with pinball loss. q90 = q50 + softplus(·), so it can never be below the median.
* **Size:** 11 → 24 → 24 → 2 MLP with JSON weights, evaluated in plain Dart on Android and in Chrome. A Dart-vs-Python parity test checks the exported predictions.
* **What the estimates mean.** The [bundled model](assets/models/delay_model.json) uses timetable feed `20260907` and a simulated traffic prior with zero rider reports. Its 90% estimate has not been validated against real bus arrivals. The [on-device correction](lib/features/prediction/domain/delay_predictor.dart) adjusts the estimates without retraining the network.

v0 test metrics (on the prior's own held-out samples):

| | Error (minutes) |
|---|---|
| Model median (q50) | **2.36** |
| Baseline: "bus is on schedule" | 5.76 |
| Baseline: median delay for that hour | 3.66 |
| q90 coverage (target 90%) | **89.7%** |

## Tech stack

| Layer | Choice |
|---|---|
| App | Flutter (Dart), Material 3, Riverpod, go_router |
| Transit data | GTFS (community BMTC feed) → compact JSON subset |
| Model | numpy MLP with quantile (pinball) loss, trained in Google Colab |
| On-device inference | Pure Dart (no plugin; works on web and Android) |
| Storage | shared_preferences (reports, rain mode, recent stops) |
| CI | GitHub Actions builds the release APK on every push |

## Run in Chrome

Use Flutter **3.47.9** with Dart **3.13.7** to match [the Android build](.github/workflows/build-apk.yml). With Git, Flutter and Chrome installed, run the following from a terminal. If you already have a checkout, start in the project folder at `flutter pub get`.

```bash
git clone https://github.com/chiragparamesh/bmtc_predictor.git
cd bmtc_predictor
flutter pub get
flutter run -d chrome
```

### Try a stop without recording a trip

1. Search for **Central Silk Board** and select a direction. If the next two hours are empty, choose **Plan for later** and try 8:30 am IST.
2. Compare **Scheduled** with **Expected** (median delay added) and **90% by** (the model's upper estimate). Tap a bus for the stop-by-stop timeline.
3. Toggle **Rain mode** and compare the same trip. The toggle supplies an input to the model. It does not read live weather.

### Record and export an actual arrival

Switch back to **Now**. **Arrived** is only available for eligible, unreported trips near their scheduled time. The [report rule](lib/features/arrival_report/presentation/report_sheet.dart) allows 30 minutes early through 120 minutes late. Confirm only when you see the bus. A report adjusts later estimates for that route on this device.

Open **Your reports → Copy reports as CSV** after the first report. Paste the clipboard into `reports.csv` for the [Colab workflow](ml/README.md). Export before switching devices or clearing app data. The CSV includes stop IDs and journey times.

## Tests

Run the checks from the project root in a separate terminal.

```bash
flutter analyze
flutter test
```

The [timetable tests](test/unit/network_test.dart) cover peak times, midnight crossings and terminating buses. Prediction tests check the exported model, rain and peak-hour effects, report corrections and CSV export. The [widget tests](test/widget/app_flow_test.dart) cover search, reporting an arrival and switching to Kannada stop names.

## Android APK

Open [Build APK](https://github.com/chiragparamesh/bmtc_predictor/actions/workflows/build-apk.yml) and select a successful run. Under **Artifacts**, download `bmtc_predictor-release-apk` and unzip it to find `app-release.apk`. The workflow keeps artifacts for 14 days. If a download has expired, a maintainer can select **Run workflow** on `main` to build another copy without a code change.

## Refresh the model

To retrain, open the [training notebook](ml/notebooks/01_train_delay_model.ipynb) in Colab. After replacing the exported weights, run `flutter test test/unit/prediction_test.dart` to compare Dart predictions with the exported Python examples.

## Screenshots

Web preview (Chrome), weekday evening peak:

| Home | Central Silk Board | Bus timeline | Rain mode |
|---|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Stop](docs/screenshots/stop.png) | ![Trip](docs/screenshots/trip.png) | ![Rain](docs/screenshots/rain.png) |

## Data and licence

Timetable data: BMTC via the Namma BMTC app, compiled by [Vonter/bmtc-gtfs](https://github.com/Vonter/bmtc-gtfs), licensed under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The subset in `assets/data/network.json` is a derived database, also under ODbL 1.0. The source notes that the Namma BMTC timetables are themselves imperfect.
