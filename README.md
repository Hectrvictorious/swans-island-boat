# Swan's Island Boat

Josh and Sarah's ferry app for the Bass Harbor – Swan's Island crossing. It lives at
**https://hectrvictorious.github.io/swans-island-boat/** and installs on a phone as its own app.

## What's in here

- `site/` — the app. `index.html` is the whole page (schedule engine, chart, planner, tickets, facts).
  `manifest.json`, `sw.js` and the icons make it installable and let it open with no signal.
  `conditions.json` holds the latest wind, gusts, seas, tides and New England 511 ferry notices.
  `data/sync.json` is the archive of shared messages (planned trips, reservation counts, boat of the day). Every entry is encrypted; see below.
  `photos/` — drop pictures here and list them in `photos/photos.json` as `{"src": "name.jpg", "caption": "..."}`; the Info tab shows them.
- `tools/fetch_conditions.py` — rebuilds `conditions.json` from the National Weather Service (marine forecast, alerts, hourly forecast, and the raw forecast grid for hour-by-hour gusts), NOAA tides and New England 511.
- `tools/merge_sync.py` — copies the encrypted messages from the relay into `site/data/sync.json`.
- `.github/workflows/site.yml` — publishes the site on every push; every 30 minutes it refreshes the conditions and archives the shared messages.

## Updates reach the phones by themselves

Push to `main` and the workflow publishes. The next time either phone opens the app (or brings it back to the screen), the service worker picks up the new build and the page refreshes once. Nobody reinstalls anything. A short "New in the boat app" note appears once when `APP_VERSION` in the page changes.

## Shared trips, reservations and the boat of the day

