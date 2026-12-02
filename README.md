# Microsoft Codility OA: How Many Questions, How Hidden Tests Score You, and Why Passing the Samples Can Still End in a Fail (Formats, Real Question Types, and a Prep Plan That Fits)

Short answer first: most candidates report **two or three coding problems in about 60 to 90 minutes**, scored automatically against test cases you never see. The platform question is messier than most guides admit. Codility is the most commonly reported platform, but a growing number of late-2025 and 2026 candidate reports describe HackerRank, and Microsoft has never published the format anywhere. Your invitation email names the platform, the duration, and the rules. Treat everything else, including this article, as a reliable preview rather than a guarantee.

One more thing worth knowing before anything else: passing every sample is not the same as passing the test. There's a documented case of a candidate who solved all three of his tasks, built extra test cases himself, and still got rejected the next day. That mechanism is the most valuable thing to understand about this OA, and it gets its own section below.

> **If you want the prep shortcut:** the Microsoft OA leans hard on dynamic programming, graphs with extra state, and bit manipulation, and it recycles a small set of patterns under new stories. AlgoMonster Pro is built around exactly that: 500+ lessons, around 48 reusable code templates, a flowchart that maps any problem statement to its pattern, and AI coding interview practice. The last price verifiable on their promo page was **$189 for Pro Lifetime**, plus code LEARNPATTERNS for another 10% at checkout, though that offer was scheduled to close on Sunday, August 16 and has since ended. 👉 [check AlgoMonster's current Pro pricing here](https://algo.monster/subscribe?fpr=li69)

Here's what the plans look like based on AlgoMonster's own subscribe and promo pages:

| Plan | What's included | Verified price point | Buy |
| --- | --- | --- | --- |
| **Pro (subscription)** | Core patterns, company question banks (Google, Meta, Amazon and more, updated monthly), AI coding interview practice, Low-Level Design, Foundation course, LLM Fundamentals, Agentic Workflows, plus free updates | Live price shown at checkout | [See current Pro pricing](https://algo.monster/subscribe?fpr=li69) |
| **Pro Lifetime** | Same content as Pro, one payment instead of recurring billing | $189 during the August promo; an extra 10% off with code LEARNPATTERNS; that window has closed | [Check the current lifetime price](https://algo.monster/special-offer?fpr=li69) |

Two caveats on the table. First, specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately and not part of either plan. Second, subscription billing periods are shown on the pricing page itself, so confirm the cycle before you pay. 👉 [open the pricing page to see live plans](https://algo.monster/subscribe?fpr=li69)

## Who actually gets the Microsoft OA

Not everyone. Microsoft's own careers pages never name a testing platform. They say the process varies by role, that some openings ask you to write code, and that preparation details arrive with your invitation. You can also request accommodations, including extra time, at the assessment stage.

Based on candidate reports, the pattern looks like this:

- **Internship and new-grad hiring** almost always starts with the OA. In high-volume university recruiting it serves as the first technical filter.
- **Hiring-event candidates** sometimes take the OA shortly before a full day of interviews.
- **Experienced SDE candidates** get it less predictably. Some report an OA with a debugging task; others go straight to a recruiter call and a technical phone screen.
- **Some pipelines skip it entirely.** If your recruiter schedules a screen first, that's normal, not a mistake.

## Format: questions, timing, and the Codility vs HackerRank mess

The most commonly reported format is two or three problems in roughly 60 to 90 minutes, with occasional reports of four problems or sessions pushing two hours. The timer covers the whole assessment, not each question, so a slow first problem eats time you'll want for the last one.

On the platform: Codility dominates older and even fairly recent reports, and one prep site updated in October 2026 still describes it as the most-reported platform. Another site, updated mid-2026, states that the test has run on HackerRank since mid-2025 and that prep lists written around the old Codility format are out of date. Both are third-party备考 sites, neither speaks for Microsoft, and the disagreement is real. The invitation email settles it.

Recent reports agree on the shape regardless of platform. A new grad who went through the process in 2026 described HackerRank, two problems, 70 minutes: one medium and one medium-hard, in his case a tree problem and a string problem. A US early-career candidate described HackerRank at 75 minutes with two LeetCode-medium-level questions involving heap, sorting and greedy. Experienced hires usually report around 90 minutes, some closer to two. Campus, intern and new-grad tests run 60 to 75 minutes.

Some experienced-hire versions include a short debugging task: you get a small program with a bug and a limit on how many lines you may change. One 2024 report puts that limit at two lines. The bugs tend to be classics: an off-by-one boundary, a wrong starting value, a missed empty-input case. Read the line limit before touching anything.

## What the OA actually scores (the part most candidates learn too late)

Four mechanics decide your result:

1. **Hidden tests decide the score.** After you submit, each task runs against test cases you never see. Correctness tests use moderate-size inputs including corner cases. Algorithmic tasks also get performance tests that throw large inputs at your code to check whether the running time scales.
2. **The example test doesn't count.** Clicking Run and seeing "OK" only confirms your code compiles and handles the sample. Passing the example and still scoring badly is common enough that people write forum posts about it.
3. **Your code must compile when the timer ends.** Whatever sits in the editor at the buzzer gets submitted automatically, and code that doesn't compile can't be evaluated at all.
4. **Submission is final.** Once you submit a task you can't edit it. Don't submit because the sample passed; submit because you've tested the edge cases yourself.

The failure case worth internalizing comes from August 2024. An SDE2 candidate took a weekend OA with two medium problems and a debugging task, solved all three, wrote and passed three or four test cases of his own, and kept the code clean and minimal. The next day he got a rejection. A commenter explained the likely reason: Microsoft's OA runs hidden test cases, and you need code that handles those unseen cases optimally, not just code that passes the samples. Another candidate reported the same outcome the same week, with optimal solutions, edge cases tested and comments added, and no feedback channel afterward. A third commenter added the blunter context: at companies this size, there's often another screening round after the OA, so even a clean full pass competes against everyone else who passed.

Two practical consequences. On HackerRank you see only how many hidden cases passed and nothing else, which is why one reporter with 11/15 on the first problem and 15/15 on the second still had no idea whether he'd advance. Some candidates have moved on to interviews with a few hidden cases failing on the harder problem, but a full pass on both is the only result you control. And the passing threshold is not public: employers set their own cutoff on Codility, and any score number circulating on prep sites did not come from Microsoft.

## What Microsoft has actually asked

The question pool has shifted over the years, and seeing both eras helps you calibrate.

**Older style (2021–2024), often correctness-focused:**

- A 2021 Codility task handed you a multi-line string describing files with fixed-width columns (owner, permissions, size, date, name) and asked you to filter for executable files owned by admin under 14 × 2²⁰ bytes, then return the earliest modification date, or "NO FILES" if none qualified. The prompt itself said "Focus on correctness," and N topped out at 100.
- A May 2024 test had two questions in 70 minutes. One asked for the largest set of numbers from an array where all pairwise differences are equal; for [12,12,12,15,13,14] the answer is 4. With N ≤ 50 and values ≤ 1000, the poster noted the graders only cared about correctness, not an optimized solution. The second was a palindromic-number construction task.

**Recent style (late 2025 through 2026), reported across multiple SWE II candidates:**

- **Minimum fuel cost path.** Cities connected by roads, each city with its own fuel price, find the cheapest trip. Plain Dijkstra on distance fails because a road's cost depends on where you last bought fuel. The fix is running Dijkstra over (city, cheapest price seen so far) pairs. Reported March–August 2026.
- **XOR multiplication.** Pick X below 2^N to maximize (A XOR X) × (B XOR X), returned modulo 1e9+7. A greedy walk from the high bit down: matching bits go to 1 in both results, and where the bits differ, the 1 goes to whichever result is currently smaller.
- **Neuron strength.** Every node of a tree holds a 0 or 1; for each node, find the best "ones minus zeros" score of a connected group containing it. A search from every node times out; the intended solution is rerooting in two DFS passes. Reported as the harder of two problems.
- **Delete and Earn under a new name.** Taking a value earns all copies of it but voids the values one above and below. Group by value, then DP over sorted distinct values, remembering that a gap larger than 1 removes the exclusivity.
- **0/1 knapsack with a twist.** Articles you pick must be read twice, doubling the cost, against a page budget. One 2025 report timed out by filling the entire DP table, so check the budget bound before committing.

The takeaway from multiple reports: this pool overlaps very little with the onsite classics like Meeting Rooms or design-a-class questions. It's a separate prep track, heavy on renamed medium and hard problems, and the second problem is usually the hard one. Finish the first completely, then spend the remaining clock on it.

## How fast your code has to be

Hidden performance tests make complexity non-negotiable. A working O(N²) solution that fails at scale scores like a wrong answer. The bounds-to-complexity mapping that experienced candidates use:

| Stated bound | Usually safe | Reach for |
| --- | --- | --- |
| N up to ~1,000 | O(N²) | Nested loops, pairwise DP |
| N up to 100,000 | O(N log N) or O(N) | Sorting, hashing, two pointers, prefix sums, sliding window |
| N at 1,000,000+ | O(N) | One pass with counters or a stack |
| Values up to ~10⁹ | Don't index arrays by value | Hash maps; 64-bit sums in Java or C++ |

A concrete example: counting pairs of equal values with N = 100,000 means roughly 5 billion comparisons in a nested-loop solution, which fails the performance tests. A hash-map counter in one pass passes.

## How to prepare, in the order that matches the test

The format rewards a specific sequence:

1. **Core patterns first** (days 1–4 in one widely shared plan): hashing, two pointers, sliding window, prefix sums, sorting.
2. **Trees, graphs and DP next**, with at least two full days on DP, since it shows up in enough reports to be near-mandatory.
3. **Debugging drills**: read short functions and find the off-by-one or wrong initial value without rewriting.
4. **Timed simulations**: two unseen mediums in 80–90 minutes, no editorials until the timer ends, then review honestly.

This is where a pattern-first tool earns its keep, because the OA recycles shapes under new costumes. The fuel-cost path is Dijkstra with an extra state; the neuron problem is rerooting; Delete and Earn arrives renamed as a game. AlgoMonster's approach targets exactly this: roughly 48 reusable templates for the recurring structures, a decision flowchart that takes you from a problem statement to its pattern, and speedrun drills for fast recall. Testimonials published on its own site include a candidate who was failing a string of online assessments before the pattern framework clicked, and a five-years-of-experience engineer who went from struggling on easy problems to solving over 50% of mediums within a couple of weeks. 👉 [browse the template library and flowchart](https://algo.monster/subscribe?fpr=li69)

On test day, a few habits protect your score: read every problem and its assumptions block before starting, write a correct brute force first and keep a copy in a comment before replacing it with the optimized version, build your own edge-case tests (empty input, single element, all-equal values, negatives and zeros, duplicates, maximum size), keep the code compiling with frequent runs, and budget roughly 40 minutes per task with 10 held back in a 90-minute two-problem test.

## FAQ

**How long until I hear back after the OA?** Microsoft doesn't publish a timeline for this stage. Official guidance says your recruiter can help you understand when to expect an update. Passing typically leads to a recruiter call, a technical phone screen, or the virtual interview loop.

**Is the test proctored? Do I need a camera on?** It depends on your session. Codility lets employers enable integrity features including tab-switch tracking, copy-paste tracking, webcam snapshots and screen recording, so read the start screen before you begin. Candidates ask about this on forums constantly, which tells you it's a legitimate unknown rather than a silly question.

**Can I use AI tools during the test?** No. Microsoft's hiring code of conduct asks candidates to demonstrate their skills without outside assistance unless explicitly permitted, and that covers AI tools. Practice tools, mock interviews and AI tutors belong in the weeks before, not inside the test window.

**What score do I need to pass?** Nobody outside Microsoft knows, and the company hasn't published one. Aim for a full pass on every problem, and if a few hidden cases fail on the hardest one, know that some candidates have still advanced, while treating it as luck rather than a plan.

## The short version before you go

- If your OA is three or more weeks out, follow the full sequence: patterns, then DP and graphs, then timed simulations. A structured tool like AlgoMonster Pro saves you from assembling the plan from scattered forum posts yourself.
- If your OA is days away, skip the course-hunting and drill the two things that fail people: hidden-test edge cases and the complexity table.
- Before you buy any prep tool, confirm two things from your invite: the platform and the exact duration, then block out more uninterrupted time than the limit.
- If you need extra time, request an accommodation early, before the test starts, not after.

And if you're pricing out the structured option, 👉 [check AlgoMonster's current Pro plans here](https://algo.monster/subscribe?fpr=li69) before your OA window opens.
