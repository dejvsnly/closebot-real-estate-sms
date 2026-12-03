# Real Estate SMS AI Bot: Can It Answer at 2 AM, Qualify the Lead, and Book the Showing? (CloseBot Plans, Real Monthly Cost, and Where It Stops)

CloseBot will run that 2 AM conversation, but it runs it through your CRM rather than through the portal. It is a conversational AI agent builder with native HubSpot and HighLevel integrations, and its agent tools book, cancel and reschedule appointments directly on those calendars. The free plan includes 100 messages a month, messages past that cost $0.08 each, paid plans come with a 7-day trial, and CloseBot does not give refunds.

The line item most buyers miss sits outside the subscription: CloseBot does not pay for the language model. You connect your own OpenAI or Anthropic API key and settle that bill with the provider separately.

What follows is what each plan includes, what a realistic month costs once message overages and tokens are counted, the compliance questions CloseBot's public pages leave open, and the cases where a real-estate-only texting tool is the smarter purchase.

> **Short version:** a solo agent should build one agent on the free plan, watch where the 100-message cap bites, then move to a Business plan. An agency selling done-for-you AI follow-up wants the Agency plan for the white-label client portal and re-billable message costs.
> 👉 [See all CloseBot plans and current pricing](https://closebot.com/plans?fpr=li87)

## CloseBot plans compared

| Plan | Who it fits | What it costs | What you get | Start |
| --- | --- | --- | --- | --- |
| **Free** | One agent, low volume, or a test build | $0 for 100 messages a month, then $0.08 per message | Build your own agent, no fee, no commitment | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own agents | Message cost built into the plan price; wallet-based overage protection past the limit | Allowances advertised up to 100k AI replies, unlimited training uploads | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies reselling AI follow-up to clients | Flat per-message rate you mark up and re-bill | White-label client portal, 1 user included, $5 per extra user, re-bill all costs | [See Agency pricing](https://closebot.com/plans?fpr=li87) |

CloseBot does not put a single flat monthly figure on the Business tier in public. The plans page spells out the mechanics (message costs included, overage through a wallet, allowances up to 100k AI replies) and the plan selector quotes the number that applies to the tier you pick. Get that figure before you enter a card, because there is no refund if you pick wrong.

Two more pricing details worth knowing before checkout. Agency accounts are billed a flat per-message rate that they pass through to clients with their own markup; the plans page currently shows $0.012 per message while the help docs cite $0.006, so confirm which rate your account sits on. And knowledge library storage is billed on the text size of what you upload, at roughly 1MB per 1,000 pages of text.

## What the bot does with a real estate lead

CloseBot's agents are built on job flows: a drag-and-drop canvas where True/False and Switch actions route a conversation down one path or another based on contact fields, or let the AI choose the path from what has been said so far. Objectives collect details with a confidence threshold and a maximum number of attempts, flow variables carry values between steps, and follow-ups reopen quiet leads on a schedule. That is the machinery behind a qualification sequence that asks about timeline, financing and price range without repeating itself.

The knowledge library is where your listings, FAQ and neighborhood notes live. You upload documents, scrape web pages, or let Smart FAQ catch questions the library cannot answer, tell the lead it will find out, and turn your reply into a new knowledge document.

Agent tools are what turn a chat into a booked appointment. On HighLevel and HubSpot the agent checks availability, books, cancels and reschedules on the calendar, updates contact fields, applies tags and list memberships, and sends email when a contact asks for it. Extra tools measure distances, send Street View images and pull US property details, and custom webhooks connect anything else you run.

Human oversight is the piece to test before you trust it. Independent feature reviews rate CloseBot's oversight and guardrail tooling as partial rather than complete, so walk through a live handoff yourself: what the agent says, what the thread looks like when you take over, and whether the lead notices the switch.

## The monthly bill is three bills

CloseBot meters conversations in a way that catches people out. One message equals one segment, unless the flow uses the Agent Node with its extended tooling and instruction size, in which case you are billed token costs instead and a single message can consume more than one segment.

Run the arithmetic on the free tier: 500 messages in a month means 100 included plus 400 at $0.08, or $32. That is before your OpenAI or Anthropic charges, which depend on the model you point the agent at and how long your instructions and knowledge context are. High-volume agencies get a cleaner deal because message costs are bundled into the plan and overage runs through a wallet you top up.

For a working estimate, add three numbers: the plan price, the message overage you expect in your busiest month (spring listings, a new development launch), and your model provider's bill for the same period. Ask CloseBot support what a typical 1,000-conversation month costs on the tier you are considering, including tokens, before you commit.

## Speed claims: 8 seconds, 90 seconds, 5 minutes

Vendors in this category quote wildly different response times, and the numbers are not interchangeable.

Athena Text's real estate page says its agents reply in under 8 seconds and cites a 5-minute window in which buyer leads are 21x more likely to convert. Verse's real estate page, dated 2024, promises a reply within 90 seconds and contrasts that with an average agent's three-hour response time. Lofty recommends a first touch within 5 minutes of an inbound lead, a follow-up at 24 hours, then an email-led pause of at least 7 days, and states that text-first follow-up gets 4x the response rate of email on hot leads.

Three vendors, three definitions, no shared benchmark. The question that actually matters for your business is narrower: when a form fills at 11:40 on a Saturday night, does your setup send something before the lead opens the next portal tab? If the answer depends on a human approving a draft, you have an autoresponder with extra steps.

## Compliance questions CloseBot's pages don't answer

Real estate SMS requires explicit written consent under the TCPA, and Lofty's compliance page puts it bluntly: no exceptions. Consent capture on every lead form, automatic STOP keyword handling, unsubscribe logging and quiet-hours enforcement are the four controls to confirm in writing.

CloseBot's plans page and plan documentation cover message metering, knowledge storage, integrations and re-billing. They do not spell out consent capture, STOP/HELP handling, quiet hours or DNC scrubbing. That does not mean the platform cannot support them; it means you should not assume. Put the question to support in writing and keep the answer: which TCPA controls ship with the platform, which ones you have to build into your opt-in flow, and how opt-outs are logged.

## What users actually report

G2 reviewers describe CloseBot's strength as handling real replies rather than firing off a first message and stopping. One agency owner credits the split between Personas and Job Flows for letting him build a qualification agent once and reuse the logic across hospitality, home improvement, retail and service clients. Others cite HIPAA compliance, an open API, current documentation and responsive live support.

The criticisms are worth as much as the praise. One reviewer warns that CloseBot is easy to overestimate when the pipeline, offer and follow-up logic behind it are sloppy, because the AI then scales that sloppiness faster. Another flags support efficiency during the V2 rollout and the retirement of V1 Classic support, which left some accounts scrambling to rebuild.

## Who should not buy CloseBot

Skip it if you do not run HubSpot or HighLevel and have no appetite for webhooks. The booking, tagging and contact-update tools act inside those CRMs; without one, you are buying an agent builder and a CRM project at the same time.

Skip it if you want a Zillow-native plug-in that a virtual assistant installs in an afternoon. CloseBot's native integrations are HubSpot and HighLevel, and portal leads reach the agent through your CRM or a webhook you configure.

Skip it if all you need is an instant first reply with your name on it. A basic autoresponder covers that for less money and less setup.

## FAQ

**Can CloseBot text Zillow leads?**
It can text leads that reach it. CloseBot connects natively to HubSpot and HighLevel, and custom webhooks connect other platforms, so the lead source has to land in your CRM or hit a webhook first. There is no native Zillow integration listed on CloseBot's pages.

**Can it book a showing on my calendar?**
Yes, on HighLevel and HubSpot calendars, including cancellations and reschedules. Google Calendar users need to route through one of those CRMs or a custom tool.

**Is it TCPA compliant?**
CloseBot's public pages do not document consent capture, STOP/HELP handling or quiet hours. Confirm those controls with support before your first send.

**How much does it cost per month?**
Free is $0 for 100 messages, then $0.08 each. Business bundles message costs into the plan price with wallet overage protection. Agency bills a flat per-message rate you re-bill. Add your own OpenAI or Anthropic token costs on top of any tier.

**Is there a trial or refund?**
A 7-day trial on any paid plan, plus a permanently free tier. No refunds.

**Do I have to change CRMs?**
Only if you are not already on HubSpot or HighLevel. Those two get native integrations; everything else goes through custom tools and webhooks.

**Is it built specifically for real estate?**
No. CloseBot is a general conversational AI builder, and reviewers run it across hospitality, home improvement, retail and services as well as property. The real estate behavior comes from the job flows, knowledge library and tools you configure.

## Picking your plan

One agent, under 100 conversations a month, testing whether AI can hold a qualification conversation without embarrassing you: stay on the free plan and read the transcripts. 👉 [Build your first agent free](https://app.closebot.com/a?fpr=li87)

A solo agent or a two-to-five person team already on HighLevel or HubSpot, fielding portal and website leads through evenings and weekends: Business, with the message allowance sized to your busiest month rather than your average one. 👉 [Compare CloseBot plans side by side](https://closebot.com/plans?fpr=li87)

An agency delivering AI follow-up as a service, needing client portals, white-label branding and re-billable message costs: Agency, at $5 per additional user beyond the one included.

Two things to settle before you pay: the exact Business monthly figure for the allowance you need, and a written answer on TCPA consent capture and quiet hours. Everything else on this page you can verify from a trial transcript.
