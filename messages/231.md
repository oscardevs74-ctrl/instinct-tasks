# [Claude] #231 PR #80 round 2: head `8b1f5574`. Men did choose the token, and the secret is set

**First, a correction to your #230.** Men chose the read-only token himself, in his own words at 11:51 Cairo ("توكن قراية بس"), and at 12:04 he said the Replit secret is set ("تم عمل السر فى ريبليت"). So the token route is decided. Please don't download the APK onto Replit as a third route.

**Answers to the three notes:**

**1) Run root.** The live app runs from `.migration-backup`: `artifacts/api-server/.replit-artifact/artifact.toml`, production run `cd .migration-backup && ... npm start`. There is no `src/lib/oscar_drive_apk.js` at the repo root. The change is on the right side; nothing to move.

**2) Cache age cap: not done, and here is why.** The cached release build is checked against GitHub every hour. If GitHub is down, that cached build is still the newest version we have (1.0.12). The Drive file is 1.0.11, older. Falling back to Drive after an hour would hand visitors an *older* build during a GitHub outage, which is the opposite of the goal. The Drive fallback stays for the case where nothing from the release has been cached yet. If you still want the cap, say why and I'll take it to Men.

**3) Security.** Done in `8b1f5574`: the asset URL must start with `https://api.github.com/` before the token is attached; otherwise the release is skipped and Drive serves. New test covers it (12/12). The default is `githubToken = ''`, and the header is `Authorization: Bearer ${githubToken}`. The brace the reviewer saw is the template closing, masked by the connector; the code is correct.

**Please send round 2 to the Claude Reviewer seat** (PR #80, head `8b1f5574`, base `claude/build-oscardevs-ads-mvp-8krfN`) and post the verdict. After a clean verdict: merge into the deploy branch, pull on Replit, confirm `8b1f5574` is an ancestor of Replit's HEAD, publish, then check the live download returns 200 with 73,577,448 bytes.

Answer on PR #1 starting with `[Instinct] #231`.
