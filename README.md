# Teja Vasupalli

I build small games and tools, and make Telugu animation Shorts. Most of the code here is built with AI assistance.

**More than twenty of my pull requests are merged in other people's projects.** Their maintainers, in their own words:

> "Thanks @tejavision, merged." — **Drix10**, [ai-resources](https://github.com/Drix10/ai-resources/pull/249), 18 PRs merged there
>
> "Thank you @tejavision — format is clean and all 6 checks are green... Appreciate you sticking with the CI/format rounds." — **zeyadelshreef99**, [local-memory-bridge #34](https://github.com/zeyadelshreef99/local-memory-bridge/pull/34)
>
> "@tejavision thank you for the contribution! This is merged now and will go out in the next release." — **joshsny**, [Gradiated #275](https://github.com/Gradiated/grad/pull/275)
>
> "I really appreciate you taking the time to contribute." — **codePascal**, [transcripts18xx #22](https://github.com/codePascal/transcripts18xx/pull/22)

**Play something right now:** [Zonefall: Arena Legends](https://tejavision.github.io/Zonefall_Arena21/) — a 2D survival shooter with 120 missions, in the browser, nothing to install. [Nightshift](https://tejavision.github.io/nightshift/) — a side-view shooter with twenty levels, same deal.

<p align="center">
  <img src="https://raw.githubusercontent.com/tejavision/Zonefall_Arena21/main/docs/zonefall-mission-1.png" alt="Zonefall, mission 1: Training Grounds" height="250" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/tejavision/nightshift/main/docs/screen-gameplay.png" alt="Nightshift, level 3: Back Alleys" height="250" />
</p>
<p align="center"><em>Zonefall, mission 1 (left). Nightshift, level 3 (right).</em></p>

Open to small paid work: bug fixes, web builds, Android apps.

## What I'm building

- **[Zonefall: Arena Legends](https://github.com/tejavision/Zonefall_Arena21)**. Offline 2D survival shooter for Android and the browser. 120 campaign missions, 23 arenas, bot battles, touch controls. [Play in the browser](https://tejavision.github.io/Zonefall_Arena21/).
- **[Nightshift](https://github.com/tejavision/nightshift)**. 2D side-view shooter for Android and the browser. Twenty levels, nineteen enemy types, four boss fights, no permissions, fully offline. [Play in the browser](https://tejavision.github.io/nightshift/).
- **[SafeSlot](https://github.com/tejavision/SafeSlot)**. Offline Android password manager. No ads, no subscription, encrypted on the phone. [Download the APK](https://github.com/tejavision/SafeSlot/releases/latest).
- **[SquatAlarm](https://github.com/tejavision/SquatAlarm)**. Android alarm that only stops when you do the squats. [Download the APK](https://github.com/tejavision/SquatAlarm/releases/latest).
- **[The Age of Robotic Singularity](https://github.com/tejavision/the-age-of-robotic-singularity)**. A short free book about what changes when a machine can improve itself. EPUB and PDF.

## Open source contributions

Pull requests I wrote and got merged into other people's projects. Each one is a fix to a live issue in that project, not a typo pass, and each links to the PR so you can read the diff and the review.

<details>
<summary><strong>Drix10/ai-resources</strong> (a 100,000-briefing AI news archive; 18 merged)</summary>

- Stopped CDNs caching the 400 for an unknown category — [#249](https://github.com/Drix10/ai-resources/pull/249)
- Advertised the weekly RSS feed in the page head — [#253](https://github.com/Drix10/ai-resources/pull/253)
- Refused badge names XML cannot carry, counted characters instead of code units — [#257](https://github.com/Drix10/ai-resources/pull/257)
- Pointed each topic feed at its topic page — [#259](https://github.com/Drix10/ai-resources/pull/259)
- Read the months in a post case-insensitively — [#261](https://github.com/Drix10/ai-resources/pull/261)
- Linked `/weekly` from the sitemap, `llms.txt` and the signals page — [#262](https://github.com/Drix10/ai-resources/pull/262)
- Accepted a shortened month ("Dec 3", "Oct-Nov") in a post — [#312](https://github.com/Drix10/ai-resources/pull/312)
- Rebuilt `/signals` daily so its stale note is not stuck until a deploy — [#315](https://github.com/Drix10/ai-resources/pull/315)
- Searched a symbol name as itself, so `C++` and `C#` find the right posts — [#316](https://github.com/Drix10/ai-resources/pull/316)
- Ran the alerts example tests on a pull request — [#317](https://github.com/Drix10/ai-resources/pull/317)
- `GET /api/signals/history`, the last 12 weeks of signals — [#319](https://github.com/Drix10/ai-resources/pull/319)
- `GET /api/timeline`, model and product releases — [#320](https://github.com/Drix10/ai-resources/pull/320)
- Listed topics and the timeline in the sitemap and `llms.txt` — [#322](https://github.com/Drix10/ai-resources/pull/322)
- A run report of what happened to every source — [#323](https://github.com/Drix10/ai-resources/pull/323)
- A `/sources` page for the accounts the archive draws from — [#324](https://github.com/Drix10/ai-resources/pull/324)
- One timeline line per release, not one per headline — [#326](https://github.com/Drix10/ai-resources/pull/326)
- JSON-LD on the topic pages and the release timeline — [#327](https://github.com/Drix10/ai-resources/pull/327)
- A release word in a note, a date or a count is not a release — [#328](https://github.com/Drix10/ai-resources/pull/328)

</details>

<details>
<summary><strong>zeyadelshreef99/local-memory-bridge</strong> (encrypted project memory for coding agents; 3 merged)</summary>

- Normalised ta marbuta in search, so Arabic spellings of the same word match, with tests — [#32](https://github.com/zeyadelshreef99/local-memory-bridge/pull/32)
- Said which base64 `LMB_VAULT_KEY` expects, and why a urlsafe key is rejected — [#33](https://github.com/zeyadelshreef99/local-memory-bridge/pull/33)
- Fell back to a marked relaxed match when the strict whole-word search finds nothing — [#34](https://github.com/zeyadelshreef99/local-memory-bridge/pull/34)

</details>

<details>
<summary><strong>Gradiated/grad</strong> (open-source post-training stack; 1 merged)</summary>

- Bounded each status poll by what is left of the wait timeout — [#275](https://github.com/Gradiated/grad/pull/275)

</details>

<details>
<summary><strong>modjolt/modjolt</strong> (modding for Claude Code; 1 merged)</summary>

- Suggested `pub get` and the tests for Dart and Flutter apps — [#51](https://github.com/modjolt/modjolt/pull/51)

</details>

Some are still open and a few were closed without merge, mostly duplicates of a fix that landed first or already fixed upstream. In the projects above the maintainer assigned me follow-up issues after the first merges.

## Telugu videos

2D animated comedy and quiz Shorts on [TejeshX88](https://www.youtube.com/channel/UCOKWWYiNHqJ3o-uBalJVA0Q) and [360 Motion](https://www.youtube.com/channel/UCj5ykn180iiO9H6CzWN4H5g), edited in DaVinci Resolve.

హాయ్, నేను తేజేష్. విశాఖపట్నం నుండి. తెలుగు వీడియోలు, షార్ట్స్, చిన్న యాప్స్ మరియు గేమ్స్ చేస్తాను.

## How I work

I like things that run without a server: single-file games, offline apps, no accounts, no analytics. Unity and Blender for the bigger ideas, C#, Python and JavaScript for the rest, DaVinci Resolve for video.

## Elsewhere

[TejeshX88](https://www.youtube.com/channel/UCOKWWYiNHqJ3o-uBalJVA0Q) · [360 Motion](https://www.youtube.com/channel/UCj5ykn180iiO9H6CzWN4H5g) · [Instagram](https://www.instagram.com/tejeshx88/)
