# WASEL · واصل

**An inclusive career and accessible-communication platform for Arabic and English speakers.**

Live demo: **https://wasel-61jl.onrender.com**

WASEL (واصل, "connect") is a web app that puts three things in one place: sign-language and caption-based communication, video meeting rooms with those accessibility tools built in, and a job feed plus CV/portfolio builder aimed at deaf and hard-of-hearing job seekers.

> **This repository is a showcase, not the source code.** See [About this repository](#about-this-repository).

## What the app does

Everything below is visible on the public pages of the live site.

### Communication studio: sign language to speech, speech to captions

- Hand tracking in the browser with a live hand-skeleton overlay; the site describes it as 21-point tracking.
- A 111-entry Egyptian Sign Language (ESL) lexicon, with an ArSL/ASL system selector, grouped into Arabic alphabet, pronouns and people, numbers and time, courtesy, daily and emergency, greetings, questions, meetings, freelance and clients, support, interview, career and technology.
- Recognised signs are written into a running text box that can be spoken aloud, with a signer confirmation step before anything is spoken.
- The reverse direction: live Arabic and English speech captions.
- A recognised sentence can be pushed into a live meeting room so the other participant reads it as text on their screen.

### Meeting rooms

- Create a room to get a room code (for example `wasel-a1b2c3`) and an invite link, or join with a code someone shared.
- Each joiner picks how they communicate: "I use sign language" (the camera tracks their hands, what they sign appears as text on the other screen and is spoken aloud there) or "I speak normally" (ordinary voice, no sign processing).
- Roles for freelancer, client or guest.
- Text captions and chat can be kept in meeting history only with explicit consent; audio and video are not recorded. Retention is set in days.

### Careers: live jobs and client projects

- A live job feed the site says refreshes every five minutes, aggregated from Remotive, Arbeitnow, Jobicy, Himalayas, WorkingNomads, Mostaql, Khamsat and Freelancer.
- A separate Client Requests board, plus direct links to Nafezly, Mostaql, Khamsat, LinkedIn, Freelancer, Fiverr and Indeed for the sources that block automated reading.
- Filters by specialization, source, work mode, type and level, a per-listing "Explain Match" action, and applications that open on the original site.

### Career builders

- A CV builder with ATS-ready templates (22 at the time of capture), live preview, and export to PDF, Word and HTML, plus import and profile auto-fill.
- Public portfolios (20 layouts), a timestamped sign-language video introduction studio, AI interview practice and a skill passport.

## Stack, as observed on the live site

- A single-page web app shipped as one hashed JS bundle and one CSS bundle (`/assets/index-*.js`, `/assets/index-*.css`).
- Tailwind CSS utility classes in the markup; Google Fonts (Amiri, DM Sans, JetBrains Mono, Playfair Display).
- Installable PWA: `manifest.webmanifest`, a service worker, an apple-touch-icon and an in-app install prompt for desktop and mobile.
- Bilingual Arabic (RTL) and English (LTR) interface, with a light/dark theme toggle and a reduced-motion switch.
- Camera and microphone features run in the browser; the app describes its meeting rooms as WebRTC rooms.
- Deployed on Render. The instance sleeps when idle, so the first visit after a quiet spell shows a "waking up the server" screen for roughly 30 to 60 seconds.

## Screenshots

All captured from the live site on 10 December 2026.

**Overview**

![WASEL home page](01-home.png)

**Communication studio: sign engine and ESL lexicon**

![Sign engine](02-sign-engine.png)

**Meeting rooms**

![Meeting rooms](03-meetings.png)

**Live jobs and client projects**

![Live jobs](04-live-jobs.png)

**CV builder**

![CV builder](05-cv-builder.png)

## About this repository

The source code for WASEL is not published here. This repository exists so the project can be seen: the live demo, screenshots and a description of what the app does. There is no build or install step, because there is no source in this repository.

Built by Eslam Faraj: [github.com/eslamfarag111](https://github.com/eslamfarag111)
