---
layout: page
title: Jansori (잔소리)
description: An Android digital-detox app that turns screen-time limits into real-world missions
img: assets/img/projects/card-jansori-logo.jpg
importance: 3
category: development
permalink: /projects/jansori/
---

<style>
  .shots img { width: 100%; aspect-ratio: 9 / 19; object-fit: contain; background: #fff; }
</style>

**KAIST Immersion Camp (Madcamp) · Summer 2025 · 1-week project · team of 2**

### Overview

Simply limiting screen time rarely changes habits. Jansori ("nagging") turns limits into small real-world missions:
when the user goes over their limit on an app, a voice "nag" reminds them, and they prove they put the phone down with a photo.
Slogan: *verify with action, overcome with motivation.*

### My role

- Came up with the idea and planned the service together with my teammate (team of 2)
- Developed the **frontend**

### How it works

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-logo.jpg" class="img-fluid rounded" alt="Jansori loading screen"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-home.jpg" class="img-fluid rounded" alt="Jansori home: weekly report and per-app usage"></div>
</div>
<div class="caption"><b>1. Home.</b> After the loading screen, the home shows this week's success rate, average screen time per day,
and today's usage for each app. Apps close to their limit are highlighted.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-limit-set.jpg" class="img-fluid rounded" alt="Setting a time limit for Instagram"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-app-detail.jpg" class="img-fluid rounded" alt="Instagram detail with weekly report"></div>
</div>
<div class="caption"><b>2. Set a limit for each app.</b> Tap an app to set a daily limit in hours and minutes.
The app page then shows its weekly success rate, average use, and a day-by-day report (success, or not applied).</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-alert-settings.jpg" class="img-fluid rounded" alt="Alert settings"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-phrases.jpg" class="img-fluid rounded" alt="Choosing a nagging phrase"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-edition.jpg" class="img-fluid rounded" alt="Idol edition phrases"></div>
</div>
<div class="caption"><b>3. Choose your nag.</b> Turn sound and vibration on or off and pick the phrase that is read aloud when you go over a limit:
a default phrase, an idol edition where each member suggests a different break (read a page, eat something, take a photo),
or a phrase you write yourself.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-calendar.jpg" class="img-fluid rounded" alt="Monthly calendar"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/jansori-photo.jpg" class="img-fluid rounded" alt="Photo verification"></div>
</div>
<div class="caption"><b>4. Prove it with a photo.</b> After a nag, you put the phone down and take a photo of what you did instead.
The calendar marks each day as a success or failure and keeps the photos, and the whole month can be saved to the gallery as one image.</div>

### Demo videos

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-sm-4"><video src="/assets/video/jansori-demo-setup.mp4" poster="/assets/video/jansori-demo-setup-poster.jpg" class="img-fluid rounded" controls preload="none" playsinline></video></div>
  <div class="col-sm-4"><video src="/assets/video/jansori-demo-alert.mp4" poster="/assets/video/jansori-demo-alert-poster.jpg" class="img-fluid rounded" controls preload="none" playsinline></video></div>
  <div class="col-sm-4"><video src="/assets/video/jansori-demo-verify.mp4" poster="/assets/video/jansori-demo-verify-poster.jpg" class="img-fluid rounded" controls preload="none" playsinline></video></div>
</div>
<div class="caption">Left: choosing a phrase and setting a limit. Middle: going over the limit in KakaoTalk triggers the nag. Right: photo verification and the calendar.</div>

### Under the hood

- A Kotlin native module exposes Android `UsageStatsManager` data and per-app limits to React Native
- A foreground service checks usage in the background and triggers a notification and voice alert when a limit is exceeded

### Tech

React Native · TypeScript · Kotlin native modules · Android UsageStatsManager · Zustand · TanStack Query · Vision Camera

### Links

- Code: [github.com/eunjuyeon/Jansori](https://github.com/eunjuyeon/Jansori)
- APK: [download (Google Drive)](https://drive.google.com/file/d/1JuDiz5hhWONxCf3P3O9nT-ScKSBllgMK/view?usp=sharing)
