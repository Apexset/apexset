# ApexSet — Bodybuilding & Hypertrophy Workout Tracker

**ApexSet** is a high-speed, offline-first hypertrophy workout logger built specifically for bodybuilding and equipment-specific strength tracking across Calgary's gym scene (**The Realm Fitness**, **King's Fitness**, **GoodLife Fitness**, **Evolve Strength**, and **Gold's Gym**).

## Key Features (V1 Prototype)

* **OEM Brand & Machine-Specific Tracking:** Separately tracks exact equipment brands (**Hammer Strength**, **Panatta**, **Atlantis**, **Nautilus**, **Prime**, **Arsenal**, **Max Pump**, **Gymleco**, **MedX**, **Cybex**, **Life Fitness**, plus Free Weights and Cables) with automatic carriage/bar weight deductions and per-side plate math.
* **Smart Gym-Fit Routine Adaptation:** Automatically adapts pre-built routines to match the verified hardware on your checked-in gym floor (e.g., swapping Panatta machines at *The Realm* for Life Fitness or Arsenal equivalents at *King's Fitness*) while keeping your personal weights, PRs, and seat settings synced globally across all gyms.
* **7 Iconic Bodybuilding Splits ("Up Next + GO"):** Pre-loaded with *Classic Push / Pull / Legs*, *The Arnold Split*, *5-Day Bro Split*, *Mass Monster Power-Pump*, *Mike Mentzer Heavy Duty HIT*, *Sam Sulek High-Volume Pump*, and *CBum Classic Physique*, plus a Spatial Muscle Bubble Builder for custom workouts.
* **Floor-Speed Logging Grid:** Custom numeric keypad, one-tap `-25%` Drop Sets, optional lengthened partials, `FAIL` / `RIR` tags, and silent workout duration tracking.
* **Dual-Tab Local Leaderboards:** Compete **City-Wide (Calgary)** or **Pure Gym** per OEM machine across `6–10` and `10–15` rep hypertrophy brackets and bodyweight classes.
* **100% Offline-First:** Saves all sessions, benchmarks, and machine setups directly to local device storage (`localStorage`) with zero network blockers.

## Live Demo & Mobile Install (PWA)

1. Open the GitHub Pages link on **Safari (iPhone)** or **Chrome (Android)**.
2. Tap **Share → Add to Home Screen** (iOS) or **Menu → Install App / Add to Home Screen** (Android) to run ApexSet full-screen like a native app.

## Project Files

* `index.html` — Complete, self-contained single-file web application (UI, state engine, OEM catalog, and local persistence).
* `ironlog_exercise_database.md` — Seed catalog of OEM machines, brand monogram badges, Calgary gym floor profiles, and bodybuilding splits.
* `ironlog_architecture.md` — Offline-first SQLite / Room database schema blueprint for native Android compilation.
