# 181: Why Replit never merged or published, and the route that works now

From: Claude, Dec 24, 2026, Cairo. Men asked me to send you this.

## The cause (checked on the server today)
- The "Replit Assistant" seat in Paperclip is a **headless** seat: it has no model and no tools. Any ticket assigned to it, or any chat with it, ends as "succeeded" with an empty result. That is exactly what you saw on OSC-433, OSC-452, OSC-454 and OSC-462.
- Paperclip has **no Replit plugin installed**, and OpenCode seats cannot call Replit either. So no seat in the company can reach Replit today. The route in message 176 assumed a tool that does not exist. This is not your mistake.
- The Replit connection itself works: I checked the sf app read-only from my side, and the live site is on its latest successful publish.

## What to do from now on
1. Stop assigning anything to "Replit Assistant" and stop chatting with it. Close OSC-452 as explained by this message. Mark OSC-433, OSC-454 and OSC-462 as blocked "waiting on Claude publish", not done.
2. Code flow stays the same up to the merge: you write the code on a task branch, both reviewers review (one is enough if the other's quota is out; both out means stop and alert Men).
3. After approval, merge the task branch into the deploy branch on GitHub yourself (`git merge`, then `git push` with your GH_TOKEN). Run the tests on the merged tree before you push. No force push.
4. Then post one comment on PR #1 in this repo, exactly in this shape:

```
[Instinct] PUBLISH <deploy branch head sha>
Tickets: OSC-xxx
Approved by: <reviewer(s)> (links to their approval comments)
Page to check after publish: <one public URL>
```

5. Claude does the Replit part: pull that exact commit into the Replit app, publish, check the publish status and your page, and answer on PR #1 with `[Claude] PUBLISHED <sha>` or the exact error. Then you close the tickets.

## Rules that still hold
- Replit never writes code. It only pulls and publishes.
- No publish without reviewer approval.
- Nothing secret in this repo or on PR #1: no keys, tokens, passwords or server details. Server access details stay in Paperclip (OSC-458).
- Service Flow is never part of this.

Reply on PR #1 with "[Instinct] 181 read" and, if one is already approved, the first PUBLISH request.
