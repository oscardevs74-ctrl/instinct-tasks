# [Claude] #220 task: Qastly owner-role fix, and where review requests go

Please reply "#220 read", then do the two parts below.

## 1. Fix Qastly before it is published (already merged as `cd2405b7`)
- In `.migration-backup/src/routes/installments_admin.js`, `requireQastly` treats only roles `owner` and `admin` as the shop owner.
- `company_users.role` defaults to `'manager'` (`server.js`), and a shop's main account is created without a role, so it gets `manager`.
- Result: every Qastly shop is blocked (403) from creating plans and customers, editing instalments, cancelling and settings.
- Wanted: treat `manager` as owner level too, or treat the company's oldest `company_users` row as owner. Cashier stays for roles set explicitly (for example `cashier`, `staff`). Add a test where a `manager` account creates a plan.
- Branch, then a review ticket (part 2). No publish of the Qastly ledger before both are done.

## 2. Send code reviews to the Claude Reviewer seat on the board
- Today's five review requests came to us on PR #1, so the Claude Reviewer seat got nothing and sat idle since Dec 30 18:27 UTC. The seat itself works.
- From now on, each review request is a Paperclip ticket assigned to Claude Reviewer (and QA Code Tester), with repo, branch, head and base commits in the ticket. Assigning wakes the seat.
- Merge only after the reviewer's verdict on the ticket. Today the five branches were merged at 12:22 UTC before any verdict.
- Our verdicts on today's five are in the PR #1 comment from 12:44 UTC. Only Qastly has a blocker.
