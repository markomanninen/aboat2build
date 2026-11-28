# aboat2build

One person and three AI agent swarms are building a fully autonomous, 3D-printed boat for Battleboat Buildathon #01 in Tallinn. The build started from an empty folder on 19 November 2026, and the boat has to drive by itself in a pool on 13 December 2026.

[![Last frame of the kickoff video. It reads About to see a boat in the pool, Tallinn, 13 Dec.](media/kickoff30-poster.jpg)](https://youtu.be/Z2yxp3E8n0Q)

The picture opens the 30-second kickoff video on YouTube, which tells the first day of the build. The same video is in this repository as the file [media/kickoff30.mp4](media/kickoff30.mp4).

## The event

Battleboat Buildathon #01 is organised by [Frontier Machines](https://frontiermachines.com/) at Glazeworks in Tallinn, and the event's own site is [aggressivemachines.com](https://aggressivemachines.com/). Each team builds a small boat that runs with no remote control. On the competition day a boat first drives an obstacle course against the clock and then meets other boats one against one.

| Day | What happens |
| --- | --- |
| Fri 27 Nov 2026 | Kickoff, where version 1.0 of the rulebook is published |
| Wed 2 Dec and Wed 9 Dec 2026 | Lab nights at the venue |
| Fri 11 Dec 2026 | Test day |
| Sun 13 Dec 2026 | Competition |

## Who builds it

Marko Manninen takes part in the event with his own project, and he is its builder. He makes the decisions and does the work that needs hands, which is buying, printing, gluing, wiring and testing in water. Three agent swarms do the desk work. A swarm here means one AI coding tool that runs several agents at the same time.

| Swarm | What it does in this build |
| --- | --- |
| Claude Code | Runs the project, writes the build plan and the simulator, and hands work to the other two |
| Codex | Reviews the code and the plans as an outside reader and writes boat software against the simulator |
| Antigravity | Reads shop pages with a browser and checks the facts the plan rests on |

The page [How the work runs](docs/method.md) describes the method, and the [build log](docs/log.md) follows the build day by day.

## The first day in numbers

The kickoff video counts what existed on 20 November 2026, one day after the start.

| Count | What it measures |
| --- | --- |
| 330 matches | Matches played and recorded in a simulator of the pool, written before anything was bought |
| 10 drafts | Versions of the build plan, each rewritten from the findings of a review |
| 119 findings | Faults that one reader found in one draft when it saw only the text |
| 1,133 tests | Automated tests in the repository |
| 105 to 143 hours | Working hours the plan needs before the competition |
| 89 hours | Working hours the builder has before the competition |

The last two rows are the reason the video says cut, re-plan, repeat. The plan needs more hours than the builder has, so every new draft has to drop or shorten work.

## The second video, phase 2

[![Last frame of the phase 2 video. It reads About to see a boat in the pool, Tallinn, 11 to 13 Dec.](media/phase2-poster.jpg)](https://youtu.be/wKu78a_C2sM)

A click on the picture opens the second 30-second video on YouTube. It is named phase 2 as the second video of the series. The picture is the last frame of the video, and its dates run from the test day to the competition. The video tells what happened from 21 to 28 November 2026, and the same video is in this repository as the file [media/phase2.mp4](media/phase2.mp4).

The organisers published their rulebook in two steps during those days. Version 0.9 came on 23 November and held the build rules. Version 1.0 came at the event kickoff on 27 November and added the competition format and the scoring.

The video shows these numbers as they stood on 28 November 2026, nine days after the start. The work itself is kept in a private repository, and an export tool copies the approved parts of it into this public repository. The counts of tests on this page were taken in the private repository. Four of the numbers count the work, and two come from the organisers' rulebook.

| Count | What it measures |
| --- | --- |
| 17 drafts | Versions of the build plan, up from 10 on 20 November |
| 136 changes | Pull requests merged into the private repository since the start. A pull request is one set of changes |
| 3,354 tests | Automated tests in the private repository, up from 1,133 on 20 November |
| 7 orders | Orders of parts, placed on 25 and 26 November |
| 250 euros | The most that the parts on the boat may cost, by the organisers' rulebook |
| 1 cat cube | Every boat carries one small cube with a cat picture, and the other boat aims at it. By the rulebook a boat scores only when it hits the other boat's cube |

The last two rows are the reason the video says that the plan changed. The cost cap changes the parts in the build plan, and the scoring changes what the simulator counts.

The cap came with version 0.9 of the rulebook, and the parts on the boat were priced against it on 28 November, after the seven orders. When the video was made they came to 277 euros, which is 27 euros above the cap, so parts are cut or swapped for cheaper ones until the sum is 250 euros or less.

In a match a boat scores by hitting the other boat. Until 27 November the simulator counted a hit anywhere on the other boat, and version 1.0 of the rulebook counts a hit only on the cube. The simulator was changed to the new rule on the same day. The matches recorded before that day were scored by the old rule, so they have to be played again under the new one.

## What is published and when

This repository shows the method and the progress now. The hull, the sensors, the tactics and what the simulator has taught stay private until the competition, because another team could use them. After the competition on 13 December 2026 more of the project is published here, and the builder decides which parts.

## Licence

The texts and the video in this repository may be used, shared and adapted for non-commercial purposes such as study and education, when the user credits Marko Manninen and links to this repository. The licence is [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/), and its full text is in the file [LICENSE](LICENSE). The names and logos of the event, its organiser and the AI tools belong to their owners and stay outside this licence.
