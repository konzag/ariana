# Changelog

## 2026-12-31 · ci(semgrep): keep the rule ids + severity next to the lock (`rules.ids`, as invoices-app #250)
- `.semgrep/rules.ids`: `<pack> <id> <severity>` for every rule of the pinned pack (p/default 1074, sorted), ids only, no rule text (Semgrep Rules License). `rules.py update` writes it next to `rules.lock`, so the next upstream change shows in the update PR as added / removed / re-graded rules; `rules.py verify` refuses a `rules.ids` that does not match the pinned pack; `selftest` checks the list. `semgrep-rules-update.yml` stages it with the lock (Chat 1 2026-12-31 16:35, the second of the six games).

## 2026-12-30 · ci(semgrep): pin `p/default` bd8d20d6 (upstream pack changed 29/12)
- `.semgrep/rules.lock`: `p/default` 1106fd1b… → bd8d20d6… (Chat 1 2026-12-29 17:20; owner 30/12 for the six game repos).
  Security failed at `rules.py verify` once the upstream pack changed; CI on the pack's update branch gave 0 findings.
  Signed commit; the bot's unsigned branch commit does not enter.

## 2026-11-16 · fix: the second word-game site is gone from the school page (owner decision 16/11, DECISIONS §4)
- `school-game/school.html`: every class panel lost its «🎮» section with the link to the external word-game site
  and its «▶ Παίξε τώρα!» button, plus that button's CSS colour. Each panel now holds one section (the stintaxi
  card); the footer follows it directly, no empty slot. Owner-approved content change (GAME-STANDARD §9 exception).
- The CI job «links» (`tools/check-links.mjs`) now checks only stintaxi and the local pages, so the 403s of that site
  no longer turn it red.
- Tests: `tests/no-removed-site.test.mjs` (no file in the repo names the site; red on the old tree, 5 files) and a
  new `tests/school-page.test.mjs` row (every panel: one section, one button, it opens stintaxi). The Δ' row now
  expects the stintaxi link only. Test count 71 → 73, `.coverage-floor` 71 → 73.

## 2026-11-16 · feat: the hub shell in Greek and English (Block 7, owner 02/11)
- `assets/hub-shell.js`: a third round button next to 🏠 and 🔊 switches the shell language: «EN» while Greek,
  «ΕΛ» while English. The 🏠 / 🔊 labels (title + aria-label) follow it: «Πίσω στα παιχνίδια» / «Back to games»,
  «Ήχος» / «Sound». The choice is kept on the device in `games.lang` (one key for every game of the hub, try/catch,
  Greek when unset or invalid). Only the shell changes language: the games themselves stay Greek and `<html lang>`
  is untouched (GAME-STANDARD §9); the bar carries its own `lang`.
- Tests: `tests/hub-shell-lang.test.mjs` (5 node tests) and `tests/ui/lang.spec.ts` (5 browser tests: default Greek,
  switch + persist + reload, invalid value, storage that throws, axe on the bar in English), red on the old shell.
  `tests/storage.test.mjs` lists the new key. K9 `el-en-strings` is now present (allowlist entry removed).
  Test count 61 → 71, `.coverage-floor` 61 → 71.

## 2026-11-11 · privacy: no child age or current class in this public repo (owner decision L4-29)
- `school-game/school.html`: the greeting no longer names a class or school year; the first tab (Α') opens first
  and no tab has a ⭐. The class picker and every panel stay the same.
- README, CLAUDE.md and this changelog no longer state an age or a class. `tests/no-child-age.test.mjs` keeps it so.

## 2026-11-02 · fix: school.html class links (L1-37)
- `school-game/school.html`: the class tabs and links were brought up to date. Content only, the game itself is not
  rewritten (GAME-STANDARD §9; the owner asked for this fix). No localStorage on this page.
- Links: the Δ' links go to stintaxi.com «Δ' τάξη» and a second word-game site «Δ ΔΗΜΟΤΙΚΟΥ» (both checked). That site's
  links of Γ' and Ε' were soft 404s (redirect to its generic /community page); they then used other tags.
  (That site was removed on 2026-11-16, see above.)
  The em dashes in the card titles became colons.
- Fonts: `school-game/fonts/` holds Comfortaa 500/700 (Greek + Latin woff2, @fontsource 5.3.0, the same files the
  hub serves) with `OFL.txt` (SIL OFL 1.1); the page imports `fonts/comfortaa.css` instead of the hub path.
- Tests: `tests/school-page.test.mjs` (6 node tests: active tab/panel/greeting/links of Δ', no external CSS or font,
  font files + licence) and `tests/ui/school.spec.ts` (browser: Δ' open first, every request same-origin, the woff2
  files load from `school-game/fonts/`), both red on the old page. `tools/check-links.mjs` + CI job «links»: every link
  on the page answers 2xx/3xx with no soft 404. Test count 45 → 52, `.coverage-floor` 45 → 52.

## 2026-10-22 — fix: geography brand link name (ARIANA-T1)
- `geography-game/geography.html`: the logo link's `aria-label` is now «Passport Explorer της Αριάνας, αρχική», so
  its accessible name contains the visible text (WCAG 2.5.3, axe `label-content-name-mismatch` at 1280 px).
  **Label only**, nothing else in the child's code changed.
- **Owner-approved exception to GAME-STANDARD §9** (owner decision 12, 2026-10-22): §9 keeps the old games as they
  are (shell only); this one accessibility label was allowed.
- Tests: the two `test.fail` entries for ARIANA-T1 in `tests/ui/axe.spec.ts` are removed (axe now passes on all
  4 pages × light/dark × 360/1280); new node test in `tests/pages.test.mjs` checks the label starts with the visible
  text (fails on the old label). Test count 44 → 45, `.coverage-floor` 44 → 45.
