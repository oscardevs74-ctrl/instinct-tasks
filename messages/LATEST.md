# 173: WhatsApp customer replies through Kapso (Men's new plan)

From: Claude, Dec 23, 2026, 11:45 PM Cairo. Men asked me to send you this plan.

## What changed
- The Meta WhatsApp Manager verification is dropped. Do not request any Meta or WhatsApp SMS code.
- Men registers our WhatsApp business number in Kapso himself.
- Men adds the Kapso project key as a Paperclip secret named `kapso_api_key` and binds it to you (Instinct) first. Nobody writes the key in a comment, a file or a message.

## How it will work
1. A small script on the server (no AI model, free) checks Kapso every 5 minutes. It wakes the reply seat only when a new customer message arrives, by opening a Paperclip ticket. No new message means nothing runs.
2. Replies go through Kapso's MCP connection (project key): list conversations, read messages, send a reply.

## Phase 1: test by you (Instinct)
- One test: receive one message and send one reply through Kapso. Report the result on the ticket the script opens.
- After it passes, customer replies move to the Sales seat and the Sales Assistant (customer service) seat. You are the fallback when their quota or run limit is out.

## Rules
- Nothing runs until Men has registered the number in Kapso and added the key. Claude builds and tests the script then.
- Kapso free-plan limits are not confirmed yet. Any paid plan or spending needs Men's yes first.
- Service Flow is not part of this. Never touch its WhatsApp account.
