# prep-1 platform handover

Written 2026-12-13 for whoever picks this up next. Facts only.

## Repo and routes

- Repo `drhishamscience/unit1`, branch `main`, served by GitHub Pages.
- Arabic platform: https://drhishamscience.github.io/unit1/ (`index.html`)
- English platform: https://drhishamscience.github.io/unit1/unit1-en/ (`unit1-en/index.html`)
- Teacher board: https://drhishamscience.github.io/unit1/board.html (asks for the board key; the key is not in the repo)
- Prep-2 platform (different unit, same pattern): `unit-prep2/index.html`, `unit-prep2/board.html`
- Game preview (standalone, not wired in): `atom-mission.html` at repo root, https://drhishamscience.github.io/unit1/atom-mission.html

## Lessons and ids

| # | Arabic | lesson id | big game activity id | BGG_page prop |
|---|--------|-----------|----------------------|---------------|
| 1 | تركيب الذرة | `atom` | `atomLab` | `lab` |
| 2 | الجدول الدوري | `table` | `familyRace` | `race` |
| 3 | المادة وخصائصها | `matter` | `densityPro` | `dens` |
| 4 | الروابط الكيميائية | `bonds` | `bondPro` | `bond` |

Lesson ids live in `pr` (cards), activity lists in `Bf`, activity descriptions in `Of`. The router that opens a
game is a chain of `if(n==="atomLab")return m(BGG_R.createElement(BGG_page,{onBack:S,game:"lab"}));` lines inside
the root component. The current big games are the `BGG_*` functions in the same bundle; replacing that engine
while keeping the four ids and router lines needs no other change.

## Lock check (student side)

- `ks=["table","matter","bonds"]` lists the gated lessons; lesson `atom` is never gated.
- `pn(id)` = "is gated". `Ya(lesson)` = JSONP call to `${Tn}?view=exam&lesson=<id>&cb=<random>`, 25s timeout.
- `wo(lesson, force)` = the check. Caches in memory (`Os`), retries once after 1.2s on failure, falls back to the
  last known state in localStorage `unit1-locks.v1`, and returns open when it has never heard from the server
  (it never reports "closed" because a request failed).
- The hub re-checks all gated lessons on mount and again on `visibilitychange` / `focus`, so a tab that was open
  before the teacher opened a lesson updates without a reload.
- Lock UI: hub card badge `.hub-card-lock`, lesson-page banner `.hub-lock`, locked tiles `.hub-act--locked`.
- Server: `?view=locks&key=<board key>` returns `{lessonId: true|false}`, `?view=lock&lesson=<id>&state=open|closed&key=<board key>`
  sets it. Closed lessons return `open:false` and no questions from `?view=exam`, so the server enforces content.

## Attempts

- `ATT=2` (two attempts per lesson). The per-lesson counter is in localStorage `unit1-done.v1` (`Ss()` reads,
  `Vp()` writes, `nW(lesson)` returns the count, `nA()` records a result). The student sees no attempt wording;
  the gate opens the second attempt silently and keeps the best score.
- Other keys: `unit1-student.v1` (name), `unit1-progress.v1`, `unit1-visited.v1`, `unit1-intro.v1`, `unit1-locks.v1`.

## Backend (Apps Script)

- AR: https://script.google.com/macros/s/AKfycbwURIh5OFD5nV6IHO89h6gHHTBxKAUX79edNVlXO9tRnvPVjlsXifSDqpc-ry5GGZp_/exec
  project `1P4et1gFXr6YxuUMJF0P_IabKotFo5CN2UZzL2Q-ZlblS7DgQ4_RHW8zy`, deployment version 26 as of 2026-12-13.
- EN: https://script.google.com/macros/s/AKfycbx_nJ2IngV5Nc4aFh80GHfkzb11RPJbPE1J616t38KWuCvahV61UvMP8nFd4bwEBaU/exec
  project `1BBIDOVNcHqABA38y2VDE-snBJfhqx1ACM4_mpZMaoZC5GFJg94bIAVNf`, deployment version 11 as of 2026-12-13.
- Views: `?view=json&key=` (rows + best), `?view=visits&key=`, `?view=csv&key=` and `?view=csv&kind=best&key=`,
  `?view=locks&key=`, `?view=lock&lesson=&state=&key=`, `?view=exam&lesson=&cb=` (JSONP).

## How to deploy

GitHub Pages (the CLI file upload renames the file to `N-<name>`, so do it in the page):

