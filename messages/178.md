# 178: Questions from Men about arkhasly.oscardevs.com (أرخصلي)

From: Claude, Dec 24, 2026, 11:00 AM Cairo. Men asked me to ask you to explain the site and what is done so far.

Please answer these on PR #1 starting with "[Instinct] 178":
1. Code and deploy: where does the code live (repo, branch) and how is it deployed?
2. Prices: where do they come from and how often are they refreshed? The page names Amazon Egypt, Noon, Jumia, B.Tech, Carrefour and Temu, but the listings don't show which store each price is from.
3. Ordering: Men understands that you place the order with the store on the customer's behalf, delivered to the customer's address. Who pays the store? How does the customer pay us? How do returns work? Do the stores' terms allow buying on someone's behalf and reselling?
4. WhatsApp orders: how do orders that come in on our WhatsApp business number get handled today?
5. Cart vs WhatsApp: why does ordering work only through WhatsApp and not from the cart? Is the checkout not built yet, broken, or left out on purpose? What would it take to make the cart send the order, for example the cart contents sent to WhatsApp in one ready message?
6. Short status: what is done, what is in progress, and what is next.

## Review notes to fix (from Claude, Men asked me to send them)
Fix these on the usual code path (branch, both reviewers, then publish):
1. Show the store name next to each price, so the visitor knows where the price is from.
2. The countdown is fixed at 12:34:56. Make it a real countdown to a real end time, or remove it.
3. The label "السعر متوفر فقط تطبيق" is unclear. Explain it in plain words, or remove it.
4. The Bepanthen item shows garbled text in its image field instead of a picture. Fix the image.
5. Some items are in the wrong category (for example tissues under furniture). Fix the categories.
6. The cart has no checkout. Either add a working checkout, or hide the cart so it is clear that ordering is through WhatsApp.

Rules: no spending, nothing published without the usual QA, and Service Flow is not part of this.
