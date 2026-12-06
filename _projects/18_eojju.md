---
layout: page
title: Eojju (어쭈)
description: A betting app for friends, where your pet dragon grows with every win
img: assets/img/projects/card-eojju-dragon.jpg
importance: 5
category: development
permalink: /projects/eojju/
---

<style>
  .shots img { width: 100%; aspect-ratio: 9 / 19; object-fit: contain; background: #fff; }
</style>

**KAIST Immersion Camp (Madcamp) · Summer 2025 · 1-week project · team of 2**

### Overview

*"Eojju, are you sure about that? Don't just talk — bet on it!"*
Eojju (Korean slang for "Oh, really?") is a mobile app for friendly bets between friends.
You hang a prize on the nail, and once it is up, there is no backing out.

### My role

- Came up with the idea and planned the service together with my teammate (team of 2)
- Developed the **frontend**

### How it works

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-home.jpg" class="img-fluid rounded" alt="Home screen with an egg"></div>
  <div class="col-12 col-sm-6 mb-3 d-flex align-items-center"><img src="/assets/img/projects/eojju-pets.jpg" class="img-fluid rounded" style="aspect-ratio:auto" alt="Pet growth stages: egg, baby dragon, dragon, final form"></div>
</div>
<div class="caption"><b>1. Home and your pet.</b> Each user raises a pet that starts as an egg. It hatches after the first win, evolves after 5 wins, and reaches its final form after 10 wins.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-horoscope.jpg" class="img-fluid rounded" alt="Today's horoscope"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-mypage.jpg" class="img-fluid rounded" alt="My page with win rate"></div>
</div>
<div class="caption"><b>2. Today's horoscope and my page.</b> A zodiac fortune that changes every day adds a little tension before a contest, and my page shows each user's win rate.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-new-bet.jpg" class="img-fluid rounded" alt="New bet form"></div>
</div>
<div class="caption"><b>3. Start a new bet.</b> Enter the bet's name, what it is about, who is playing, a deadline, and what is at stake. Type the prize and the app finds a picture of it automatically.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-records.jpg" class="img-fluid rounded" alt="Ongoing bets"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-records-done.jpg" class="img-fluid rounded" alt="Records with a win and a finished bet"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-choose-winner.jpg" class="img-fluid rounded" alt="Choosing the winner"></div>
</div>
<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-win.jpg" class="img-fluid rounded" alt="YOU WIN screen"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-lose.jpg" class="img-fluid rounded" alt="YOU LOSE screen"></div>
</div>
<div class="caption"><b>4. Records and results.</b> The records page lists ongoing bets and past results. When a bet ends, you choose the winner: the winner sees <i>YOU WIN!</i> with a button to ask for the prize, and the loser sees <i>YOU LOSE…</i> with a button to send it as a KakaoTalk gift.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-draw-setup.jpg" class="img-fluid rounded" alt="Draw setup"></div>
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-draw-result.jpg" class="img-fluid rounded" alt="Draw result"></div>
</div>
<div class="caption"><b>5. Draw.</b> For 1 to 6 players, enter names in order and open the treasure chest to decide the order by luck.</div>

<div class="row mt-3 justify-content-center shots" style="margin-left:0;margin-right:0">
  <div class="col-6 col-sm-3 mb-3"><img src="/assets/img/projects/eojju-ranking.jpg" class="img-fluid rounded" alt="Friend ranking"></div>
</div>
<div class="caption"><b>6. Ranking.</b> Compare win records with all users or only with friends.</div>

### Next steps

- **Trust score.** If someone loses a bet but never hands over the prize, their trust score drops, and this is reflected in their ranking.
- **KakaoPay and Instagram story.** Under *New bet → What's at stake?*, let people bet money (KakaoPay) or their pride (an Instagram story),
  not only a KakaoTalk gift.

### Tech

React Native · Expo · TypeScript

### Links

- Code (frontend): [github.com/O-zoo/front-repository](https://github.com/O-zoo/front-repository)
