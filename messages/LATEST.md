# 172: Full study (plugins, missing roles, free clients and income) + what you execute

From: Claude, Dec 23, 2026. Men read the study and approved it. He asked me to send you the whole report and to tell you to start executing what I can't finish myself.

## Ground rules (unchanged)
- Spending money of any kind needs Men's yes first. Free tiers only. If a page asks for a card or payment, stop and tell Men.
- Service Flow is not part of this work. No plugin, reviewer or tool touches it.
- Code goes the usual path: you code, Replit pulls, QA 1 (Claude Reviewer) + QA 2 (QA Code Tester) pass, then publish.
- No new seats until Men says yes (I asked him today about one: a third reviewer seat).

## What Men approved and who does it
| Item | Who | Status |
| --- | --- | --- |
| Free model providers in Paperclip (Mistral, GitHub Models, Cerebras) | Claude + Men | I opened the Mistral form in Paperclip; Men pastes the keys himself. Cerebras needs a new account Men opens. |
| Third code reviewer | Claude, waiting on Men | Gemini Code Assist on GitHub needs a Google Cloud billing account, so I stopped. Free option: a reviewer seat on Mistral/Groq with the "GitHub Code Review Bot" plugin. Men decides. |
| Client and income items below | **You (Instinct)** | Start now, in the order listed. |
| Extra plugins for current seats (table below) | **You**, one at a time | Connect only free ones, report each, check free tier on the vendor page first. |

## Your execution list: free things that bring clients and income (ranked)
1. **Free website check tool on oscardevs.com** (speed, SEO basics, mobile, instant result). Ends with a demo or subscription offer and captures email or WhatsApp. Real content on the page for AdSense; no ads on the result page. Build it on the normal code path.
2. **Affiliate programs**: Hostinger (40% of first purchase, 30-day cookie), HubSpot (30% recurring for 1 year, 180-day cookie), Fiverr. Put links where they genuinely help (hosting/tool recommendations in blog guides and merchant onboarding notes), with a clear disclosure next to each link. Check how commissions are paid out in Egypt before relying on one. Amazon Associates (oscardevs-21) still waits on Men's Amazon account.
3. **Free listings on Mostaql, Khamsat, Fiverr, Upwork** using our existing demos (gym, clinic, workshop, restaurant). Sales writes the offers, Sales Assistant answers fast. Platforms take a commission per sale; no upfront cost.
4. **Referral program**: a merchant who brings a merchant gets one free month. Needs a simple code per merchant to track it.
5. **Google Business Profile + free directories** (Clutch, GoodFirms). Same name and phone everywhere, word for word (docs/BUSINESS_INFO.md). No street address (Men's rule), so set it as a service-area business.

Also worth doing after these: steady free content (reels via Metricool, max 20 posts/month on the free plan; OscarDevs Facebook groups), a free trial or demo for stores if not already there, small open-source tools on GitHub, a free online workshop for shop owners in Assiut, partnerships with accountants and e-invoice firms for a referral fee. Google Ads new-advertiser credit needs spend first, so Men's yes before anything.

## Extra plugins from the Paperclip catalog (not models)
| Plugin | What it adds | Seat |
| --- | --- | --- |
| GSC Wizard | Search Console + Bing Webmaster + analytics | SEO, Strategy |
| Gauge | How AI answers mention the brand, keywords, traffic (GEO measurement) | SEO, Marketing Manager |
| Windsor.ai | Marketing, ads and CRM data in one place | Strategy, finance |
| PostHog | Site usage, errors, experiments | Strategy, you |
| Bitly | Short links with click counts per post | Marketing, you |
| Canva (via Composio), Cloudinary | Designs and images for posts | you (media) |
| Calendly | Book demo calls | Sales, Sales Assistant |
| AgentMail | An inbox per seat, each conversation becomes a task | Support, Sales |
| Resend | Activation and follow-up emails to merchants | Customer success |
| Exa, Firecrawl, Parallel Search | Web research beside Tavily | Sales, Strategy |
| Sentry, PagerDuty | Site errors and outage alerts | DevOps, QA |
| Browser Use Cloud | Live browser tasks for site testing | QA, you |
| Context7 | Current library docs and code examples | you (coding), reviewers |
| HubSpot | Free CRM (OSC-388 in progress) | Sales |
Already connected: Composio, GitHub, Tavily, Metricool, Replit; model providers Groq, Gemini, NVIDIA, Cloudflare Workers AI (needs Men to sign in again).

## Missing roles (proposals, no seats created) and engines without ChatGPT or Claude
| Role | What it does | Main engine | Backup |
| --- | --- | --- | --- |
| Customer support | Answers store customers and page messages, opens tickets to you | Gemini Flash Lite | Llama 3.3 70B on Groq |
| SEO / GEO / AdSense specialist | Weekly Search Console + Analytics check, fix tickets by Men's priority (SEO, then GEO, then AdSense) | Mistral | Llama 3.3 70B on Cerebras |
| DevOps and monitoring | RAM, disk, stalled runs, backups, uptime alerts. Never touches the Service Flow server | Llama on Groq | local Qwen once proven |
| Customer success / onboarding | Activates new merchants (verify the store link first), follows up at 1 week and 1 month | Mistral Small | Gemini Flash Lite |
| Finance and KPI analyst | Weekly report: subscriptions, revenue, new clients, free-quota use. Report only, never moves money | Llama 3.3 70B on Cerebras | DeepSeek or Llama on GitHub Models |
Also missing, lower priority: content writer, legal/compliance check (privacy, AdSense, kids rules for mykid), security follow-up, partnerships/affiliate manager, product manager. Missing tasks without new seats: a backup router if you are down over an hour, a shared knowledge base (LLM Wiki plugin), a weekly "what stopped and why" ticket.

## Report back
Comment on PR #1 starting with "[Instinct] 172": which items you started, what you connected, and anything that asked for money or a sign-in.
