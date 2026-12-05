---
layout: page
title: Eojju (어쭈)
description: A betting app for friends, where your pet dragon grows with every win
img: assets/img/projects/card-eojju-dragon.jpg
importance: 5
category: development
permalink: /projects/eojju/
---

**KAIST Immersion Camp (Madcamp), Week 3 · Summer 2025 · team of 2**

### Overview

*"Eojju, are you sure about that? Don't just talk — bet on it!"*
Eojju (Korean slang for "Oh, really?") is a mobile app for friendly bets between friends.
You hang a prize on the nail, and once it is up, there is no backing out.

### My role

- Came up with the idea and planned the service together with my teammate (team of 2)
- Developed the **frontend**

### How it works

**1. Home and your pet.** Each user raises a pet that starts as an egg.
It hatches after the first win, evolves after 5 wins, and reaches its final form after 10 wins.

<div class="row mt-3">
  <div class="col-sm"><img src="/assets/img/projects/eojju-home.jpg" class="img-fluid rounded z-depth-1" alt="Home screen with an egg"></div>
  <div class="col-sm"><img src="/assets/img/projects/eojju-pets.jpg" class="img-fluid rounded z-depth-1" alt="Pet growth stages: egg, baby dragon, dragon, final form"></div>
</div>
<div class="caption">Home screen, and the pet growth stages (egg → 1 win → 5 wins → 10 wins).</div>

**2. Today's horoscope.** A zodiac fortune that changes every day adds a little tension before a contest.

**3. Start a new bet.** Enter the bet's name, what it is about, who is playing, a deadline, and what is at stake.
Type the prize and the app finds a picture of it automatically.

**4. Records.** See ongoing bets and past results. When a bet ends, choose the winner: the winner sees *YOU WIN!*,
the loser sees *YOU LOSE…* and a button to send the prize as a KakaoTalk gift.

**5. Draw.** For 1 to 6 players, open treasure chests to decide the order by luck.

<img src="/assets/img/projects/eojju-draw.jpg" class="img-fluid rounded z-depth-1" width="260" alt="Draw setup screen">
<div class="caption">Draw: choose the number of players and enter their names.</div>

**6. Ranking.** Compare win records with friends.

### Ideas for next steps

- A trust score that lowers the ranking of people who lose a bet but never hand over the prize
- More things to bet: money via KakaoPay, or pride via an Instagram story

### Tech

React Native · Expo · TypeScript

### Links

- Code (frontend): [github.com/O-zoo/front-repository](https://github.com/O-zoo/front-repository)
