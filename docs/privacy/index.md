# Privacy Policy for GeoSweeper

**Effective date:** 7 December 2026

**Last updated:** 8 December 2026

## The short version

GeoSweeper does not collect, transmit, sell, or share any personal information. Every
board you play, every setting you pick, and every country you've cleared is stored only on
your device. Nothing is uploaded to us, and there is no account to create in the first
place. GeoSweeper only ever connects to anything in three cases: StoreKit talking to
Apple when you make or restore a purchase, a once-a-day check of the App Store for a newer
version of GeoSweeper, and pages you deliberately open from a link inside the app (this
site, the App Store, or Apple's own legal pages). All three are covered below, and none of
them carries your progress or any identifier for you. The two reminders GeoSweeper can send
are scheduled on your device and never pass through a server.

## Who we are

GeoSweeper is developed by Ivan Cayabyab. Questions about this policy or the app can be
sent to ivnsjdev@gmail.com.

## What the app stores, and where

Everything below lives only on your device, in one of three places: `UserDefaults` (small
settings values), JSON files in the app's own Application Support folder, or local SQLite
databases.

| What | Primary storage | Sent automatically to us? |
|---|---|---|
| Display settings — board theme, neon color, explosion effect, blast sound, map projection (globe or flat), map difficulty (Normal or Expert), Infinite Tower difficulty (Normal or Expert), sound and haptics on/off | `UserDefaults` | No |
| Language you've chosen inside the app | `UserDefaults` | No |
| The mode you last played, and which welcome and how-to-play screens you've already seen | `UserDefaults` | No |
| The country you last started on each map, so the **Continue** shortcut can take you back to it | `UserDefaults` | No |
| The board size and difficulty you last picked in Classic mode | `UserDefaults` | No |
| Reverse Minesweeper progress — which puzzles you've opened, which you've solved, and the one you opened last | `UserDefaults` | No |
| Rating-prompt bookkeeping — the dates GeoSweeper has asked iOS to show the native rating sheet, and which milestone triggered the last one | `UserDefaults` | No |
| Update-check bookkeeping — when GeoSweeper last checked the App Store, the newest version number it saw there, and which update notice you've already seen or hidden | `UserDefaults` | No |
| Free-trial counters — how many of your 5 free map countries and 5 free Classic games you've used | `UserDefaults` | No |
| Per-country record — wins, losses, best time, and when you unlocked it, for every country you've played, kept separately for each map | Two JSON files in the app's Application Support folder: `progress.json` for Expert and `progress-normal.json` for Normal | No |
| Classic mode history — the board size, difficulty, mine count, time, and win-or-loss of every finished Classic game | A JSON file (`Classic/history.json`) in the app's Application Support folder | No |
| Infinite Tower progress — the row you've reached, your saved viewport, and which rows you've cleared, kept separately for each tower | Two local SQLite databases: `Tower/world.sqlite` for Expert and `Tower/world-normal.sqlite` for Normal | No |
| Reminders you've allowed — the two scheduled notifications described below | iOS's own notification scheduler, on your device | No |

None of this is transmitted, sold, or shared with anyone, including us. StoreKit's own
traffic, the update check, and the external links you tap (all below) carry none of it. An
iOS device backup may include these files as part of backing up the app as a whole — that
backup is initiated by you or by iOS, never by GeoSweeper, and it stays wherever you send
it (iCloud or your computer), not with us.

## No account, no sign-in, no cloud

GeoSweeper never asks for a name, email address, phone number, date of birth, or any other
identifying information — there is nothing to sign in with, because there is no account.
Your progress does not sync through iCloud, CloudKit, or any other service: it lives only
on the device you're playing on. Play the same country on a second device and it starts
fresh there, because there is no server copy anywhere to sync from.

## Anything deliberately not persisted

The board you're in the middle of — every tile you've opened, every flag you've placed — is
held only in memory while you play. This is true on the map (Normal or Expert), in Classic
mode, and in Reverse Minesweeper, where the mines you've placed on an unsolved puzzle
are not saved. Close the app mid-game and that board is gone; it is never written to disk,
and there is no autosave to resume an unfinished board from. Only a *finished* game (a win
or a loss) updates the per-country record or the Classic history, and only a solved puzzle
marks a Reverse Minesweeper puzzle as solved. Infinite Tower is the one exception, by
design: the row you're on is saved after every move, as described above.

## The one thing that sounds like it isn't local

The first time you launch the app, the map opens near your own country — on it, or on a
small country close by, so the first board is a quick one. This comes from your device's
**region setting** (the country tied to your language and locale, the same one iOS uses to
pick a keyboard and a calendar) — not from GPS, Wi-Fi, or any other form of location
tracking. GeoSweeper does not request location access and could not read your coordinates
even if it wanted to.

## Reminders

On the welcome screen the first time you open GeoSweeper, iOS asks whether the app may send
you notifications. This is the only time GeoSweeper asks, and you can say no; the app works
exactly the same either way. If you allow them, GeoSweeper schedules at most two reminders:
one three days after you last opened the app, and one seven days after, each delivered at
7 p.m. your local time. Every time you open the app both are pushed back, so anyone who
keeps playing never sees either one, and after the second there are no more.

The reminders are local notifications: they are scheduled on your device by iOS itself, not
sent from a server, and GeoSweeper has no push-notification service, no device token, and
no way to send you anything from outside the app. Their text is fixed — a short invitation
back to the map — and carries no progress figures and nothing promotional. You can turn
them off at any time in **Settings → Notifications → GeoSweeper** on your device; the app
will not ask again.

## Checking for updates

At most once a day, when you open GeoSweeper, it asks Apple's public App Store lookup service
(`itunes.apple.com/lookup`) which version of GeoSweeper is currently on the App Store. The
request carries only GeoSweeper's own App Store ID, which is the same for everyone — no
account, no device identifier, no progress, and nothing about how you play. The answer is a
version number. If it is newer than the one you're running, a dot appears on the Settings
button and a notice in Settings offers a link to the App Store listing. The version number
is kept on your device, so the notice can disappear on its own once you've updated.

As with any request on the internet, Apple's server sees your device's IP address when it
answers. That is handled by Apple under
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/), not by us: GeoSweeper never
receives your IP address, and we have no server for the request to reach. If the check
fails, for example because you're offline, nothing happens and the app tries again later.

