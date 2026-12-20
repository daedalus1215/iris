# Decisions

Newest at the bottom. A status is **Accepted** (agreed with you), **Proposed** (my recommendation, not yet confirmed) or **Superseded**.

### D1: Specs live in `specs/` as Markdown

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** They're versioned with the code (D7), Claude reads them at the start of each session, and they diff cleanly.

### D2: Replace the NestJS backend with Python (FastAPI + pyatv)

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** pyatv is the mature implementation of Apple's Companion and AirPlay remote protocols, and using it as a library keeps the connection open, so presses are fast. The NestJS code was a thin wrapper around the `atvremote` command and had a shell-injection hole.
- **Consequences:**
  - One language and one process in the backend.
  - The API moves from `/apple-tv/*` to `/api/*`, and devices are keyed by id instead of MAC (M1). The frontend needs small changes to match.
  - The NestJS code stays in `iris-backend`'s git history.

### D3: Deploy with Docker Compose on a home-lab Docker host

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** You run a Compose host. The same Compose file and image work on this PC and in the home lab.

### D4: The Android app is a native Kotlin client of the backend

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** It reuses the backend's pairing and connection handling, and it's a moderate amount of work.
- **Deferred:** a standalone mode, where the phone talks to the Apple TV directly. That would mean porting pyatv's discovery, pairing and encrypted-session code to Kotlin, which is several days or more.

### D5: One container image serves both the API and the frontend

- **Date:** 2026-10-04
- **Status:** Superseded by D16 (2026-10-04). The home lab's apps all ship a backend and a frontend image, with Traefik sending `/api` to the backend on the same host name, and its `build-push.sh` builds one image per folder. Iris follows that: `iris-backend` and `iris-web`. It's still same-origin, so there's still no CORS setup.
- **Why:** The page and the API share an origin, so there's no CORS setup and no hardcoded API URL in the frontend. It's also one thing to deploy and version.
- **Alternative:** separate frontend (nginx) and backend containers. That adds routing between them for no gain at this size.

### D6: A device's id is pyatv's identifier, and any of its identifiers finds it

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** Bedroom's MAC is locally administered, which suggests a private, randomized Wi-Fi address that can change.
- **Finding:** pyatv's main identifier for Bedroom turned out to be that same value (its AirPlay device id). So the API uses it as the id, but looks a device up by any identifier it advertises, including the Companion UUID. If the MAC changes, a client holding the old id gets a 404 and has to rescan; the pairing itself is unaffected.

### D7: One monorepo, `daedalus1215/iris`

- **Date:** 2026-10-04
- **Status:** Accepted
- **Decision:** the `iris` repo holds everything, one folder per app: `backend/`, `web/` and `android/`, plus `specs/` and, later, `deploy/`.
- **Why:**
  - The backend image needs the web build, both clients follow the backend's API, and the specs cover all three.
  - One PR can change the API and both clients together.
  - The Docker build context is simply the repo root.
- **How:** `backend/` and `web/` were imported with their full history, rewritten with `git filter-repo --to-subdirectory-filter` so `git log` and `git blame` work on the new paths. The Android app was moved with `git mv`.
- **Consequences:** `iris-backend` and `iris-frontend` get archived on GitHub once the monorepo reaches `main`. CI uses path filters per folder.
- **Replaces:** the earlier options of an `iris-root` repo, or Docker files in `iris-backend`.

### D8: The container uses host networking

- **Date:** 2026-10-04
- **Status:** Superseded by D16 (2026-10-04). Plain bridge networking works: a container on `docker-dev`'s edge network scanned and listed both Apple TVs by address. That only works because `IRIS_SCAN_HOSTS` lists them, since a multicast scan can't get out of a container. Host networking would have bypassed Traefik.
- **Why:** Multicast scanning (mDNS) and any connections the Apple TV opens back to the server work without extra setup. The cost is that ports come from `IRIS_PORT` instead of port mappings.
- **Revisit:** bridge networking with `IRIS_SCAN_HOSTS` set may also work; test it in M2 if host networking is a problem.
- **Note:** the backend now scans Bedroom directly by IP (`IRIS_SCAN_HOSTS`) on this PC, which works.