- Tap a boat on the Plan tab (or the Now tab) to plan a trip: who's going, car or walking on, who holds the car reservation, whose phone has the tickets, the boat back, a note.
- Phones send these through a public relay (ntfy.sh, topic in the workflow) as AES-GCM sealed messages. The family key is only on the phones: it rides in the family link after `#join=`, and the part of a link after `#` never reaches any server. The relay, GitHub and anyone reading this repo see only ciphertext.
- The relay keeps messages about 12 hours, so the workflow archives them in `site/data/sync.json` (trips for 400 days, ride counts for 3 years, reservation posts and package lists for 3 weeks, the last few boat and problem notes). GitHub runs that schedule only every few hours in practice, so phones re-send any message the archive is still missing after 3 hours.
- Since Dec 16, 2026, ntfy.sh refuses messages sent by web pages on other sites ([their note](https://blog.ntfy.sh/2026/12/16/abuse-cross-site-publishing/); the browser reports it as a CORS error). Reading the relay still works everywhere, and the daily check on Josh's computer sends from an ntfy.sh page instead (see below). A phone's own messages (trips, ride counts, Got it taps, pasted posts) can't go out that way, so they wait on the phone; Info → Sharing check shows how many are waiting and when this phone last sent one. Sending from phones again needs a small server in between, or a different relay.
- To link a phone: open the family link on it, or on a linked phone go to Info → "Send … the link".
- Optional buzz: each person has an ntfy topic shown on the Info tab; subscribe in the ntfy app to get a notification when the other one plans a trip.
- To start over with a new key: generate 32 random bytes (base64url), send new links, and change `SYNC_FP` in the workflow to the first 8 hex digits of the key's SHA-256. Old messages become unreadable.

## The daily Facebook check

The car reservation counts come from the daily reservations post in the island's Facebook group. Different people post it in their own words ("Friday 11/6 / SI Traffic: / 6:45 25' of truck, 4 cars", "11/7/26 Ferry Reservations / SI / 6:45 2 veh", "Monday's schedule 11/9/2026 / SI: / 6:45- 2 veh"), so nothing depends on who posts it: any post with a date near the top and at least two sailing lines (a time, then veh, cars or truck), or with both an SI and a BH section, counts. Some posts write the date in words ("Swan's Island Ferry Reservation News / Sunday, November 22."), list only the boats that have reservations, or mark a side with nothing booked "⭕....⭕" or "Go Fish"; the app counts every boat such a post doesn't name as nothing booked, but only in a section the post covers, where it understood every line, and not in a section Facebook cut short with "See more". A Claude scheduled task on Josh's computer opens the group in Claude's browser (signed in to Facebook there). That browser pane is usually hidden while the task runs, and a hidden pane never draws, so the group page shows only its newest post and never loads more; the task therefore uses the group's search set to Most recent (the `filters=` part of the address), for "truck", then "veh", then "reservation", then "cars" (each shows about ten matching posts at once, roughly newest first), and the newest-posts page last. Its script opens every "See more" on the page and puts the posts for the wanted day first. It hands the posts to this app with `window.boatAPI.importPosts(posts, url)`, which reads them with the same parser the tests cover. Headings sometimes carry the wrong date ("Wednesday 11/17" for Wednesday 11/18) or a garbled one ("Friday's schedule 11/22026"), so the app decides which day each post is really for: it weighs the weekday and date in the heading, how well the boat times fit each nearby day's timetable, whether that day already has a different post, and the time of day it's read. When it moves a post to a different day than its heading says, that day shows a "Heads up: the Facebook post had a typo in its date" note with the reasons. The check passes every post it finds and never drops one for a heading that looks wrong. Search also turns up old posts (some over a year old), so a post only moves to a day its heading could have meant: a day either side of the date it states, the same day with last year's year in January ("1/3/26" for 1/3/2027), or for a garbled date, a day of that month whose number is in its digits. For the daily check (`importPosts`), the app also leaves alone a post with no date, one for more than three days out, one whose weekday doesn't fit its day, and one whose weekday fits its date only a year back ("Wednesday 10/8" read in 2026). Until Dec 18, 2026 old posts could land on upcoming days ("11/10/26 Ferry Reservations" shown for Saturday 12/19, on 16 days from Nov 30), which also kept the next check from looking for the real post; the app now ignores any such move the daily check made, so those days show nothing until their own post is read. An old post with neither a year nor a weekday in its heading still can't be told from a new one. In the morning it also reads the Henry Lee's and the Philbrook's VesselFinder pages and calls `window.boatAPI.boatReport(...)`. If something goes wrong it calls `window.boatAPI.reportProblem(reason)`, and the phones show a red "Couldn't reach reservations" box with the reason, a call button, and a paste-the-post fallback.

Each run it also reads the newest "FedEx/UPS at TIMS" post in the HOPKINS FREIGHT group (The Island Market & Supply's daily list of packages waiting) and calls `window.boatAPI.importPackages(posts)`. The app matches Josh's and Sarah's whole names ("(2) Sarah Greene"), not a lone first name, so lines like "Joshua Sarah …" or "(3+1 for Josh) …" don't count. Only their lines are shared; nobody else's name leaves that browser. When the newest list has a package for either of them, a big banner tops the Now tab on both phones until someone taps Got it. Got it also covers a newer list with the same packages dated the day it was tapped (the list goes up in the morning, so the one from the day you pick up still shows you); a later list that still has them brings the banner back.

`window.boatAPI.state()` reports whether that browser is linked, what it already has, what the run should do (`todo`: `traffic`, `boat`, `packages`), and how many messages are `waiting` to go out.

Every run ends by sending what it found. Because of ntfy.sh's Dec 16 rule the app page can't post to the relay itself, so the task calls `window.boatAPI.relayOut()`. That moves the app's own tab to `https://ntfy.sh/v1/health` with the waiting sealed messages after `#boat-relay=` (the part after `#` never reaches a server), and the task then runs a short relay script on that ntfy.sh page, which posts each message to the topic from ntfy.sh's own page. The script checks each one's family id, kind and size, sends at most 40, skips any the relay already has, and stops at an error or rate limit. Nothing is lost if a run's send fails: the messages stay waiting on the computer, and the next run sends them. Each run also drops any waiting message it finds on the relay or in the archive, and Info's "last sent" shows when the relay got the newest one. The relay script lives in the scheduled tasks' prompts.

## Mainesota Grill

The Now tab has a card for the Mainesota Grill food trailer (737 Atlantic Road): Order online (their own order-ahead page, which can't be shown inside another page, so it opens on top of the app), their Facebook page for hours and the day's menu, and directions.

## Keeping it current

- **Timetable:** the tables are at the top of the schedule engine in `site/index.html` (`SCHED`, `HOLIDAY`, `SEASONS`). When the state finalizes a summer schedule or changes the winter one, update the minutes-after-midnight values and the season dates, then push.
- **Fares:** the `FARES` list in the page script.
- **If GitHub emails that the scheduled workflow was disabled for inactivity** (it does that after 60 quiet days), open the Actions tab and enable it again.

Not affiliated with the Maine State Ferry Service. Confirm with the terminal before a trip that matters.
