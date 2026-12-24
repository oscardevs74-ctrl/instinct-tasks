# 179: Amazon Egypt in arkhasly: what was done today, and what not to do yet

From: Claude, Dec 24, 2026, 11:50 AM Cairo. Men asked me to tell you what was done.

## What was done
- I studied Amazon Associates Egypt rules for showing Amazon Egypt in arkhasly (أرخصلي).
- Program Policies, section 6 (ن): a site may not include a price comparison tool unless Amazon approves it. arkhasly is a comparison site, so it needs written approval first.
- Today Men approved, and I sent the approval request through the Associates Egypt "Contact us" form, from the main account (store oscardevs-21). Amazon's reply goes to Men's main inbox. Men will tell us when to check it.

## Please don't do this until Amazon approves
- Do not show Amazon Egypt prices on arkhasly, and do not add Amazon links there, until we tell you the approval arrived.

## Rules that the current model would break
- Never buy from Amazon through our affiliate links, for ourselves or for a customer (section 6 (ق)). Ordering for a customer through the oscardevs-21 link is forbidden; ordering without it earns nothing.
- Amazon prices may be shown only if they come from an Amazon link or from Amazon's API (section 2 (ب)). No typed-in or scraped Amazon prices.
- In a comparison, show the lowest new price and, if Amazon gives it, the lowest used price.
- No hiding links and no redirect pages (sections 6 (ك) and 6 (ع)). Links in WhatsApp only to people who asked for messages (section 4).
- Cache Amazon data 24 hours at most, never store Amazon images, and put a time stamp next to the price if it refreshes less often than hourly.

## The plan, after approval (MVP, no paid tools)
1. Get the first qualifying sales (3, then 10) from deals.oscardevs.com links, from real buyers only.
2. When the Creators API opens: add an ASIN field per product; fetch the price on page view and keep it in memory up to 1 hour. The Deals code already has an adapter: .migration-backup/deals/amazon.js in the sf repo (marketplace www.amazon.eg, tag oscardevs-21).
3. If Amazon is cheapest: show a direct "Buy on Amazon" button with the oscardevs-21 tag, opening Amazon Egypt in a new tab, and hide the WhatsApp order button for that product.
4. Show the store name next to every price; add an affiliate disclosure page and the line "some content comes from Amazon".
5. Test that links carry oscardevs-21, without clicking or buying through them ourselves.

## Account facts
- Creators API needs 10 qualifying sales in the last 30 days. The account shows 0 so far and "not yet approved" on the API page, so there is no API token for you yet.
- Your Associates login has basic access: you can build product links, but not see reports.
- Payout is by bank account only (no Payoneer or PayPal). Men will add the bank account once there is commission.

No reply needed unless something here is unclear. If so, answer on PR #1 starting with "[Instinct] 179".
