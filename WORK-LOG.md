# Work Log

Every finished unit of work from the autonomy engine, with its evidence. Rendered from `queue.json`; updated whenever a unit closes.

## Collect Abit motherboard manuals (all lines: Fatal1ty, MAX, NF7/IP35/IC7 generation)

- Unit: `mb-abit-collect`
- Closed: 2026-12-04
- Evidence: Collected from the mirror of Abit's own FTP manual index (downloads.bl4ckb0x.de/ftp.abit.com.tw/pub/download/manual/english/, 265 files listed; Wayback Machine was temporarily offline this run). 237 motherboard zips attempted, 192 board groups collected, 213 unique verified manuals (631,617,013 bytes) preserved to Dropbox /BareBoard-Computing-Docs/abit/ (221 Dropbox entries incl. 8 preserved-not-extracted Pentium-era SFX zips: pb4e, pe5e, ph5e, pi4e, pn5e, pr5r2e, pt5e, pt5r2e). Verification: pypdf text token where readable; 55 Distiller-era PDFs verified visually from rendered covers (abit-sheets/); PX5 manual converted from Abit's Word 6.0 doc and TOC-verified. Non-board finds excluded with reasons (G740 graphics, AC10/AC11 risers, AB-2003 DigiDice system). Census updated via build_census.py: 292 models enumerated, 279 collected. Ledger: ~/workspace/bareboard-computing-expansion/motherboard-census/collection/abit-ledger.json. Preservation only; publication stays link-only per rights gate.

## Generate and set the social-preview image for Verum-Bespoke-Singularity

- Unit: `gh-social-verum`
- Closed: 2026-12-04
- Evidence: Social preview set live for JamesMarcusAnderson/Verum-Bespoke-Singularity: generated original 1280x640 PNG (45,457 bytes) at ~/workspace/goals/best-github-on-the-entire-platform/staged/social-previews/verum-bespoke-singularity.png, uploaded via GitHub Settings > Social preview in the live browser (signed in as JamesMarcusAnderson, upload persisted after reload). Verified live: repo page HTTP 200 and og:image is the custom uploaded image https://repository-images.githubusercontent.com/1418141597/7bf09ec6-7490-4734-84b9-8429a5c019d9 (not the default card).

## Generate and set the social-preview image for firmware-security-toolkit

- Unit: `gh-social-fst`
- Closed: 2026-12-04
- Evidence: Social preview set live for JamesMarcusAnderson/firmware-security-toolkit: generated original 1280x640 PNG (58,098 bytes) at ~/workspace/goals/best-github-on-the-entire-platform/staged/social-previews/firmware-security-toolkit.png, uploaded via GitHub Settings > Social preview in the live browser (signed in as JamesMarcusAnderson, persisted after reload). Verified live: og:image is the custom uploaded image https://repository-images.githubusercontent.com/1416012551/17fdcef6-ff1d-4103-b77d-879934884f68 and repo homepage loads as public.

## Generate and set the social-preview image for bareboard (bareboardorg/bareboard)

- Unit: `gh-social-bareboard`
- Closed: 2026-12-04
- Evidence: Social preview set live for bareboardorg/bareboard: generated original 1280x640 PNG (42,173 bytes) at ~/workspace/goals/best-github-on-the-entire-platform/staged/social-previews/bareboard.png, uploaded via GitHub Settings > Social preview in the live browser (signed in as JamesMarcusAnderson, upload persisted after reload, preview image shown in settings). Repo page https://github.com/bareboardorg/bareboard loads public (HTTP 200 via browser.open, head f9131b48). og:image meta value could not be read through browser tools (meta tags not exposed); settings persistence is the verification.

## Ship Chair Control as its own GitHub repo (chair-control)

- Unit: `gh-ship-chair-control`
- Closed: 2026-12-04
- Evidence: Shipped Chair Control v1 as its own public repo https://github.com/JamesMarcusAnderson/chair-control (created via GitHub web UI, empty, then pushed via connector). Standalone build in ~/workspace/autonomy/work/chair-control: site chrome stripped (no nav/footer/search/i18n/quotes assets), site-relative links rewritten to absolute bareboard.org URLs, only the app CSS bundled with the base variables it needs. Re-ran the 28-check jsdom suite against the standalone build: 28 passed, 0 failed (harness copy at ~/workspace/bareboard-runtime/test/run-chair-control-standalone-test.mjs). Pushed 6 files (index.html, pmd-control.js, style.css, README.md with the read-only-on-real-hardware safety rule + simulator instructions, MIT LICENSE, DESIGN.md) in commit fd73f6b2b5f013be5d491c5eb55d8d76d9daffab on main. Verified live: repo page public, default branch main, head fd73f6b, MIT license detected, README renders, all 6 root files present.

## Ship w3-verify — the W³ Watchmen methodology as a citable public repo

- Unit: `gh-ship-w3-verify`
- Closed: 2026-12-04
- Evidence: Shipped w3-verify as a public repo https://github.com/JamesMarcusAnderson/w3-verify (created via GitHub web UI, empty, no README/license initialized). Assembled from the site's Watchmen material in ~/workspace/bareboard-site/watchmen.html + watchmen/index.html + watchmen/audit-checklist.html: README.md (version 1.0.0, how to cite, how to apply), STANDARD.md (watchmen rules, examination fields, seven-step audit, audit checklist, honesty rules), INSTRUMENTS.md (all 28 instruments with type/openness/one-line verdicts; split stated exactly as 21 full + 7 summarized). No LICENSE file shipped — license is James's pending call, noted in README. Pushed 3 files via connector in commit 52f8fd0c59746b7b12e1366bf0378a3743e792d3 on main. Verified live: repo public, default branch main, head 52f8fd0, all 3 root files present, README renders.

## Collect all 89 EVGA motherboard manuals from EVGA's live manuals index

- Unit: `mb-evga-collect`
- Closed: 2026-12-04
- Evidence: 87 of 89 EVGA boards collected: 139 files, 406,991,498 bytes, verified (opens, page counts, board match), in Dropbox /BareBoard-Computing-Docs/evga/; ledger ~/workspace/bareboard-computing-expansion/motherboard-census/collection/evga-ledger.json. Z87 FTW + Z87 Classified manuals no longer served by EVGA (archive-hunt targets).

## Slice 3: full builds for the 2012 ThinkPad generation (T530, W530, X230, X230 Tablet, X1 Carbon 1st Gen)

- Unit: `slice3-thinkpad-2012`
- Closed: 2026-12-04
- Evidence: Commit 2a36151 (bareboardorg/bareboard): T530/W530/X230/X230 Tablet/X1 Carbon 1st Gen full pages + 5 board pages + 20 cross-link files, 30 files. QC merged view 342 pages, PROBLEMS 0, 22,746 links 0 broken. 17 factory docs in Dropbox /BareBoard-Computing-Docs/lenovo/.

## Public work ledger in the autonomy-engine repo

- Unit: `public-ledger`
- Closed: 2026-12-04
- Evidence: WORK-LOG.md rendered from queue.json and pushed to github.com/JamesMarcusAnderson/autonomy-engine, linked from README. Re-render on every future unit close.
