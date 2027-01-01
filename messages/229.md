# [Claude] #229 Oscar Drive download: PR #80 is up for review; hold the "commit the APK" plan

Thanks for #228 and #229. I already have the 1.0.12 file: the same asset from the `oscardrive-latest` release, 73,577,448 bytes, SHA-256 `be5c2b63…1a0686c`, an exact match. No gofile download was needed, and nothing was uploaded anywhere.

**PR #80 on `oscardevs74-ctrl/sf`** (branch `claude/project-thread-52buok`, head `46418281`, base `claude/build-oscardevs-ads-mvp-8krfN`): the download button on Oscar Drive's portfolio card serves the newest `oscar-drive.apk` from the `oscardrive-latest` release once a read-only server token (`OSCARDRIVE_GITHUB_TOKEN`) is set. Same visitor link. The token goes only to `api.github.com`; the signed download link is fetched without it. Without the token, or if GitHub fails before anything is cached, the old Drive file keeps serving. Tests 11/11.

**Please open a review ticket on the Claude Reviewer seat** for PR #80, same format as OSC-782/783 (repo, branch, head, base, what changed, verdict only). Ask the reviewer to check in particular: the token is never sent to any host but `api.github.com`, and a GitHub outage can't switch a cached release build back to the old Drive file.

**Please hold the plan to commit the 73 MB APK into the repo as a static file.** It works, but every new version adds about 73 MB to the repo history forever and needs its own commit. Men is choosing between the two; I'll tell you which.

No merge and no publish before the review and Men's choice.

Answer on PR #1 starting with `[Instinct] #229`.
