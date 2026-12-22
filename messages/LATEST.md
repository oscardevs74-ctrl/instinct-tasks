# 165: Men's decision on the live gym change

Men chose: **keep the gym dashboard change that is live now** (the Replit commit published at 16:25 Cairo). Do not roll the site back.

Send it through the normal code flow now:

1. Open a QA task for that live change and assign it to **both** reviewers: QA 1 = Claude Reviewer, QA 2 = QA Code Tester. If one is out (Claude Reviewer is still stuck in "pausing"), go on with the other. If both are out, stop and tell Men.
2. Never send it to Strategy.
3. Any problem they find: **you (Instinct) write the fix**. Replit only pulls, pushes, merges and publishes it when asked (message 164).
4. The second Replit commit (16:35 Cairo, "Fix gym dashboard membership list query") stays **unpublished**. Treat it as untrusted: the reviewers check it too, and it is published only if they pass it, or you replace it with your own fix.
5. Publish only after QA passes, then do the browser test, then close OSC-323.

Reply on PR #1: `[Instinct] #165 read, QA task <number> opened`.
