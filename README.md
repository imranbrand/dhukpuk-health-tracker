# Dhukpuk — শরীর-দর্পণ

A Bengali-first family wellness and personal health-record tracking web application.

**Created and developed by Imran Hasan Badhon**

<p>
  <a href="https://dhukpuk-sreer-drpn.hatchable.site"><img src="https://img.shields.io/badge/Live%20App-Open%20Dhukpuk-0f766e?style=for-the-badge" alt="Open Dhukpuk"></a>
  <img src="https://img.shields.io/badge/Language-Bangla-006A4E" alt="Bangla">
  <img src="https://img.shields.io/badge/Frontend-Vanilla%20JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>

- **Live app:** [Open Dhukpuk](https://dhukpuk-sreer-drpn.hatchable.site)
- **Repository:** [dhukpuk-health-tracker](https://github.com/imranbrand/dhukpuk-health-tracker)
- **Portfolio:** [imran-hasan-badhon-portfolio.onrender.com](https://imran-hasan-badhon-portfolio.onrender.com)

## Demo Preview

![Dhukpuk project banner](https://raw.githubusercontent.com/imranbrand/dhukpuk-health-tracker/main/assets/dhukpuk-banner.svg)

## Contents

- [Overview](#overview)
- [Features](#features)
- [Technology](#technology)
- [Run Locally](#run-locally)
- [Data Storage and Privacy](#data-storage-and-privacy)
- [Important Health Disclaimer](#important-health-disclaimer)
- [Project Structure](#project-structure)
- [Author](#author)

## Overview

Dhukpuk aims to make everyday wellness tracking more accessible through a Bengali-first interface. Users can create family profiles, enter readings manually, and review simple wellness habits in one browser-based application.

## Features

- Bengali-first responsive dashboard.
- Multiple family member profiles.
- Manual entry of weight, blood pressure (SYS/DIA), pulse, SpO₂, and blood glucose readings.
- Wellness habit tracking for steps, water, and sleep.
- BMI estimate when both weight and profile height are available.
- Recent reading history.
- Habit score based only on steps, water, and sleep.
- Share habit score through the Web Share API, with clipboard fallback where supported.

## Technology

| Area | Technologies |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Application logic | Vanilla JavaScript |
| Local persistence | Browser Local Storage |
| Typography | Noto Sans Bengali, DM Sans, fallback fonts |

## Run Locally

No package installation or build step is required.

```bash
git clone https://github.com/imranbrand/dhukpuk-health-tracker.git
cd dhukpuk-health-tracker
python -m http.server 8000 --directory public
```

Open [http://localhost:8000](http://localhost:8000).

You can also open `public/index.html` directly, but using a local HTTP server is recommended.

## Data Storage and Privacy

- Records are stored in browser Local Storage on the device and browser where they were entered.
- There is currently no account system, cloud database, automatic backup, or cross-device synchronization.
- Clearing browser data may delete locally stored records.
- Do not assume records are backed up or available on another device.

## Important Health Disclaimer

Dhukpuk is a personal tracking and wellness-record tool, **not a medical device or diagnostic service**. It does not diagnose, treat, or prevent disease. It does not measure blood pressure or oxygen saturation using a phone camera. Enter readings obtained from appropriate measurement devices. Do not make medical decisions based on the habit score or display alone. Consult a qualified healthcare professional for symptoms, unusual readings, or urgent concerns.

## Project Structure

```text
.
├── hatchable.toml
├── README.md
└── public
    ├── app.js
    ├── index.html
    └── style.css
```

## Author

**Imran Hasan Badhon**

- [Portfolio](https://imran-hasan-badhon-portfolio.onrender.com)
- [GitHub](https://github.com/imranbrand)
- [LinkedIn](https://www.linkedin.com/in/imran-hasan-b4a4921a7/)