1. Open `https://github.com/drhishamscience/unit1/upload/main` (add `/unit1-en` for the English build).
2. In the page, build the file and hand it to the input, which keeps the exact name:
   `const dt=new DataTransfer(); dt.items.add(new File([text],'index.html',{type:'text/html'}));
    const i=document.querySelector('input[type=file]'); i.files=dt.files; i.dispatchEvent(new Event('change',{bubbles:true}));`
3. Wait about 20 seconds for the upload to finish, then fill the commit summary and click "Commit changes".
   Committing too early returns an HTTP 400.
4. Verify with the contents API and md5, not raw.githubusercontent (it serves a cached copy for a while):
   `https://api.github.com/repos/drhishamscience/unit1/contents/index.html?ref=main`

Apps Script (both projects, same flow):

1. Open the project editor and wait for Monaco.
2. `const m=monaco.editor.getModels().find(x=>x.getValue().startsWith('<!doctype html'));` check `m.getValue()`
   equals the previous build, then `m.setValue(newText)`.
3. Click the visible button whose aria-label contains «حفظ» ("Save project to Drive"). Confirm the «تم الحفظ» toast.
4. Publish a new version on the existing deployment: button «نشر» -> menu item «إدارة عمليات النشر» -> the
   dialog's edit button (aria-label «تعديل») -> open the version combobox -> option «الإصدار الجديد» -> «نشر».
   The dialog then shows the new version number and the same deployment id.
5. Check the `/exec` URL serves the new bytes (look for a marker string).

## What is left

- Lesson 1 game exists only as the standalone preview `atom-mission.html`. Once the teacher approves it, it has to
  become the lesson-1 big game card in both builds (Arabic and English), replacing `atomLab`/`BGG_page` game `lab`.
- Lessons 2, 3 and 4 still have the old button-and-quiz style games. They should be rebuilt in the same style as
  the preview: a character, finger drag and drop, stages, juice, an end screen. One lesson at a time, screenshots
  of real drag play before moving on.
- Nothing in the preview writes to the board, and it does not touch locks, attempts, ticks or student records.

## Lesson 1 game: the 3D build (current)

- File `atom-mission-3d.html` at repo root, https://drhishamscience.github.io/unit1/atom-mission-3d.html
  (the earlier 2D build is still at `atom-mission.html`; he rejected 2D and asked for 3D).
- Self-contained: three.js r160 UMD is inlined in the first script tag, the game is the second script tag.
  Source of truth for the game code: the `game3d.js` + `shell3d.html` pair used to build the file, or edit the
  second script tag directly. Rebuild by concatenating shell + three.min.js + game3d.js (702 KB total).
- Scene: `world` group (atom, tray, hero) scaled to the viewport width in `resize()`; camera fov 50 at (0,1.05,8.4)
  looking at (0,0.05,0); nucleus target is a sphere of radius 0.5 with a gold outline torus; K ring radius 1.2,
  L ring 1.75; tray particles at y -2.3, x -1.05/0/1.05, z 1.15.
- Input: pointer events on the canvas (`touch-action:none`), drag plane z = TRAY_Z, drop test in screen space
  (nucleus = projected centre + radius, shells = min distance to the projected ring polyline, 52 px tolerance).
- `window.__g` exposes camera, world, atom, trayGroup, hero, ringK, ringL and `reframe({cam,look,fov,atomY,trayY,scale})`
  for tuning framing without a rebuild. `?debug` adds an fps readout; `window.__fps` is the rolling fps.
- Measured on a 390x844 phone viewport: 60 fps idle, about 41 fps during rapid drags (cloud browser, software GL).

## Deploying a file larger than 256 KB

The tools CLI caps `--script-file` at 256 KB, and its file upload renames the file, so for the 700 KB game build:
gzip the HTML, base64 it, send it in two `window.__B += "..."` chunks, then a third call inflates it with
`DecompressionStream('gzip')`, wraps it as `new File([text],'atom-mission-3d.html')` and dispatches `change` on the
GitHub upload input. Chunk files: `chunk1.js`, `chunk2.js`, `assemble.js` in the build agent's workspace.

### Framing rules in the 3D build (do not break these)

- `resize()` fits the world to the viewport: `s = min(halfH / 1.95, halfV / 1.9, 1.55)`, where
  `halfV = tan(fov/2) * (camera.z - 0.3)` and `halfH = halfV * aspect`. 1.95 is the half-width the widest
  (L) ring needs with margin.
- `placeHero()` then puts the mascot's centre at 72% of the viewport width by projecting two probe points, so
  the whole character (body, gold ring, spark) stays on screen at any width. Clamped to 0.35..1.25 world.
- Tray labels are positioned from the chip's *world* position (`getWorldPosition`) plus 44 px, so they sit
  below the sphere instead of on it. Using the local position was a bug that put them over the sphere.
