# AI Appointment Setter for Roofing: Can It Beat a 42-Hour Callback Habit, What Does It Cost, and Which of the Three Routes Fits Your Crew? (CloseBot Plans Compared)

A roofing lead that waits a day for a callback is usually somebody else's inspection. Two vendor pages I read both cite 42 hours as the average first-response time across home services, and a test run by one AI answering company found 63 of 125 roofing companies let the phone ring out during business hours on ordinary, non-storm days.

CloseBot approaches the problem from the build-it-yourself side. It's a conversational agent platform where you write the qualification flow, the agent handles the text conversation, and the booking lands on your calendar. The free tier includes 100 messages a month at $0. Paid Business tiers start at a 500-message ceiling you can raise, and Agency tiers bill per message with white-label reselling. You supply your own OpenAI or Anthropic API key, so model token costs sit on top of the subscription.

What follows is the full plan structure, the questions a roofing setter has to ask before it books anything, a per-booked-inspection cost comparison against what you already pay for leads, and a straight answer on when a $697-a-month voice dialer is the better purchase.

> **Quick pick:** If someone on your team can spend an afternoon building a conversation flow, start on CloseBot's free plan, prove it books real inspections on your own leads, then move to a Business tier once you outrun 100 messages a month. If you want the phones dialed for you with zero setup work, CloseBot is the wrong product and a done-for-you voice service is the fit.
> 👉 [Start on the free plan and build your first roofing agent](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans: what each tier actually includes

CloseBot sells three tiers split by who does the work. A single business running its own agent sits on the Business plan. An agency building agents for roofing clients and reselling them sits on the Agency plan. Everything below that is a free tier meant for testing.

The billing unit is the message. That single detail matters more than any feature list, because voice services in this category charge by booked appointment while CloseBot charges for the conversation that produces the booking.

| Plan | Built for | Messages included | Price and overage | Start |
| --- | --- | --- | --- | --- |
| Free | Testing an agent, one-person shops | 100 per month | $0, then $0.08 per message over the cap | [Start free](https://app.closebot.com/a?fpr=li87) |
| Business | Roofing companies running their own agent | 500 per month on any paid tier, ceiling can be raised | Monthly fee set by the ceiling you pick, with bulk pricing as you go up; overage at 2x the per-message rate drawn from a wallet | [See the Business tiers](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies reselling agents to roofers | Billed per message | Per-message rate you re-bill to clients at your own markup; white-label client portal | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Details that change the real bill:

- **Your API key is your cost.** CloseBot V2 requires an OpenAI or Anthropic key that you pay for directly. CloseBot does not cover model tokens. A long, tool-heavy agent conversation can cost meaningfully more in tokens than in CloseBot message fees.
- **One message is one segment**, unless you use the Agent Node with many tools and unlimited instruction size, where token-based billing replaces segment billing.
- **Knowledge library storage bills on text size**, not file size. Roughly 1MB of text equals about 1,000 pages, so uploading a product catalogue and warranty PDFs costs very little.
- **Overage is the storm-season risk.** On Business tiers, going past your ceiling bills at twice the per-message rate from a prepaid wallet. On the free tier it's a flat $0.08 per message.
- **Native integrations are HubSpot and HighLevel**, which is where most of the SMS and chat traffic will actually run.
- **Agency adds white-labeling, re-billing of all costs, 50+ extra templates and 24/7 human support**; the plans page mentions a 7-day trial on that tier.
- **Agency per-message pricing is quoted inconsistently.** The help docs say $0.006 per message; the plans page says a flat $0.012 that agencies re-bill. If your margin depends on that number, confirm it in writing before you sign clients.

## What a roofing AI setter has to ask before it books anything

Booking an inspection is the easy half. The value sits in the answers that decide whether the visit justifies a truck roll, and any setter you evaluate should be measured against this list:

1. **Repair or full replacement.** A repair call gets a different slot length and a different crew than a replacement estimate.
2. **What the damage is.** Hail, wind, missing shingles, an active leak, or an aging roof nobody has looked at in 20 years.
3. **Is water coming in right now.** Active leaks jump the queue.
4. **Insurance status.** Has a claim been filed, has the adjuster been out, is the homeowner planning to file.
5. **Address, ownership, and who decides.** Renters and adult children calling for a parent change how the visit runs.
6. **Roof age and material**, plus when someone can be home. Asphalt shingle, metal, tile and flat roofs price differently, and access windows decide the route.

Objection handling is the second test. When a homeowner says they're just shopping around, the right answer explains that nobody can quote a fair number without seeing the roof, and offers two specific times. When they say a new roof sounds too expensive, the right answer does not discount and does not quote. It points out that plenty of these calls turn out to be repairs, and in storm cases that an inspection record helps the conversation with the insurer.

The third test is knowing when to stop. Questions about material comparisons or adjuster negotiation should hand off to a human with a callback time, not get improvised by a model.

CloseBot supports this kind of build directly. Personas and Job Flows let you construct a qualification path once and reuse the logic, the Knowledge Library holds your warranty terms and material specs, and the Agent Node handles tool calls into your CRM. Templates (15+ on Business, 50+ on Agency) give you a starting point rather than a finished roofing script. The building is on you, and that labor is the real cost of this route.

👉 [See how the plans line up by message ceiling](https://closebot.com/plans?fpr=li87)

## How much does speed actually buy you?

Enough that the gap between a 60-second reply and a next-morning callback decides who gets on the roof.

The numbers get quoted loosely, so here they are with their measures attached. Harvard Business Review's much-cited finding is that you are **100 times more likely to contact** a lead within five minutes than after 30 minutes. A separate Lead Response Management study, cited by another vendor, puts the gain at **21 times for qualifying** a lead on the same five-minute window. Contact and qualification are different outcomes, so don't blend them into one multiplier.

The baseline is ugly. Two vendor pages cite **42 hours** as the average home-services response time, and one of them ran its own test: 125 roofing companies called between October 21 and 23, 2026, during their business hours. A person answered 51. Sixty-three rang out. Ten went to voicemail. That was the lowest pickup rate of the three trades tested, and none of those days followed a storm.

Then consider what the lead costs and how many roofers got it. Angi and HomeAdvisor roofing leads are reported at roughly **$25 to $60 each** and go to three to five contractors at once, and Angi's own help center tells pros to call within 15 minutes. After a hailstorm, professional storm-chasing crews with 50 or more sales reps are often knocking doors in affected neighborhoods within two to six hours.

CloseBot's contribution here is a reply that lands in seconds and an agent that keeps working at 11pm, bounded by your message ceiling and the quality of your flow. What it doesn't do is place a phone call. If your market is one where homeowners answer unknown numbers and hang up on texts, that distinction decides the purchase for you.

## Three ways to buy this, and where CloseBot sits

| Route | Example | How you pay | Fits when |
| --- | --- | --- | --- |
| Voice outbound, done for you | HelloSetter | $697/mo for 20 booked appointments, up to $2,197/mo for 120 | Storm-season form volume, homeowners who pick up the phone |
| Text reactivation, done for you | Setterly | Per booked appointment, no setup fee, no retainer | Six to 18 months of unsold estimates sitting in a spreadsheet |
| Build your own | CloseBot, SuperCampaign | CloseBot: message fees plus your own API tokens. SuperCampaign: free plan plus Vapi and Twilio minutes at cost | You have someone to own the flow and want control over scripts |

**Voice outbound.** HelloSetter runs two separate packages on separate numbers. The AI Receptionist is $297 a month flat for up to 500 inbound calls, no outbound dialing. The AI Appointment Setter calls new leads within 60 seconds, retries up to 8 times on the Starter tier and 16 times on Growth and Scale, and only dials between 8am and 9pm in the lead's timezone. Pricing is $697 for 20 booked appointments, $1,297 for 50, $2,197 for 120, with custom plans above that. Month-to-month, no setup fee, starting with a 30-minute setup call and a live test call. iGreen's AutoCaller occupies the same category with a 60-second promise and a claim of training on 3 million sales calls, and publishes no pricing at all, which makes it hard to compare.

**Text reactivation.** Setterly sends two-way texts to unsold estimates, old storm lists and inspection requests that never booked, and charges per booked appointment with no retainer. Its own guidance is to start with unsold estimates from the last 6 to 18 months, since those homeowners already let a roofer onto the property. The published case data is UK, in pounds, and mostly outside roofing: a glass repair chain booked 673 appointments from 6,769 leads at a 64% reply rate. Treat that as evidence the channel works, not as a roofing benchmark.

**Build your own.** SuperCampaign is the closest structural cousin to CloseBot. It ships a free plan, connects Vapi and Twilio for telephony with minutes billed at cost, and runs workflows like SMS, a 60-second wait, an AI call, then a retry loop three times at 90-minute intervals. Its default call window closes at 10pm and the documentation tells you to change it to 9pm in the homeowner's timezone.

CloseBot sits in that third camp with a different center of gravity. Where SuperCampaign sells the workflow and the phone line, CloseBot sells the conversation layer: deeper agent logic, a knowledge library, Personas you can reuse across clients, and a white-label portal for agencies. Nothing in the plan structure I verified sells phone minutes. If outbound dialing is a hard requirement, CloseBot is a complement to a voice tool, not a replacement for one.

## What a booked inspection costs on each route

Lead costs depend on the channel, and mixing the two published figures produces a number that describes nothing.

- **Shared marketplaces (Angi, HomeAdvisor):** roughly **$25 to $60 per lead**, sold to three to five roofers simultaneously.
- **Google Local Services Ads:** one dataset puts roofing at about **$106.87 per lead**.

Divide your monthly lead spend by the inspections you actually run and you get the real number, which is routinely several times the per-lead cost. Add the setter fee on top and the arithmetic gets blunt:

- HelloSetter at $697 for 20 booked appointments is **$34.85 per booking**.
- At $1,297 for 50 it's **$25.94**.
- At $2,197 for 120 it's **$18.31**.

CloseBot prices differently, so run the message math on your own flow. Say a qualification conversation takes about a dozen messages to get from "hail last night" to a confirmed slot. The free tier's 100 messages cover roughly eight such conversations. Past that, at $0.08 per message, a dozen-message conversation costs about $0.96. If one in four of those conversations books an inspection, you're near **$3.84 per booking** in message fees, before API tokens and before the hours you spend building and tuning the flow.

That gap is the whole trade. A $697 voice plan buys bookings with no labor. A message-based build buys bookings with labor and a smaller invoice. If your time is worth $50 an hour and setup takes 10 hours, the "cheap" route costs more than the voice plan in month one unless you're running real volume through it. And on Business tiers, a storm spike that doubles your message volume doubles your effective per-message rate through the 2x overage, which is exactly the week you can least afford a surprise.

## The compliance details that decide whether you can send at all

In February 2024 the FCC ruled that AI-generated voices count as an "artificial voice" under the TCPA. If you're planning automated outbound calls, that ruling governs consent, and the consent has to come from the person you're calling, not from a list you bought.

For text-based follow-up, the operating rules are less dramatic and easier to get wrong:

- **Register for A2P 10DLC** before you send at volume, and honor opt-outs immediately.
- **Keep the window at 8am to 9pm** in the homeowner's timezone. SuperCampaign's default of 10pm is a good reminder that product defaults aren't compliance advice.
- **Only message form fills that included consent language.** A purchased storm list is a different legal risk from a homeowner who typed their number into your site.
- **Never promise an insurance outcome.** Several states restrict what contractors can say about claims. Confirm whether a claim exists, note the adjuster's status, book the inspection, and leave coverage decisions to the adjuster.

CloseBot's own compliance posture is your responsibility to configure, since you're building the agent. That's a feature if you want control over every sentence a homeowner reads, and a liability if nobody on your team wants to own it.

👉 [Start free and test your first follow-up script on real leads](https://app.closebot.com/a?fpr=li87)

## What users say, including the complaints

CloseBot's reviews read like a tool built for operators rather than for buyers who want a finished product.

On G2, the recurring praise is about the split between Personas and Job Flows, which lets an agency build a qualification agent once and reuse the logic across verticals, plus deep customization and clean HubSpot and Notion integrations. Reviewers describe it as handling real conversation rather than firing off triggers.

The complaints are consistent too. One reviewer notes new features shipping at the expense of support efficiency, and the retirement of V1 Classic pushing users onto V2 whether or not they were ready. Another says the tool is too complicated, that features keep changing, and that it isn't worth the cost. A Trustpilot review from mid-2025 describes unanswered requests about lost chat history. There's no aggregate score on those pages worth quoting, so weigh the themes rather than a star rating.

One testimonial hosted on CloseBot's own plans page, from an agency user, cites 12 booked appointments, $53,000 closed, and a six-figure roofing job plus a $25,000 estimate still in the pipeline. It's a vendor-hosted quote, not an audited case study, but it's the most roofing-specific result the company publishes.

## Who should not buy this

Three situations where the answer is no.

You're running fewer than 20 leads a month on referrals and yard signs. The free tier is fine for experimentation, but any paid tier is overhead against a lead flow that a callback rule and a shared inbox already handle.

Nobody on your team wants to own the agent. Flows decay. Scripts drift out of date when you add a service line or change your service radius. A neglected CloseBot agent produces confident, wrong answers, which is worse than a voicemail.

You need phones dialed today. CloseBot doesn't sell minutes. Buying it expecting outbound calls means buying a second product to go with it.

There's also a cheaper first move for a specific profile: a company sitting on 6 to 18 months of unsold estimates with almost no new lead flow. Reactivation by text, billed per booked appointment, tests the demand before you commit to a monthly platform fee.

## Which tier to pick, by lead volume

Roughly 10 to 20 new leads a month, or a first experiment: stay on the **free plan**. A hundred messages covers about eight real conversations, enough to learn whether your flow books anything.

Steady flow with someone who owns the agent: pick the **lowest Business ceiling** that covers a normal month, then raise it before storm season rather than eating 2x overage mid-storm. That's the one pricing lever that actually protects you.

Running agents for multiple roofing clients: the **Agency tier**, with white-labeling and re-billing, is the only version where the economics work.

Only missing inbound calls, with no outbound ambition: a flat-rate receptionist product is simpler and cheaper than any agent platform.

Two things to confirm before you enter a card: the exact overage rate at the ceiling you choose, and whether that tier bills monthly or annually. Everything else you can test on the free plan this week.

👉 [Start free on CloseBot, then raise the ceiling when you hit 100 messages](https://app.closebot.com/a?fpr=li87)
