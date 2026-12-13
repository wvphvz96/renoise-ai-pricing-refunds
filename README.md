# Is Renoise AI Legit? Plans, Refund Rules, Real Per-Second Costs, and Who Should Skip It (Full Plan Table)

Renoise AI is a real product from an identifiable company. It has a public pricing page, written refund terms, an operator named in its terms of service, and third-party scans that turned up no fraud signals. It also launched in March 2026, has no free tier and no free trial, and prices video by the second in a way that can burn through a $20 month in a handful of clips.

Both halves of that belong in the same answer, because most "is Renoise AI legit" write-ups pick one and quietly drop the other. What follows is the full plan table, the evidence on the company itself, what a single generation actually costs on each tier, the limits buried in the pricing footnotes, and the cases where you should not buy at all.

> **Short version if you just want to decide.** Starter at $20/month (first month $18) is enough to judge the Agent, the Canvas and the model lineup. If you only want to test the models, a one-off $20 pack of 1,000 credits does the same job without a subscription. Advanced at $200/month only makes sense if you need free Director Mode editing and the deeper per-second discount. 👉 [See the current Renoise AI plans and prices](https://www.renoise.ai/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li)

## Renoise AI plans and prices

Four plans are listed, all billed in US dollars, all in credits. Teams is quote-only.

| Plan | Credits per month and what sets it apart | Monthly | Annual | Get it |
| --- | --- | --- | --- | --- |
| Starter | 1,200 credits; Director Mode editing billed in credits | $20/mo | $192/yr (about $16/mo) | [Start on Starter](https://www.renoise.ai/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li) |
| Standard | 3,600 credits; Frontier Agent model; annual billing adds 2 days of Unlimited Gens per cycle | $60/mo | $504/yr (about $42/mo) | [Compare Starter and Standard](https://www.renoise.ai/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li) |
| Advanced | 14,000 credits plus a 2,000-credit bonus; free Director Mode editing; 7 days of Unlimited Gens per cycle | $200/mo | $1,440/yr (about $120/mo) | [See Advanced pricing](https://www.renoise.ai/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li) |
| Teams | Custom credits and terms; sales contact is enterprise@renoise.ai | Custom | Custom | [Ask about Teams](https://www.renoise.ai/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li) |

Three things about that table matter more than the headline numbers.

New monthly subscribers pay a reduced first installment: **$18 on Starter, $48 on Standard, $140 on Advanced**. The second month reverts to $20, $60 and $200. It is a first-payment discount, not a permanent rate, and it does not change the annual comparison.

The annual discount is not a flat percentage. Starter at $192 against 12 × $20 saves about 20%. Standard at $504 against $720 saves about 30%. Advanced at $1,440 against $2,400 saves about 40%. Any article telling you annual billing "saves 30%" across the board is averaging three different numbers.

Credits never expire. Subscription credits are added to your balance each cycle and stack on top of whatever you already hold, and purchased credit packs stack on top of that. One-off packs start at $20 for 1,000 credits and scale to $1,000 for 65,000 credits, and you can buy them without a subscription.

## What actually backs up the "legit" claim

The contracting party is **YouWare HK Limited**, named in Renoise's terms of service and privacy page. The privacy policy goes further and says Stripe payments are processed by either YouWare HK Limited or YouWare Inc, a US entity, with the assignment depending on the country tied to your IP address at first payment. That is the level of detail you get from a company that has actually incorporated somewhere and thought about tax and billing jurisdiction, not from a template site.

The domain was registered on 17 March 2026, last updated 11 August 2026, and is paid through 17 March 2028. It runs behind Cloudflare with a valid Let's Encrypt certificate. There is a reachable privacy policy and a public support address, support@renoise.ai, listed on the company's Trustpilot profile.

On Trustpilot the score is **4.2 from roughly a dozen reviews**. Trustpilot flags two things on that profile: the company has not recently invited customers to review, so the sample may not be representative, and it has not replied to negative reviews. One reviewer discloses membership in Renoise's Creator Partner Program.

The most detailed independent measurement is from legit.show, which ran its seven-frame production-readiness benchmark on 4 December 2026 and scored the site **75/100**, measured across five of seven frames. Privacy scored 100/100, Discoverability 100/100, Reliability and Standards 75/100 each. Performance and Accessibility could not be measured and were recorded as null rather than zero. The same test found a valid HTTPS certificate and a 318 ms time to first byte.

The negatives from that same test and from ScamAdviser are worth stating plainly rather than burying:

- **Security frame scored 25/100.** The site has no Content-Security-Policy and no HSTS header. Those are hardening measures, not signs of fraud, but a payments-and-generation platform without them is under-built on the security side.
- **Cookies and scripts load with no consent prompt**, per the same measurement.
- **WHOIS is hidden** behind a privacy service with a Delaware address, and ScamAdviser notes the registrar is popular among low-trust sites and that the domain is young.
- ScamAdviser's own summary line is still "we think renoise.ai is legit and safe for consumers to access," which is a scan verdict, not a guarantee.

One older data point floats around: a scan dated 25 March 2026, from the site's launch month, carried a blacklist warning. It is the oldest and thinnest data in circulation and it conflicts with every later measurement, so I would not weight it. What I would take from the whole picture is that this is an eight-month-old company with real paperwork and under-hardened infrastructure, which is a different risk profile from either "scam" or "established vendor."

## What a generation actually costs

This is where the subscription price stops being the useful number. Renoise resells third-party models under one credit balance, and each model has its own per-second or per-image rate that also varies by plan. The published rates at the lowest resolution:

| Model (lowest resolution tier) | Starter | Standard | Advanced |
| --- | --- | --- | --- |
| Seedance 2.5 video, per second | $0.240 | $0.213 | $0.160 |
| Seedance 2.0 video, per second | $0.150 | $0.133 | $0.100 |
| Seedance 2.0 Fast, per second | $0.120 | $0.107 | $0.080 |
| GPT Image 2, per image | $0.120 | $0.107 | $0.080 |
| Grok Imagine Image, per image | $0.045 | $0.040 | $0.030 |
| Lyria 3 Pro, per song | $0.060 | $0.053 | $0.040 |

Run the arithmetic on Seedance 2.5, the flagship video model. A 10-second clip costs **$2.40 on Starter** and **$1.60 on Advanced**. A 30-second sequence costs **$7.20 on Starter**. Higher resolutions cost more than the base rate. Your 1,200 Starter credits are worth roughly $20 of generation at list rates, which means the monthly fee and the monthly output are the same number expressed two ways.

That math explains a review pattern that otherwise looks contradictory. The longest five-star review on Trustpilot is titled "Love the platform, wish it was more affordable" and says the cost per generation is high, especially for longer films and episodic work, because AI filmmaking needs experimentation and repeated generations to get a scene right, so "the expenses can add up incredibly quickly." A five-star rating and a cost complaint in the same review is exactly what per-second pricing produces. The same reviewer asks for cheaper generation options or packages aimed at people producing consistently.

Cheap work exists too. Grok Imagine at $0.045 an image on Starter, or Lyria 3 Pro at $0.060 a song, means image and audio work barely registers against a monthly credit balance. The credit squeeze is a video problem.

👉 [Check the per-model rates on the pricing page before you commit](https://www.renoise.ai/pricing?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li)

## The limits that are easy to miss

"Unlimited Gens" sounds like the answer to the cost problem. It covers **three models only**: MiniMax H3, Seedance 2.0 Mini and Seedream 5.0 Pro as listed on the pricing page. It does not apply in Agent chats, Director Mode, MCP or CLI. On Advanced it runs for the first 7 days of each billing cycle; on Standard it applies only on annual billing, for 2 days per cycle. So the realistic Unlimited workflow is batch out short clips on the cheap models during the window, then go back to paid generation for anything involving the Agent, the editing suite or your own toolchain.

Chatting with Renoise Agent does not consume credits. Every generation the Agent launches is billed at the same rate as doing it manually, which is fair but easy to misread as "the Agent is free."

Refunds are narrow. **Only your first paid subscription is refundable, within 7 days, and only if you have used no credits and no paid benefits at all.** Renewals are non-refundable except where law requires otherwise. There is no free trial and no free plan. If you want to know whether the models suit your footage, the cheapest honest test is the $20 credit pack, not a subscription you plan to cancel.

Spending is at least gated by default. Before each generation the Agent shows a confirmation card listing the task parameters and the total credits it will use, and nothing is charged until you approve. Auto mode skips that card, so leave it off until you know your per-clip burn. One Trustpilot reviewer specifically names this as the feature they like.

## Who should not buy Renoise

**You want one lab's newest model the week it ships.** Renoise resells third-party models and adds them shortly after release, which is not the same as day-one access. If Seedance or Kling or Google's video model is the whole reason you are here, the vendor's own product will always be ahead. Runway, which builds its own video models and editing tools rather than reselling others, is the obvious example of that model.

**You need a free trial before spending anything.** There isn't one. Krea and Pollo AI are also multi-model aggregators and are the natural comparisons if a free entry point is a hard requirement. Flora is worth a look if what you actually want is a node-based canvas for a creative team. None of these are wrong choices; they're different shapes of the same category.

**You make a handful of images a month and nothing else.** The image rates are low enough that $20 of credits lasts a long time, but $20 is still the floor, and you are paying for a video-first platform with an Agent and a cloud editor you will not open.

**You need hardened enterprise security today.** No CSP, no HSTS and no cookie consent prompt are all fixable, and none of them affect whether your renders complete. If your procurement team runs header checks, though, that conversation is happening now, not later.

## What you get for the money

The platform puts **48 third-party models under one credit balance**: 22 for video, 18 for images, 8 for audio. The video lineup includes Seedance 2.5 and Seedance 2.0 from ByteDance, Kling from Kuaishou, Gemini Omni Flash from Google, Wan 3.0, MiniMax H3, Vidu Q4, Grok Imagine and MAGI-2, Sand AI's 1080p model with audio added in November 2026. Images cover GPT Image, Nano Banana, Midjourney, Seedream and Qwen-Image. Audio covers Lyria 3 Pro, Suno V6 and ElevenLabs, plus Seed Audio for dialogue and text-to-speech.

Around the models sit three tools that do the actual work of holding a project together. **Renoise Agent** reads a brief, asks for missing details, pulls references from your library including video it can watch, breaks the idea into shots and generates them, creating a character image first when a face has to recur. **Canvas** lays results out as nodes beside the conversation so you can reuse the last frame of one shot as the first frame of the next, or hand a node back for revision. **Director Mode**, included on Advanced and billed by usage on Starter and Standard, edits in the cloud: assembling clips, transitions, captions, motion graphics, voiceover and music, with the Agent writing and running the edit and checking its own output. Brand logos and on-screen text are placed from your real brand files rather than generated as pixels, so they stay accurate across versions.

Consistency has concrete numbers behind it. Seedance 2.5 accepts up to 50 reference files in a single task, split as 30 images, 10 videos and 10 audio clips; image models like GPT Image accept up to 16 reference images. Video Reshoot reworks a 4 to 30 second clip by circling a region on any frame and describing the change in plain language, outputting a same-length, same-aspect version. Repaint Image handles character turnarounds, costume and scene changes, and first-frame prep. Upscaling goes to 4K, and output ratios include 16:9, 9:16 and 1:1.

Dubbing covers **29 languages** and preserves each speaker's voice, with one honest caveat: it does not change lip movement.

For developers, the Renoise plugin installs in Claude Code through the official plugin marketplace, with equivalent guides for Codex and OpenClaw plus MCP and CLI access. Connecting does not require a Renoise subscription and generations bill at the same rates as the website. Claude Code itself does require a paid Anthropic subscription, which is a separate cost people forget to count.

The company's own numbers: more than **200,000 creators**, paying users in more than **160 countries and regions**, and over **500,000 images and videos** generated since the March 2026 launch. Those are company-reported figures, not audited ones. The two use cases it says dominate paying users are serialized short dramas and product advertising, which lines up with a platform built around character consistency and multi-aspect ad variants.

## FAQ

**Does Renoise AI have a free plan or free trial?**
No. The pricing page lists Starter at $20/month as the entry point, and there is no free tier. The cheapest way to evaluate the models is the $20 one-off pack of 1,000 credits, which needs no subscription.

**Can I get a refund?**
Only on your first paid subscription, within 7 days, and only if you have used no credits or paid benefits. Renewals are not refundable outside legal requirements. If you subscribe, generate once and change your mind, the refund window is effectively closed.

**Do credits expire?**
No. Subscription credits accumulate in your balance each cycle and purchased packs stack on top. This is one of the more generous terms in the category and it makes the annual plans less risky than they first look.

**Can I use it inside Claude Code or ChatGPT?**
Yes. The Claude Code plugin is installed through Renoise's official plugin marketplace, and ChatGPT users can add Renoise as a custom MCP server after enabling developer mode. Connecting needs no Renoise subscription; each generation still costs credits, and Claude Code needs its own paid Anthropic plan.

**Can I use the output commercially, and is there a watermark?**
Every paid plan includes commercial use and watermark-free exports, including Starter.

**Is annual billing actually cheaper?**
Yes, but by different amounts: roughly 20% on Starter, 30% on Standard and 40% on Advanced. The higher the tier, the bigger the annual saving, which is unusual and worth knowing before you default to monthly on the cheap plan.

**Who is the company behind it?**
YouWare HK Limited is the contracting party named in the terms and privacy policy, with a US entity, YouWare Inc, handling payments from the US, Canada, Latin America, the UK and Europe.

## How to choose

Match the plan to the volume you already produce, not the volume you hope to.

You want to see whether the Agent and Canvas fit how you work: **Starter at $20/month**, or the $20 credit pack if you would rather not subscribe at all. Nothing about the models is locked behind the higher tiers, only the rates.

You publish regularly, mostly short-form or product work, and want the Frontier Agent model plus cheaper per-second rates: **Standard at $60/month**, and annual if you are confident about twelve months, since that also buys 2 days of Unlimited Gens per cycle.

You are producing finished cuts, need Director Mode without per-use billing, and want the $0.160 per second Seedance 2.5 rate plus 7 Unlimited days a cycle: **Advanced at $200/month**. Do the arithmetic on your own output first; at $1.60 per 10 seconds, 14,000 credits plus the 2,000 bonus is a lot of footage, and if you are not close to using it, Standard plus a top-up pack is cheaper.

You are buying for a team: **Teams**, quoted through enterprise@renoise.ai, since seats and credit pooling are not published.

Two checks before you pay. Confirm which specific models your work depends on and price them at your plan's per-second rate, because the gap between $0.080 and $0.240 a second is the difference between a comfortable month and a top-up in week two. And decide now whether you will ever want the money back, because the 7-day unused-credits condition is strict and there is no trial to fall back on.

👉 [Start with the $20 Starter plan or a 1,000-credit pack](https://www.renoise.ai/?utm_campaign=affiliate_program&utm_medium=affiliate&utm_source=rewardful&via=li)
