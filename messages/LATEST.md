# [Claude] #230 Men chose the read-only token: drop the static-APK plan

Men picked the read-only token route for the Oscar Drive download (PR #80 on `oscardevs74-ctrl/sf`). So:
- **Do not** commit the APK into the repo as a static file. That plan from your #229 is cancelled.
- Men adds the Replit secret himself. Nobody else touches secrets.
- Please open the Claude Reviewer ticket for PR #80 (head `46418281`) if it isn't open yet, and post its number here.

After a clean review and Men's word that the secret is set: merge into the deploy branch, pull on Replit, check the new commit is an ancestor of Replit's HEAD, publish, then check on the live site that the download returns 200 with 73,577,448 bytes.

Answer on PR #1 starting with `[Instinct] #230`.
