# Automated Lead Follow Up AI: How Fast to Reply, How Many Touches, and When to Stop (With a CloseBot Plan Comparison)

When researchers behind a Harvard Business Review study audited 2,241 US companies, only 37% answered a web lead within an hour, and 23% never answered at all. The same article cites a study of 1.25 million leads: firms that made contact within an hour were nearly seven times as likely to qualify a lead as firms that waited one more hour, and more than 60 times as likely as firms that waited 24 hours or more.

Speed is the cheapest advantage in lead follow-up and the one most teams lose to manual work. This guide covers the full loop: what to automate, the cadence and message types that hold up, the stop rules that decide whether your sequence feels helpful or pushy, the compliance lines you cannot cross, and when buying a tool like CloseBot beats building the workflow yourself.

> **Quick verdict.** Most small teams should start CloseBot on the free plan (100 AI replies a month, free for as long as you stay under the cap). Move to Business at **$97/month month-to-month or $81/month billed yearly** once real traffic passes that ceiling. Agency at $397/month only pays off if you resell AI setters to clients and want the white-label portal and message re-billing. 👉 [Compare all CloseBot plans and current prices](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

CloseBot sells three plans: Free, Business and Agency. The differences that matter are the reply allowance, whether message costs sit inside the subscription, and whether you can re-bill usage to your own clients.

| Plan | What you're paying for | Price | Billing | Buy |
| --- | --- | --- | --- | --- |
| Free | 100 AI message replies a month; $0.08 per message beyond that | $0 | Monthly; free while under the cap | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Message costs included inside the plan limit, wallet-based overage protection if you exceed it | $97/mo monthly; $81/mo billed yearly | Monthly or yearly; 7-day trial | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Unlimited agents, white-label client portal, re-billing at your own markup, $0.012 per message | $397/mo | Monthly; 7-day agency trial | [Start the agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Three costs sit outside that table and change the real monthly number:

- **Your own model keys.** CloseBot V2 requires you to bring an OpenAI or Anthropic API key. Token costs are billed by the model provider, not by CloseBot, and they scale with how much conversation each lead generates.
- **Moving prices.** CloseBot's plans and message rates changed more than once in 2026, and its own pages have quoted different entry prices for Business. Check the number at checkout rather than trusting a screenshot from six months ago.
- **No refunds** except where the law requires one, which makes the free plan and the 7-day trial the sensible way to test the builder before committing.

One scope note: CloseBot describes itself around text-based channels. It replies to new inbound leads, qualifies them, follows up and books calls, with native HubSpot and HighLevel integrations. If your follow-up depends on AI voice calls, that's a different category of tool.

## What an automated follow-up system is actually made of

Nine steps, in this order: a trigger fires when a lead arrives, the lead is saved to the CRM before anything else happens, the record is enriched with context the reply can use, a language model drafts the message, a human approves it at first, it sends, a schedule queues the next touch, stop rules run before each send, and every action gets logged.

Most of the work sits in steps four, five and eight: the drafting prompt, the approval habit, and the stop logic. Buying a tool doesn't remove those three; it just hosts them.

The trigger layer deserves its own decision. A demo request or a pricing-page visit should start a fast sequence with a call attempt. A newsletter signup should start a slower email series. Treating every form fill the same is how teams end up with a sequence that's too aggressive for one segment and too slow for another.

## Cadence: two schedules that hold up

There is no proven best number of touches. The honest answer is to pick a sane default, then test timing against your own audience. Two defaults are worth copying depending on your channel mix.

**Email and SMS, four touches over seven days:**

| Touch | Timing | Channel |
| --- | --- | --- |
| 1 | Within 2 minutes | SMS and email |
| 2 | Next day | SMS |
| 3 | Day 3 | Email with a different angle |
| 4 | Day 7 | SMS: "Should I close your request?" |

**WhatsApp and phone, four touches over seven days:** a short friendly reminder in the first hours of day 1, something of value on day 2 (catalogue, comparison, testimonial, or the answer to your industry's most common objection), a brief AI courtesy call on day 4 if messages went unanswered, and a polite close-the-loop message on day 7. Leads who still don't reply move to a reactivation campaign with a new reason to get in touch.

For mid- and high-ticket sales, one vendor suggests 5 to 8 touches across 10 to 14 days as a starting reference. Treat that as a vendor's default, not a benchmark: it comes from a product page, not from independent research. The same applies to the widely repeated claim that most deals close between the fifth and twelfth follow-up. Nobody has published the underlying dataset.

Two rules survive regardless of schedule. Space the touches so the sequence doesn't read as spam, and switch channels when one goes silent. A reminder that repeats the first message adds nothing; a reminder that adds a new reason to reply does.

## Three messages, three jobs

Every sequence needs exactly three kinds of message, and each one should do a single thing.

**Initial.** Confirms what the lead asked for and offers one next step. "Hi Anna, thanks for requesting a demo. I can walk you through it on Thursday at 10:00 or Friday at 14:00. Which works better?"

**Reminder.** Adds something new rather than restating the first message: a relevant case, a different time slot, a direct answer to the objection that usually comes up in your category.

**Breakup.** Closes the loop politely and leaves the door open. "Hi Anna, I haven't heard back, so I'll stop following up for now. If the timing changes, just reply to this email."

Three details make all of them work: open with the reason ("Following up on your demo request from Tuesday"), give one clear next step, and close with an easy exit ("If now isn't a good time, just let me know").

## What the AI should write, and what it must never write

A prompt you can lift almost verbatim: under 60 words, friendly plain language, no exclamation marks, the first name used once, one short phrase referring to what the lead asked about, a booking link, and a hard block on quoting prices, promising availability, or giving advice. Complaints, emergencies and non-sales enquiries set `needs_human` to true with an empty reply.

The output should be structured, not prose: `{"reply": "...", "channel": "sms" or "email", "needs_human": true or false, "reason": "..."}`.

Then validate in code before anything sends. Is it valid JSON? Is it over the word limit? Does it contain the booking link? Does it hit any banned phrase, such as a currency symbol or the word "available"? Any failed check routes the draft to a human instead of the lead. That validation layer is the part most guides skip, and it is the part that keeps a hallucinated discount out of a customer's inbox.

Rollout matters as much as the prompt. For the first week or two, approve every draft by hand and record how often you edit it and why. When a message type stops getting edited, switch that type to auto-send and leave the rest on review. Complaints and anything unusual keep human review permanently.

## Stop rules decide the experience

Check stop conditions immediately before every send, not once at the start of the sequence. Four conditions end it: the lead replied, the lead booked an appointment, the lead opted out, or someone marked the record as a customer, spam or not a fit in the CRM. A lead who booked an hour ago should never receive a "still interested?" text.

Not every reply should end the sequence. An out-of-office autoresponder should delay the next touch, not kill it. "Not now" belongs in a slower, longer sequence rather than the closed pile. Only a real reply, a booking, or an opt-out earns a full stop.

The four failure modes that show up again and again: messages sent after a lead already booked, replies that promise something the business can't deliver, texts sent without consent, and duplicate contacts getting two sequences at once. Duplicate matching on email and phone at the CRM step prevents the last one cheaply.

## The compliance lines that are not negotiable

**US calls.** The TCPA requires prior consent for calls using an artificial or prerecorded voice, and in February 2024 the FCC ruled that AI-generated voices count as artificial. An AI voice agent calling a lead without consent is a robocall in the legal sense.

**US email.** CAN-SPAM requires a working opt-out in every marketing email, honoured within 10 business days.

**EU and UK.** GDPR requires a lawful basis for contacting a lead and respect for their data rights, deletion included.

**Sending-side guardrails.** Only contact people who agreed to be contacted, such as through a form that says so. Hold SMS to reasonable local hours and send in the morning. Respect your SMS and email providers' rate limits and cap messages per lead per day. Honour STOP on every text and an unsubscribe link on every email.

## Build it yourself, or buy it?

A published n8n template shows the self-build route in concrete terms. It searches Gmail's personal category for replies to your intro email subject, matches each reply to a lead by email ID, and flips "Reminder 1 needed?" to No. It then pulls every row where that column isn't No and the intro email date is older than five days, has Gemini draft a short friendly reminder, finds the original thread in the sent folder, and replies inside that thread so the context survives. Finally it writes back to Google Sheets: status "Reminder 1 Drafted", reminder date logged.

That template needs a Gmail account, a Google Sheet with the right columns (name, email, company, message, location, status, intro date, reminder flags) and a Gemini API key. Out of the box it handles the first reminder only, and it covers email only. SMS, WhatsApp and calls each need another integration, another consent check and another stop rule.

Self-build is the right call when your sequence logic is unusual, when you already have engineering time, and when email is genuinely the only channel you use. It stops being cheap the moment you add a second channel or need per-message validation, because you now maintain a system that sends messages to customers.

Buying is the right call when you want the drafting, the approval flow, the scheduling and the stop logic to already exist, and when the product connects natively to the CRM you actually run on. CloseBot's fit is inbound: new leads arrive, an AI agent replies by text, qualifies, follows up and books. Reviewers on G2 consistently single out reply speed, the HighLevel integration, the debugging panel for testing flows before deployment, and the ability to run one bot across multiple subaccounts. One reviewer reported a 4% booking rate on leads that hadn't responded in months. The recurring criticism is a learning curve on the builder, and at least one public review calls the feature set a moving target.

Where CloseBot is the wrong purchase: you need AI voice calls, you need cold outbound email at volume, or you want a refund window to fall back on. It also isn't the cheapest way to send plain email sequences. Dedicated cold email tools handle high-volume outbound with reply-based stopping and deliverability controls; WhatsApp-first and voice-first tools handle markets where nobody reads email; call-centre AI handles inbound and missed-call coverage. Those are different jobs.

## Which setup fits your situation

- **Inbound leads on HighLevel or HubSpot that need an instant text reply and a booked call:** CloseBot, starting on the free plan and moving to Business once you pass 100 replies a month.
- **Cold outbound email at volume:** a dedicated cold email platform, with follow-ups that stop on reply.
- **WhatsApp-first or AI-voice-first follow-up:** a multichannel or voice agent built for those channels.
- **Unusual logic, in-house engineering, email only:** the n8n route, budgeted as a maintenance project rather than a one-off build.

Before you pay CloseBot, confirm two things on the plans page: the current Business price, since it has been quoted differently across CloseBot's own pages in 2026, and your model API costs, since V2 runs on your own OpenAI or Anthropic key and those tokens are billed separately. The free plan answers both questions for the price of setup time.

👉 [Check the current CloseBot plans and start on the free tier](https://closebot.com/plans?fpr=li87)