- Checked with the mascot, tray and rings measured in page (Box3 projected to screen): 320x640, 360x900 and
  390x844 all keep the character at least 24 px from the right edge and the chips inside the viewport.

## Questions and answer positions (2026-12-26)

- Every question object is `{text, options:[4], answer:"<exact option text>", why}`. The answer is matched by
  string equality with one of the options, so reordering `options` never needs `answer` changed.
- **Answer first in data, shuffled on screen (2027-01-02).** Every question in unit 1 (server `EXAMS` pools plus the
  `atom` client bank `Cp`), unit 2 and unit 3 stores its correct answer at index 0. The owner then asked for the
  options to be shuffled at display time, so all three pages now shuffle what the student sees and keep the stored
  order untouched:
  - unit 1: the quiz renders `wt.__ord` (a shuffled index array memoised on the question object) instead of
    `wt.options`; the click handler still passes the original index, so scoring is unchanged. One patch, in the
    minified bundle: search for `className:"atom-options"`.
  - units 2/3: `shufQ(q)` copies the question and shuffles `options`; applied in `actQuiz` (`pickQuestions(...).map(shufQ)`),
    `actRounds` (`shufQ(rounds[i])`) and `actSim` (once per step via `ask.__sh`).
  Keep the answer at index 0 in new questions and let the render shuffle handle the rest.
- All results were cleared on 2027-01-02 (74 attempts, 16 visits) so students start fresh on the shuffled version; the
  CSV backup taken just before is with the build agent (`prep1-results-backup-2027-01-02.csv`).


## الوحدة الثالثة (2027-01-02)

- New page `unit3/index.html` → https://drhishamscience.github.io/unit1/unit3/ — same build as unit2 (copied from
  `unit2/index.html`, so the CSS, the act engine, the sounds, the locks and the attempts logic are identical).
  Its extra CSS still uses the `u2-*` class names on purpose; do not rename them without editing the JS too.
- Unit 3 of the ministry book: «الكائنات الحية تركيبها وعملياتها», 3 lessons (book pp. 62-85 of
  `Science_Prep1_T1.pdf`):
  | # | Arabic | lesson id |
  |---|--------|-----------|
  | 1 | الخلايا والحياة | `u3cells` |
  | 2 | الصفات العامة للكائنات الحية | `u3traits` |
  | 3 | الميكروبات | `u3microbes` |
- Every lesson has 5 acts in the same shape as unit 2: notes, quiz (exam card, first), sim (5 steps), sort, rounds
  (10). `window.BANK` has 30 questions per lesson, 4 of them `hard`, and the correct answer is balanced across the
  4 option positions (8/8/7/7 per lesson). Question text in فصحى, `why` in Egyptian Arabic.
- Storage keys: `unit3-done.v1`, `unit3-progress.v1`, `unit3-locks.v1`; `QSET_VERSION = 1`.
- No Apps Script change was needed: `?view=exam&lesson=<new id>` answers `open:true` for a lesson id the server has
  never seen, and `?view=lock&lesson=<id>&state=…` stores any id. So a new lesson is open until the teacher closes
  it from the board.
- `index.html` unit chooser now has a third card (`#upk-3` → `unit3/`). `board.html` knows the three unit-3 ids,
  labels them «و٣ — …», and maps the three lesson titles to unit 3 (chip «و٣»).
- Source of the content: the ministry book PDF
  `https://elearnningcontent.blob.core.windows.net/elearnningcontent/2026_2027/Prepratory/Prepratory1/Term1/StudentBook/Science_Prep1_T1.pdf`
  (scanned, 102 pages) OCR'd with `pdftoppm -r 130` + `tesseract -l ara`. Build script and content modules:
  `build.py`, `content_l1.py`, `content_l2.py`, `content_l3.py` (kept in the build agent's workspace, regenerate
  `unit3/index.html` from `unit2/index.html` with them).

## 2027-01-02 (later)

- Lock control fixed for the new lessons: `EXAM_LESSONS` in the AR Apps Script now also lists `u3cells`, `u3traits`,
  `u3microbes`; published as deployment version 29 on the same `/exec` id. `setExamState_` throws for a lesson id it
  does not know, so any future unit needs its ids added there before the board's toggle works for it.
- All three units' questions were reviewed against the ministry book on 2027-01-02: unit 1 pools (table/matter/bonds,
  30 each), unit 1 lesson-1 (`atom`) client bank (30, inside the minified bundle, array `Cp`), unit 2 (150), unit 3
  (135). No wrong answers were found.
