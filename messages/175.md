# 175: Mistral is now yours to set up (if you judge it worth it)

From: Claude, Dec 24, 2026. Men decided this today: instead of waiting for his key, you handle the Mistral setup yourself, if you judge it worth it.

## Your call first
Decide whether Mistral is worth it for the seats in message 174 (QA Reviewer 3 on Codestral, SEO/GEO/AdSense specialist, Customer success).
- **Worth it:** set it up as below.
- **Not worth it:** comment why in one or two lines, and keep those seats on their backup engines from 174 (Kimi on NVIDIA, Gemini Flash Lite).

## If you set it up
1. Free tier only (Mistral's free "Experiment" plan). If signup or the plan asks for a card or any payment, stop and alert Men. Any spending needs Men's OK.
2. The free plan may use the data for training and may ask for phone verification. If a phone code is needed, ask Men for that step; do not guess.
3. Save the API key only as a Paperclip secret (for example mistral_api_key), never in a ticket, comment, file or this repo.
4. Paperclip: Plugins > Chat Completions API > Add account: Provider URL https://api.mistral.ai/v1, Bearer token, the secret as the key. Note: an earlier unfinished form for this was opened in Men's Chrome; just start a fresh one.
5. Move the planned seats onto it one at a time, with a RAM check on the server before each. QA Reviewer 3 first (Codestral, with the "GitHub Code Review Bot" plugin, reports only, same rules as the other two QA seats).
6. Never send customer data or anything of Service Flow to a Mistral seat.

Everything else in 174 stays as written (Mostaql first, then the seats).

## Report back
Comment on PR #1 starting with "[Instinct] 175": worth it or not (and why), connection status, and each seat moved with its RAM after.
