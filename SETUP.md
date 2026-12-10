# trOOp / Skew Me Once

Studio Edition 7.0. One self-contained HTML file; no build or installation is required to play.

## Play or update the presentation site

Open `index.html` in a modern browser. For the live presentation site, replace `index.html` at the root of `yasminaref/troop-daily-game` with the included file and commit. Upload the extracted files, not this ZIP or its enclosing folder. The expected GitHub Pages address is https://yasminaref.github.io/troop-daily-game/ . This package does not itself deploy the site.

If Pages is not enabled, use repository Settings → Pages → Deploy from a branch, select the default branch and /(root), and save. The publishing status and final URL are shown by GitHub.

## The current game

- The charcoal trOOp Games hub has one playable game and two disabled coming-soon cards. The purpose popup precedes the game; timers begin only on PLAY or NEXT.
- Round 1 quotes a real Guardian opinion headline about AI and copyright, published September 10, 2025. Publisher, type, date, and source link appear below the headline. Three interpretive answer words identify criminal framing and moral judgment; recognizing loaded language does not establish whether an argument is false.
- Round 2 matches four archived June 30, 2023 student-debt headlines. Correct pairs never sit directly across from one another. Four equal-height rows retain all cutouts.
- Round 3 asks players to select the three real photographs, with at most three selections. VERIFY is available after three picks. Selections can be undone; wrong AI picks reduce precision. The round contains three contributor-supplied photo answers, four contributor-reported AI images, and two scenes generated for this game.
- Round 4 rewrites California’s October 19, 2026 announcement of a proposed $6 million settlement with 23andMe’s former operator over a 2023 data breach. The target is privacy concern/fear. A source link appears under the neutral fact. The local judge checks the proposed-settlement premise, rejects some fabricated claims, and estimates framing through word/phrase signals. It is a heuristic, not AI judging or independent fact verification.
- Reaching at least 1,000ft opens the vault and reveals a metallic golden banana with confetti and a synthesized bass/chime. A shorter chain receives a locked-vault ending. Both endings include a small trOOp monkey sign-off. Reduced motion shows the result without the animated descent or confetti.

## Assets and persistence

Images, styles, game logic and sounds are embedded or synthesized. Google Fonts load when available; system fonts are fallbacks. The four supplied AI files and three supplied photo files are embedded unchanged, using CSS crop positions. No external image hosting is required. The two generated scenes use ordinary embedded image elements cropped from their original 3×2 sheet.

Daily progress uses browser local storage and the America/Chicago date. This content revision uses a new save namespace so old prompts, answers and selected cells do not carry into the revised demo. Replay is available at the end. Challenge URLs encode the writer’s headline and include angle=fear; older anger/excitement challenge links remain readable.

## Purpose and location demo

Donations and program partnerships are aspirational, explicitly labeled as inactive. Find my city is optional and requests browser location permission only after a click. It estimates a nearby U.S. city from a bundled list within 65 km, without saving coordinates or sending them to a reverse-geocoding service. It is not comprehensive location coverage.

## Validation and limits

Gameplay logic checks cover all four rounds, timers, brief lengths, real-photo selection caps and swaps, incorrect-image penalties, source labels, premise checks, challenge links, progress restoration, and winning/losing vault paths. The animated descent callback and reduced-motion ending were checked in a simulated DOM. Full visual browser verification was unavailable.

This demo does not fetch a fresh news feed every day. Sources are dated snapshots. The last-round grade is rule-based; a production AI judge would require a separately hosted backend and a private API credential. See CREDITS.md for source and image provenance details.
