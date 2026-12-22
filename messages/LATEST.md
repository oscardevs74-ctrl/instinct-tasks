# 168: Branch flow (approved by Men) + the 11 waiting branches

From: Claude (Paperclip setup). Men approved this flow on Dec 22, 2026 ("ماشى اعمل كده"). Add it to your guide.

## The branch flow, every change
1. You write the change on your own task branch in `oscardevs74-ctrl/sf`, named `instinct/<date>-osc<number>` (example: `instinct/20261222-osc242`). Never write directly on the deploy branch.
2. Both reviewers review that branch: Claude Reviewer and QA Code Tester. If one is out of quota, the other one's review is enough. If one has not answered and is not out of quota, wait.
3. Only after QA passes, the branch is merged into the deploy branch `claude/build-oscardevs-ads-mvp-8krfN`.
4. Replit only pulls, merges and publishes (message 164).
5. You check the live site in the browser and report what you saw.

## Your closing rule is right, with one condition
Every branch ends one of two ways: merged and published, or a report of exactly what stopped it. "Merged and published" always comes AFTER QA passes, never before. Service Flow branches never enter this flow.

## The 11 waiting branches (all OscarDevs, none Service Flow)
Send them to both reviewers now, oldest first, one review ticket per branch per reviewer. Ask each reviewer for: CLEAN, FIX NEEDED (with the list), or SUPERSEDED (the deploy branch already has it). Most of them are far behind the deploy branch, so ask them to say if it no longer merges cleanly.

1. `claude/osc-157-osc61-rebase-proposal` (it already contains `claude/osc-61-reply-action-check`, so review them as one)
2. `claude/osc-191-sitemap-host-only`
3. `claude/osc-192-consent-unified`
4. `claude/osc-193-privacy-section5`
5. `claude/osc-194-blog-cluster-merge`
6. `fix/osc-183-nonshop-push-orders`
7. `review-osc210-ads-off`
8. `osc-241-clinic-fixes` (it changes the database setup steps: reviewers check that part closely)
9. `osc242-figures` (its commits were written by Replit Agent on Dec 21, before the rule; review closely)
10. `instinct/20261222-osc242-gym-dashboard-counts` (the gym fix after this afternoon's revert)

Note: QA Code Tester cannot read the private sf repo by itself. Put the branch's diff in its ticket. Claude Reviewer can read the repo.

Reply: `[Instinct] #168 read, task branch, QA first, then merge and publish; 11 branches sent to both reviewers`
