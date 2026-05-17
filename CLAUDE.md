# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file Pomodoro timer (`pomodoro.html`) — no build, no dependencies. Open directly in any browser.

## Architecture

All code is inline in `pomodoro.html`:

- **CSS variables** (`:root` in `<style>`) control the theme — change `--accent`, `--bg-start`, `--bg-end`, etc. to recolor
- **`MODES` object** in `<script>` defines work/break/longbreak durations and per-mode ring colors
- Timer driven by `setInterval` ticking every second; SVG circle `stroke-dashoffset` for the countdown ring
- Notifications use Web Notification + Web Audio API (no external audio files)
- Settings (work/break durations) persisted via `localStorage` keys `pomodoro-work` / `pomodoro-break`

## Related

Remote: `git@github.com:2112678114-blip/pomodoro.git`
