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
- **Analytics follows the consent form.** Where the IAB TCF applies, the games
  send analytics only when the form's answer grants purposes 1 and 10, and the
  answer is read again when Privacy Options closes (`TcfConsent` in each game,
  `docs/SPEC.md` section 4). UMP's `CanRequestAds` is true after any answer, a
  refusal included, so it decides ads only. The policies name consent as the
  GDPR basis. Outside the TCF regions there is no in-app switch; the policies
  give the email route.
- **Sylvanwick Match sells random items.** Its suitability page and EULA state
  the odds and the pity rule from `gacha.json`; a change there changes both.
- **Max ad content rating** is not claimed on the three suitability pages: the
  games set none in code. Set it in AdMob and add the sentence then.

## Cephalo (7 December 2026)

- **The showcase app sends one device report per launch** (10 December 2026;
  before that it sent nothing). It goes to Bloodhound Live as a `device` event:
  install id, build, device and GPU facts, start-up stages, how recent runs
  ended, recent error lines. The privacy page lists it, the 400-day retention
  and the switch, **Settings, Send device report**, which is on by default.
  There is no consent form in the app: it has no ads SDK and so no UMP. That is
  acceptable on Internal testing; decide the default, or add a first-run
  question, before a public release in a TCF region. No ads, purchases,
  third-party SDK or accounts. Adding any SDK or network call changes that page.
- **Google Play only.** The pages name no App Store listing; add it when one
  exists.
- **Notices cite MIT and OFL only**, so `tools/check.js` now requires a licence
  text only where a page cites it. The built-in Unity font is recorded as
  Liberation Sans under OFL 1.1 from Unity's documentation, not read from the
  engine binary.
- **Confetti has no pages yet.** Its services are not deployed, so what they
  store and for how long is not decided. Write its policy when M5 ships.

## Potion Master (9 December 2026)

- **Pages follow Mystic Loom's**, the same mobile stack: AdMob with UMP
  consent, Unity IAP (Remove Ads), Bloodhound Live analytics decided by the
  consent form, saves on the device only. The store review prompt is in the
  build (`com.google.android.play:review`), so the privacy page and notices
  carry it. Potion Master has no notifications: no reminder text, and no
  Mobile Notifications package in its notices.
- **The game page mentions colour mixing on Easy** without addressing it to
  children: the app is not directed at under-13s, and Play's Families policy
  reads child-directed marketing copy as a target-audience signal.
