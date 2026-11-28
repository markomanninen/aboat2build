# Build log

The log has one entry for each day of work, with the newest day last. It leaves out the hull, the sensors and the tactics, which stay private at least until the competition on 13 December 2026.

## Thu 19 Nov 2026, day 1

The project starts in the evening from an empty folder. The first thing written is a simulator of the pool and of a match between two boats, so that ideas can be tried before anything is bought. The kickoff video calls this phase 0, gamification.

- The simulator gets its tests, a replay view and a tournament mode that records every match.
- Research notes are written on the drive, the electronics, the hull material and the printing.
- The work queue and the decision queue are taken into use.

## Fri 20 Nov 2026, day 2

The day goes to the build plan and to finding out how far it is from reality.

- The three agent swarms exchange their first messages through the work queue.
- The build plan goes through several drafts. A cold reader finds 119 faults in one of them, and a paper build finds 29 gaps in the shopping list and the instructions.
- The plan is moved onto data files, and a script now checks that its sums, dates and hours agree with the data.
- The hour count comes out above the hours the builder has, so the plan names what is dropped first.
- The shopping list becomes a phone page that is grouped by shop and has a tick box on every row.
- The hull model gets its open points solved, and the model stays private.
- The 30-second kickoff video is made.

Nothing has been bought yet. The first purchases are due on Mon 23 Nov 2026.

## Sat 21 Nov 2026, day 3

The day goes to reviews.

- This public repository is written by an export tool, which copies chosen content from the project's private repository. The tool is rebuilt on this day, so that it publishes only content that the builder has read and approved. A second Claude Code agent, separate from the one that wrote the tool, attacks it in four rounds. The faults it finds are fixed, and Codex then finds no serious fault in the tool.
- The builder will try the finished boat in the pool, and a program will lead each of those trials, log it and compute its result. Codex checks this program three times during the day, and the faults it finds are fixed between the checks.
- Claude Code and Codex each write boat software. On this day Codex reviews the part that Claude Code wrote to play a match in the simulator. The review gives 15 findings, and all 15 are closed the same day.
- The build instructions have a picture for every step, and a review of the pictures leads to nine of them being redrawn.
- The organisers have not yet published a rulebook, so a list of open questions about how the matches will be run is written for them.

## Sun 22 Nov 2026, day 4

The day goes to preparing the prints before any large part is printed.

- Every part that will be printed is sliced for two types of printer. Slicing turns the 3D model of a part into instructions for one type of printer, and the slicing program also gives the print time. The build plan now uses those print times.
- Printed test pieces, gauges and jigs are added to the plan, so that a fit can be tried on a small piece before a large part is printed.
- The shopping list is checked against shops in Finland, so that fewer parts have to be ordered from abroad.
- The first printed test piece arrives. It was printed on a colleague's printer.

## Mon 23 Nov 2026, day 5

- The printed test piece is weighed, and its mass is recorded in the build plan.
- The organisers publish version 0.9 of the rulebook, four days before the event kickoff. It holds the build rules and a list of parts and suppliers, and it caps the cost of the parts on the boat at 250 euros.

No change was made to the private repository on Tue 24 Nov 2026, which would have been day 6, so that day has no entry.

## Wed 25 Nov 2026, day 7

- The first four orders of parts are placed, two days later than the day 2 entry expected.
- The project records which costs count toward the cap of 250 euros, after the organisers answer the builder's questions about it.
- The boat's computer is set up, and the boat software is installed on it for the first time. A page on the phone starts and stops a run on the computer over a wireless link. On this day the run is a simulated drive, which only calculates a drive and moves nothing. During a run the phone sends a signal ten times a second, and the run ends by itself when the signal stops. The phone gives only the start and the stop, which the organisers' rules allow, and the boat steers by itself in between.

## Thu 26 Nov 2026, day 8

- Three more orders are placed, which makes seven.
- The wiring is drawn as harness and circuit diagrams and laid out as a printable sheet.
- The shopping list and the build plan are brought in line with what was ordered.
- A dashboard page shows the state of the boat's computer during a run.

## Fri 27 Nov 2026, day 9

The event kickoff is held at Glazeworks in Tallinn. Eight teams take part, with more than fifty people in all. Two mentors of the event advise the builder on this build during the evening.

- The organisers publish version 1.0 of the rulebook, which adds the competition format and the scoring.
- The scoring counts a hit only on the cat cube, a small cube with a cat picture that every boat carries. The same day the simulator is changed to count a hit on the cube alone, and the boat software is changed to go for the cube.
- The pool in the simulator takes the size that the organisers state for the real pool.
- The wireless start and stop from day 7 now starts and stops the programs that will drive the real boat in the pool. The connection is tested with stand-in devices in place of the boat's hardware, and it has not yet run on the boat's computer.

## Sat 28 Nov 2026, day 10

- The parts on the boat are priced against the cap of 250 euros for the first time, two days after the last order. When the video is made, the sum is 277 euros, which is 27 euros above the cap. A list of cuts and swaps is drawn up to bring the sum to 250 euros or less, and the list is still changing.
- The organisers check every boat for safety before it goes into the water. For that check the boat software gets an inspection mode, which runs each moving part slowly and measures how long the part takes to stop after the stop command.
- The wiring diagrams from day 8 are checked by a program that reads them as a list of connections.
- The second 30-second video is made. It is named phase 2 as the second video of the series.

When the video is made, the build plan is in its 17th draft, 136 pull requests have been merged into the private repository, and that repository has 3,354 automated tests.
