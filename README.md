# Crossroads — All Episodes player

One page with every Crossroads episode, split into Season 1, Season 2
and Season 3 sections (Season 3 starts at Episode 63, Hanna 2026-11-28;
Season 2 ended at Episode 62), with a **Play All Episodes** button
plus per-season Play buttons.

Live at: https://crossroadsadventist.github.io/crossroads/

## How it works

No audio files live in this repo. Each episode's audio is loaded by absolute
URL from its season player:

- Episodes 1–21 → https://crossroadsadventist.github.io/crossroads-season-1/
- Episodes 22+ → https://crossroadsadventist.github.io/crossroads-season-2/

So the season players stay the single home of each MP3, and this page just
points at them. Same player design as the season pages (Play All, seek,
auto-advance, remembered position, MediaSession). Resume position is saved
under the `crossroads-all` localStorage key, separate from the season pages.

The page also has a separate **A Crossroads Christmas Special: Home for
Christmas** section after Season 2 (added 2026-11-27, Hanna's call — the
special was too hard to find). The 5 Christmas episodes live in their own
`CHRISTMAS` array and list, with audio by absolute URL from the Christmas
player (https://crossroadsadventist.github.io/crossroads-christmas/) — they
are NOT in `EPISODES`, so Play All, Shuffle, chunks and the auto-update
poller never touch them. Tapping one plays it directly; the next Christmas
episode follows when it ends (if continuous play is on). The
**Play Christmas Special** button in the top row plays just the 5
Christmas episodes in order. Rebuilt by
`build_combined.py` from `christmas/player-deploy/episodes.json`.

The page also has a separate **We're All In — Teen Sitcom** section
(added 2026-12-10, Hanna's call) after the Christmas section, with a
**Play We're All In** button that plays the sitcom episodes back-to-back.
They live in their own `WEREALLIN` array (audio by absolute URL from
https://crossroadsadventist.github.io/were-all-in/) — NOT in `EPISODES`,
so Play All and ordered chunks stay Crossroads-only; Shuffle DOES include
them (queue entries 20000 + index). Episode list source:
`were-all-in-episodes.json` in this folder — add future We're All In
episodes there and re-run `build_combined.py`.

## Adding a future episode

1. Finish the episode in its season player first (master + push there).
   Season 3 audio lives in the Season 2 repo (absolute URLs) — new Season 3
   episodes are added to the Season 3 player, not the Season 2 player.
2. Re-run `python3 build_combined.py` in this folder — it re-reads the
   EPISODES arrays from the Season 1, Season 2 and Season 3 player `index.html` files
   and rebuilds this page's `index.html` (it also corrects Episode 16's
   duration to 26:07, the v2 master length — the Season 1 page still lists
   24:55). It also re-reads the chunk list from the
   `crossroads-continuous` repo's `chunks.json`, so rebuild the affected
   continuous chunk FIRST (see that repo's README — only the last chunk
   of a season is rebuilt, append-only), then re-run this script.
3. Commit + push. Pages rebuilds automatically.

## Continuous mode (Keep playing with screen off)

Same as the season pages: the button plays the ~2-hour chunk recordings
from the `crossroads-continuous` repo (all five chunks: S1 parts 1–4,
then the Season 2 chunk), so playback keeps going with the screen off.
The page polls that repo's `chunks.json` every 5 minutes and picks up
rebuilt chunks without a refresh or interrupting playback.

Episode numbers run continuously across seasons (Season 1 = 1–21, Season 2
starts at 22) — never restart numbering at 1 for a new season.
