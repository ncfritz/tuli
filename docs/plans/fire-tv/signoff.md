# Tuli on Fire TV: sign-off flows

Each flow is run after the phase that names it is built and installed on
the Cube. A step marked `[Claude]` is one Claude can check through its
tools; `[Neil]` needs Neil at the TV. Unit tests cover the pure parts (the
ABS client, the sync engine, chapter maths, the sleep timer); these flows
prove the app on the device.

## Environments

| Id      | Where                                                             |
| ------- | ----------------------------------------------------------------- |
| **CUBE**| the Fire TV Cube (3rd gen) on the LAN, debug or release build     |
| **ABS** | Neil's ABS server, over HTTPS with the internal CA                |
| **ABS2**| a second ABS server (a throwaway container) over plain `http://`  |

## T0 — Foundation

1. [Claude] `pnpm install` then `pnpm check` pass from a clean clone.
2. [Claude] `scripts/build-apk` produces a debug APK; `scripts/install-cube`
   installs and starts it on the Cube.
3. [Neil] Tuli's banner shows in the Cube's apps row and opens the app.
4. [Neil] The debug gallery: the rail, a shelf and a grid move with the
   D-pad, the focus ring is clear from the couch, and nothing sits outside
   the safe area.
5. [Claude] ADR 0001 is in `docs/decisions/` and the plan links it.

## T1 — Connect

1. [Neil] Add ABS by URL: Tuli shows the internal CA's subject and
   fingerprint; check the fingerprint against the CA, choose Trust this CA,
   and the server's name and version appear.
2. [Neil] Remove the CA in Settings, add it again with Load a CA from a
   URL: the same details, and the server connects.
3. [Neil] Add ABS2 over `http://`: it connects with the unencrypted note.
4. [Neil] Sign in to ABS as Neil with a password, and as a second user
   with an API key. "Who's listening?" shows both tiles with the server
   named.
5. [Neil] Restart the Cube: Tuli opens as the last user without a
   sign-in. Switch user from the rail.
6. [Claude] `adb logcat` for a sign-in and a day's use holds no token or
   password.
7. [Neil] Remove the second profile: it is gone and signing in again asks
   for credentials.
8. [Neil] A user with two book libraries is asked to pick one; the choice
   is kept.

## T2 — Browse

1. [Neil] Home shows the same shelves, in the same order, as ABS's web
   home for the same user.
2. [Neil] Library: sort by author, filter to In progress; open a book and
   come back: the same card is focused.
3. [Neil] Series: a part-read series shows its books in sequence with
   progress, and Continue opens the right book.
4. [Neil] Authors and Collections open and list their books.
5. [Neil] Search "expanse": books, series and authors appear while typing.
6. [Neil] Book detail shows narrator, duration, time left, chapters and
   the next in the series; Mark finished shows as finished in ABS's web
   app, and Mark not finished reverts it.
7. [Neil] Scroll a 500-book library grid quickly: covers fill in without
   the grid jumping.

## T3 — Playback

1. [Neil] Resume a book started in SoundLeaf: Tuli starts within a few
   seconds of where SoundLeaf stopped.
2. [Neil] Listen five minutes, pause, then open the book in SoundLeaf: it
   resumes where Tuli paused.
3. [Claude] ABS's listening sessions show Tuli's session with about five
   minutes listened and Tuli as the device.
4. [Neil] Press Home and open another app: audio keeps playing; the
   remote's play/pause, rewind and fast-forward work from there.
5. [Neil] On a 30-hour m4b, jump to the last chapter: playback resumes
   within two seconds.
6. [Neil] Speed 1.5×; sleep at the end of the chapter: it fades and stops
   at the chapter's end, and the position in ABS is that point.
7. [Neil] Pull the Cube's network for a minute while playing, then
   restore it: playback continues from the buffer, and ABS has the right
   position afterwards.
8. [Neil] Finish a book in a series: it shows finished in ABS and the next
   book is offered with a countdown.

## T4 — TV polish

1. [Neil] Leave the player a minute: the ambient screen dims and drifts;
   any key wakes it; the Fire TV screensaver doesn't start.
2. [Neil] Add a bookmark on the TV: it shows in ABS's web app; one added
   on the web shows in Tuli.
3. [Neil] Settings: change skip to 15 seconds and default speed to 1.2×;
   they take effect on the player.
4. [Neil] VoiceView on: the rail, cards and player buttons are read with
   their labels and state.
5. [Claude] On the Cube: cold start to Home, frame rate while scrolling
   Library, and memory while playing are measured and within the plan's
   budgets; the numbers are recorded here.
6. [Claude] `scripts/build-apk --release` makes a signed APK whose version
   is the git tag; it installs over the debug build's data after an
   uninstall.

## T5 — Listening stats

1. [Neil] Your listening, Month: the month's time, streak and books
   finished match ABS's web stats for the same user.
2. [Neil] Listen 10 minutes on the TV and 10 in SoundLeaf, then open
   Your listening: today shows 20 minutes, split 10 and 10 by device.
3. [Neil] Move along the per-day chart: each bar's day and value show in
   the header; Week, Month, Year and All time each redraw it.
4. [Neil] Listening sessions: both sessions are listed with their device;
   This TV keeps only Tuli's; choosing one opens its book.
5. [Neil] Year in listening for 2026 shows the year's hours, books
   finished and top five; ‹ 2025 shows last year.
6. [Claude] `core`'s tests cover ranges, streaks across a missed day and a
   time-zone boundary, and device shares.
7. [Neil] VoiceView on: the chart's bars read their day and minutes.
