# OpenCode website implementation — Worlds

Use this file and the accompanying ZIP. This is a self-contained static Netlify repository for this game only. Do not modify the Android project or include private Android keys or source in the website Git repository. First validate page content and local links, then create the owner-approved separate Git repo, deploy to Netlify and verify actual URLs; do not claim publication until verified.

# Sliding Picture Puzzle: Worlds — Netlify and Git handover

Package: `com.slidingpicturepuzzle.worlds`
Proposed Netlify site: `https://sliding-picture-puzzle-worlds.netlify.app` (availability not confirmed).
Publisher: Stralen Digital LLC; support: stralendigital@gmail.com.

The repository contains a dependency-free static website in `public/`, including all six legal/support pages mirrored from the Mahjong site's navigation, plus a landing page. Editable Markdown is in `content/`. If editing Markdown, update its corresponding HTML in `public/<slug>/index.html` too.

## Create a private Git repository
Run this **inside this app's folder**, not the Android source folder:
```sh
git init -b main
git add .
git commit -m "Add game website and privacy pages"
git remote add origin <YOUR_NEW_REPOSITORY_URL>
git push -u origin main
```
Create the empty Git repository first. Never put the game keystore, passwords, Firebase configuration, API keys or Android source in this public website package.

## Netlify
- Add new project → Import existing repository. Choose this app's separate repository and main branch.
- Build command: leave blank. Publish directory: `public` (already in netlify.toml). No environment variables required.
- Alternatively, drag `public/` onto Netlify Drop for manual deploy.
- Set site name to `sliding-picture-puzzle-worlds` if available. Use the actual final hostname if not.
- Verify the live URLs before adding them to game settings or Play Console:

| Purpose | Proposed URL |
|---|---|
| Developer website | https://sliding-picture-puzzle-worlds.netlify.app/ |
| Privacy policy | https://sliding-picture-puzzle-worlds.netlify.app/privacy-policy |
| Data deletion link | https://sliding-picture-puzzle-worlds.netlify.app/data-deletion |
| Trader information | https://sliding-picture-puzzle-worlds.netlify.app/trader-status |
| Developer | https://sliding-picture-puzzle-worlds.netlify.app/developer |
| Support | https://sliding-picture-puzzle-worlds.netlify.app/support |
| Terms | https://sliding-picture-puzzle-worlds.netlify.app/terms-of-use |
| Advertising seller record | https://sliding-picture-puzzle-worlds.netlify.app/app-ads.txt |

Add the developer website and privacy URL in Google Play; data deletion URL where the form requests it. Verify the AdMob account's exact app-ads.txt snippet (publisher ID follows the supplied production ad IDs) and confirm the crawler finds the plaintext file. The Play link becomes useful once listing availability is established.

## Release checks
The legal text reflects the intended build (local-only puzzles, AdMob/UMP, optional analytics and Crashlytics, local reminders). Before publishing, confirm final source, actual SDK configuration, audience, data retention and legal publisher details. Match in-game policy and opt-out paths exactly. Explicit opt-outs must persist; required regional consent must be respected. Do not claim the site is deployed or approved by Google until verified. The documents are review-ready drafts for the developer, not legal advice.


## Required source content

All following pages already exist in the supplied repository as Markdown in content/ and ready-to-deploy HTML in public/. Use the exact app-specific policy text, names and package. No unrelated disclosures; retain accurate required disclosures and third-party credits.

---

## index

# Slide into a world of pictures.

Move tiles into place and uncover a collection of 1,000 picture puzzles.

