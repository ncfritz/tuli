# Tuli on Fire TV: phased implementation plan

Tuli is an Audiobookshelf (ABS) client for the TV. It runs on Fire OS
(first target: the Fire TV Cube, 3rd generation) and browses an ABS
library the way ABS itself does: home shelves, series in order, authors,
collections, search. It plays a book with ABS as the only source of truth
for progress, so a book started on the TV picks up in SoundLeaf or any
other ABS client, and the other way round. It is meant for anyone running
ABS on their own network, not only Neil's.

Tuli is React Native in TypeScript. It targets Fire OS now and is laid out
so a Vega OS app can be added later without a rewrite: React Native 0.83
(the version Vega OS 2.0 ships), the ABS client, the sync engine and the
screens in shared packages, and the platform pieces (the audio player,
secure storage, certificate trust) behind small adapters. Each phase ends
in a build that installs on the Cube and a sign-off against
[signoff.md](signoff.md).

Design: canvas https://claude.ai/artifact/Su4g62bfa4vWDQ3ec8LgvS (Home, Book detail, Player, Who's listening?, Trust this CA, Series detail, Themes, Your listening, Listening sessions, Year in listening; the rail, cover and backdrop components).

| Phase | Delivers                                                                                              | Depends on | Sign-off flows |
| ----- | ----------------------------------------------------------------------------------------------------- | ---------- | -------------- |
| 0     | ADR 0001; the pnpm monorepo; `apps/firetv` booting on the Cube; theme, focus primitives, tooling      | —          | T0             |
| 1     | Connect: servers, custom CAs, sign-in, several users and the user picker                              | 0          | T1             |
| 2     | Browse: the rail, Home shelves, Library, Series, Authors, Collections, Search, Book detail             | 1          | T2             |
| 3     | Playback: play sessions synced to ABS, the player, chapters, speed, sleep, remote keys, background    | 2          | T3             |
| 4     | TV polish: the ambient now-playing screen, bookmarks, settings, VoiceView, budgets, release builds    | 3          | T4             |
| 5     | Listening stats: your listening, listening sessions, year in listening                                | 2, 3       | T5             |
| Later | A Vega OS app; podcasts; downloads; editing collections and playlists; a PIN a user                    |            |                |

Phase 3's first step (the player adapter on the Cube) is the risky one:
run it as a spike during phase 0 if anything about `@rntp/player` on
Fire OS looks doubtful.

## Decisions

From Neil, 2026-12-24:

- **A TV app, not a Plex integration.** Tuli talks to ABS directly; Plex
  is out of the picture. The Go `absplex` tool in `plex-audiobookshelf`
  is not carried over.
- **Fire OS first, Vega later.** The Cube runs Fire OS and installs APKs;
  Vega OS devices take apps only from the Amazon Appstore. React Native
  keeps a Vega app open without a second codebase.
- **ABS is the source of truth.** Progress, finished state, bookmarks and
  series all live in ABS. Tuli keeps nothing about a book that ABS
  doesn't, beyond a cache.
- **Several users.** Several ABS users (and servers) on one TV, chosen on
  a "Who's listening?" screen.
- **Custom CAs.** Servers on a personal network often use a private CA.
  Tuli lets the user trust one in the app; it is not baked in at build
  time.
- **Minerva project `TULI`**, in Software, outside the Olympus product.

From Neil, later on 2026-12-24, after the first screens:

- **Frosted glass over abstract backdrops.** Panels, the rail, buttons and
  the now-playing strip are translucent white glass with a blur. Behind
  them sits one subtle abstract backdrop (soft colour fields, faint contour
  lines, grain) in a few layouts. **Colour themes** recolour the backdrop
  and set the accent: Ember, Tide, Moss and Dusk to start, chosen per
  profile. The accent marks what is active; focus stays a white ring.
- **Listening stats** move from Later into the plan as phase 5, built only
  on what ABS already records, so they cover every device.

## Where the code goes

