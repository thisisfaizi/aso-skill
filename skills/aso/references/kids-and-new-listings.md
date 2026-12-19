# Writing a new Google Play listing (no live page yet), incl. kids' apps

The audit flow assumes a live listing. For a first release, write the listing against the same scoring criteria.

## Text
- **Title (30):** brand + the top category keyword, e.g. "<Brand>: <Genre> Simulator". Check how the top 10 competitors name themselves (search `site:play.google.com <genre>`) and use the term they all share; that's the query people type.
- **Short description (80):** the core verbs plus the audience ("Make, mix & squish … made for kids"). It's indexed, so don't repeat the title's words.
- **Full description:** first 2 lines carry the pitch (shown before "more"), then ALL-CAPS feature headers. Use each main keyword 1–3 times naturally, about 2% density for the main term. ~2,000 characters is plenty for a new app.
- **Count characters in code**, not by eye, and keep the counts in the deliverable.
- **Banned in the title:** emoji, ALL CAPS words, "free", "best", "#1", "top", "new", "sale", and calls to action. Also keep them out of icon and screenshot text.
- **No competitor or other-game names** anywhere, including "like <game>".

## Kids' and Families apps
- Parents decide the install, so put a trust block near the end of the description: no ads, no in-app purchases, no accounts or chat, works offline, no timers, grown-up check before sharing. **Only claim what the build actually does**, because the Families review checks it.
- Competitor reviews in kids' genres mostly complain about **ads** and **items locked behind ads**. If the app has neither, say so plainly; it's the strongest conversion line.
- Category: check which category and tags the top competitors use (e.g. Simulation + "Toy simulation"). Matching them puts the app in the same browse rows.
- Screenshots: show real gameplay with short, verb-led captions. Leave out screens with third-party logos (share targets) and test or placeholder names.

## Deliverable
Save in fastlane `supply` layout (`metadata/android/<locale>/title.txt`, `short_description.txt`, `full_description.txt`, `changelogs/<versionCode>.txt`, `images/icon.png`, `images/featureGraphic.png`, `images/phoneScreenshots/`), so it can be uploaded by hand or with `fastlane supply` later.
