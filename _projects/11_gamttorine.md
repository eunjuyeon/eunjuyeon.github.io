---
layout: page
title: Gamttorine (감또리네)
description: A literature therapy app for older adults · CRP Competition, 1st Place
img: assets/img/projects/card-gamttori-character.jpg
importance: 1
category: development
permalink: /projects/gamttorine/
---

**KU Creative X Creative Research Project (CRP), Korea University · 2025 · team of 6 · 1st Place (Excellence Award)**

### Overview

Older adults in Korea face both emotional isolation and the lowest digital literacy of any surveyed age group.
Literary therapy can help with mood and self-esteem in later life, but it is usually offered offline.
Gamttorine brings its structure (*reading a poem → putting feelings into words → telling one's own story*) into a mobile app
designed around older users' needs.

<img src="/assets/img/projects/gamttori-character.jpg" class="img-fluid" width="160" alt="Gamttori character" style="float:right; margin-left:1rem;">

- **30-day journey in 10 thematic blocks**, from "present self" and memories to relationships, values, and one's own story.
  Poems and reflective questions were chosen by the Korean-literature members of the team, with reference to literary-therapy research and psychological scales (GDS, RSES).
- **Gamttori storytelling**: Gamttori, a persimmon-tree spirit, grows from a seed to a tree over the 30 days. A new short story video unlocks every three days to encourage users to come back.
- **Accessibility for older users**: large text and buttons, one action per screen, high contrast, a single linear flow, and voice input and output (TTS/STT) so that typing is never required.

### My role

- **Service planning and UI/UX design**: created the Gamttori character and its concept, which became the core of the app,
  and the idea of binding each user's 30 days of reflections into a personalized printed book at the end, so that older users could hold something they made and feel proud of it
- Built the **entire frontend** (React Native / Expo): screen flow, login, poem reading with TTS/STT, story video playback, and the records calendar

### User testing

A first usability test with two Korean-literature students found the story flow emotionally engaging, and asked for larger text and buttons,
stronger contrast, and faster loading. The next steps are a test with older adults and an emotion-aware poem recommender.

### Poster

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-sm-6"><a href="https://github.com/eunjuyeon/gamttori/blob/main/docs/poster.pdf"><img src="/assets/img/projects/gamttori-poster.jpg" class="img-fluid rounded" alt="Gamttorine CRP poster"></a></div></div>
<div class="caption">CRP Competition poster. Click to open the PDF.</div>

### Tech

React Native · Expo · TypeScript · Zustand · TanStack Query · TTS / STT · Supabase (backend by a teammate)

### Links

- Live web version: [gamttori-front2.vercel.app](https://gamttori-front2.vercel.app)
- Code: [github.com/eunjuyeon/gamttori](https://github.com/eunjuyeon/gamttori)
- Final report (Korean, 32 pages): [final-report.pdf](https://github.com/eunjuyeon/gamttori/blob/main/docs/final-report.pdf)
- Poster: [poster.pdf](https://github.com/eunjuyeon/gamttori/blob/main/docs/poster.pdf)
