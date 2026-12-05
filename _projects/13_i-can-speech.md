---
layout: page
title: I Can Speech
description: Presentation and interview practice with speech-to-text and AI feedback
img: assets/img/projects/icanspeech-dashboard.jpg
importance: 3
category: development
permalink: /projects/i-can-speech/
---

**KAIST Immersion Camp (Madcamp), Week 2 · Summer 2025 · team of 2**

### Overview

I Can Speech helps users prepare for presentations and interviews. The user records a practice run in the browser,
speech-to-text turns it into a transcript, and an AI analysis report gives feedback.

<img src="/assets/img/projects/icanspeech-dashboard.jpg" class="img-fluid rounded z-depth-1" alt="I Can Speech dashboard">
<div class="caption">Dashboard with practice projects and scores.</div>

### Features

- **Presentation practice**: upload slides (PDF) and a script, then record a run
- **Interview practice**: answer the question of the day on video
- **AI report**: scores clarity, consistency, and confidence; flags filler words and repetition; reviews content, structure (introduction–body–conclusion), tone, and how well the message comes across
- **Progress tracking**: compares the number of practice runs with the user's goal

### Tech

Next.js · Whisper (STT) · Gemini API · MongoDB · AWS S3 · NextAuth · Prisma

### Links

- Code: [github.com/Minseong-Choi/ICanSpeech](https://github.com/Minseong-Choi/ICanSpeech)
