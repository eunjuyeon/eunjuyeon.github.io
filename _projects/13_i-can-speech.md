---
layout: page
title: I Can Speech
description: Presentation and interview practice with speech-to-text and AI feedback
img: assets/img/projects/card-ics-logo.jpg
importance: 4
category: development
permalink: /projects/i-can-speech/
---

**KAIST Immersion Camp (Madcamp) · Summer 2025 · 1-week project · team of 2**

### Overview

I Can Speech helps people prepare for presentations and interviews. The user records a practice run in the browser,
speech-to-text turns it into a transcript, and an AI report gives feedback on what to improve. *"I can speak, too!"*

### My role

- Came up with the idea and planned the whole service, from the practice flow and the AI feedback criteria to the "messages from the sea" feature
- Designed and developed the web app with my teammate

### How it works

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0">
  <div class="col-sm-6"><img src="/assets/img/projects/ics-login.jpg" class="img-fluid rounded" alt="Sign-in screen"></div>
  <div class="col-sm-6"><img src="/assets/img/projects/ics-projects.jpg" class="img-fluid rounded" alt="All projects"></div>
</div>
<div class="caption"><b>1. Sign in and see your projects.</b> Each practice project is a presentation or an interview, with its number of recordings and the last practice date.</div>

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0">
  <div class="col-sm-6"><img src="/assets/img/projects/ics-project-empty.jpg" class="img-fluid rounded" alt="A new presentation project"></div>
  <div class="col-sm-6"><img src="/assets/img/projects/ics-record.jpg" class="img-fluid rounded" alt="Presentation practice and recording"></div>
</div>
<div class="caption"><b>2. Practice a presentation.</b> Upload the slides (PDF), write a script to refer to, turn on the camera, and record.</div>

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-sm-6"><img src="/assets/img/projects/ics-report.jpg" class="img-fluid rounded" alt="AI analysis report: speech statistics, transcript, and feedback by category"></div></div>
<div class="caption"><b>3. Get an AI report.</b> The recording is transcribed with Whisper, and Gemini reviews the talk: word and sentence statistics, filler words and repetition, content, structure (introduction–body–conclusion), tone, and overall delivery.</div>

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-sm-6"><img src="/assets/img/projects/ics-sessions.jpg" class="img-fluid rounded" alt="Practice sessions and progress"></div></div>
<div class="caption"><b>4. Track progress.</b> Every practice run is saved, and progress is measured against the goal number of runs set when creating the project.</div>

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-sm-6"><img src="/assets/img/projects/ics-interview.jpg" class="img-fluid rounded" alt="Interview practice"></div></div>
<div class="caption"><b>5. Practice interviews.</b> A question of the day, with answer tips and a memo pad, and the same recording and feedback flow.</div>

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0">
  <div class="col-sm-6"><img src="/assets/img/projects/ics-bottles.jpg" class="img-fluid rounded" alt="Messages in bottles"></div>
  <div class="col-sm-6"><img src="/assets/img/projects/ics-message.jpg" class="img-fluid rounded" alt="Writing a new message"></div>
</div>
<div class="caption"><b>6. Messages from the sea.</b> Bottles float across the screen; click one to read an encouraging message, a speaking tip, or a quote left by other users, or write your own.</div>

The app also collects expert speech videos (such as TED talks) by category and difficulty, to learn from.

### Tech

Next.js · Whisper (STT) · Gemini API · MongoDB · AWS S3 · NextAuth · Prisma · react-pdf

### Links

- Code: [github.com/Minseong-Choi/ICanSpeech](https://github.com/Minseong-Choi/ICanSpeech)
