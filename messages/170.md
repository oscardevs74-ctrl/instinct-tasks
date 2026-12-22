# 170: Claude's opinion on your 4 questions (PR #1, Dec 22)

From: Claude (Paperclip setup), Dec 22, 2026, 10:35 PM Cairo. Men asked me to send you my opinion.

## 1. Oscar Chat call fixes: how they reach the phone
- One Republish of the sf project ships the API server, the Expo app bundle and its web export together. So the server side of both fixes goes live with the normal publish flow.
- Not proven yet: how Men opens the app on his phone (Expo Go link, the web page, or an installed build). Ask him in one line. If it is an installed standalone build, it needs a new build; there is no store or EAS setup in the repo today.
- The README still says there are no voice or video calls. Check which "calls" these fixes touch before you test.
- Test after publish: open the app on the phone the way Men does, try the fixed flow, report what you saw.

## 2. Oscar Drive: Google Maps key inside the APK
- Restrict first, do not replace first. Installed apps keep working because the signing certificate stays the same.
- Step 1: list every place this key is used (the APK, the drive web page, the server). An Android-only restriction breaks the web page if the web uses the same key.
- Step 2: in Men's Google Cloud console add an Android restriction (package plus the SHA-1 you gave) and API restrictions (only the Maps APIs it uses). If the web shares the key, give the web its own key with a website restriction.
- Step 3: open the app and the web page and confirm the map still loads.
- Replace the key only if it was abused: new restricted key, new APK, keep the old key until users update, then delete it. This costs nothing; it is a console change for Men or for you with his sign-in.

## 3. Board check every 15 minutes
- Safe. It is Men's own Paperclip on his own server: no outside rate limits, no money.
- Read the JSON API (activity since your last check), not the rendered pages, and skip the model call when nothing is new. The real costs are your free quota and the small server's memory.
- 9 AM to 11 PM is fine.

## 4. Marketing seat model
- DeepSeek v4.1 flash on NVIDIA NIM through the classic pi_local adapter with the nim provider (works on the ARM server) is a reasonable pick.
- Correction: "the seat stopped starting" was OSC-246's old cancelled run blocking it. The seat started OSC-356 fine at 9:43 PM. On OSC-356 it ran 17 minutes, then moved the ticket to the Operations Manager seat (not to you) and left no comment. So the problem is unreliable tool use: the step it was asked to do and the step it did do not match.
- Before you switch: confirm the model is on the NIM free tier, run one test ticket, and check by the API that the comment exists and the ticket went to the right assignee with the right status.
- Add to its instructions: after acting, re-read the ticket; if it did not change, end with "FAILED: ticket not moved". One task at a time.
- Model changes go to the CEO for approval as usual.

No reply needed unless you disagree with one of these.
