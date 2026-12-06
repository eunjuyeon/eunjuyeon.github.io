---
layout: page
title: Adaptive Vision Mirror
description: A hands-free smart mirror that magnifies what you look at, controlled by gaze, hand gestures, and voice
img: assets/img/projects/card-avm-architecture.jpg
importance: 2
category: research
permalink: /projects/adaptive-vision-mirror/
---

**HCI course team project, Korea University · Spring 2026 · team of 3**

### Overview

People with refractive errors (myopia, astigmatism, presbyopia) often take off their glasses for grooming, such as shaving or makeup, and then cannot see their face clearly.
Conventional mirrors give no vision support, magnifying glasses distort and need a free hand, and smartphone camera apps need hand use and an awkward setup.
Adaptive Vision Mirror is a smart mirror with a real-time picture-in-picture (PIP) magnifier that the user steers with **gaze, hand gestures, or voice**, so their hands stay on the task.

### My role

I was responsible for the Vision AI part of the system.

- **Hand tracking** with MediaPipe (21 landmarks), smoothed with a moving-average filter so the magnifier follows the hand steadily
- **Face region tracking** with Lerp smoothing of the face bounding box, which fixed distortion and blank regions in the zoomed view
- **Gaze tracking** with EyeGestures v3, using two smoothing windows and a dead zone to reduce jitter, plus per-user calibration that can be saved and loaded
- **Pinch-to-zoom** (1×–5×) from the distance between thumb and index fingertips, with a dead zone to ignore hand tremor
- Designed the trackers as separate modules that pass structured data to the UI

### Needsfinding

Semi-structured interviews with five people who groom without corrective lenses led to three design insights:

1. **Moving closer does not help**: leaning in reduces arm space and adds shadow and strain without improving clarity → digital magnification
2. **Blind spots** (under the chin, jawline, sides of the ears) force users to pick up a second mirror → a magnifier that follows the user's gaze
3. **Both hands are busy** during grooming → hands-free voice commands (12 command types in Korean and English)

### System

Built in Python / PyQt5 with three concurrent threads: a UI thread, a **vision thread** (camera at 30 fps, MediaPipe, OpenCV, EyeGestures), and a voice thread (SpeechRecognition).

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0"><div class="col-12"><img src="/assets/img/projects/avm-architecture.jpg" class="img-fluid rounded" alt="Adaptive Vision Mirror system architecture"></div></div>
<div class="caption">Development workflow and system architecture (figure from the team's final report).</div>

### User study

Five participants (ages 21–55, with myopia, presbyopia, or post-LASIK vision) completed three grooming tasks using hand, gaze, and voice control, with a think-aloud protocol,
SUS- and UEQ-based questionnaires, and a debrief interview.

- **SUS 69.0 / 100** (average threshold 68), with individual scores from 55 to 85
- **UEQ**: highest in Stimulation (4.8) and Novelty (4.6); lowest in Perspicuity (2.8), meaning the system was hard to learn without guidance
- All five participants adapted to **gaze tracking** without training and described it as natural. One participant spontaneously used the mouth-zoom mode to remove a food particle.
- Voice commands often needed several attempts, and four participants said the image felt "like a webcam, not a mirror." The main lesson: in assistive UI, users need to see **why** a command failed, not only that it failed.

<div class="row mt-3 justify-content-center" style="margin-left:0;margin-right:0">
  <div class="col-sm"><img src="/assets/img/projects/avm-sus.jpg" class="img-fluid rounded" alt="SUS scores per participant"></div>
  <div class="col-sm"><img src="/assets/img/projects/avm-ueq.jpg" class="img-fluid rounded" alt="UEQ scores per dimension"></div>
</div>
<div class="caption">SUS score per participant (left) and UEQ-based scores per dimension (right).</div>

### Tech

Python · PyQt5 · MediaPipe · EyeGestures · OpenCV · SpeechRecognition · Figma

### Links

- Code: [github.com/eunjuyeon/AdaptiveVisionMirror](https://github.com/eunjuyeon/AdaptiveVisionMirror)
