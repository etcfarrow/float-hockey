# Float: product requirements

*Find your flow, change the game.*

| | |
|---|---|
| Version | 2 · 1 December 2026 (ready for the first test week) |
| App | https://etcfarrow.github.io/float-hockey/ |
| Product page | https://etcfarrow.github.io/float-site/ |
| Built | Hackathon, judged by Claude, live demo |
| Platform | Web app added to the iPhone home screen, hosted on GitHub Pages |

## 1. Why it exists

The player is a U18 attacking midfielder on an elite youth pathway, with clear ambitions: age-group international selection and a top university first team.

Two things stand between him and the next level:

1. **Physical:** explosive power (plyometrics) and repeat-sprint (anaerobic) capacity, so he can keep playing his way in the last ten minutes and against senior players.
2. **Mental:** his coaches say that when he plays with *freedom and belief* he is the best player in a team that includes international players. On other days he plays the safe, brilliant game: around 90% pass completion, linking everyone else. He doesn't lack belief or nerve. When given a clear job (first shuffle taker, short-corner receiver) he delivers every time. He needs a *licence* to take the game on himself.

In his own words, when he plays at his best he **floats**: he ghosts past players with soft hands, positioning and balance rather than raw pace. The app is named after that.

## 2. Who it's for

- **One player, training alone.** Every cue, timing and rest period comes from the app.
- **Four places:** the local park (the Vines), the cage, the pitch, and home.
- **Session lengths:** 30 minutes is the main session, with 5 and 15 minute options. Each length is designed on its own terms.
- **Device:** iPhone, used the way a focused teenager uses it: quick glances, earbuds in, no fiddling.
- **Kit:** stick and balls, a medicine ball, dumbbells (at home only), running shoes.
- **Ownership:** it must feel like *his* tool, not a parent checking up. Nothing is shared with anyone unless he chooses.

## 3. His week, and why the plan changes daily

| Day | Typical load | What Float recommends |
|---|---|---|
| Mon | U18 training | Balance and control, 15 min, nothing heavy |
| Tue | Men's training | Balance and control, 15 min |
| Wed | Free | **Build day**: the hardest session, 30 min |
| Thu | Men's training | Balance and control, 15 min |
| Fri | Free, match tomorrow | Short and sharp, 5 min |
| Sat | League match | Match day: set your licence |
| Sun | Sometimes a second match | Recover and reset |

- The load changes through the season: lighter before Christmas, weekly academy sessions after, and indoor hockey and school fixtures in the spring term.
- The Christmas break (mid-December to mid-January) is the window to build plyometric and sprint capacity.
- The player can mark any day as Free, Training or Match, and the recommendation follows.

## 4. What's in the app

### On opening
- A **welcome quote** appears at the bottom of the screen: one of 40 lines credited to British athletes, chosen at random and never the same twice in a row. It is non-blocking, fades after 7 seconds, and closes with a tap. (See open issues: attributions.)

### Today
- **Plan first.** The day's name, then the plan card, with Start above the fold.
- **Plan card:** a small label that changes with the time of day (for example "Training later today", "Training tonight", "Training done"), a category tag (for example *Stickwork & Balance • Low impact*), the title, one line of guidance, and time, drill count and place.
- **Match days:** before 5pm the card leads to *Before you play*; from 5pm it flips to *How did it go?* and leads to the check-in.
- **What's the plan?** Below the card, a week strip and Free / Training / Match pills. Tapping a day updates the pills and the card together.

### Train
- Pick a place, a length and a focus: Build, Sharp, Control or Recover.
- Sessions come from a drill library. Drills a place can't support are swapped automatically (no sprints at home, no wall work in the park).
- **Plyometrics start at entry level:** landing mechanics, snap-downs, squat jumps stuck on landing, lateral hops, broad jumps. No depth jumps.
- **Optional check-in before every session:** "How are the legs feeling?" Fresh (full session), Heavy (fewer jumps), Sore knees (no jumps), or Skip.
- **During a session:** hands-free. A large ring timer (lime for work, blue for rest), a "Drill 3 / 7 · minutes left" counter, a calm British voice for each cue, and beeps for the last three seconds. One tap to pause or skip. The screen stays awake.
- **Cues link drills to match moments**, for example "Low hips, like closing down", "like breaking onto a long ball", "Turn from the hips. Like the reverse."

### Play: before you play
- Silent, about 30 seconds, done at home *before* the drive. The music on the drive is his ritual, so the app stays out of it.
- Shows a coach's words, two of his own float moments, and a choice of licence (or his own).
- Locking it in produces a licence ticket, then: *Phone away. Music on.*

### Play: after the game
- Under 60 seconds, mostly taps, always optional:
  1. Licence: used it / partly / not today, with no judgement.
  2. One moment he floated (a short line).
  3. Legs and knees: fresh / heavy / sore. Heavy makes tomorrow a recovery day. Sore switches off jumps for two days.

