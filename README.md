# Split Meter

[Run the print shop](https://loaitayem.github.io/split-meter/)

[![Three gauges show what gets done, how often I’m interrupted and the balance left at closing time.](preview.png)](https://loaitayem.github.io/split-meter/)

I run a small imaginary print shop. A paper restock arrives at 9:15 AM and the order window closes at 10 AM. Is it worth interrupting my work to tell me?

Pick **Instant**, **Digest** or **Off**, then choose **Replay day**. Follow the paper order in the task receipt. I start with 24 fictional units in every run. The same three manual requests cost 9 units together.

| Background checks | Useful tasks | Interruptions | Units left |
| --- | ---: | ---: | ---: |
| Instant | 6 | 3 | 3 |
| Digest | 5 | 1 | 9 |
| Off | 3 | 0 | 15 |

The afternoon digest catches a new design and a pickup change. It arrives too late for the paper order. My next experiment would let just the time-sensitive update interrupt me.

## Inspiration

[Claude Duet’s launch](https://claude.com/changelog/claude-duet-out-of-research-preview) got me thinking about the cost of checking for work between requests. [Anthropic’s guide](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) describes how Duet actually handles background work and plan limits.

I made up the shop, modes, deadlines and units for this independent experiment. They do not predict Claude usage or prices. No accounts or connected apps are needed. The simulation runs locally in the browser. To run it offline, download the repository, unzip it and open `index.html`.

© 2026 FABROQ LLC. All rights reserved. [Terms of use](https://loaitayem.github.io/fabroq-free-tools/terms/)
