---
layout: page
title: Jansori (잔소리)
description: An Android digital-detox app that turns screen-time limits into real-world missions
img: assets/img/projects/card-jansori-logo.jpg
importance: 3
category: development
permalink: /projects/jansori/
---

**KAIST Immersion Camp (Madcamp), Week 1 · July 2025 · team of 2**

### Overview

Simply limiting screen time rarely changes habits. Jansori ("nagging") turns limits into small real-world missions:
when the user goes over their limit on an app, a voice "nag" reminds them, and they prove they put the phone down with a photo.
Slogan: *verify with action, overcome with motivation.*

<div class="row mt-3">
  <div class="col-sm"><img src="/assets/img/projects/jansori-logo.jpg" class="img-fluid rounded z-depth-1" alt="Jansori loading screen"></div>
  <div class="col-sm"><img src="/assets/img/projects/jansori-home.jpg" class="img-fluid rounded z-depth-1" alt="Jansori home: weekly report and per-app usage"></div>
  <div class="col-sm"><img src="/assets/img/projects/jansori-calendar.jpg" class="img-fluid rounded z-depth-1" alt="Jansori calendar"></div>
  <div class="col-sm"><img src="/assets/img/projects/jansori-photo.jpg" class="img-fluid rounded z-depth-1" alt="Jansori photo verification"></div>
</div>
<div class="caption">Loading screen, home (weekly report and per-app usage), monthly calendar, and a verification photo.</div>

### My role

- Came up with the idea and planned the service together with my teammate (team of 2)
- Developed the **frontend**

### Features

- **Home**: weekly success rate, average screen time, per-day usage chart, live per-app usage with warnings
- **Calendar**: daily success or failure, with verification photos saved to each day
- **App detail**: per-app statistics and time limits
- **Alert settings**: sound, vibration, and message style, read aloud with an AI voice

### How it works

- A Kotlin native module exposes Android `UsageStatsManager` data and per-app limits to React Native
- A foreground service checks usage in the background and triggers a notification and voice alert when a limit is exceeded

### Tech

React Native · TypeScript · Kotlin native modules · Android UsageStatsManager · Zustand · TanStack Query · Vision Camera

### Links

- Code: [github.com/eunjuyeon/Jansori](https://github.com/eunjuyeon/Jansori)
- APK: [download (Google Drive)](https://drive.google.com/file/d/1JuDiz5hhWONxCf3P3O9nT-ScKSBllgMK/view?usp=sharing)
