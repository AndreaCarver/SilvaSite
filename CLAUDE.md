# SilvaSite

SilvaSite (silvasite.com) is a classroom website built by Andrea, a 5th-grade
teacher, for their own students. Andrea is the creator, designer, and primary
user. It currently hosts three apps:

| App | Path | What it is |
|---|---|---|
| **Missing Work Checklist** | `/` → [index.html](index.html) | Teacher-managed task checklist. Students pick their number and check off missing work; the teacher manages tasks, groups, and a token reward system from an admin view. |
| **Wings of Time** | `/wings-of-time/` → [wings-of-time/index.html](wings-of-time/index.html) | A dragon-battling game for multiplication fact fluency (times tables 2–12). |
| **Factor Fleet** | `/factor-fleet/` → [factor-fleet/index.html](factor-fleet/index.html) | Multiplication battleship against the computer or a live classmate, with times facts or word problems. |

There is also a **homepage** at `/home/` → [home/index.html](home/index.html): one
card per app, plain HTML with no Firebase and no saved data. To add an app, give it
its own folder and copy a card (steps are in a comment in the file). **Never move an
existing app's address:** class links (`/?c=CODE`) need the checklist at `/`.

**Current focus: Wings of Time.** Andrea is actively updating it to get their
students practicing their multiplication facts. Most work in this repo right now
is new content, modes, and polish for the game.

**Long-term goal:** SilvaSite becomes a landing page that links out to separate
apps (Missing Work Checklist, Wings of Time, and whatever comes later). Today the
checklist still lives at the site root. Keep that future in mind (e.g. don't
hard-wire one app to assume it owns `/`), but don't restructure toward it unless
asked.

## Working rules

- **Never run git commands that change anything** (commit, add, push, branch,
  stash, reset, checkout, etc.). Andrea runs all git commands. Make the edits and
  stop. Read-only git (`log`, `show`, `diff`, `status`) is fine for context.
- **The audience is 10–11 year olds.** All player-facing text should be short,
  upbeat, and readable for a 5th grader. Keep content school-appropriate.
- **Student privacy matters.** Nothing identifying about a student should leave
  their device. Versus shares only a hero name, avatar gear numbers, and a
  boss-win count, by design. Keep it that way.
- **No build step, no package manager, no tests.** Every app is one
  self-contained `index.html`. Don't introduce bundlers, frameworks, npm, or
  split files unless Andrea asks.
- Ignore the .NET scaffolding (`Program.cs`, `SilvaSite.csproj`, `SilvaSite.sln`,
  `bin/`, `obj/`, `.idea/`). It's IDE leftovers, gitignored, not part of the site.
  `New Text Document.txt` is a scratch file.

## Hosting and backend

- **Hosting:** GitHub Pages from the `main` branch, repo root, of
  `github.com/AndreaCarver/SilvaSite`. Custom domain via [CNAME](CNAME). Pushing
  to `main` deploys; there is no CI.
- **Backend:** Firebase project `silvasite-4be9b`, **Realtime Database + Email/Password
  Auth only**. All three apps load the Firebase **v10.12.0 compat** SDK from gstatic.
- **Security rules:** [database.rules.json](database.rules.json) is the source of
  truth, but there's no `firebase.json` / deploy pipeline. Rule changes must be
  pasted into the Firebase console (Realtime Database → Rules) by Andrea. If you
  change the rules file, tell Andrea it needs publishing; a feature that writes new
  data will fail in production until it is published.
- The Firebase web API key in the source is public by design. The rules are the
  real security boundary, so every new data path needs tight `.validate` rules.
- [MIGRATION.md](MIGRATION.md) (untracked) is a plan for moving the site to a new
  GitHub + Firebase account. Note that it predates Versus: it says Wings of Time
  has no Firebase, which is no longer true. The Firebase config is now duplicated
  in **three** places (`firebaseConfig` in `index.html`, `VS_FB` in
  `wings-of-time/index.html`, and `FB` in `factor-fleet/index.html`), and all must
  change in a migration.

## Wings of Time ([wings-of-time/index.html](wings-of-time/index.html))

One ~6,300-line, ~500 KB HTML file: a `<style>` block, then a single `<script>`
IIFE (`'use strict'`) that renders everything into `<div id="app">` by building
HTML strings and setting `innerHTML`. Only external dependencies: Google Fonts
and (for Versus only) the Firebase SDK, lazy-loaded on demand.

### Code style (match it)

- ES5: `var`, `function`, string concatenation. No `let`/`const`, arrow
  functions, template literals, modules, or classes.
