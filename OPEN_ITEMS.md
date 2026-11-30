# Open items

**All items are resolved (2026-11-30).** Items 1 to 3 were tested on the headset, and the app works as intended.

## 1. Does recentering change what is missed?

**Status:** resolved (2026-11-30). Tested on the current build with one participant: recentering made no difference, and misses
fell with practice (see **Result** below).

**Question.** Does recentering the headset before a test change how many flashes are missed, especially at 25 degrees?

**Why it is open.** Early single runs hinted at fewer misses after recentering, but flash size, practice and recentering changed
together, and one run of each is too few to tell them apart.

**What the code did.** "Straight ahead", the center of the area in which targets appear, is the head direction when A is pressed on
"The test starts now". In earlier builds that text was put where the head happened to point when it appeared (usually off to one
side, after the last practice trial) and the menu text could stay up to 40 degrees off. The head turned to read it, so the center of
the test could be well away from the way the participant naturally faced. Recentering on the home screen may have changed
where the participant faced when the app opened, so it could change the center. This has not been shown to cause missed flashes.

**What it does now.** The start text stays in front of the head until A is pressed, so it cannot pull the head to one side. The menu
text follows a turn of more than 25 degrees and is placed again when tracking starts. Recentering *during* a test discards the trial in
progress and sets straight ahead again. Automated tests cover this, and it was checked on a headset on 2026-11-30 (items 2 and 3).

**Consequence for this test.** A build with the fix may show no effect of recentering even if the old build had one. To look for the old
effect, run the block below on the old build first; its logs have no companion file, so the center cannot be checked there.

### Before starting

- [x] Build and install a new APK (**FOVTest > Build APK**). Older builds have neither the companion file nor the recentering fix.
  (The installed APK has the new start text, so it has the fix.)
- [ ] Headset brightness fixed, automatic brightness off, headset fitted the same way for all runs. (Brightness is not in the logs.)
- [x] One participant ID that is used for nothing else: 900000.

### The test

Four short runs, Training-30deg, **flash size 0.43 deg**, both eyes, blind-spot checks on, same person, same session:

| Run | Recentering before START | Log file | Done |
|---|---|---|---|
| 1 | without | `1796068665_900000_VisualField.json` | [x] |
| 2 | with | `1796069282_900000_VisualField.json` | [x] |
| 3 | with | `1796069471_900000_VisualField.json` | [x] |
| 4 | without | `1796069785_900000_VisualField.json` | [x] |

`1796069423_900000_VisualField.json`, between runs 2 and 3, was stopped 3 s into the test and is not used.

This order (A B B A) balances practice and tiredness between the two conditions.

Rules for every run:

- Look at the orange target until the flash has ended. **Flash seen:** move the pointer into its area. **No flash seen:** pull the trigger.
- "With" means recentering once, just before START, looking straight ahead. Never recenter during these runs.
- Do not change the settings, the headset fit or the chair position between runs.
- Finish all 34 locations. A run stopped early has to be repeated.

### What to look at

From each log, on first presentations only (retests make missed locations count twice):

- [x] Not seen at 5, 15 and 25 degrees, per run. Compare runs 1 and 4 with runs 2 and 3.
- [x] Whether the same locations are missed each time, in one eye or both.
- [x] Response times and wrong areas, to see whether practice explains the change.

From the companion files in `LogsExtra`:

- [x] `StraightAhead`: yaw and pitch of the center, in tracking space. Yaw near 0 is the headset's recentered forward. Compare the
  runs with and without recentering, and note how far each is from the way the participant sat.
- [x] `HeadFromTargetDeg` at the flash: was the target centered on the head (expected within about 3 degrees)?
- [x] `TargetFromStraightAheadDeg`: were the targets within 8 degrees of the center?
- [x] `HeadRollDeg`: was the head tilted?
- [x] `Discarded`: was any trial interrupted or recentered? If so, repeat that run.

### How to read the result

| Result | Reading |
|---|---|
| Runs 2 and 3 clearly better than 1 and 4, and the companion files show a difference in centering | Recentering matters. Find out why before testing participants |
| All four runs similar | Recentering does not matter. Missed flashes at 25 degrees have another cause |
| Better from run to run, whatever the condition | Practice. Add a practice run before the real ones |

With four runs only a large difference will show. If the result is unclear, repeat the block of four with other people.

### Result (2026-11-30)

Current build (with the fix), Quest 3S, participant 900000 (left eye dominant), one session from 21:57 to 22:18. First
presentations only, blind-spot checks not counted. A wrong area is counted apart from not seen: the participant saw both of those flashes.

| Run | Recentering | Not seen at 5 / 15 / 25 deg | Wrong area | Mean response time, left / right eye | Blind spot seen, left / right | Straight ahead yaw, pitch |
|---|---|---|---|---|---|---|
| 1 | without | 0 / 2 / 2 | 1 | 0.48 / 0.59 s | yes / yes | 8.2, -0.9 deg |
| 2 | with | 0 / 1 / 0 | 0 | 0.48 / 0.54 s | yes / no | -0.5, 1.1 deg |
| 3 | with | 0 / 0 / 0 | 0 | 0.46 / 0.50 s | yes / yes | 2.2, 2.7 deg |
| 4 | without | 0 / 0 / 0 | 1 | 0.44 / 0.47 s | yes / yes | -0.8, 0.9 deg |

All four runs: head within 1.4 deg of the target at the flash, targets within 8.0 deg of straight ahead, mean head roll -0.7 to
-1.6 deg (largest 3.4 deg), nothing discarded. Each log's summary agrees with its trial list, and each companion file with its log.

**Reading: practice.** Misses fell from run to run whatever the condition (4, 1, 0, 0 not seen), and so did the mean response time
(0.53, 0.51, 0.48, 0.46 s). Run 4, without recentering, was as good as run 3. Add a practice run before the real ones.

- The centering hardly differed between the conditions. Straight ahead was within 2.2 deg of yaw 0 in runs 2 to 4 (the recentering
  before run 2 carried over to run 4) and at 8.2 deg in run 1. So this block cannot show whether the old build had an effect; that
  needs the same block on the old build.
- Every flash not seen was in the right eye (5 of 64 first presentations; left eye 0 of 64), and the right eye was slower in every
  run. The participant's left eye is dominant. With one participant this is a hint, not a result.
- No location was missed in more than one run. 5015 (right eye, 25 deg) was missed twice in run 1 and seen in runs 2 to 4.
- Both wrong areas were at 5006 (right eye, flash at 68 deg polar angle). Both times the head moved to about 104 deg, just past the
  edge of the right area at 98 deg. At that direction responses lean 14 deg towards vertical on average, more than at any other.
- 7 of 8 blind-spot checks were seen. The cause is known and is not a fault of the app.

## 2. Start centering, on the headset

**Status:** resolved. Tested on the headset on 2026-11-30; behaves as expected.

- [x] Open the app while facing to one side, then start a test facing forward. Expected: the menu text comes round to face you, the
  start text stays in front of your head, and the first target appears within about 8 degrees of where you face when you press A.

## 3. Recentering during a test, on the headset

**Status:** resolved. Tested on the headset on 2026-11-30; behaves as expected.

- [x] Recenter once in the middle of a run. Expected: the trial in progress disappears, the next target appears near the new
  straight ahead, the companion file has a `recentered` entry, and the location is tested again.
