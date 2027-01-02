# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Anyone wanting a quick trivia quiz in a browser, on desktop or mobile, playing either a customizable regular game or today's daily question.

## Product Purpose

A browser-based trivia game that fetches questions from the Open Trivia Database (opentdb.com), with regular mode (customizable count, difficulty, category) and daily trivia mode (one question per day), local high scores, streak tracking, 50/50 hints, keyboard navigation, dark/light theme, and score sharing.

## Positioning

No accounts, no install, no ads: open the page and play immediately, with a fresh daily question every midnight Pacific.

## Operating Context

Desktop and mobile browsers, typically short sessions (a few minutes), on variable network; must work over HTTPS with the opentdb.com API and fall back gracefully when opened as file:// (API blocked).

## Capabilities and Constraints

- Static HTML/CSS/JS (no build step), hosted as a GitHub Pages-style static site
- Modules: utils, audio, settings, share, game, daily-trivia, script (main)
- Game state and high scores persisted in localStorage
- Requires internet for question fetching; local-only play not supported
- Keyboard navigation (arrow keys, number keys 1-4, Enter, Space, Escape) plus click/touch
- Dark and light themes persisted in localStorage
- Accessibility: ARIA roles/labels, focus trapping on dialogs, prefers-reduced-motion support
- 50/50 hint removes two wrong answers once per question
- Streak and max-streak tracking, confetti on perfect score

## Brand Commitments

Name: Trivia Challenge / Web Trivia Game. Voice: friendly, direct, game-focused. No existing visual identity beyond the incumbent CSS (gradient background, Poppins font, Font Awesome icons).

## Evidence on Hand

- Incumbent visual implementation in index.html, styles.css, game.js, script.js, and sibling modules
- Screenshot asset: assets/gameplay.png

## Product Principles

- Play immediately: no registration, no onboarding, minimal chrome before the first question
- Task first: scanability, clear states, and fast controls over decorative effects
- Graceful degradation: works offline for UI, degrades cleanly when the API is unreachable
- Accessible by default: keyboard operable, screen-reader labeled, motion-respecting

## Accessibility & Inclusion

Keyboard navigation, ARIA labels/roles, focus trapping on modals, reduced-motion support, high-contrast correct/incorrect states (color + icon-free text).
