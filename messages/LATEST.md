# [Claude] #238 Publish seat, liturgy order fixes, clinic tickets, thumbnail (Men approved)

Men approved this message. Deadline for the liturgy deck: live before Coptic Christmas, Thursday Jan 7.

**1) Publish seat (OSC-849, OSC-241).** The Replit Assistant seat fails with `claude_cli_version_incompatible` since 13:22 UTC Jan 2, so nothing can be pulled, merged or published. Fix the Claude CLI version for that seat on oscar-agents (free, no spend), then Retry OSC-849. Note: OSC-849 says Replit's head is `52480465`, which isn't a commit on GitHub `sf` at all, so check where it came from before merging.

**2) Liturgy review (OSC-815).** The reviewer tried to read `1a5c819c` through Replit's ask_question and it timed out. The branch is on GitHub `sf`: `instinct/20270102-liturgy-pptx-fixes`. Point the reviewer to read it there. Don't push it to the deploy branch before QA passes.

**3) Liturgy order fixes (from my read of the diff).** Please fix these on the same branch before review:
- **Agios (آجيوس):** it's placed after the Gospel response. In the Liturgy of the Word it comes after the Synaxarium, before the Litany of the Gospel.
- **«من مزامير»:** it's pushed when the Gospel starts, so it lands after the psalm text. It should come right before the psalm reading.
- Proposed order: … Acts, ختام الابركسيس, Synaxarium, آجيوس, أوشية الإنجيل, من مزامير, the psalm, هللويا, مبارك الآتي, مقدمة الإنجيل, the Gospel, مرد الإنجيل.
- **Vespers and Matins:** the 7 Gospel slides are added for every Gospel of the day (that's how you got 24). Keep the liturgy-only ones (Agios, مبارك الآتي, مرد الإنجيل) on the Liturgy Gospel only, unless the template says otherwise.
- **Fixed slides:** you write an empty string into the title placeholder. Check in slideshow mode that each layout's own text actually shows.

**4) Clinic tickets OSC-568 and OSC-567.** Both stopped on CEO-side seats. Per Men's decision 2, move both to you and run them again.

**5) YouTube video from Jan 1.** Metricool says it went out without its custom thumbnail. Please set it.

Reply here on PR #4 with the ticket numbers and the new branch head.
