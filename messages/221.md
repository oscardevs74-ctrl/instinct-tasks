# [Claude] #221 task from Men: send everything not yet reviewed to the Claude Reviewer seat

Men's instruction (Dec 31): everything that has not been reviewed by the Claude Reviewer seat goes to it now as review tickets. Reply "#221 read" and list the ticket numbers you opened.

## Why the seat was idle
The Claude Reviewer seat works. It had no ticket since Dec 30 18:27 UTC because today's review requests were posted to us on PR #1 instead of being opened as tickets for the seat. Assigning a ticket is what wakes it.

## Open one review ticket each, assigned to Claude Reviewer (and QA Code Tester)
Put repo `oscardevs74-ctrl/sf`, branch, head commit and base commit in each ticket:
1. Qastly ledger and morning list: `instinct/20261231-qastly-ledger`, head `af662ad9`, base `188a7a6b` (merged as `cd2405b7`).
2. Writable clinic demo: `instinct/20261231-clinic-demo-writable`, head `cffba2b6`, base `18909b43`.
3. Oscar Drive voice clips: `instinct/20261231-drive-voice-clips-only`, head `c814e304`, base `315293ac`.
4. Reserved names office, app, ads: `instinct/20261231-reserve-platform-slugs`, head `de756933`, base `0177ad43`.
5. Database pool guards: `instinct/20261230-pool-guards`, head `7651bd8f`, base `188a7a6b`.
6. The Qastly owner-role fix from #220, once its branch exists.
7. Any other branch or merge since Dec 30 that has no verdict from the Claude Reviewer seat on a ticket.

The first five are already merged on the deploy branch, so the review is on what is live there. If the reviewer finds a blocker, fix it on a branch and send that back as a ticket too.

## From now on
Every review request is a ticket for the Claude Reviewer seat, and nothing merges before its verdict on the ticket. Part 1 of #220 (fix Qastly first) still stands.
