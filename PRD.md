# Float: product requirements

*Find your flow, change the game.*

| | |
|---|---|
| Status | First iteration live: https://etcfarrow.github.io/float-hockey/ |
| Built | December 2026, hackathon (judged by Claude, live demo) |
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
- **Session lengths:** 30 minutes is the main session, with 5 and 15 minute options. Each length is designed on its own terms, not cut down from the 30.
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

## 4. What's in the first iteration

### Today
- A week strip showing what's on each day, plus one recommended action with its time, drill count and place.
- One tap to start the recommended session.

### Train
- Pick a place, a length and a focus: Build, Sharp, Control or Recover.
- Sessions come from a drill library. Drills that a place can't support are swapped automatically (no sprints at home, no wall work in the park).
- **Plyometrics start at entry level:** landing mechanics, snap-downs, squat jumps stuck on landing, lateral hops, broad jumps. No depth jumps.
- **Knee-safe by design:** a knee check comes before any session with jumps. "A bit sore" means fewer jumps; "sore" swaps every jump for a non-impact alternative.
- **During a session:** hands-free. A large ring timer shows work in lime and rest in blue, a calm British voice gives each cue, and beeps count down the last three seconds. One tap to pause or skip. The screen stays awake.
- **Why these drills:** they protect and sharpen the float. Balance and single-leg strength, deceleration and first step, med-ball rotation (the reverse-shot pattern), and repeat sprints.

### Play: before you play
- Silent, about 30 seconds, done at home *before* the drive. The music on the drive is his ritual, so the app stays out of it.
- Shows a coach's words: "Play with absolute freedom and be yourself."
- Shows two of his own float moments.
- He sets today's licence from suggestions or writes his own, e.g. "Carry into the D three times", "In space at the top of the D, I shoot".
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
- Examples: "Six hops. Land soft. Rest 40." / "Today's licence: carry into the D."

## 6. Design

- **Logo:** a single-stroke hockey stick with a lime ball floating above the hook and two lift lines underneath. The "o" in the "fl●at" wordmark is the same ball.
- **Colour:** near-black, a pitch-blue glow (water-based turf) and fluorescent lime (a training ball).
- **Type:** Unbounded for headlines, Inter for body text, monospace for labels.
- **Details:** the shooting circle (the D) drawn faintly in the background, film grain, glass cards and a floating pill navigation bar.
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

1. **Today:** tap Wednesday, "Build day". Choose something else: the Vines, 15 minutes. Start, answer the knee check, and let the voice and ring timer run.
2. **Play, before you play:** read the coach's words and the float moments, pick "Carry into the D three times", lock it in, and show the ticket.
3. **Play, after the game:** "Used it", type a float moment, legs "Sore", save. Show it in Moments, and that jumps are now switched off.

## 10. Roadmap after the hackathon

- **My tests:** log official test results, plus self-tests (standing broad jump, phone-timed 10 m sprint).
- **Season phases:** automatic load changes (pre-Christmas, post-Christmas, indoor, summer).
- **Progression:** plyometric levels that unlock over weeks based on completed sessions and knee check-ins.
- **Physio export:** a one-page summary of load and knee check-ins, shared only if he chooses.
- **AI coach (Claude):** a calm pre-match note written from his own float moments, and a weekly plan adjusted to his fixtures.
- **Partner mode:** feeds and reaction drills for when someone trains with him.
- **Real app icon file** and offline fonts.
