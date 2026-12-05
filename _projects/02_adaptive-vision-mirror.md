---
layout: page
title: Adaptive Vision Mirror
description: A smart mirror for users with low vision, controlled by hand, gaze, and pinch gestures
importance: 2
category: research
permalink: /projects/adaptive-vision-mirror/
---

**HCI course team project, Korea University · 2026 · team of 3**

### Overview

Adaptive Vision Mirror is a smart mirror for people with low vision. It follows where the user is looking or pointing
and magnifies that part of the mirror image, so the user can see details of their own face without leaning in.

### My role: Vision AI

- **Hand tracking** with MediaPipe Hand Landmarker, smoothed with a moving-average filter for a stable magnifier position
- **Face tracking** with Lerp smoothing of the face bounding box, which fixed distortion and blank regions in the zoomed view
- **Gaze tracking** with EyeGestures, using two smoothing windows (fast for on-screen feedback, slow with a dead zone for the magnifier) plus saved calibration
- **Pinch-to-zoom**: zoom level from the distance between thumb and index fingertips, with a dead zone to ignore hand tremor
- Designed the trackers as separate modules that return structured data to the UI module

### Tech

Python · MediaPipe · EyeGestures · OpenCV

### Links

- Code: [github.com/eunjuyeon/AdaptiveVisionMirror](https://github.com/eunjuyeon/AdaptiveVisionMirror)