### D9: FastAPI rather than plain aiohttp

- **Date:** 2026-10-04
- **Status:** Proposed
- **Why:** FastAPI validates requests and generates OpenAPI docs, which help when building the Android client. aiohttp would avoid extra dependencies, since pyatv already depends on it.

### D10: Android APKs are built by GitHub Actions, not on this Mac

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** This Mac (Apple Silicon running Linux, with a 16 KB-page kernel) can't run `aapt2`, the Android resource compiler that every app build needs:
  - Google publishes `aapt2` for Linux only as an x86-64 binary.
  - The community ARM builds are aligned for 4 KB pages, so a 16 KB-page kernel refuses to load them.
- **Consequences:**
  - The app's logic lives in `android/core`, a plain Kotlin build that compiles and tests here without the Android SDK (`./gradlew -p core test`).
  - The `app` module only compiles in CI.
  - Every push that touches `android/` publishes both APKs to the rolling `android-dev` pre-release, which the phone installs from.
- **Revisit:** if the home-lab host (x86) becomes a faster place to build.

### D11: AGP 9 with compileSdk 37

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** The current AndroidX core (1.19) and Compose (1.12) libraries require AGP 9.1+ and compileSdk 37. Staying on AGP 8 would mean pinning year-old libraries.
- **Consequences:** AGP 9 compiles Kotlin itself, so there's no `kotlin-android` plugin in the app module. That plugin is declared only to pin the Kotlin version.
- **Consequences:** Targeting API 37 means Android 17's local network protection applies. The app must hold the `ACCESS_LOCAL_NETWORK` runtime permission ("Nearby devices") to reach the server on the LAN; without it, connections just time out. The app asks on first launch, and shows an "Allow" banner if denied.

### D12: Application id `io.github.daedalus1215.iris`

- **Date:** 2026-10-04
- **Status:** Proposed
- **Why:** It replaces the template's `com.example.iris` with a reverse-domain id based on the GitHub account. The dev flavor adds `.dev`, so both apps can be installed side by side.
- **Note:** changing it after installing means uninstalling and reinstalling, so decide before relying on it.

### D13: The app allows plain HTTP

- **Date:** 2026-10-04
- **Status:** Proposed
- **Why:** The server runs on the home network over HTTP, at an address set in the app.
- **Revisit:** once M2 puts HTTPS in front of the server through a reverse proxy.

### D14: The debug signing key is committed

- **Date:** 2026-10-04
- **Status:** Proposed
- **Why:** Each CI build has to install over the previous one on the phone, which requires the same signing key every time. Debug keys aren't secrets; Android's own is the same well-known password everywhere.
- **Consequences:** the release key (M3) must stay out of git, in a CI secret.

### D15: No home-network details in this repo

- **Date:** 2026-10-04
- **Status:** Accepted
- **Why:** The repo, its CI logs and its APKs are public. Private addresses can't be reached from the internet, so publishing them isn't dangerous. But there's no reason to publish a map of the home network either: addresses, device names and IDs, the tailnet address.
- **How:**
  - Specs use placeholders such as `<bedroom-ip>`. The real values live in `LOCAL.md` (git-ignored) and the home-lab `INVENTORY.md`.
  - The app has no built-in server address. It asks on first launch, or takes one from your own `~/.gradle/gradle.properties`.
  - Test fixtures use documentation addresses (`192.0.2.x`).
- **Not done:** older commits still contain the values. Rewriting public history and force-pushing isn't worth it for private addresses.

### D16: Deploy through the home-lab repo

- **Date:** 2026-10-04
- **Status:** Accepted
- **Decision:** Iris is deployed as an app in the home-lab repo, like its other apps:
  - `compose/apps/iris.yml`
  - per-environment env files
  - `build-push.sh` and `ship.sh`, with dev on `docker-dev` and prod on `docker-prod2`
  - Traefik and `.lan` names

  This repo only provides the Dockerfiles.
