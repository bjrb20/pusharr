# Changelog

## 1.7.2 (2026-12-23)

- **Replacements are never audio-description releases.** When an episode or film is reported and
  replaced, the picker now also rejects releases whose name marks them as audio description (a narrated
  track for blind and partially sighted viewers): "Audio Description", "Audio-Described", "Described
  Video", "Descriptive Audio/Video", and the tags AD and DVS as separate words (so "Add", "Bad", "ADHD"
  or a title like "Ad Astra" don't count). The real torrent name is checked again in the queue, as for
  dubs and camera copies. The patterns are `approvals.picker.audio_description_tags`; existing configs
  need no change.

## 1.7.1 (2026-12-17)

- **One person's Jellyfin account no longer stops everyone's episode alerts.** If someone's account
  can't see a series (its library isn't shared with them, so Jellyfin answers 404), they're skipped with
  "can't see this series in Jellyfin" and everyone else is still told. Before, the whole batch failed
  and nobody got the alert. Any other error looking up one person's episodes (a server error, a
  timeout) also skips just that person, and is logged.

## 1.7.0 (2026-11-08)

- **Download removed** (notification type `cleanup`, admins by default): Cleanuparr's ntfy provider can
  post to `/cleanuparr` on the webhook port (webhook login). Each removal becomes one push,
  "🧹 <title>" with Cleanuparr's description.
  - **Setup:** `integrations.cleanuparr.enabled: true`; in Cleanuparr, an ntfy provider with server
    `http://pusharr:8000/cleanuparr`, Basic auth, event *Queue Item Deleted*.
  - **Who gets it:** `notifications.types.cleanup.who` (`admins`, `approvers`, `everyone` or a list).

## 1.6.0 (2026-10-31)

- **Music:** Lidarr's webhook (`/lidarr`, *On Release Import*) announces new albums in their Jellyfin
  library, e.g. "🎵 New in Music / Skepta – Konnichiwa".
  - **When:** the alert waits until Jellyfin has the album with its cover (albums have no overview).
    After `refresh_after`, Jellyfin is told about the new files, as it already is for films.
  - **Not announced:** upgrades (e.g. MP3 to FLAC).
  - **Setup:** `integrations.lidarr.enabled: true`, and show the music library
    (`libraries: {Music: {show: true}}`). It's hidden by default.
- **Per-library `who`:** a library can be limited to some people (`admins`, `approvers`, `everyone` or a
  list of usernames). Only they are offered its toggle, and only they get alerts about its content,
  even if others can open it in Jellyfin.

## 1.5.0 (2026-10-27)

- **Request approved** (notification type `approved`, on by default).
  - **The alert:** "✅ Ben approved The Odyssey / We'll let you know when it's ready on Jellyfin."
  - **A film that isn't out yet** gets one message: "✅ The Odyssey approved" with the "still in
    cinemas, out digitally on 17 Nov" text.
  - **Self-approval:** nobody is told about a request they approved themselves (admins requesting for
    themselves, or auto-approval by their own permission). They still get a film's release date.
- **Request declined** (type `declined`, on by default): "❌ Your request for X wasn't approved", with the
  reason given on Pusharr's Pending page. Seerr itself has no decline reason, so declines made in Seerr
  say to ask an admin. The decline made on the Pending page and Seerr's webhook that follows send one
  alert, not two.
- **Seerr setup:** its webhook needs *Request Declined* ticked too.

## 1.4.0 (2026-10-27)

- **Approved films that aren't out yet:** when Seerr approves a film request (by an approver, or by
  itself) and Radarr says the film can't be downloaded yet, the requester hears when to expect it.
  - **Example:** "🎬 The Odyssey is still in cinemas / It's out digitally on 17 Nov, and Jellyfin will
    grab it then. We'll let you know when it's ready."
  - **Which date:** Radarr's digital release, else its disc release, in UK format. Without a date, the
    message says it isn't out digitally yet.
  - **Date changes:** the film is watched every 6 hours, and a short update goes out if the date moves.
  - **When it lands:** the usual "ready to watch" alert still comes.
  - **Seerr setup:** its webhook needs *Request Approved* ticked as well.
  - **Wording:** templates `release_*` in `messages`.

## 1.3.0 (2026-10-27)

