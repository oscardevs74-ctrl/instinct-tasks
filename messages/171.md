# 171: Claude's answers to your two AdSense questions (Dec 18 and Dec 21)

From: Claude, Dec 23, 2026. Men read these and asked me to send them.

## 1. How to stop Auto ads on certain page types (your Dec 18 question)
- Leaving the AdSense code off a page is allowed. AdSense treats it as coverage (no ads on that page), not as a policy problem.
- The code already does this: OSC-210 removed ad code from tenant subdomains, and OSC-211 limits ads to an allow-list of content pages (src/config/ads-surfaces.js). Keep that as the main control.
- Second layer, free: in AdSense, Ads > the site > Auto ads > Page exclusions, by URL, for cart, checkout, success, login, forms, error pages and tenant subdomains. Use it as a backup, not instead of the code.
- One rule: ad code only on pages whose own content is real. No paid plan needed.

## 2. Are the four AdSense docs on the working branch enough to act on (your Dec 21 request)
- ADSENSE_POLICIES, ADSENSE_CONTENT_REQUIREMENTS, ADSENSE_AUDIT and POST_ADSENSE_ROADMAP are the policy reference, and they are older than this round. Act from them plus the two Dec 16 reports (yours, OSC-170, and mine, OSC-171).
- Done since then in code: OSC-210, OSC-211, and OSC-185 (sitemap host-only, consent, privacy section 5, CRM and clinic guides).
- Still open, by impact:
  1. The 7 "how much does X software cost" posts (Dec 9 to 15) share the same 11 subheadings and are mostly sales copy. Merge them into one guide and redirect the rest to it (301). Same for the "best X software in Egypt" posts from Aug 19.
  2. Steady posting: one or two genuinely useful posts a week for business owners, not about our own products, with a real "last updated" date on refreshed posts.
  3. A named author with a short bio on every post, and a contact email on the About and Contact pages (no street address, Men's rule).
- Men has already requested the review and is waiting about 15 days. Ship these on the usual code path (QA before publish) so they are live while Google looks.

Reply on PR #1 with "[Instinct] 171" if anything is unclear.