- **Why:** The home lab already has a registry, a reverse proxy, DNS, backups and a promotion flow (build once in dev, promote the same tag to prod). A separate setup for one app would duplicate all of that and drift from it.
- **Consequences:**
  - M2's own Compose files, Makefile targets and GHCR plan are dropped.
  - Real addresses live in the home-lab repo, which is private, rather than here (D15).
  - Deploys need the home lab's SOPS age key on the machine running them.

### D17: Phones reach Iris on a port of its own, not through `.lan` names

- **Date:** 2026-10-04
- **Status:** Accepted
- **Decision:** On each home-lab host, the `web` container is published on port 8080, outside Traefik. Its nginx forwards `/api` to the backend, using the network alias `iris-backend`. Phones use `http://<host-ip>:8080`.
- **Why:** Phones can't resolve `.lan`, and the router is staying as it is. Prod's bare IP belongs to another app. A port of Iris's own needs no phone or router setup, and doesn't touch the other apps' Traefik.
- **Details:** the rejected options are recorded in home-lab D37. The port gives up nothing Traefik currently adds; Iris uses no TLS or auth from Traefik.

### D18: A touchpad that passes real touches to the Apple TV

- **Date:** 2026-10-04
- **Status:** Accepted
- **Decision:** The remote's main control is a touchpad, like the Siri Remote's touch surface and Apple's iPhone remote:
  - A drag streams touch events (press, move, release) over a WebSocket, `/api/devices/{id}/touch`. The backend passes each one to pyatv's Companion `touch.action`, and tvOS does the rest.
  - A tap sends `select`, and a long press sends `select` with `hold`. Neither sends touch events.
  - The arrow buttons stay available as a setting, in the app and the web remote.
- **Why:**
  - Real touches get tvOS's own behavior: glide, flick to scroll, and scrubbing during playback. Turning swipes into arrow presses can't do that.
  - A WebSocket keeps the events in order and cheap at 60 a second. Separate HTTP requests could arrive out of order.
  - It works: on 2026-10-04 both TVs reported the touch features as available, and a streamed drag moved the scrub bar on Living Room (M1, "Spike results").
- **Details:**
  - ~~The pad stands for the remote's whole surface, 0–1000 on each axis, so where a drag starts matters, as on the remote.~~ Replaced by D21: every drag starts in the middle.
  - Moves go out at most every 16 ms. A touch only becomes a drag once it moves past touch slop, so a tap never sends touches, and a tap near an edge can't read as an arrow.
  - Touch events share the per-device lock and reconnect logic with commands. If the socket drops mid-drag, the backend lifts the finger.
  - The server only sends errors back, as `{detail, status}`, and keeps the socket open. The next touch reopens a dropped socket.
  - The Android screen no longer scrolls, so the app is portrait only.
- **Known limit (fixed in D20):** pyatv timestamps each event when the backend sends it, not when the finger moved, so Wi-Fi jitter could make flicks uneven. If that shows up, send the phone's timestamps through, which needs pyatv's lower-level API.

### D19: Type on the TV with the phone's keyboard, opened by the TV

- **Date:** 2026-10-05
- **Status:** Accepted
- **Decision:**
  - The backend watches each Apple TV's text field through pyatv's Companion keyboard, and serves it on a WebSocket, `/api/devices/{id}/keyboard`.
  - The server sends `{focused, text}` when the socket opens and whenever a text field gains or loses focus. The client sends `{text}` to replace what's typed in the field.
  - While the app or web page is open, it keeps that socket open for the selected TV. When a text field gets focus, a dialog opens with the phone's keyboard, starting from the field's text.
  - Each change sends the whole text, so backspace, autocorrect and paste all work, and the TV's search results follow along as you type.
  - Closing the dialog leaves a keyboard button until the field loses focus.