- **"Someone new joins" alert for admins** (notification type `joins`, on by default for admins).
  - **What it says:** who joined and which Wizarr invite they used (e.g. "👋 Sam joined Jellyfin /
    Used Wizarr invite ABC123 (made 2026-10-20).").
  - **How joins are noticed:** in Jellyfin itself, by checking the user list every minute. Wizarr's
    own notification agents only say "User X has joined", so the invite comes from its database (the
    read-only copy the contact sync reads).
  - **Faster option:** pointing Wizarr's ntfy agent at `http://pusharr:8000/wizarr` (webhook login)
    makes the check run at once.
  - **Existing accounts** never cause an alert.
  - **Who can have the toggle:** set `notifications.types.joins.who` to `admins`, `approvers`,
    `everyone` or a list of usernames.

## 1.2.0 (2026-10-27)

- **"New in <library>" alerts from your Jellyfin libraries** replace the fixed films / TV shows / anime
  alerts.
  - **Which libraries:** each library (Movies, Shows, Anime, Documentaries…) is its own notification
    type. Home videos, music, collections, photos and books are hidden unless shown in the config.
  - **Classifying new content:** by the library folder that holds the file (Sonarr's and Radarr's
    paths are Jellyfin's), else by where Jellyfin put the item. No more guessing from folder names or
    series types.
  - **Per-library options** in `config.yaml` → `libraries`: show/hide, label, emoji, default on/off
    and order.
- **Library access:** people only see toggles for, and only get alerts about, content in the
  libraries they can open in Jellyfin. That covers new-in, new episodes, requests ready and problems
  fixed. Admins and "all libraries" users see everything. Access is re-read every 10 minutes and at
  sign-in.
- **Migration:** existing films / TV shows / anime choices move once to the Movies / Shows / Anime
  libraries, keeping instant or daily digest. Queued alerts move with them, so nothing is lost or sent
  twice. Old `notifications.types.movies/shows/anime` settings are dropped quietly.
- **Message variables:** `library_one` / `library_many` now take `{library}` and `{emoji}`.

## 1.1.0 (2026-10-27)

- **Exact app links:** recommended apps can have a `play.item` template with `{server_id}` and
  `{item_id}`, e.g. Plezy's `plezy://play?server={server_id}&id={item_id}`. The server id is Jellyfin's
  own `Id`, which is what Plezy registers a Jellyfin server under. "▶ Play in …" then opens the exact
  episode or film; for a batch, the first new episode. The TMDB/TVDB links stay as the fallback while
  the item isn't known.
- **Alerts wait until the content is really ready** (`notifications.wait_for_ready`).
  - **Which alerts:** new-episode, new-film/show and request-ready alerts are held until Jellyfin has
    the item with its title, overview and poster (for episodes, also their series).
  - **Checking:** every 2 minutes at first, backing off to every 30 minutes.
  - **Nudging Jellyfin:** after 10 minutes it's told about the new files, or asked to refresh the item.
  - **Giving up:** after 6 hours the alert goes anyway, and its page still finds the item later.
  - **Batches** of the same show keep merging while they wait.
  - **Restarts:** the waiting list is in the database, so it survives them.
  - **Unidentified items:** shows or films Jellyfin hasn't identified yet (no provider ids) are found
    by their folder, since Sonarr's and Radarr's paths are Jellyfin's.
  - **New command:** `notifier.py waiting`.

## 1.0.1 (2026-10-27)

- **Every push opens a note page with the item's buttons.** Before, alerts whose Jellyfin item wasn't
  found at send time (new shows and films still being scanned, request-ready alerts without a Jellyfin
  id) opened the home page, with no Watch, app or request buttons.
- **Late lookup:** the note page now looks the item up by its TMDB/TVDB id when it opens (the episode
  itself for a single new episode), retries for a while, and stores the link once found.
  `core.backfill_notes()` fills in stored notes.
- **Taps open the note even when the installed app is already open.** The service worker no longer
  relies on memory it loses when the browser stops it. It asks the open windows which one is the
  installed app, and the app asks for the tapped note when it comes to the front.
- New tests for each notification type's note page, and for notification taps (`tests/test_sw.js`).

## 1.0.0 (2026-10-27)

First release as **Pusharr**: the app is now white-label, and one config file describes an instance.

- **One config file** (`config.yaml`) for everything except secrets, merged over neutral defaults and
  validated (unknown keys, colours, https links, template variables, ports, time zone). The
  environment is for secrets only.
- **Branding & settings page** for admins: a form or raw YAML, with validation before anything is
  saved and the previous file kept as `config.yaml.bak`. Changes apply at once.
- **Branding:** names, about 20 theme colours, bundled or uploaded fonts, and a text or image
  wordmark. The icon is one uploaded SVG, which becomes every PWA size (any, maskable, Apple touch,
  favicon) plus the monochrome badge.
- **Links:** Watch and Request links and item templates. Recommended apps have per-platform store
  links and optional deep links ("▶ Play in <app>"), and alternative apps can be listed.
- **Messages:** the title and text of every notification is a template with variables.
- **Notification types** can be switched off or have new defaults. Digest hour, time zone, batching
  thresholds and follow rules are settings.
- **Integrations** (Seerr/Jellyseerr/Overseerr, Sonarr, Radarr, Bazarr, Wizarr sync) each have an
  on/off switch and a URL.
- **Approvers** are Jellyfin admins or a list of usernames. The replacement picker's languages and
  rejected tags are configurable.
- **Sign-in** methods (password, Quick Connect) can be switched on or off.
- **Web push is the only channel:** the Home Assistant delivery, its issue-approval path and its
  settings are gone.
- **Removed:** the one-off import of a stand-alone notifier's JSON state.
- **New:** `tools/demo.py` (try it with a fake Jellyfin), a Docker Compose example, `.env.example`,
  `config.example.yaml`, the MIT licence and this changelog.

Before 1.0.0 this was a single-instance app with its branding built in.
