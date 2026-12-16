# Bloodhound Studios — public site

Static legal and support pages for Bloodhound Studios titles. GitHub Pages
serves this repo from `main`, `/` (root); `.nojekyll` keeps Pages from running
the content through Jekyll.

```
/index.html                    studio landing
/style.css                     the only stylesheet, shared by every page
/robots.txt                    indexing decision, with its caveat
/404.html
/gridinfect/index.html         Grid Infect — game and support page
/gridinfect/privacy.html       privacy policy
/gridinfect/terms.html         EULA
/gridinfect/suitability.html   age suitability
/gridinfect/notices.html       third-party licence notices
/cryptogramjam/index.html      Cryptogram Jam — game and support page
/cryptogramjam/privacy.html    privacy policy
/cryptogramjam/terms.html      EULA
/cryptogramjam/suitability.html  age suitability
/cryptogramjam/notices.html    third-party licence notices
/crystalheist/index.html     Crystal Heist — game and support page
/crystalheist/privacy.html, terms.html, suitability.html, notices.html
/mysticloom/index.html       Mystic Loom — game and support page
/mysticloom/privacy.html, terms.html, suitability.html, notices.html
/sylvanwick/index.html       Sylvanwick Match — game and support page
/sylvanwick/privacy.html, terms.html, suitability.html, notices.html
/cephalo/index.html          Cephalo — showcase app and support page
/cephalo/privacy.html, terms.html, suitability.html, notices.html
/ultimate/index.html         Ultimate Tic-Tac-Toe — game and support page
/ultimate/privacy.html, terms.html, suitability.html, notices.html
/tools/check.js                pre-merge checks, plain Node, no dependencies
/OPEN-QUESTIONS.md             decision record for these pages
```

The per-title subfolders are load-bearing: store consoles hold direct links
into them. Do not flatten them and do not rename a file once it has been
submitted to a console. `tools/check.js` fails if one of the five pages of any
title moves.

## Rules these pages hold to

Hand-written HTML plus one shared stylesheet. No build step, no framework, no
dependency to install. Whoever fixes a clause in two years should be able to
open the file and edit it.

No script, no webfont, no image, no analytics, no tracker. Every page reads with
JavaScript off and makes exactly two requests: itself and `style.css`, both
same-origin. A privacy policy that loads a font from a third party contradicts
itself. Anchor links out to Google's own policies are fine — the reader chooses
to follow those.

Every page is readable at 390px wide. Store reviewers open these on a phone.

## Checks

```
node tools/check.js
```

Runs in CI on every push and every pull request into `main`
(`.github/workflows/check.yml`, status check name `check`). It asserts the
frozen paths exist, that no page carries a placeholder, that nothing off-origin
is fetched, that every internal link and fragment resolves, that each page links
its siblings and the root, that Grid Infect's level and world counts match the
shipped game, that page metadata is present, that each title's legal pages agree
with each other, and that each title's `notices.html` reproduces in full, rather than names, every licence
text (Apache 2.0, MIT, OFL 1.1) its components cite.

The check reports but does not block: there is deliberately no branch ruleset
requiring it, so a red run will not stop a merge or a direct push to `main`.
Read the run before you push a policy change. `OPEN-QUESTIONS.md` records that
decision and the rest of them.

## Editing

**This repo carries pages only.** No code, no build tooling, no game content.
It has to outlive the projects it documents.

Adding a title: copy the `gridinfect/` folder, replace the content, add a link
from `/index.html` (the title entry and its five pages in the footer), and in
`tools/check.js` add a row to `TITLES` and extend the `FROZEN` and `SIBLINGS`
lists. The per-title checks (package id, effective dates, address, legal name,
governing law, licence texts) then run for the new title too.

Amending a policy: change the effective date in the same commit. The check
requires the effective dates on each title's legal pages to agree, so they
move together.

Contact: bloodhoundstudios@gmail.com
