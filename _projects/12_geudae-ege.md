---
layout: page
title: ㄱㄷ에게
description: A retro-style anonymous messaging web app · SKYST Hackathon, 1st Place
img: assets/img/projects/card-gdege-landing.jpg
importance: 2
category: development
permalink: /projects/geudae-ege/
---

<style>
  .shots img { width: 100%; aspect-ratio: 9 / 19; object-fit: contain; background: #fff; }
</style>

**SKYST Hackathon · 2025 · overnight hackathon · 1st Place**

### Overview

ㄱㄷ에게 is a retro-style anonymous messaging web app that uses Korean initial consonants (초성).
The name itself is written that way: 그대에게 ("to you"), with 그대 reduced to its initials ㄱㄷ.
The interface is built around a phone and letter metaphor, with layouts for both mobile and desktop.

The idea: you write a letter to someone using only their initials (and optionally their university), without saying who you are.
Anyone who searches for those initials can find the letter, so the receiver is left wondering, *is this letter for me?*

### My role

- Led service planning and UI/UX design, including the feature list and development plan
- Came up with the **secret back side** idea (below)
- Developed the frontend

### How it works

Screenshots from running the frontend locally with sample letters.

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-01-landing.jpg" class="img-fluid rounded" alt="Landing screen with a flip phone"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-02-name.jpg" class="img-fluid rounded" alt="Entering a name on the flip phone"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-03-menu.jpg" class="img-fluid rounded" alt="Menu on the flip phone showing the initials"></div>
</div>
<div class="caption"><b>1. Sign in with your name.</b> The whole app is controlled from a retro flip phone at the bottom of the screen.
You type your full name, and the app keeps only its initial consonants (은주연 → ㅇㅈㅇ), so letters stay anonymous but still reach you.
The phone then offers two choices: go to your mailbox or write a letter.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-04-inbox.jpg" class="img-fluid rounded" alt="Mailbox with letters addressed to ㅇㅈㅇ"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-06-view.jpg" class="img-fluid rounded" alt="Viewing a single letter"></div>
</div>
<div class="caption"><b>2. Read letters addressed to your initials.</b> The mailbox lists every letter sent to your initials, on the paper the sender chose.
Each letter can be opened on its own page, shared with a link, or turned over to the back (see the secret-letter idea below).</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/gdege-05-post.jpg" class="img-fluid rounded" alt="Writing a letter"></div>
</div>
<div class="caption"><b>3. Write a letter.</b> Enter the receiver's initials, write your message, and pick one of six letter papers.
The sender is shown only by initials too.</div>

### Next steps

**A secret back side.** The sender can lock part of the letter, or their own initials, with a **4-digit PIN** that only the two of them would know,
such as a date that means something to both.
A reader who suspects the letter is for them tries the number they have in mind, and if it is right, the back of the letter opens with the fuller message.
The data model already includes fields for this (a hidden message and a PIN), and a limit on PIN attempts was planned,
but we ran out of time during the hackathon, so it is left as the next step.

### Tech

React · Vite · Redux Toolkit · React Router · Styled Components · Axios

### Links

- Code (frontend): [ToYou_frontend on GitHub](https://github.com/SunshineTunaKimbap/ToYou_frontend)
