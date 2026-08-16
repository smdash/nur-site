# nur-site

Public site for **Nur**, the Arabic literacy app — landing page, support page and privacy
policy, served by GitHub Pages.

    Landing  https://smdash.github.io/nur-site/
    Support  https://smdash.github.io/nur-site/support.html
    Privacy  https://smdash.github.io/nur-site/privacy.html

Both the Support URL and the Privacy Policy URL are required by App Store Connect.

## ⚠️ The privacy policy is not boilerplate

It was written against Nur's actual behaviour, and Apple cross-checks it against the App
Store privacy label. If either changes, both change. As of 2026-08-16 the app:

- stores voice recordings, progress and settings **on device only** — no server, no account,
  no iCloud sync. Voice audio never leaves the device under any circumstances;
- sends **Mixpanel** milestone events (which lessons and games get finished) to a US-resident
  project, with an opt-out under Progress → Privacy. Declared as Analytics, not tracking:
  Mixpanel does not use the IDFA and the events are never joined to advertising data;
- schedules reminders **locally**, with no push server;
- shows **AdMob interstitials between practice games**, which collect device identifier
  (IDFA, subject to ATT), advertising data, ad interaction and IP-derived coarse location.
  Tracking is **YES** on the privacy label.

The advertising section is the part most likely to go stale. If ads are ever removed, or a
Remove Ads purchase is added, this file and `privacy.html` change in the same commit as the
app.

## ⚠️ app-ads.txt does NOT live here

Nur shows ads, so Google needs `app-ads.txt` at the **domain root** —
`https://smdash.github.io/app-ads.txt` — which is served by a separate user-page repo named
`smdash.github.io`, not by this one. `github.io` is on the Public Suffix List, so
`smdash.github.io/nur-site/app-ads.txt` is never crawled. Putting it next to the privacy
policy silently does nothing. See `~/WORK/ios/SKILL.md`.

## Publishing

    git init -q && git add -A && git commit -q -m "Public site: landing, support, privacy"
    git branch -M main
    gh repo create smdash/nur-site --public --source=. --remote=origin --push
    gh api -X POST repos/smdash/nur-site/pages -f "source[branch]=main" -f "source[path]=/"

The first Pages build takes 1–3 minutes. Confirm all three URLs return 200 before pasting
them into App Store Connect.