## Permissions

The only permission GeoSweeper ever asks for is to send notifications, for the two reminders
described above. It never asks for the camera, photo library, microphone, location,
contacts, calendar, health data, or motion data. This matches the app's `Info.plist`: there
is not a single usage-description entry in it, because notification permission needs none.

## Purchases

GeoSweeper is free to download, and each of its four modes has its own free trial. Your
first 5 countries — on either map, any tier, Beginner included — are free to play, and
once you've played a country it stays replayable for good, on both maps, even after that
trial is spent. Classic mode gives you 5 free games the same way. Infinite Tower is free up
to row 5, on the Normal tower and on the Expert tower alike. Reverse Minesweeper lets you
open 2 different puzzles for free, and any puzzle you've opened stays replayable for good.
Beyond those points, there are four independent purchases and one bundle, all one-time,
non-consumable, and offered through Apple's StoreKit and processed entirely by Apple:

- **All Countries** — permanently unlocks all 204 countries on both the Normal and the
  Expert map.
- **Classic Lifetime** — permanently unlocks unlimited Classic games once your 5 free ones
  are spent.
- **Infinite Tower Lifetime** — permanently unlocks climbing past row 5 on both towers.
- **Unlock Reverse** — permanently unlocks a Reverse Minesweeper puzzle for every country.
- **Unlock Everything** — a single purchase that grants all four of the above at once. It is
  offered only while you own none of the four.

None of these renews, and GeoSweeper offers no subscription of any kind.

