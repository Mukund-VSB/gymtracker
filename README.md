# GymTracker

GymTracker is an offline-first single-page fitness tracking web app built with plain HTML, CSS, and JavaScript.

## Features

- Workout planning with weekday templates
- Monthly calendar with daily log access
- Auto-generated daily workout logs from templates
- Real-time analytics dashboard
- Notes system with autosave
- LocalStorage persistence

## Usage

1. Open `index.html` in your browser.
2. Use the `Workouts` screen to define weekday workout templates.
3. Use the `Calendar` screen to select a date and generate daily logs.
4. View analytics and notes on the `Home` screen.

## Files

- `index.html` - application entry point and UI

## Storage

Data is stored in browser `localStorage` under keys `workouts`, `dailyLogs`, and `notes`.