- **Why:**
  - Typing a search letter by letter on the TV's on-screen keyboard is slow.
  - The TV announces focus changes itself (pyatv's keyboard listener), so the phone can offer its keyboard at the right moment, as Apple's iPhone remote does, with no polling.
  - A socket gives those events instantly, and keeps typed text in order.
- **Details:**
  - The socket closes when the backend loses the connection to the Apple TV. Clients reopen it after 1 s, doubling the wait up to 30 s, until a state arrives.
  - Errors before the first state aren't shown, since they're about watching itself and the retry covers them.
  - pyatv holds listeners weakly, so the backend keeps each connection's listener alive itself. Before this, the connection-lost listener was collected straight away, and a lost connection only came to light on the next command's retry.

### D20: Swipes keep the finger's timing and their axis, and ignore the slide back at lift-off

- **Date:** 2026-10-05
- **Status:** Accepted
- **Problem:** swipes felt slightly janky, and a swipe right sometimes ended by snapping left. This was D18's known limit showing up.
  - The Apple TV takes a swipe's speed from each touch event's time, and pyatv stamped events as they left the backend.
  - Phone Wi-Fi often delivers several events at once, so their times bunched together.
  - A finger also often slides back a few pixels as it lifts. Squeezed into a tiny time gap, that slide read as a fast flick the other way.
- **Decision:**
  - Touch events carry `t`, the finger's time in ms on the client's clock: pointer uptime on Android, `event.timeStamp` on the web. It's optional, so older apps still work.
  - The backend puts each drag's press at the Companion session's present, and keeps the client's spacing for the rest. Times never go backwards.
  - pyatv has no public way to pass a time, so the backend sends the Companion `_hidT` event itself, through pyatv internals. A test fails if a pyatv upgrade changes them.
  - On release, if the unsent tail of the drag points back against it, the release goes where the drag last was, at the lift's time. A tail that keeps going is kept, so flicks keep their speed.
  - A swipe that sets out within 30° of an axis stays exactly on it, at the press's other coordinate; a more diagonal swipe stays free. The angle comes from the on-screen movement up to the press, since touchpad units are stretched to the pad's shape.
- **Why the axis:** after the first two fixes, swipes right were better but nearly every swipe left was still bad. A log of 21 swipes showed no backward steps and even timing. But over their last third, left swipes curved 12–30° downward (a right thumb's arc), while right swipes stayed within 5°. Every swipe started within about 10° of horizontal. A Siri Remote's small touchpad hardly shows the arc; the phone's large pad does, and the TV read the drift as part of the swipe.
- **Why not hold events back on the server to re-space them:** that adds latency to every swipe. Passing the time is what the protocol's own time field is for.

### D21: Every touchpad drag starts in the middle of the TV's touchpad

- **Date:** 2026-10-05
- **Status:** Accepted
- **Decision:** a drag no longer maps the phone pad onto the Apple TV's touchpad position for position (D18). It starts at (500, 500) and moves with the finger. The pad's width spans the touchpad's, on both axes alike.
- **Why:**
  - After D20, swipes that started on the right side of the pad worked, but ones that started left of the middle snapped back right as the finger lifted.
  - The log showed nothing rightward in those swipes: no backward steps and even timing. So the TV treats touches differently depending on where they are, and the start position decided it.
  - Starting in the middle makes where the thumb lands irrelevant, and gives left and right swipes the same room. Before, the many left swipes that started near the middle ran off the touchpad's left edge and pinned at 0. Apple's iPhone remote very likely works the same way.
  - One scale for both axes also keeps on-screen angles true on the TV. Before, the pad's height and width were each stretched to 1000.
- **Not done:** the scripted test (five swipes from different start points, with you watching) wasn't run. Your observation pointed at the start position first. If left swipes still misbehave, run it next; it's in the 2026-10-05 log.

### D22: Media controls in the notification shade, and a Quick Settings tile

- **Date:** 2026-10-11
- **Status:** Accepted
- **Decision:**
  - A setting, on by default, puts the selected Apple TV where music apps show up: the notification shade and the lock screen. It's a media session in a foreground service, with play/pause, previous and next, plus back and home in the two spare buttons. Tapping the card opens the remote.
  - The session plays remotely, so the phone's volume keys change the TV's volume with the app closed, as long as nothing on the phone itself is playing. A held key repeats every 40 ms or so; presses are dropped while one is on its way and for 150 ms after, the pace of the app's held buttons.
  - The session always says it's playing. The TV doesn't report whether it is, and Android only hands the volume keys to a playing session. So the middle button always shows pause, and sends `play_pause` either way.
  - Each press reads the selected device and the server from the app's settings, so the card follows the app without being told. Its title is the device's name, and its second line says why the last press failed, until one gets through.
  - It's a `connectedDevice` foreground service rather than `mediaPlayback`: Iris drives a device over the network and plays nothing on the phone. Android 14+ asks such apps to hold `CHANGE_NETWORK_STATE`.
  - The app starts the service each time it opens, since Android only allows that from the front. After a reboot, the card is back once the app has been opened.
  - A Quick Settings tile, named after the app, opens the remote, unlocking first if needed.
- **Why:** you asked to reach the app by swiping down, the way music shows up. A media session is what puts music there, and it brings the volume keys along. The tile is a cheap second way in.
- **Limits:**
  - The card has room for five buttons, so there's no d-pad or touchpad on it.
  - It shows the device, not what's playing, because the backend doesn't read now-playing yet. pyatv can, so that's a possible follow-up.
  - Since Android 13, some phones only hand the volume keys to a remote session that also has a matching MediaRouter2 route (a device setting, `config_volumeAdjustmentForRemoteGroupSessions`). If the volume keys do nothing with the app closed, that's the likely cause, and the fix would be a route provider.
  - While the setting is on, the app asks to show notifications when it opens (with the local network permission), and again when the setting is turned back on. Android exempts media notifications, so the card should appear even if you say no.
- **On by default:** it was off at first, since the card stays up for good and takes the volume keys, unlike a music app's player. You expected it to just be there, as Apple Music's is, so it's on, and Settings turns it off.

### D23: The remote shows over the lock screen

- **Date:** 2026-10-11
- **Status:** Accepted
- **Decision:**
  - The remote's activity shows over the lock screen (`showWhenLocked` in the manifest). The Quick Settings tile opens it there without unlocking: swipe down on the lock screen, tap Iris, and the whole remote is there. Google's TV remote tile on Pixels works the same way.
  - Settings and pairing ask to unlock first, so nobody holding the phone can change the server or the token, or pair a TV.
  - The tile is labelled with the app's name, with the selected TV's name under it in place of Android's "Off".
- **Why:** you wanted to reach the remote by swiping down, and the media controls (D22) didn't show up on your phone. This gives you the whole remote rather than five buttons, and doesn't depend on Android's media card.
- **Side effect:** if the phone locks while the remote is open, waking it shows the remote again rather than the lock screen. Back or Home goes to the lock screen.
- **Why the manifest, not `setShowWhenLocked()` at run time:** System UI decides whether a tile's or a notification's activity needs the unlock by reading the manifest.

### D24: The logo is the "click eye"

- **Date:** 2026-12-19
- **Status:** Accepted
- **Decision:**
  - The mark is an eye whose iris is the remote's clickpad: an almond outline, a ring, and a violet select button. Violet `#8b5cf6 → #6d28d9` on the app's navy.
  - The brand set lives in `brand/`: full color, mono white and dark, a tile for light backgrounds, a bold simplified mark for favicon sizes, and a wordmark lockup. The two runner-up concepts (iris flower, aperture) stay in `brand/` for reference.
- **Why:** the name is the product in one word, and this is the only concept that fuses both sides — an eye (Iris) you steer like a remote. The clickpad ring is a detail no TV-remote logo has. You chose it from the three concepts on 2026-12-19.
- **Consequences:**
  - Wired in: the web favicons (`web/public/`), the Android launcher icon (adaptive vector foreground and background, plus legacy webp at all five densities), and the README.
  - The wordmark letters are stroke-drawn paths, so the lockup renders without any font installed.
