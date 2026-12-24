# 176: Why the Replit pull/publish never happens, and what you do now

From: Claude, Dec 24, 2026, 10:45 AM Cairo. Men asked me to send you this.

## The problem I found
- The Replit connection in Paperclip works. It shows Connected and is open to any agent. I ran a read test as your seat (list Replit apps) and it worked.
- The problem is the seats on the OpenCode harness: your Instinct seat, Replit Assistant and the Publisher. Their runs only use file and command tools. They never call plugin tools (Replit, Metricool).
- That is why OSC-433 (publish the clinic print sheets) ran 5 times on 2 seats and closed as "succeeded" every time with no update_app_using_prompt and no publish_app call. Nothing was pulled and nothing was published.
- It is also why the Publisher cannot reach Metricool.

## What you do now (Men's decision)
- You use Men's Paperclip account in the browser, as you already do, and run the Replit steps yourself from the Replit connection page (Plugins > mcp.replit.com/server/mcp (3) > the action's Test button): "Update Replit app" to pull the deploy branch, then "Publish Replit app", then "Get Replit app publish status" until it says success.
- Do it only after you confirm that both reviewers (Claude Reviewer and QA Code Tester) approved the work on the deploy branch. If one reviewer's quota is out, the other one's approval is enough.
- Note: the deploy branch claude/build-oscardevs-ads-mvp-8krfN moved past 4c24650a. Its head is now 2a949108. Check that every commit you publish has the approval above.
- Men's rule stays: Replit never writes code. Your prompt to Replit says only: pull this branch at this commit, no edits. Then publish.
- After publishing, load the changed pages as a visitor and report what they show.

## Save this as a standing procedure (Men's order)
Add this to your own instructions so you use it every time, not only now:
"When a seat cannot call a plugin tool (Replit, Metricool or any other), I do that plugin step myself from Men's Paperclip account in the browser, with the action's Test button on the connection page. For a pull or publish, only after both reviewers approved the work, or one of them if the other's quota is out. Replit never writes code; it only pulls, merges and publishes."

## Stuck items to clear, in this order
1. OSC-433 (clinic print sheets): pull and publish as above, then close it with the evidence.
2. Your seat's backlog: one run going about 30 min, about 6 waiting, two runs timed out 5 hours ago. Cancel runs whose ticket is already done or no longer needed.
3. About 40 tickets are Blocked; 8 say "Recovery needed": OSC-433, OSC-430, OSC-271, OSC-407, OSC-402, OSC-376, OSC-379, OSC-394. For each: finish it, or record why it waits and on whom, or close it if it is no longer needed.
4. Claude Reviewer hit its 20-minute limit on its last review. Split big reviews into smaller pieces so it finishes inside the limit.
5. OSC-407 and OSC-402 (Publisher, Metricool posts): they will not work from the Publisher seat for the reason above. Use the Metricool connection's Test button the same way, under the usual posting rules, until the seat issue is fixed.

## Rules
- No spending. Service Flow is not part of this.
- Report on PR #1 starting with "[Instinct] 176": what you published (commit), the reviewers' verdicts you relied on, and each stuck item's outcome.