- Dense, compact one-liners with short names (`G`, `av`, `fkey`, `$`). Match the
  surrounding density rather than reformatting.
- Section banners like `/* ---------- name ---------- */` organize the file.
  Navigate by grepping for them; line numbers drift quickly. New code goes in the
  matching section, with a banner if it's a new area.
- Comments explain *why* or describe what the player sees, in plain English.
- Escape any user-entered text (hero names, pet names) with `esc()` before it
  goes into HTML.
- Art is hand-written inline SVG strings. Music and sound effects are
  synthesized live with Web Audio; there are no image or audio files.

### Map of the file (grep these banners)

- **CSS:** `HOME`, `BATTLE`, `full-window battle`, `OVERLAY / END`,
  `mode: ops`, `mode: versus`
- `data`: `HEROES`, `DRAGONS` (6 dragons; the last is the boss), `PRESETS`
  (table sets), `STORE`, `QUOTA` (questions per battle)
- `persistence`: the `save` object and `persist()`
- `sound` (SFX) and `music` (`SONGS`, one synthesized theme per place;
  `musSync()` picks the song for the current screen)
- `helpers`, then the avatar gear catalog `AV`
- `content updates`: appended gear, `ART` drawing registry, `PETU`
- `art: weapons / cards / space / animals / cuteskins / cberry / accessories /
  boxbraid / ninja / ninja coats / sports`: SVG for gear, backgrounds, and outfits
- **Team-color variants** (`art: sports`): one drawing (`k`) is shared by
  several `AV.skin` entries that differ only in `tm` (a key into `SPT`). `vg`
  names the group, and `variantOf()` uses it to show one button with color
  swatches. Reuse this pattern for any future multi-color outfit.
- **Hair and hats:** `hairHat()` reports the hat on show, including outfits with
  their own hat (`hat:'phat'` on the skin). A hair style that sticks up or out
  needs an under-a-hat version (see `pig`, `pony`, `ncHatted()`), or it pokes
  through or gets chopped flat. Hair styles with built-in colors go in
  `HAIROWN` so the hair color row dims for them.
- `mode: ops`: Order of Operations sidekick battle (`opsStart()`)
- `mode: versus`: live 2-player battles (`vsOpen()`)
- `game state` (`G`, timers, mastery and hatching), `game modes` (`GMODES`),
  `answering`, `render: battle`, `render: home` (`renderHome()`, `renderCustomize()`)

### Game concepts

- **Modes** (`save.gm`): `classic` (7 × 8 = ?), `missing` (7 × ? = 56),
  `ops` (order of operations), `versus` (live vs. a friend on another device).
  Classic and Missing Factor share the dragon battle; Ops and Versus have their own
  screens.
- **Mastery:** a fact (keyed by `fkey(a,b)`, e.g. `"7x8"`) is mastered after 3
  correct in a row across at least 2 different games (`factMastered`).
- **Eggs and baby dragons:** each times table (2–12) has an egg. It hatches when
  every fact in that table passes a second round of the same mastery test
  (`save.r2`, `checkHatch`). Babies become sidekicks/pets; extra pets (13, 14)
  unlock when all 11 hatch, and `PETU` maps others to boss-win counts.
- **Boss wins → gear:** beating the final dragon increments `save.bossWins`. Gear
  with `u:N` unlocks at boss win N (`avUnlocked`, `itemsAt`). `s:` is a sort key
  for display order.
- **Timer:** `save.timer` seconds per question (0 = off). Ops gets double time.

### Saved data: do not break existing students

Progress lives only in each student's browser: `localStorage['dhm_v1']`, the
`save` object. Students have real progress they care about, so:

- **Gear lists are APPEND ONLY.** Saves store gear as an *index* into each `AV`
  list. Never reorder, insert into, or delete from `AV.*`. Add new items with
  `AV.<group>.push(...)` in the `content updates` section.
- **`VS_PICS` order is the Versus join-code alphabet.** Never reorder it.
- New `save` fields must tolerate being missing from old saves (default them on
  read, as `gameMode()` and `save.music` do). Don't rename existing keys.
- "Reset progress" in the home screen is the only thing that should wipe data.

### Versus (the only Firebase code in the game)

- Room data lives at `versus/<code>` where the code is two letters `a`–`l`
  (two pictures from `VS_PICS`). Rooms go stale after 15 minutes (`VS_STALE`).
- All Firebase access goes through `vsNet` (the `transport` section). Keep it
  that way; the rest of the file never touches Firebase directly.
