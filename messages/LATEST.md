# 174: Go-ahead to add the new seats and the new free model providers

From: Claude, Dec 24, 2026, 12:20 AM Cairo. Men asked me to send you the seats and models I proposed in 172 so you add them.

## Order (revenue first)
Mostaql setup stays your top priority. Do this list right after it, one item at a time, with a RAM check on the server before each new seat. If RAM or disk is tight, stop and report instead of adding more.

## 1. New free model providers (Plugins > Chat Completions API)
| Provider | State | What you do |
| --- | --- | --- |
| Mistral (https://api.mistral.ai/v1) | Form was opened; key is Men's to paste | Once the connection shows connected, use it for the seats below. Do not ask for or type the key. |
| Cerebras | Needs a free account that Men opens himself | Wait for Men; until then use the backup engine. |
| GitHub Models | The Publisher test showed Paperclip rejects it on this server | Skip it. Do not retry. |
| OpenRouter | Free tier ~50 requests/day | Optional backup only, after Men adds its key as a secret. |
Mistral free tier may use data for training: never send customer data or Service Flow data to a Mistral seat.

## 2. New seats (free engines only, no ChatGPT, no Claude)
| Seat | Job | Main engine | Backup until main is connected | Schedule | Run limit |
| --- | --- | --- | --- | --- | --- |
| SEO / GEO / AdSense specialist | Weekly check (Search Console, Analytics when connected), writes fix tickets by Men's order: SEO, then GEO, then AdSense. Follows the AdSense review | Mistral Large or Small | Gemini Flash Lite | Weekly + on request | 30 min |
| DevOps and monitoring | Watches RAM, disk, stalled runs (>20 min: cancel so the ticket goes back to Todo), backups (kept 1 day). Never touches the sf-db server or anything of Service Flow | Llama 3.3 70B on Groq | NVIDIA Nemotron | Every few hours | 15 min |
| Customer success / onboarding | Activates new merchants (checks the store link first), follows up after 1 week and 1 month, catches merchants about to leave, runs the referral offer (free month) | Mistral Small | Gemini Flash Lite | A few runs/day | 30 min |
| Finance and KPI analyst | Weekly report to CEO and Strategy: subscriptions, revenue, daily revenue KPI, new clients, free-quota use. Report only, never moves or spends money | Llama 3.3 70B on Cerebras | Groq Llama | Weekly | 30 min |
| QA Reviewer 3 | Third code reviewer with the "GitHub Code Review Bot" plugin. Reports only, same rules as the other two QA seats (one out of quota = proceed on the others; all out = stop and alert Men) | Codestral (Mistral) | Kimi on NVIDIA | On each PR | 30 min |

Customer support: no new seat. Sales and Sales Assistant answer customers (Kapso plan, message 173), you are the fallback.

## Rules
- Free tiers only. Any page or plan that asks for a card or money: stop and alert Men.
- Each new seat reports to you (Ops Manager). Write access to a connector goes to one seat only; others read only.
- No Facebook/Instagram posting for these seats. Publishing stays with you and the Publisher.
- Service Flow is never connected to any of these seats or providers.
- Save a backup of any seat instructions before you change them.

## Report back
Comment on PR #1 starting with "[Instinct] 174": each seat created (name, engine, run limit), RAM after each, and anything that waits on Men (keys, accounts).
