# Changelog

Every change to the trainer, newest first. Versions 1 to 21 were made on 26 December 2026.

The commit history holds versions 9, 10, 17, 19, 20 and everything after. The earlier versions in between are described here but don't have their own commit.

## Version 32: shorter menu
- Moved the Yaw + roll and Combo pages out of the top menu. Open them from the home page.
- Removed the note about keeping the quad unplugged from the Warm-up page.

## Version 31: level test
- Added a Find my level button to the Train page. It tests the picked drill in short parts and sets your starting level.
- The test gets harder when you pass a part and easier when you do not. It ends after four parts at most.
- Added Find your levels to the home page. It tests every drill in about 16 minutes, and you can stop and carry on later.
- You can test all the drills again from the Progress page.
- The test always runs at 100% speed and 100% ring size, so your sliders do not change the result.

## Version 30: faster figure eight
- Sped up the ends, top and bottom of the figure eight by 20 to 25%. The cross in the middle keeps its speed.
- The left stick still matches the right. A full-speed loop now takes about 1.4 seconds instead of 1.7.

## Version 29: figure eight combo
- Added a Combo page and a Figure eight combo drill. The right stick draws a sideways figure eight while the left stick sweeps an upward curve.
- The shapes are clean and even. The order, direction and speed come from a flight recording.
- Added a step-by-step session of about 5 minutes: right stick, left stick, then both.
- Level 8 runs at the speed in the recording. Lower levels are slower.
- Tips say if one hand runs behind the other, and the Progress page graphs it.

## Version 28: roll and yaw practice, one hand at a time
- Added a Roll stops drill. Turn the quad with the roll stick, stop it on the mark and keep pitch still.
- Added a Yaw stops drill. Turn the nose with the yaw stick, stop it on the mark and keep throttle still.
- Added a session of about 5 minutes on the Yaw + roll page that alternates hands, then uses both together.
- Tips say if you went past the mark, spilled into the other direction, or are weaker turning one way.
- The Progress page graphs how far past the mark you go and how long each turn takes.
- Fixed the picked drill's name being hard to read with the mouse over it.

## Version 27: new name
- Renamed the app from Pinch grip trainer to FPV Aim Trainer.
- Added a crosshair in front of the name, in the style of the one in Betaflight's on-screen display.

## Version 26: home page and a simpler Train page
- Added a home page. It shows your sticks moving live and lets you start a warm-up, your last drill or your planned session.
- Moved the sliders, one-stick mode, No-look and radio options on the Train page behind one Settings button.
- Next to Settings, the page shows any slider or stick setting you have changed.
- Replaced the buttons at the ends of the sliders with plain labels.
- The drill list now shows just the drill name and level number.
- Previews now run at your own level and no longer show a score or timer.
- Stick time today moved from the Train page to the home page.

## Version 25: coordinated yaw spins and rolls
- Added a Yaw + roll page. It shows how to use both sticks so your view stays clean, matched to your camera angle.
- Added a Yaw and roll drill with four moves: yaw spins, rolls, slow blend and mixed.
- Pick your camera angle from 10 to 60 degrees and both rings move to fit it.
- After a round, it tells you if the second stick was too little, too much or the wrong way.
- Added a second stick graph to the Progress page and a source to the Science page.

## Version 24: example buttons removed
- Removed the Good example and Sloppy example buttons from the Train page.
- Picking a drill still plays a short preview, so you can see what to do before you start.

## Version 23: drill notes removed
- Removed the four notes under the sticks on the Train page: a good rep, the usual slip, where you fly it and why it is here.
- Good and sloppy examples still show their tips on the radio screen. The studies are still on the Science page.

## Version 22: progress graphs
- The trainer now saves every round, up to the last 800. Earlier rounds were not saved one by one, so the graphs start fresh.
- Rebuilt the Progress page with graphs for accuracy, level, left against right hand and daily stick time.
- Each drill also graphs its own numbers, such as timing error, time per ring, leak and memory miss.
- Added filters for time and drill, headline numbers, details on hover and a table of recent rounds.
- Cold tests and drill levels are still there, further down the page.

## Version 21: grip guide removed
- Removed the "Set the pinch first" picture and tips from the Train page.

## Version 20: ring size
- Added a **Ring size** slider to Quick hops, from 50% to 300%.
- Level-ups in Quick hops need rings at 100% or smaller.

## Version 19: gray case
- Changed the radio case from yellow to gray, with a darker gray in dark mode.

## Version 18: radio look
- Redesigned the Train page as an original handheld radio with an LCD screen, metal gimbals and rubber keys.
- Added **Hide sliders** and **Reset sliders**.

## Version 17: one-stick mode
- Added **Use only one stick** to all 11 drills, with a choice of left, right or taking turns. It replaced "Keep both sticks live".
- In Live quad, the other stick's controls hold themselves.

## Version 16: Full snaps on both sticks
- Both sticks flick at once, each with its own rings.
- Scores show each hand, and the tip points out the slower one.

## Version 15: Quick hops on both sticks
- Both sticks hop at once, and neither waits for the other.

## Version 14: random snaps
- Full snaps rings now pop up at random spots all the way around the stick, not only on opposite sides.

## Versions 12 and 13: faster flicks
- Full snaps became non-stop flicking. A ring pops when you touch it and the next one appears straight away.
- Made the rings smaller and quicker in Full snaps and Quick hops.
- Kept the old out-and-back style as **Stop at centre each time**.
- Fixed the sloppy example, which scored too well.

## Version 11: new drills, warm-up and round length
- Added four drills: Full snaps, Tiny moves, Stick memory and Live quad.
- Added linked runs of three tricks.
- Added a Warm-up tab with circles, X corners, box, plus sign, figure eights and spirals.
- Added a **Round length** slider, from 30 seconds to 3 minutes.
- Added a counter for 20 simulator tries of each trick.
- Moved the start buttons directly under the sticks.

## Version 10: research update
- Replaced all five trick paths. In a simple flight model, none of the old ones flew the trick it was named after.
- Added orbit, inverted yaw spin, Rubik's cube and Matty flip, and a menu to pick one trick.
- Added a "Fix next" tip after rounds.
- Kept both sticks live, with a slow ring for the resting stick.
- Changed level-ups to 75%, and only at 100% speed or faster.
- Hid the live score and look-ahead dots in cold tests. Older test scores no longer count in the charts.
- Added a short warm-up, longer breaks and a daily stick-time count.
- Expanded the Science tab.
- Fixed a crash in no-look rounds, and easy points for doing nothing in Throttle float.

## Version 9: start the drill you picked
- **Start session** now runs six rounds of the selected drill.
- Moved the mixed session to the Plan tab as **Start planned session**.

## Version 8: speed
- Added a **Speed** slider, from 50% to 200%.

## Version 7: live slider
- The ring distance slider now moves the rings live, even in the middle of a round.
- Added Closer and Further buttons.
- Fixed examples stopping by themselves when a stick rested off centre.

## Versions 5 and 6: ring distance
- Added a **Ring distance** slider and moved the rings further out by default.
- Fixed Freestyle shapes, which broke for a moment in version 5.

## Version 4: throttle direction
- Fixed the upside-down throttle.
- Added **Flip throttle**, plus flip buttons for every control in the stick set-up.
- Changed the set-up order so a dropped throttle can't be saved as "up".

## Version 3: radio picker and grip
- Added a menu to choose which USB radio to use.
- Rewrote the grip guide for thumbs on top and index fingers on the front.

## Versions 1 and 2: first release
- Seven stick drills with good and sloppy examples.
- A four-week plan, six hand drills, progress charts and a Science tab.
- USB radio support with stick set-up.