| Path                 | What                                                                                                  |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| `apps/firetv/`       | The Fire OS app: react-native-tvos 0.83, `android/`, the platform adapters, `index.js`                |
| `packages/abs/`      | The typed ABS client: auth, libraries, items, series, authors, collections, search, sessions          |
| `packages/core/`     | The play-session sync engine, chapter maths, sleep timer, the `Player`, `SecureStore` and `Trust` interfaces |
| `packages/ui/`       | Theme, focus primitives (rail, shelf, grid, focusable card) and the shared screens                    |
| `docs/decisions/`    | ADRs                                                                                                  |
| `docs/plans/fire-tv/`| This plan and its sign-off                                                                            |
| `scripts/`           | `build-apk`, `install-cube` (adb over the network), `logs`                                            |

Package name and Android application ID: `net.ncfritz.tuli`. Minimum
Fire OS 7 (Android 9, API 28).

## Phase 0 — Foundation

1. **ADR 0001: Tuli's stack.** React Native 0.83 through react-native-tvos,
   the New Architecture with bridgeless (required by 0.83 and by
   `@rntp/player`), pnpm workspaces with `node-linker=hoisted` for
   Metro, TypeScript strict, Vitest for the packages and Jest for the app.
   It records why Fire OS first and how a Vega app would slot in (a second
   app beside `apps/firetv` using the same packages, with a Vega `Player`
   on `@amazon-devices/react-native-w3cmedia`). It records that
   `@rntp/player` v5 is free for personal use and needs a commercial
   licence otherwise, and that the `Player` interface keeps it replaceable.
2. **The monorepo.** Root `package.json`, `pnpm-workspace.yaml` with a
   catalog for shared versions, `tsconfig.base.json`, ESLint and Prettier,
   and `pnpm check` running typecheck, lint and tests across the
   workspace. Internal packages use `workspace:*`.
3. **Scaffold `apps/firetv`** from the react-native-tvos 0.83 template:
   Android only, the leanback launcher intent and banner, Hermes, and a
   placeholder screen proving focus moves with the D-pad. `scripts/build-apk`
   makes a debug APK; `scripts/install-cube` installs it over
   `adb connect <cube-ip>:5555` and starts it.
4. **Packages in place.** `packages/abs`, `packages/core`, `packages/ui`
   exist with their builds and a first test each, and the app imports from
   all three.
5. **Theme and focus primitives.** Tokens sized for 10 feet (type scale,
   spacing, focus ring, safe area of 5% each side at 1080p); the glass
   surface (fill, border, blur); the `Backdrop` (colour fields, contour
   lines, grain, three layouts) and the four themes, each a base colour,
   four field colours and an accent, switchable at run time. Check the blur
   costs nothing noticeable on the Cube, with a plain translucent fallback
   if it does;
   `Focusable`, `Rail`, `Shelf` (horizontal, remembers its focused card)
   and `Grid` (virtualised, with D-pad paging). A gallery screen in debug
   builds shows each one.

## Phase 1 — Connect

1. **The ABS client's auth.** `GET /status` to identify a server and its
   version; `POST /login` with username and password; API keys (ABS 2.26
   and later) as a Bearer token; access and refresh tokens where the
   server issues them, refreshed before expiry and on a 401 once.
   Tests against recorded responses for an old and a current server.
2. **Server setup screen.** Enter a URL with the on-screen keyboard
   (`http://` or `https://`, a port, an optional path), test it, and show
   the server's name and version. Plain `http://` on the LAN is allowed
   (cleartext permitted in the network security config) with a note that
   it is unencrypted.