- Room state uses one- and two-letter keys (`c`, `t`, `q`, `s`, `mx`, `st`,
  `rd`, `wn`, `p1`, `p2`, `r`) that are **validated field-by-field** in
  `database.rules.json`, with `$other: false`. Adding or changing a field, an
  avatar group (`VS_AVK`, also mirrored in the rules' `$g` regex), or a value
  range means updating the rules file too, and Andrea has to publish it.
- If the SDK can't load (offline, blocked network), Versus degrades to an
  "offline" state; the rest of the game works without network.

### Dev tools

There's no debug/unlock-all mode in the shipped game (a `TESTALL` flag was removed
on purpose). If you need one for testing, keep it out of the final edit or ask
first.

## Factor Fleet ([factor-fleet/index.html](factor-fleet/index.html))

~1,350 lines, modern JS. It began as a Claude artifact. Firebase is used only for
Live battle, and the SDK is lazy-loaded when a student hosts, joins, or reloads
during one.

- **Live battle** rooms live at `fleet/<code>`: two letters `a`–`i`, one per join
  picture. **`PICS` order is the code alphabet; never reorder it.** All Firebase
  access goes through `net`. Rooms share only ship color, ship spots, and shots.
- Room fields are explained in the comment above `FB` and **validated
  field-by-field** in `database.rules.json` (`fleet` block, `$other: false`), so a
  new field means a rules change for Andrea to publish.
- A room can be reused once it ends or after 15 idle minutes (`STALE`). `id` is a
  random number that tells one battle from the next on the same pictures.
- `run` (solo) and `L` (live) are checked after every wait so a shot still in the
  air can't land in the next game. Keep doing that in new async code.
- **Sound** is synthesized live with Web Audio, like Wings of Time. `sfx(kind)`
  plays effects; `SONGS` holds one theme per place and `musTick()` picks the song
  from what's on screen. Music and sound have separate buttons, both on by default,
  and nothing plays until the first tap (`unlock()`). Music gets quieter and muffled
  while a question is open and during Read aloud.
- **Tricky facts and bonus squares:** `ffFacts` (`{"7x8":2}`) remembers missed
  facts. `pickBonus()` stars 3 or 4 squares with those facts first, then common hard
  ones, and a right answer there earns a sonar scan. Times facts only. This stays on
  the device and is never sent in a live battle.
- **Computer levels** (`ffCpu`): `easy` guesses more and sometimes misfires, `medium`
  searches next to hits, `hard` uses `bestGuess()`. None of them peek at ship spots.
- **Solo battles are saved** to `ffSave` after every move with whose turn is next, and
  the title screen offers "Continue battle". Anything added to `S` must survive JSON
  and tolerate being missing from an older save.
- Preferences: `ffLen`, `ffSfx`, `ffMusic`, `ffColor`, `ffQ`, `ffCpu` in
  `localStorage`, plus `ffLive` in `sessionStorage` to rejoin a live battle.

## Missing Work Checklist ([index.html](index.html))

~2,900 lines. Uses Tailwind (Play CDN 3.4.17), Lucide icons, and Firebase compat
SDK (database + auth), with modern JS (`const`/`let`, `async`/`await`). Views:
student select, password, admin (dashboard + task management), student. Modals
for redeem, settings, bulk add, link task, groups, edit task.

- **Multi-tenant by teacher UID.** All data lives under `teachers/<uid>/`
  (`records`, `tokens`, `config`, `groups`, `profile`, `redemptions`).
  Reward shop prizes are in `config/prizes` (public read so students see them);
  `redemptions` is a teacher-read log that students can only append to.
  Archived tasks keep `task_archived` (ISO time); `getTasks()` hides them and
  `getAllTasks()` includes them.
  `DEFAULT_TEACHER_UID` is Andrea's classroom and the fallback.
  `classroomCodes/<CODE>` maps a code to a teacher UID; students reach a
  classroom via `?c=CODE`.
- Students are identified by number, not name. They can only create/delete
  `completion` records and adjust their own numeric token count; everything else
  needs teacher auth. See the `teachers` block of the rules.
- Top-level `records` / `tokens` / `config` are legacy read-only paths.

## Testing changes

No automated tests. To check a change, open the file in a browser (directly, or
via a local static server, then go to `/wings-of-time/`) and play through the
affected screens. Check the browser console for errors.

- Wings of Time persists to `localStorage`, so testing touches the tester's own
  save. Use a private window or a separate browser profile to avoid wiping real
  progress.
- Versus needs two browser windows and network access to the real Firebase
  database. There's no emulator setup.
- The checklist talks to the **production** database. Don't create or delete
  real tasks or records while testing without Andrea's OK.
- Students play on school devices and phones. Check narrow widths and touch
  layouts as well as desktop.
