# Ta5mena (Top 10)

A real-time online multiplayer party game built with Vanilla JavaScript, HTML5, CSS3, and Firebase Realtime Database.

## Live Demo
Play online: [https://omarikoz.github.io/Ta5mena/](https://omarikoz.github.io/Ta5mena/)

## Overview
Ta5mena is a turn-based guessing game where players rank their Top 10 favorites in a chosen category (Singers, Footballers, Actors, Football Clubs, Countries, Series, Movies, Foods, or a Custom Topic) from #1 (1 point) to #10 (10 points). Opponents take turns guessing entries on each other's lists to score points. A local Pass & Play mode supports 2 to 10 players on one device.

## Features
- **Real-Time Multiplayer**: Instant synchronization via Firebase Realtime Database with zero Node.js server required.
- **3-Layer Verification Engine**:
  1. Exact Normalized Matching (strips prefixes, punctuation, and normalizes Arabic diacritics).
  2. Fuzzy Levenshtein Matching for typos.
  3. Live Target Confirmation Popup fallback when spellings differ.
- **Hybrid Autocomplete**: Preloaded database of Egyptian, Arab, and International stars with dual-script English and Arabic search plus full free-text fallback.
- **Strict Anti-Vibe UI**: Flat, high-contrast Swiss-grid dark theme with sharp 4px corners and zero emojis.
- **Mobile-First**: Optimized for mobile browsers (`100dvh`, no auto-zoom on inputs).

## Firebase Setup
Online multiplayer requires Firebase Anonymous Authentication and the Realtime Database. Add `omarikoz.github.io` to Firebase Authentication's Authorized Domains, enable Anonymous sign-in, and publish `database.rules.json` from the Firebase console or with the Firebase CLI. The Google Cloud browser API key should be restricted to the GitHub Pages origin and any local development origin in use. These baseline rules block unauthenticated access but do not enforce room membership or host-only writes; authoritative anti-cheat and per-room privacy require server-side authorization.

## Local Development
Run a local static server inside this directory:
```bash
python3 -m http.server 8080
```
Open [http://localhost:8080](http://localhost:8080) in your browser.