3. **Custom CAs.** When a server's certificate isn't trusted, Tuli shows
   the chain's root: subject, issuer, validity and SHA-256 fingerprint,
   and offers **Trust this CA**. A second path, **Load a CA from a URL**,
   fetches a PEM (for example from the CA's own web page) and shows the
   same details first. Trusted CAs are stored per app, listed in Settings
   and removable. A native `Trust` module adds them to a trust manager
   alongside the system roots and installs it for React Native's OkHttp
   client (`OkHttpClientProvider`), image loading, and the player's HTTP
   data source, so API calls, covers and audio all trust the same CAs.
   Tests: fingerprint and PEM parsing in `core`; the native module by the
   sign-off.
4. **Sign in.** Username and password, or **Use an API key**. The token
   goes in Android's encrypted storage through the `SecureStore` adapter,
   never in plain storage or logs.
5. **Several users.** Each sign-in adds a **profile**: server, user, token.
   "Who's listening?" shows every profile as an avatar tile (the ABS
   user's name and its server when there are several servers) with **Add
   someone**. The last profile is remembered and opened at launch, with
   **Switch user** on the rail. Removing a profile signs it out and forgets
   its token.
6. **Library choice.** A user with more than one book library picks one;
   podcast libraries are hidden in this plan. The choice is remembered per
   profile.

## Phase 2 — Browse

1. **The ABS client's reads.** Personalized shelves
   (`/api/libraries/:id/personalized`), items with sort, filter and paging,
   an item expanded with chapters and progress, series with their books in
   sequence, authors, collections, search, and cover URLs at a requested
   width. Types for each, and tests against recorded responses.
2. **The rail and shell.** A left rail that collapses to icons: Home,
   Library, Series, Authors, Collections, Stats, Search, then Settings and
   the profile's avatar. Stats opens a placeholder until phase 5. Back from a top-level screen focuses the rail; Back
   from the rail asks before leaving the app.
3. **Home.** ABS's own shelves in its order: Continue Listening (with
   progress bars), Continue Series, Recently Added, Listen Again,
   Discover. A focused card shows its title, author and time left in a
   header band.
4. **Library.** A cover grid with sort (title, author, added, published,
   duration, progress) and filters (genre, narrator, progress: not started,
   in progress, finished). Remembers its scroll and focus when coming back
   from a book.
5. **Series.** A grid of series with stacked covers and "3 of 9 finished";
   **Series detail** lists the books in sequence order with each one's
   progress, and a **Continue** button that picks the in-progress book, or
   else the first unfinished one.
6. **Authors and Collections.** An author grid with photos; **Author
   detail** with a short bio, their series and their books. A collections
   grid; **Collection detail** in its own order.
7. **Search.** The on-screen keyboard on the left, results on the right
   in rows: books, series, authors, narrators. Results arrive as you type,
   debounced.
8. **Book detail.** A large cover, title, series and number, author,
   narrator, duration, time left, published year, genres, the
   description, and the chapter list. Actions: **Resume** (or **Play**),
   **Start over**, **Mark finished** / **Mark not finished**, and the
   next book in its series.
9. **Covers.** Requested at the size shown, cached on disk, with a
   placeholder that keeps the grid steady while they load.

## Phase 3 — Playback

1. **The `Player` adapter on Fire OS.** `@rntp/player` behind
   `core`'s `Player` interface: load a track with auth headers, play,
   pause, seek, rate, position, and state events. Background playback
   through its Media3 service, a media notification and session so the
   remote's play/pause, rewind and fast-forward work anywhere. Proved on
   the Cube with a 30-hour m4b: seeking near the end is quick.
2. **Play sessions.** `POST /api/items/:id/play` opens a session with
   Tuli's device info; the engine in `core` reports
   `POST /api/session/:id/sync` with the time listened every 15 seconds of
   playback and on pause, seek and stop, and closes the session when
   playback ends. Before playing, it reads the item's current progress
   from ABS so a position set in SoundLeaf wins. Syncs that fail are kept
   and retried in order; one that is far behind is dropped for the newer
   position. Tests with a fake clock: listened time, retries, and a
   position from another device winning.
3. **The player screen.** Cover, title, chapter name, a chapter-relative
   scrubber with the book's total underneath, and a row of large buttons:
   back 30 seconds, previous chapter, play/pause, next chapter, forward 30
   seconds, speed, sleep, chapters. Left and right on the scrubber step
   10 seconds and accelerate when held.
4. **Chapters overlay.** The chapter list with times, the current one
   marked; choosing one seeks to it.
5. **Speed and sleep overlay.** Speed from 0.5× to 3× in 0.1 steps, kept
   per book. Sleep after 15, 30, 45, 60 or 90 minutes, or at the end of
   the chapter, with a fade over the last 10 seconds; the timer shows on
   the player and the now-playing strip.
6. **The now-playing strip.** At the bottom of every other screen while a
   book plays: cover, title, chapter, time left, play/pause. Selecting it
   opens the player.
7. **The end of a book.** It is marked finished in ABS, and the next book
   in the series is offered with a ten-second countdown and **Not now**.

## Phase 4 — TV polish

1. **Now playing (ambient).** After a minute on the player with no input,
   the screen dims to the cover, title and chapter, drifting slowly so
   nothing burns in; any key wakes it. The Fire TV screensaver stays off
   while it shows.
2. **Bookmarks.** Add one from the player (at the current position, named
   with the chapter and time); list, play from and delete them in the
   chapters overlay's Bookmarks tab. They are ABS's bookmarks, so they
   show in other clients.
3. **Settings.** The profile's theme (with a live preview of the
   backdrop), skip intervals (10, 15, 30, 45, 60 seconds), default
   speed, sleep default, the ambient delay, profiles and servers, trusted
   CAs, and About (version, licences).
