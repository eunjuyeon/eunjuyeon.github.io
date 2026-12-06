---
layout: page
title: GazeADHD
description: "[In progress] Can eye-tracking data predict attention lapses in children with ADHD? A Nextflow ML pipeline"
importance: 4
category: research
permalink: /projects/gazeadhd/
---

**Health Innovation Lab, Hertie Institute for AI in Brain Health, University of Tübingen · Winter 2026/27 · interdisciplinary team project**

> **🚧 In progress.** This page describes work so far and will be updated as the project develops.

### Overview

The Health Innovation Lab brings together medical and computer science students at the University of Tübingen,
supervised by course instructors and tutors. Our team includes a medical student.

The team is building a reproducible machine learning pipeline in **Nextflow** on pupil and gaze-tracking data recorded while children
(with ADHD on and off medication, and controls) perform a cognitive task.
The current question is whether eye data recorded just **before** a trial can predict an upcoming **attention lapse**,
the kind of signal smart glasses could one day use in real time.

### My role

- Wrote the **model tuning** stage (logistic regression with grid search), and caught that the data had more sessions than children,
  so splits must be grouped **by child** to avoid leakage between training and test data
- Worked on the **lapse label design** and checked what the labels actually capture, including shuffle tests of whether slow responses cluster in time
  (apparent clustering turned out to be a practice effect)
- Tested per-child feature normalization and reaction-time-based labels. So far, eye data before a trial adds little over behavioural baselines,
  which we are treating as an informative negative result
- Next directions under discussion: **detecting** lapses from eye data during a trial, and session-level questions such as medication status

### Tech

Nextflow · Python · scikit-learn

### Links

- Code: [github.com/LauraFahrer/wearables](https://github.com/LauraFahrer/wearables) (team repository)
