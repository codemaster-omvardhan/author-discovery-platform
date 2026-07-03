# Author Discovery Platform

A mobile-first author discovery app, built from the attached architecture spec.
Two parts: an **Express/Node API** (`/backend`) and a **React Native (Expo) app** (`/mobile`).

This is a working MVP slice of the full spec — the reader-facing product surface
(discovery feed, author profiles, follow graph, search, notifications) plus the
"Master Stroke" sponsored-content engine and a simulated tiered cache, all running
on real, runnable code. It is **not** the Java/Spring/Kafka/Spark production stack
described in the spec — that's a multi-engineer, multi-month build. This is the
fastest path to something you can actually run, test, and show people today.

## What's implemented

**Backend** (`/backend`, Node + Express, JSON file store via `lowdb`)
- Reader auth (simple email-based login, demo account pre-seeded)
- Author profiles, follow/unfollow (implements the `(author_id, reader_id)`
  composite-index semantics from the ER diagram)
- Discovery feed: merges "Following" content with a simple genre-match
  recommender (stand-in for the Spark/collaborative-filtering engine)
- **Master Stroke ad engine**: campaign creation, eligibility matching against
  reader genre preferences, top-slot injection into the feed
- Simulated **L1/L2 tiered cache** (per-reader feed cache + global ad-config
  cache) with TTLs and a live hit-ratio / effective-latency calculation,
  matching the formula in section 5 of the spec
- Search (substring match — stand-in for Elasticsearch)
- Notifications, analytics event ingestion

**Mobile app** (`/mobile`, React Native + Expo)
- Editorial/bookish design system — paper-light palette, serif titles, a
  recurring "library spine" card motif color-coded by genre
- Discovery feed (infinite-scroll-ready list, sponsored-card injection,
  pull-to-refresh)
- Author profile with follow/unfollow
- Book detail screen with simulated audio-hook playback (progress bar,
  play/pause) and 5-minute text summary
- Search with genre filter chips + live author/book search
- Library (followed authors) tab
- Notifications screen
- Talks to the backend over plain HTTP/JSON — no native modules requiring
  config beyond what's already wired up

## Running it

### 1. Backend

```bash
cd backend
npm install
npm run seed     # populates data/db.json with sample authors/books/readers
npm start        # http://localhost:4000
```

Health check: `curl http://localhost:4000/health`

### 2. Mobile app

```bash
cd mobile
npm install
npx expo start
```

Then either:
- Press `w` to run in a browser (uses `localhost:4000` directly — easiest way
  to verify everything works)
- Scan the QR code with **Expo Go** on your phone, or press `a`/`i` for an
  emulator/simulator

**Important — connecting to the backend from a real device:** `localhost`
only resolves to "this device" — your phone is not the same device as your
laptop running the backend. Open `mobile/src/api/client.js` and replace the
default URL with your computer's LAN IP, e.g.:

```js
const DEV_HOST = Platform.select({
  android: 'http://10.0.2.2:4000',       // Android emulator only
  default: 'http://192.168.1.42:4000',   // <- your machine's LAN IP, for physical devices and iOS simulator
});
```

(Android *emulators* — not physical devices — should keep `10.0.2.2`, which is
the emulator's alias for the host machine.)

## Project structure

```
backend/
  src/
    db/            lowdb connection + seed script
    routes/         auth, authors, feed, books, search, notifications, campaigns
    services/cache.js   simulated Redis L1/L2 tiered cache
    index.js        Express app entry point

mobile/
  src/
    api/            fetch client + endpoint functions
    components/      Avatar, BookCard (the genre-spine card), loading/error states
    context/         ReaderContext (current logged-in reader)
    navigation/      tab + stack navigator wiring
    screens/         Discover, Search, Library, AuthorProfile, BookDetail, Notifications, Onboarding
    theme/           design tokens (colors, type, spacing)
    utils/           lightweight relative-time formatter
  App.js
```

## Known simplifications (so nothing here surprises you later)

- **Data store**: JSON file via `lowdb`, not PostgreSQL/MongoDB/Elasticsearch.
  Swapping in real databases means rewriting `backend/src/db` and the queries
  in each route — the route/service boundary is already set up to make that
  a contained change.
- **Cache**: in-process `Map`-based simulation of Redis, not real Redis.
  Good enough to demo the hit-ratio/latency model from the spec; won't survive
  a server restart or scale across multiple backend instances.
- **Auth**: no passwords, sessions, or tokens — email-based identify-or-create.
  Fine for a demo, not for production.
- **Audio hooks**: the player UI is real and functional, but there's no actual
  audio file behind it (sample data has no audio asset) — progress is simulated
  on a timer so you can see/test the UX. Wiring real playback means dropping
  audio files into the backend and pointing `expo-av` at real URLs.
- **Push notifications**: in-app notification list only — no real Firebase
  Cloud Messaging integration, so nothing arrives when the app is closed.
- **Search**: substring matching, not real full-text/typo-tolerant search.

## Suggested next steps, roughly in order of leverage

1. Swap `lowdb` for Postgres (Authors/Readers/Followers/Campaigns — relational,
   matches the ER diagram exactly) — this is the highest-leverage change since
   everything else depends on it.
2. Add real auth (sessions or JWT).
3. Wire `expo-av` to real audio files once you have them.
4. Add FCM for real push notifications.
5. Move feed ranking from genre-match to a real collaborative-filtering job
   (the spec's Spark layer) once you have enough interaction data to train on.
