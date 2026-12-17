# Have I Been Rewarded? The UK Data Breaches Built on Data Nobody Needed

> Tesco, Sainsbury's and Travelodge all admitted a data breach in one week. haveibeenrewarded.com is my parody wallet of nine, and why AI isn't the culprit.

Source: https://exitcode0.net/posts/haveibeenrewarded-uk-loyalty-card-data-breaches/
Author: Tom Cocking (https://tomcocking.com)
Published: 2026-12-17
Updated: 2026-12-17
Tags: privacy, security, data-breach, loyalty-cards, uk-gdpr, data-minimisation, ai


For years I've got on my soapbox about loyalty cards and shop apps. They take your data, they make money from it, and one day they'll lose it and you'll get nothing back. December 2026 turned out to be my "I told you so" moment. Tesco, Sainsbury's, The Range, Homebase, Wilko and Travelodge were all in the news for a customer data breach inside five days.

So I built [haveibeenrewarded.com](https://haveibeenrewarded.com/). It's a leather wallet full of made-up loyalty cards, one per company, each with a till receipt for what went missing. This post is the long answer for anyone asking what it is, and why some breaches are in it and others aren't.

The name is borrowed, with thanks, from Troy Hunt's [Have I Been Pwned](https://haveibeenpwned.com/). He [launched it in December 2013](https://www.troyhunt.com/introducing-have-i-been-pwned/) and it has been free to search ever since. That's thirteen years of public good. My site is a derivative joke on his name and has nothing to do with his. Thank you, Troy. If the wallet makes you smile, [his donate page](https://haveibeenpwned.com/Donate) is the right place to say so.

> **Short version:** haveibeenrewarded.com is a parody site I launched in December 2026. It holds nine cards, one for each UK company that collected customer details for an everyday service and then had a data breach. A breach only gets a card if the service worked fine for decades without that data. Every fact on it links to a source. The jokes are the only made-up part.

![The haveibeenrewarded.com home page: a yellow checkout divider reading "Next customer's data, please" above an open leather wallet holding a parody Tesco Whoosh card and a till receipt](https://exitcode0.net/images/haveibeenrewarded-uk-loyalty-card-data-breaches-wallet-desktop.jpg)

## What is haveibeenrewarded.com?

It's a flick-book wallet. Each plastic sleeve holds a card for one company, and you drag, scroll or arrow-key through them. On a phone it's a stack of card pockets and you pull one out.

Each card comes with four things:

- **The card.** A made-up design with a joke slogan and a sticker. Tesco's says "Every little leaks." There are no real logos.
- **The receipt.** Every kind of data involved, in the company's own wording. If the company said data "may have been accessed", the receipt says "MAY HAVE BEEN". If it said the data was safe, the receipt says "SAFE, THEY SAY".
- **The till display.** What the company last reported in profit, or loss.
- **The story.** What happened, in a few paragraphs, with the sources underneath. The company's own statement goes first wherever one exists.

The slogans, stickers and card designs are jokes. Everything else comes from the linked sources, which were last checked on 16 December 2026.

## Why these breaches and not others?

No breach is good. I'm not saying the ones I left out don't count.

My gripe is narrower than "companies get hacked". It's with breaches built on data the company never needed to hold. A breach gets a card if it passes three questions:

1. **Did the service work for decades without this data?** Food shopping, a hotel room and an airport car park all did.
2. **Did the company choose to collect it?** An account, an app, a membership, a booking profile, a marketing sign-up.
3. **Did it get out?** By the company's own admission, or it doesn't go on a card.

Tesco is the clearest case. Its Whoosh rapid delivery service hands your order to outside couriers, and one of them, Stuart, was hacked. Tesco's age-check policy has couriers take a date of birth for alcohol and tobacco, and its own guidance lets delivery partners keep it for up to a year. Tesco hasn't confirmed whether the dates in this breach came from those checks ([The Grocer](https://www.thegrocer.co.uk/news/tesco-whoosh-deliveries-hit-by-cyberattack/726845.article), [Grocery Gazette](https://www.grocerygazette.co.uk/2026/12/11/tesco-diverts-whoosh-orders-after-delivery-partner-hit-by-data-breach/)).

Hargreaves Lansdown is the obvious one missing. In December 2026 it told clients that names, dates of birth and National Insurance numbers had been compromised ([ITPro](https://www.itpro.com/cyber-resilience/data-breaches/hargreaves-lansdown-breach-everything-we-know-so-far-as-investment-firm-admits-client-data-lost-to-hackers)). That's a worse haul than anything in my wallet, and it still fails question one. An investment platform has to know who you are before it can open an account.

## Don't you get cheaper prices in return?

You do. The Competition and Markets Authority [checked about 50,000 loyalty-priced products](https://www.gov.uk/government/news/groceries-loyalty-prices-offer-genuine-savings-says-cma) across Tesco, Sainsbury's, Waitrose, Co-op and Morrisons, and reported in November 2024. It found 92% offered a genuine saving against the usual price. It also looked at how supermarkets collect and use the data, and saw no consumer law concerns.

So the discount is real. My "nothing back" is about what happens later.

When the data gets out, you get an email that says the company takes your security seriously. You don't get the discount back-dated, and you can't change your date of birth. The company keeps the years of value it had from the data. That's what the till display on each card is for:

- **Tesco** made £1,787m after tax in the 53 weeks to 28 February 2026. The [same results](https://www.tescoplc.com/media/ch1fbgss/tesco-plc-preliminary-results-statement-fy26.pdf) count "over 400 data scientists at dunnhumby", its customer data company.
- **Sainsbury's** says in its [2025/26 results](https://corporate.sainsburys.co.uk/news/press-releases/preliminary-results-for-the-52-weeks-ended-28-february-2026/) that its Nectar360 retail media business "now supports over 900 clients and media agencies".
- **M&S** booked £131.3m of costs from its cyber incident, and the [same results](https://corporate.marksandspencer.com/sites/marksandspencer/files/2026-05/fy26-rns.pdf) say "Sparks has been relaunched, with the aim of improved personalisation".

Each card carries the same figures, with the page they came from.

## Collecting less is already the law

None of this needs a new rule. UK GDPR already has a data minimisation principle, in [Article 5](https://www.legislation.gov.uk/eur/2016/679/article/5). Personal data must be "adequate, relevant and limited to what is necessary", and the [ICO's guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/data-minimisation/) puts it more bluntly:

> So you should identify the minimum amount of personal data you need to fulfil your purpose. You should hold that much information, but no more.

Hold that against a courier keeping a date of birth for up to a year after dropping off a bottle of wine.

Data that was never collected can't be stolen. It's the cheapest security control there is, and it's the one a marketing department will always argue against.

## Is AI to blame for these data breaches?

![Three-panel bike meme: a cyclist labelled "ignores security for decades" pushes a stick through his own front wheel, labelled "gets hacked", then lies on the ground beside the bike saying "it's all AI's fault"](https://exitcode0.net/images/haveibeenrewarded-uk-loyalty-card-data-breaches-its-all-ais-fault-meme.jpg)

This meme sums it up better than I can.

The coverage this winter has leaned hard on AI. One trade headline read "Retail and Manufacturing see 100% surge in cyber breaches as AI supercharges UK threat landscape" ([Retail Times, 3 December 2026](https://retailtimes.co.uk/retail-and-manufacturing-see-100-surge-in-cyber-breaches-as-ai-supercharges-uk-threat-landscape/)). The numbers under it came from a Freedom of Information request by a biometrics company. ITV's report on The Range, Wilko and Homebase said "experts have warned over the increasing sophistication of attacks using AI" ([ITV News](https://www.itv.com/news/2026-12-15/the-range-wilko-and-homebase-customer-data-accessed-in-cyberattack)). When Hargreaves Lansdown was hit, the Daily Mail at first suggested the breach could be linked to the firm's AI support chatbot. [ITPro](https://www.itpro.com/cyber-resilience/data-breaches/hargreaves-lansdown-breach-everything-we-know-so-far-as-investment-firm-admits-client-data-lost-to-hackers) reports that the online version of the Mail's story no longer carries that detail, and that Hargreaves Lansdown has neither confirmed nor denied the cause.

I'll give the AI argument its due. Richard Horne runs the National Cyber Security Centre, and his foreword to its [2026 Annual Review](https://www.ncsc.gov.uk/collection/annual-review-2026/foreword-ncsc-ceo) says AI makes cyber attacks "easier, faster and cheaper to execute, and at greater scale". I believe him. AI finds real holes, too. In October Anthropic published [a working exploit chain](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude) for a Linux kernel bug that it had found with Claude, and I wrote up [what I checked on my own server](https://exitcode0.net/posts/linux-kernel-tcp-cve-2026-98432-mptcp-mitigation/).

The Retail Times piece quotes that line from Horne. It stops before his next two sentences:

> But AI did not create these cyber security weaknesses; it revealed them. It exposed years of technical debt and the failure to implement even basic cyber protections, with technology and security investments too often deferred.

That's the country's own cyber security agency making the meme's point.

Cheaper attacks still need something to attack. AI didn't build a customer database for [a car park](https://haveibeenrewarded.com/mag/), and it didn't decide a courier should keep dates of birth for a year. The doors were open long before the new tools arrived, and the cards say so:

- **Travelodge, August 2011.** Someone got at "an unencrypted section of our marketing database" and customers were spammed. Travelodge said "we have taken every step to ensure this doesn't happen again" ([The Register](https://www.theregister.com/2011/08/05/travelodge_email_snafu/)).
- **Tesco, February 2014.** 2,239 logins appeared on Pastebin with their passwords and Clubcard balances ([Have I Been Pwned](https://haveibeenpwned.com/Breach/Tesco)).
- **Tesco, March 2020.** It reissued more than 620,000 Clubcards after someone tried passwords stolen from other websites against Clubcard accounts ([Which?](https://www.which.co.uk/news/2020/03/over-620000-tesco-clubcard-customers-affected-by-data-breach/)). Reused passwords are the hole that [passkeys](https://exitcode0.net/posts/passkey-login-self-hosted-file-browser-tailscale-serve/) close.

To be fair to the nine, I haven't seen any of them blame AI. The notices from [Travelodge](https://www.travelodge.co.uk/news/security-update/index.html), [MAG](https://www.manchesterairport.co.uk/help/data-security-incident/) and [M&S](https://corporate.marksandspencer.com/cyber-update) don't mention it at all. The framing comes from the coverage around them, and from people with security products to sell.

I've no grudge against the tools either. I built this site in about a day with an AI coding agent on [my dev VM](https://exitcode0.net/posts/dumb-terminal-dev-vm-tailscale-claude-code/), and had it fetch every source and check each card against it, twice. I've written before about [why I make agents check their own research](https://exitcode0.net/posts/verify-claude-code-subagent-research-haiku/). Cheaper for attackers means cheaper for the rest of us as well. A company with £1.8bn in profit can afford to use that.

## How to push back on data harvesting

You can't un-leak a date of birth. You can give shops less to lose next time.

1. **Check out as a guest.** Don't open an account for a one-off order.
2. **Leave optional fields blank.** A sofa delivery doesn't need your date of birth. If a field isn't marked required, skip it.
3. **Use a different email address for each shop.** With Gmail that's `you+shopname@gmail.com`, which [Google documents](https://support.google.com/a/users/answer/9282734). Apple's [Hide My Email](https://support.apple.com/en-gb/guide/icloud/mme38e1602db/icloud) and [Firefox Relay](https://relay.firefox.com/) will make one per site. When the scam emails start, the address tells you who leaked.
4. **Ask what they hold, then ask them to delete it.** UK GDPR gives you both rights and the company has one month to answer. The ICO has plain guides for [getting a copy of your data](https://ico.org.uk/for-the-public/getting-copies-of-your-information-subject-access-request/) and [getting it deleted](https://ico.org.uk/for-the-public/your-right-to-get-your-data-deleted/). If the company ignores you, [complain to the ICO](https://ico.org.uk/make-a-complaint/data-protection-complaints/).
5. **Close the accounts you've forgotten.** The shop you last used in 2019 still has your address.
6. **Turn on breach alerts.** Have I Been Pwned will [email you](https://haveibeenpwned.com/NotifyMe) when your address turns up in a breach it has loaded.
7. **After a breach notice, expect better scams.** A message that knows your hotel and your stay dates is convincing. Don't follow links in it. Go to the company's site yourself. The NCSC has [a guide for people caught in a breach](https://www.ncsc.gov.uk/guidance/data-breaches).
8. **When a headline says AI did it, ask what was in the database and why.**

It's the same itch that had me [turning off telemetry in T3 Code](https://exitcode0.net/posts/t3-code-disable-telemetry-linux-windows/) last month. If you'd like to block adverts across your whole home network as well, [Pi-hole](https://exitcode0.net/posts/creating-a-local-dns-server-with-pi-hole/) is where I'd start.

## I'd rather have been wrong

The soapbox rant was more fun when it was a prediction. Nine cards took about a day to source, and Have I Been Pwned [lists 1,062 breached sites](https://haveibeenpwned.com/PwnedWebsites), so the wallet has room to grow.

It doesn't have to. Your details are yours, and the law already says a company may only hold what it needs. You're allowed to ask why a shop wants your date of birth, to say no, and to have it deleted afterwards. Leaving the field blank is the easy half. The other half is the letter. A company has one month to tell you what it holds, and it has to delete what it no longer needs.

So ask what it's for, and expect a better answer than "to improve your experience". If you don't get one, keep your details and take your custom elsewhere. Companies will ask for less when their customers demand it. So far we've mostly asked for points.

Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/haveibeenrewarded-uk-loyalty-card-data-breaches/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