4. **VoiceView.** Every focusable element has a label; the player's
   buttons and the scrubber read their state and time.
5. **Budgets on the Cube.** A cold start to Home under 3 seconds on a
   warm server; grids scroll without dropped frames at 60 fps; memory
   under 250 MB while playing. Measured and recorded in the sign-off.
6. **Release builds.** A release keystore kept outside the repo, signed
   APKs from `scripts/build-apk --release`, a version from the git tag,
   and a short install guide in the README for people sideloading it.

## Phase 5 — Listening stats

Everything here comes from ABS's own records of listening, so time spent
in SoundLeaf or the web app counts the same as time on the TV.

1. **The ABS client's stats reads.** The user's listening stats
   (`/api/me/listening-stats`: totals, seconds by day, by day of the week,
   today, recent sessions) and the paged listening sessions
   (`/api/me/listening-sessions`), with types and tests against recorded
   responses. Sums for a range, the day streak and the best streak, top
   authors, genres and narrators, and each device's share are worked out in
   `core` from those, with tests (a missed day ends a streak; days follow
   the profile's time zone).
2. **Your listening.** Stats on the rail opens it. A Week / Month / Year /
   All time switch; four totals (the range's time with the change on the
   one before, the day streak with the best, books finished this year,
   today split by device); a minutes-per-day bar chart for the range, whose
   focused bar shows its day and value in the chart's header; and the
   range's top authors with bars. **Listening sessions ›** opens the list.
3. **Listening sessions.** A table of sessions, newest first: the book and
   chapters, the device (Tuli's own sessions marked in the accent), when,
   and time listened. Filters: All devices, This TV, Other devices. Pages
   in as you scroll; choosing a row opens the book.
4. **Year in listening.** From Your listening in Year: the year's hours,
   books finished, longest streak and Tuli's share; the five most listened
   books; top genres; hours by month with the busiest marked; the
   favourite narrator. Earlier years from a year switch.
5. **Charts on the TV.** Bars drawn with plain views (no chart library),
   one hue from the theme's accent, a recessive grid, and a label on each
   bar for VoiceView ("Tuesday, 48 minutes"). Empty ranges say so instead
   of drawing a flat chart.

## Commands

| Command                    | Why                                                        | Phases     |
| -------------------------- | ---------------------------------------------------------- | ---------- |
| `Bash(pnpm install:*)`     | Install the workspace's dependencies                       | 0–5        |
| `Bash(pnpm check:*)`       | Typecheck, lint and test the workspace                     | 0–5        |
| `Bash(pnpm --filter:*)`    | Build or test one package                                  | 0–5        |
| `Bash(npx @react-native-community/cli init:*)` | Scaffold `apps/firetv` from the react-native-tvos template | 0 |
| `Bash(./gradlew assembleDebug:*)` | Build the debug APK                                 | 0–5        |
| `Bash(./gradlew assembleRelease:*)` | Build the release APK                             | 4–5        |
| `Bash(adb connect:*)`      | Reach the Cube over the network                            | 0–5        |
| `Bash(adb install:*)`      | Install the APK on the Cube                                | 0–5        |
| `Bash(adb logcat:*)`       | Read the app's logs from the Cube                          | 0–5        |
| `Bash(adb shell am start:*)` | Start the app on the Cube                                | 0–5        |

## Later

- A Vega OS app beside `apps/firetv`, with a `Player` on Vega's W3C media
  API, once there is a Vega device to test on or the Cube moves to Vega.
- Podcasts from ABS podcast libraries.
- Downloads for offline listening.
- Creating and editing collections and playlists.
- A PIN on a profile.
- The Amazon Appstore, if Tuli is ever offered to others that way.

## Open

- The oldest ABS version Tuli supports.
- Tuli's icon, banner and wordmark.
