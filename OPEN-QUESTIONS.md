# Decisions — Grid Infect legal and support pages

Nothing is open. This file is kept as the decision record for the Grid Infect
legal and support pages, so a later edit can see what was chosen and why rather
than re-deciding it. No placeholder text exists on any live page, and
`tools/check.js` fails the build if one appears.

## Decisions taken

- **Required status check on `main`.** Declined. `tools/check.js` runs in CI on
  every push and every pull request and reports a status check named `check`,
  but no branch ruleset requires it, so a red run reports without blocking.
  On a single-committer repo that is a deliberate trade: no ceremony to push,
  and the cost is that nothing stops a failing commit reaching `main` and
  publishing. If that ever bites, the rule is Settings -> Rules -> Rulesets ->
  target `main` -> Require status checks to pass -> add `check`.
- **Developer legal name.** Christopher Mahar, trading as Bloodhound Studios.
  Published in the EULA Contact section beside the address, which is what
  Apple's Minimum Terms ask for. The landing page and the privacy policy carry
  the studio name alone, which is correct for those surfaces. The check fails if
  the legal name is dropped from the EULA.
- **Governing law and forum.** Connecticut. `terms.html` clause 11 now names the
  law of the State of Connecticut and gives the state and federal courts in
  Connecticut non-exclusive jurisdiction, without displacing a consumer's local
  protections. Connecticut abolished county government in 1960 and organises its
  courts by judicial district, so naming the state rather than a county is the
  correct form. `tools/check.js` fails if clause 11 reverts.
- **Trader address.** 1656 Meriden-Waterbury Turnpike, Unit #2124, Milldale,
  CT 06467, United States. A mailbox unit, not a residence, so it is safe on
  indexed pages. Published in three places: the EULA Contact section (Apple's minimum terms),
  the studio landing page (imprint, and the same details the store listings
  show), and the privacy policy as the controller's identity (GDPR Art. 13). The
  EU DSA traceability duty binds the stores rather than this site, and is
  discharged by entering the same details in both consoles. The check asserts
  all three pages carry an identical address and that no fourth page grows one.
- **Phone number.** Not published. The support email satisfies Apple's
  contact-details requirement. Both consoles will still ask for a phone
  separately for DSA trader verification; that stays in the console rather than
  on an indexed page.
- **"Fourteen languages"** (`gridinfect/index.html`). Confirmed correct.

## Standing maintenance

- **"the Lock wallet"** (`gridinfect/privacy.html`, on-device data). An
  unexplained in-game term on a privacy page. Worth renaming to something a
  store reviewer will recognise next time that page is touched.
- **SDK and package versions** in `notices.html`. Generated from build manifests
  on 17 September 2026. Regenerate and bump the "Generated" date whenever the
  dependency set moves; the three items under "Scope and limits of this notice"
  record what could not be read from the source tree.

## Crystal Heist, Mystic Loom, Sylvanwick Match (7 December 2026)

- **Pages written from the game repos**, in Cryptogram Jam's form. These three
  differ from the first two titles in carrying the studio's own gameplay
  analytics (Bloodhound Live), a daily reminder and the store review prompt,
  and their privacy policies say so.
- **Analytics is disclosed before it is switched on.** `analyticsUrl` is blank
  in all three `content.json` files, so nothing is sent yet. The policy
  describes what the client sends once the URL is set.
- **Open: analytics and the consent form.** The client sends analytics whenever
  Google's consent step ends with `CanRequestAds` true, which UMP reports after
  any answer to the form, a refusal included. The policies therefore do not
  promise that declining in the form stops analytics; they state legitimate
  interest and an email objection route. Before `analyticsUrl` is set for EEA
  and UK players, either gate analytics on the form's own purposes or add a
  switch in Settings, then amend the three policies.
- **Sylvanwick Match sells random items.** Its suitability page and EULA state
  the odds and the pity rule from `gacha.json`; a change there changes both.
- **Max ad content rating** is not claimed on the three suitability pages: the
  games set none in code. Set it in AdMob and add the sentence then.
