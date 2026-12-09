# App Store / Play screenshot refresh

Living plan. Update the slot table and the iteration log each round.

- App version covered: 1.8.0 (build 95)
- Baseline set reviewed: iOS 6.9" (1320x2868), 10 slides, in `~/tmp/iPhones  6.9` (two spaces in the folder name). Not committed here. Android is the first 8 of the same list.
- App repo: `../sportshub`. Capture tooling: `generate-screenshots.sh` and `integration_test/screenshots/`. Seed data: `sportshub-functions/functions/data/`.
- Earlier plan: `sportshub/docs/screenshot-refresh-plan.md` (written before match results shipped). This file replaces its slot order. Its competitor research step and hygiene checklist still apply.

## Goals

1. Slides 1-3 work alone at search-result thumbnail size: find, fill, trust.
2. Show what is new: match history and head to head, live location and safety contacts, player ratings, venues and their community.
3. No test artifacts.

## Proposed slots

Android gets slots 1-8. iOS adds 9-10. Captions are en-US drafts.

| # | Headline | Subtitle | Screens (names in `screenshot_utils.dart`) | Status |
|---|---|---|---|---|
| 1 | FIND YOUR GAME | Players and games near you | `searchPeople` + `searchEvents`, two phones | Captured today |
| 2 | SHORT A PLAYER? | Alerts help fill open spots | `fillSpotAlerts` + `waitlistMembers` | Captured today |
| 3 | PLAY WITH PEOPLE YOU CAN COUNT ON | Rate reliability, friendliness and ability | `reliabilityProfile` + `sportsRatingDialog` | Captured; add `rateParticipants` if it reads better |
| 4 | KEEP SCORE, CLAIM BRAGGING RIGHTS | Match history and head to head | `matchHistory` + `headToHead` | **New capture** |
| 5 | RUN YOUR GROUP | One-tap confirm, player caps and waitlists | `eventDetails` + `activityParticipants` | Captured today |
| 6 | PLAY SAFER | Optionally share live location during activities | `liveLocationShare` + `safetyContacts` | Second screen **new** |
| 7 | KNOW THE VENUE | Facilities, ratings and reviews | `venueDetails` + `venueReviews` | Second screen **new** |
| 8 | JOIN THE COMMUNITY | Venue events and chat | `venueEvents` + `venueChat` | **New captures** |
| 9 | SCAN TO JOIN | Share a link or QR code | `eventShareQR` | Captured today |
| 10 | FAMILY FRIENDLY | Guardian accounts for junior players | `youthGuardianMinors` + `youthEventDetails` | Captured today |

Changes from the baseline set:

- Dropped: workplace league (schedule editor), manage event members (a column of checkboxes), venue members (every row ADMIN with REMOVE), sanctioned events as its own slide, standalone local courts map.
- Folded in: run club into slides 1 and 5, courts map into slide 1, chat into slide 8.
- Slot 4 goes to results because it is the 1.8.0 headline and appeals to any player. Safety is the alternative if research favors it.
- Slide 3 must say "ability" only if the skill rating screen is legible in it.

Wording rules: alerts "help fill" spots, never guarantee. Live location is optional, around the activity only, and not an emergency service. Only activity admins record results. Full match history is private to its owner, so do not imply public leaderboards. en-US spelling ("ORGANIZE").

## Problems in the baseline to fix

- "◀ Safari" or "◀ SportTest" back link under the clock on most slides.
- `firebase.local` in the QR slide's address bar.
- British spelling on the run club slide ("ORGANISE").
- Demo event "Weekend Football" with soccer imagery. Use "Weekend Soccer" for en-US.
- Chat slide mostly blank, dated May 2026.
- Clock differs between slides. Set the status bar to 9:41, full signal and battery.
- Map slides are small or mostly empty.

Sportshub PR #660, made after the baseline, shows the production QR address and renames the back link to "◀ Sports HQ". It does not remove the back link, so crop it or reach those screens from inside the app.

## Work to do

### 1. Tooling (`sportshub`)

- [ ] `generate-screenshots.sh` defaults `SCREENSHOT_DATA_BRANCH` to `task/screenshot-data`, which is no longer on the remote and lacks `match-results.ts`. Change the default to `dev`. Until then run with `SCREENSHOT_DATA_BRANCH=dev`. If the clone fails the script only warns and carries on with stale data.
- [ ] Add status bar overrides if the first capture shows they are missing.
- [ ] The script generates every locale. Limit it to en-US while iterating.

### 2. Seed data (`sportshub-functions/functions/data`)

| Need | State on `dev` |
|---|---|
| Match results (soccer, tennis singles and doubles, fixed win/loss pattern) | Seeded (`match-results.ts`) |
| Reliability ratings | Seeded |
| Safety contacts | Seeded |
| Venue amenities | Set from venue data. Check the demo venue has enough to show |
| Venue ratings and reviews | No seeding found. Add 4-6 reviews with mixed scores |
| Venue community (non-sanctioned) events | No seeding found. Slide showed "COMMUNITY (0)" |
| Venue chat | No seeding found. Add 6-8 recent messages |
| Names, avatars, dates | Make consistent and relative to capture date |

### 3. New captures (`integration_test/screenshots`)

- [ ] `resultsEntry` (website only)
- [ ] `matchHistory`
- [ ] `headToHead` (one opponent's record and matches)
- [ ] `profileResults` (website only: sport results card on My Profile)
- [ ] `teamHistory` (website only: team record with filters)
- [ ] `rateParticipants` (optional)
- [ ] `safetyContacts`
- [ ] `venueReviews`
- [ ] `venueEvents` (community tab, populated)
- [ ] `venueChat`
- [ ] Make `venueDetails` show the facilities
- [ ] Update `EXPECTED_SCREENSHOT_COUNT` in `generate-screenshots.sh` (currently 53)

### 4. Compose

- [ ] Update the slide template (captions appear to be composed in AppScreens, outside the repo; `res/screenshots_en.yaml` does not match the baseline captions). Treat the table above as the caption source.
- [ ] Headline at most 3 lines, subtitle clear of the device frame.
- [ ] Export iOS (1320x2868) and Android (2160x3840) to a new folder. Keep the old set.

### 5. Review, then localize

- [ ] Check slides 1-3 at thumbnail size.
- [ ] Optional: competitor research from step 1 of the earlier plan, then confirm the order.
- [ ] Translate captions only after en-US is approved, using the same terms as the store listing. Check in-app sport names first (sportshub issue #663).

## Website images from the same run

Image list for the Casual Sports Groups and Track Rivalries pages: `screenshots-needed.md`, section D.

## Iteration log

| Date | App version | Change |
|---|---|---|
| 2026-12-03 | 1.8.0 | First version of this plan |