Apple, not GeoSweeper, processes every payment. No card number, billing address, or Apple
Account credential is ever visible to us — StoreKit only tells the app what it needs to
show a paywall and grant access: the price to display, and whether you currently own each
item. Those answers stay on your device; GeoSweeper does not run a purchase server of its
own and has nowhere to send them. Restoring purchases asks Apple to re-confirm what your
Apple Account owns and applies the answer locally — it does not create or transmit any new
record.

See also Apple's [App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/),
the [Media Services Terms](https://www.apple.com/legal/internet-services/itunes/), and the
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), which
govern the purchase itself.

## Support communications

If you email ivnsjdev@gmail.com, we receive your email address, whatever you write, and any
attachment you choose to add. We use it only to answer you and to fix the problem you wrote
in about — our lawful basis is our legitimate interest in responding to people who contact
us. That mailbox is a standard Gmail account, processed by Google LLC under
[Google's Privacy Policy](https://policies.google.com/privacy), and hosted on infrastructure
that may be located outside your own country, which is why that transfer is disclosed here.
We keep support emails for up to 24 months and then delete them; you can ask us to delete a
specific email sooner at any time by writing to the same address.

## External links

GeoSweeper's paywalls link to this site's own privacy policy and to Apple's Standard EULA.
Settings can link to the App Store's write-a-review page and, when an update is available,
to GeoSweeper's App Store listing. No user data or app-specific identifier is appended to
any of these links — they are plain URLs, the same for everyone.

## Nothing to wager

GeoSweeper has no in-app currency, no loot, no prize draws, and no feature where an outcome
is staked or wagered. Every purchase is a fixed, disclosed price for permanent access to
content; nothing can be won, lost, or gambled.

## What we do NOT do

- No analytics, crash reporting, or telemetry of any kind
- No advertising, no ad networks, and no advertising identifiers
- No cross-app or cross-site tracking, and no data brokers
- No accounts, no sign-in, no passwords
- No push-notification server — the two reminders are scheduled on your device
- No camera, photo library, microphone, contacts, precise or coarse location, or health data
- No training of machine-learning models on your data
- No third-party SDKs of any kind — the only code in this app is our own

This matches the "Data Not Collected" label GeoSweeper carries on the App Store.

## Retention and deletion

Deleting the app deletes every file it stored on your device — settings, your per-country
record on both maps, Classic history, Reverse Minesweeper progress, and both Infinite Tower
climbs — and cancels any reminder still scheduled, immediately and completely, because there
was never a server copy for us to hold onto or to delete on our end. An iCloud device backup
made before deletion may still contain a copy; that backup is entirely under your control
through **Settings → your name → iCloud → Manage Account Storage** on your device. Support
emails are retained and deleted separately, as described above.

## Your rights

Because GeoSweeper keeps no copy of your in-app data, the access, correction, export, and
deletion rights that GDPR, UK GDPR, and the CCPA/CPRA describe are ones you already exercise
directly, on your own device — there is no record here for us to produce or erase on your
behalf. The one place we do hold something is a support email you've sent us, and you can
ask to see, correct, or delete that at any time by writing to ivnsjdev@gmail.com. We do not
sell or share personal information for cross-context behavioral advertising, and never have.
If you believe we have mishandled your data, you have the right to lodge a complaint with
your local data protection authority.

## Children

GeoSweeper carries an age rating suitable for a general audience and is not directed at
children specifically. We do not knowingly collect personal information from anyone,
including children under 13, and there is nothing in the app that could — no chat, no
sharing, no social feature, no advertising, and no account for a third party to reach a
child through.

## Changes to this policy

If this policy changes, the date at the top will change with it, and a material change to
what GeoSweeper does with data will also be noted in that update's release notes.

The 7 December 2026 update adds the two optional reminders and the once-a-day update check,
and covers Reverse Minesweeper, the Normal and Expert towers, and the Unlock Everything
bundle.

## Contact

ivnsjdev@gmail.com