[View the Google Play listing](https://play.google.com/store/apps/details?id=com.slidingpicturepuzzle.worlds)

## How to play

Tap or drag a tile adjacent to the empty square to slide it. Rearrange the tiles until the original picture is restored. Use Picture to view the reference and Hint if you are stuck.

Main puzzles can be solved offline. Optional rewarded videos require internet access.

## Support

[Contact support](/support) for help with puzzles, saved progress, notifications or advertising.

---

## privacy-policy

# Privacy Policy

Updated December 30, 2026

Stralen Digital LLC, United States, publishes Sliding Picture Puzzle: Worlds (com.slidingpicturepuzzle.worlds) and its website. Contact [stralendigital@gmail.com](mailto:stralendigital@gmail.com) with privacy enquiries.

## Saved on your device

The game stores unlocked levels, completion records, move counts, unfinished tile arrangements, hint usage, language and preferences locally so you can continue where you stopped. No online player account or cloud save is required or provided. Local data remains until it is replaced or removed.

## Reminders

With your device's permission, the game schedules local reminders when you are away. These are due after approximately three hours and can recur about every three hours until you return. Android power settings may delay delivery. The reminders do not use a remote push service. You can manage them in Android Settings → Apps → Worlds → Notifications.

## Advertising and privacy choices

Google AdMob supplies banner and interstitial ads and voluntary rewarded videos. Google and its advertising partners may process IP addresses, approximate location derived from IP, advertising and app-set identifiers, app interactions, consent information, crash details and performance diagnostics for advertising, measurement, security and fraud prevention. Google’s consent tools provide choices where required; available advertising privacy choices can be managed in the game. Android also provides advertising identifier controls. Declining personalized advertising may still result in ads.

## Analytics and crash reports

When configured and permitted by applicable consent requirements, Google Analytics for Firebase and Firebase Crashlytics help us understand usage and improve stability. They may process installation and app-instance identifiers, device model and OS, language, approximate region, sessions, gameplay events, crash and diagnostic reports. Advertising identifiers depend on consent and configuration. The game enables analytics and crash reporting by default where permitted. You can turn them off under Settings → Privacy Policy. The preference is saved; analytics collection is disabled and Crashlytics automatic reporting may stop from the next launch. Disabling reporting does not automatically erase data already received. These controls do not change your advertising choices.

## Website and correspondence

This website does not run an analytics or advertising script. Netlify may process IP addresses, browser details, requested pages and access times to host and secure the site. When you contact support, our email provider processes your address, messages and attachments so we can respond and verify requests.

## Security and retention

Data sent by the Google SDKs is protected in transit. Service providers may process information in other countries, including the United States, and apply their own retention settings. We retain support correspondence for handling the request and as necessary for lawful obligations or disputes, then remove or anonymize it. We may disclose records where required by law or to prevent abuse. See [Google privacy](https://policies.google.com/privacy), [Google retention](https://policies.google.com/technologies/retention), [Firebase privacy](https://firebase.google.com/support/privacy/) and [Netlify privacy](https://www.netlify.com/privacy/).

## Your rights

Depending on your location, you may have rights to access, correct, delete, restrict or obtain a copy of data, object to processing, withdraw consent, or complain to a data protection authority. Email us or consult our [data deletion page](/data-deletion).

## Children and changes

The game is intended for a general audience. Parents or guardians may contact us about removal of personal information supplied by a child. We will publish changes to this policy on this page with its revision date.

---

## data-deletion

# Data deletion

Stralen Digital LLC · Sliding Picture Puzzle: Worlds

There is no online game account to close. You can remove local game data or request deletion of identifiable records without reinstalling.

## Request deletion by email

Email [stralendigital@gmail.com](mailto:stralendigital@gmail.com?subject=Worlds%20-%20Data%20deletion%20request) with the subject “Worlds - Data deletion request”. Describe the relevant records and, if applicable, the approximate date of earlier contact. Do not send passwords or payment information.

We may need to verify your identity and locate the records before deleting information we control. We will explain what we can remove and whether lawful retention for security, legal obligations or disputes applies.

## Erase local game data

1. Open Android Settings → Apps → Sliding Picture Puzzle: Worlds.
2. Choose Storage or Storage & cache.
3. Select Clear storage or Clear data and confirm.

Clearing only the cache will not erase your save. Clearing storage removes your level progress and unfinished tile arrangements, hints and preferences permanently from this installation. There is no publisher cloud save to restore. Uninstalling normally removes local data; check device backups if you want to remove remaining copies.

## Service providers

Removing app storage does not erase records already received by Google or Netlify. For provider-held records, see [Google My Activity](https://myactivity.google.com/) and our [Privacy Policy](/privacy-policy). Contact us to request assistance identifying data that can be deleted.

---

## trader-status

# Trader status

Stralen Digital LLC offers Sliding Picture Puzzle: Worlds as a commercial trader.

## Business information

Stralen Digital LLC

30 N Gould St Ste R

Sheridan, WY 82801-6317

United States of America

Email: [stralendigital@gmail.com](mailto:stralendigital@gmail.com)

App support: [+92 300 1736525](tel:+923001736525)

## Consumer enquiries

For a complaint or question about consumer rights, email us with the game name and details of the problem. Applicable statutory rights and remedies are not affected.

---

## developer

# Developer

Stralen Digital LLC is a US-registered company and the publisher of Sliding Picture Puzzle: Worlds for Android.

## About the game

Move tiles into place and uncover a collection of 1,000 picture puzzles. The main puzzles are available offline, and local progress lets you resume your game.

Android package: com.slidingpicturepuzzle.worlds

[View the Google Play listing](https://play.google.com/store/apps/details?id=com.slidingpicturepuzzle.worlds)

## Get in touch

[stralendigital@gmail.com](mailto:stralendigital@gmail.com) · [Business details](/trader-status)

---

## support

# Support

Contact [stralendigital@gmail.com](mailto:stralendigital@gmail.com) or [+92 300 1736525](tel:+923001736525). To help diagnose a problem, include your device model, Android version, game version, level and a brief description. Remove personal information from screenshots.

## How do I solve a puzzle?

Only a tile next to the empty space can move. Look for the edge and corner tiles first; use the picture reference.

## Why won't a rewarded video load?

Main puzzles can be played offline. An optional rewarded video requires a connection and an available ad. A reward is granted after the provider confirms completion; if the video is unavailable, continue playing or try again later.

## Can I transfer progress?

Your progress is stored on the device, not a publisher account. Clearing app storage, uninstalling or changing devices can remove your save. We cannot restore an erased local save.

## How do I turn off reminders?

Use Android Settings → Apps → Worlds → Notifications. For removal of stored information, visit [Data deletion](/data-deletion).

## How do I turn off analytics and crash reports?

Open Settings → Privacy Policy and switch off analytics and crash reporting. Advertising privacy choices are separate.

---

## terms-of-use

# Terms of use

Sliding Picture Puzzle: Worlds · December 30, 2026

Stralen Digital LLC, a United States limited liability company, publishes the game and this website as a commercial trader. See [Trader status](/trader-status). Contact [stralendigital@gmail.com](mailto:stralendigital@gmail.com).

## Playing the game

Use of the game or site is subject to these terms and applicable law. If you are not old enough to agree under local law, seek permission from your parent or guardian. You may play for personal, noncommercial enjoyment.

## Fair play and ownership

The software, artwork and sound belong to us or our respective licensors. Do not distribute unauthorized copies, interfere with the service, manipulate rewards or circumvent ad verification. These terms do not restrict rights permitted by law or by applicable third-party licenses. See artwork credits in the game.

## Progress and rewards

Progress is stored on your device. Clearing storage, uninstalling or changing devices can result in permanent loss of progress. Hints and other game rewards are virtual features without cash value. Two hints are free per level attempt; further hints may be obtained through available rewarded videos. See [Data deletion](/data-deletion) for removal instructions.

## Advertising

The game is supported by banner and interstitial advertising. Watching a rewarded video is optional, and availability varies with connection, region and provider. Rewards depend on successful confirmation by the ad provider. Contact support if an earned reward is missing.

## Changes and responsibility

Features, availability and these terms may be updated. We will notify users of material changes where required. We cannot guarantee uninterrupted service. Nothing in these terms limits mandatory consumer protections or other rights that cannot lawfully be excluded. Read the [Privacy Policy](/privacy-policy) for information about data handling.

## Contact

[stralendigital@gmail.com](mailto:stralendigital@gmail.com)