### Moments
- His highlight reel of every float moment, newest first, with totals for sessions, licences set and licences used.

## 5. Voice and tone

- Calm and understated, like the player himself, and like a top coach who quietly rates him.
- Few words. No hype, exclamation marks, emojis, gym-bro talk or therapy-speak.
- Uses his language ("float"), not sports-psychology terms.

## 6. Design

- **Logo:** a single-stroke hockey stick with a lime ball floating above the hook. The "o" in the "fl●at" wordmark is the same ball.
- **Strapline:** "find your flow...change the game" flows like a river from the stick, under the wordmark, to the right edge. It is the only thing that moves when the app opens.
- **Colour rule:** lime means *press this*. It appears only on action buttons, plus the logo, the licence ticket and the timer. Selection and state use white and grey.
- **Type:** Unbounded for headlines, Inter for body text, monospace for labels (12–13px minimum for readability outdoors).
- **Contrast:** all text meets the 4.5:1 readability standard against the background.
- **Navigation:** a tab bar docked to the bottom edge. Icons share the logo's stroke (a day tile, a stopwatch, the stick, a moments reel), and the lime ball floats above the active tab.
- **Accessibility:** big tap targets for cold hands, and all animation switches off when the phone is set to reduce motion.

## 7. Privacy

- Everything is stored on the phone (localStorage). No accounts, no server, no analytics.
- Nothing is sent to parents, coaches or anyone else.

## 8. What good looks like

- He opens it on a cold Wednesday at the Vines without being asked.
- He sets a licence before most matches, and the "used it" count rises over the season.
- His float moments list grows, and he reads it before big games.
- Jump volume rises gradually with no knee flare-ups.
- Official tests from his academy (sprint, jump and fitness tests, starting December) improve by Easter and summer.

## 9. Demo script (about 2 minutes)

1. **Today:** the plan card and Start. Tap Wednesday to show the build day. Start, take the legs check-in, and let the voice and ring timer run.
2. **Play, before you play:** read the coach's words and the float moments, pick "Carry into the D three times", lock it in, and show the ticket.
3. **Play, after the game:** "Used it", type a float moment, legs "Sore", save. Show it in Moments, and that jumps are now switched off.

## 10. Test week (first real use)

No changes to the app during the week. Watch, ask, and note.

**Questions to answer:**
- Does he open it without being asked? Which days, and where?
- Which sessions does he actually start, and does he finish them?
- Does the voice help, or does it annoy him by day three?
- Is the legs check-in useful, or does he always skip it?
- Does he set a licence before matches, and fill in the after-game check-in?
- Is the welcome quote motivating, or noise?
- Anything he finds confusing, slow, or hard to read outdoors?

**How to capture it:** one honest conversation at the end of the week, plus anything he mentions along the way. His words beat ratings.

## 11. Open issues (before sharing beyond family)

- **Quote attributions.** The 40 welcome quotes are credited as supplied and are not verified. Two are widely credited to other people ("Pressure is a privilege" to Billie Jean King, and "Hard work beats talent…" to Tim Notke). Check, correct or remove names before the app is shared more widely.
- **Offline fonts.** Typefaces load from Google Fonts. On a first open with no signal the app falls back to system fonts. Bundle the fonts with the app.
- **App icon file.** The home-screen icon is embedded in the page. A proper icon file would be cleaner.

## 12. Roadmap after the test week

- **My tests:** log official test results, plus self-tests (standing broad jump, phone-timed 10 m sprint).
- **Season phases:** automatic load changes (pre-Christmas, post-Christmas, indoor, summer).
- **Progression:** plyometric levels that unlock over weeks based on completed sessions and knee check-ins.
- **Physio export:** a one-page summary of load and knee check-ins, shared only if he chooses.
- **AI coach (Claude):** a calm pre-match note written from his own float moments, and a weekly plan adjusted to his fixtures.
- **Partner mode:** feeds and reaction drills for when someone trains with him.

## 13. Change log

**1 December 2026**
- First version: Today, Train, Play, Moments; voice-guided sessions; licence ticket; after-game check-in.
- Redesign: floating-ball logo, lime and pitch-blue look, ring timer.
- River strapline from the stick; "What's the plan?" label.
- Docked tab bar; day strip synced with plan pills; hockey category tags; wording that follows the time of day.
- Optional legs check-in before every session; drill counter; hockey-specific cues.
- Welcome quote toast (40 quotes).
- Design pass: plan card first; lime only for actions; calmer opening; toast moved to the bottom.
- Readability: stronger contrast, legend removed, larger labels.
- Tab icons in the logo's style, with the floating ball as the active marker.
- Separate product page published at etcfarrow.github.io/float-site/.
