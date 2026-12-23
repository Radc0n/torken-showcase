<p align="center">
  <img src="assets/icon.png" width="96" alt="Torken app icon" />
</p>

<h1 align="center">Torken</h1>

<p align="center">
  An offline-first strength and hypertrophy workout tracker built for fast, one-handed logging between sets.
</p>

<p align="center">
  Torken, ağırlık ve hipertrofi antrenmanları için tasarlanmış, çevrimdışı öncelikli bir mobil takip uygulamasıdır. Program oluşturma, set ve ağırlık kaydetme, dinlenme süresi takibi ve haftalık ilerleme geçmişini sosyal akış veya dikkat dağıtan kalabalık olmadan tek bir odaklı arayüzde sunar. Tüm veriler önce yerel veritabanına anında yazılır, bağlantı olduğunda arka planda bulutla senkronize edilir.
</p>

> **Note:** This is a showcase repository containing documentation and screenshots only. The application source code is private.

## Screenshots

<p align="center">
  <img src="screenshots/01-active-workout.png" width="200" alt="Active workout rest timer and inline multi-week history" />
  <img src="screenshots/02-home.png" width="200" alt="Torken home screen with quick resume" />
  <img src="screenshots/03-programs.png" width="200" alt="Push, Pull, Legs programs overview" />
  <img src="screenshots/04-program-detail.png" width="200" alt="Program editor with drag-to-reorder and antagonist superset pairing" />
  <img src="screenshots/05-history.png" width="200" alt="Workout history and session detail sheet with total volume" />
</p>

## Features

- **Structured programs and antagonist supersets:** Build custom splits with drag-and-drop exercise ordering, inline set steppers, muscle-group labels, and A/B antagonist pairing that alternates sets round by round.
- **Active workout flow with inline history:** Automatically pre-fills the previous weight for the matching set number and displays horizontally scrollable multi-week history directly inside the active workout and rest screens.
- **Wall-clock rest timer:** One-tap customizable rest presets (default 90s / 120s / 150s in 15-second increments) plus custom durations, backed by absolute timestamps and OS-scheduled completion alerts.
- **Crash-safe session resumption:** Every phase change, draft weight/rep input, and rest deadline is saved locally to SQLite so an interrupted workout resumes at the exact set on relaunch.
- **Offline-first storage with cloud sync:** Instant local reads and writes with zero spinner delays in gyms with poor reception, paired with background bidirectional sync when connectivity returns.
- **Workout history and manual backfill:** Browse completed sessions with duration, set counts, calculated session tonnage, and per-exercise breakdowns, or log past workouts manually.
- **Searchable exercise library:** Manage personal exercises with muscle-group tags and create new movements inline without leaving the program editor.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | React Native `0.81.5`, React `19.1.0`, Expo SDK `54` (`~54.0.35`) |
| Routing & Language | Expo Router `6.0` (`~6.0.24`), TypeScript `5.9` |
| Local Database | `expo-sqlite` `16.0` (WAL mode, custom typed collection layer) |
| State & Validation | Zustand `5.0`, Zod `4.3` |
| Backend & Auth | Supabase JS `2.99`, `expo-secure-store` `15.0` |
| Motion & Gestures | `react-native-reanimated` `4.1`, `react-native-gesture-handler` `2.28`, `react-native-draggable-flatlist` `4.0` |
| Keyboard & Fonts | `react-native-keyboard-controller` `1.18`, Space Grotesk (`@expo-google-fonts/space-grotesk`) |
| Notifications & Monitoring | `expo-notifications` `0.32`, Sentry React Native `7.2` |

## How It Works

```mermaid
flowchart LR
  UI["Active Workout & Program UI"] --> State["Zustand Stores & Cursor Machine"]
  State --> DB["Local SQLite (WAL Mode)"]
  State --> Timer["Wall-Clock Rest Timer"]
  Timer --> OS["OS Alerts & Native Chronometer"]
  DB <--> Sync["Serialized Push / Pull Sync Queue"]
  Sync <--> Cloud["Remote PostgreSQL & Auth"]
```

### Local-First SQLite Layer and Serialized Sync

To keep native builds lightweight and avoid asynchronous SQLite race conditions, the app uses a small typed model and collection layer built directly over synchronous `expo-sqlite` in WAL mode with additive schema migrations. All mutations commit locally first and mark rows unsynced.

A serialized push-then-pull queue reconciles local rows with the remote database using client-assigned UUIDs and `updated_at` timestamps. Dirty local edits are never overwritten by stale pulls, discarded sessions stay suppressed across syncs, and duplicate join rows from overlapping syncs are automatically collapsed.

### Background-Accurate Rest Timer Without Interrupting Music

JavaScript timers drift or suspend when a phone locks between sets, and playing in-app audio claims audio focus and pauses gym music. Torken persists an absolute end timestamp (`endsAt`) instead of counting ticks, recalculates remaining time whenever the app returns to the foreground, and relies on OS-scheduled notifications for completion alerts (using an alarm audio channel on Android and a bundled notification sound on iOS) so background music keeps playing.

On Android, a custom Expo config plugin patches `expo-notifications` to reuse a single sticky notification tag and attach a native OS countdown chronometer, avoiding repeated notification spam while still displaying a live countdown on the lock screen.

### Antagonist Block State Machine and Crash Recovery

Paired exercises are compiled into single or A/B antagonist blocks driven by a pure cursor (`blockIndex`, `round`, `side`) that alternates rounds cleanly even when the two movements have different set counts. Each phase transition, draft load, and rest deadline is serialized into the active session's SQLite progress column, allowing the app to recover the exact exercise, set number, and running rest timer after a force-quit or OS memory kill.

## Development

- **Started:** 3 July 2025
- **Platforms:** Android, iOS
- **Status:** In active development, not publicly released yet

---

© 2026 Alp. All rights reserved.
