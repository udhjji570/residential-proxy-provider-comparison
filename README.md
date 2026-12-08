# Bright Data vs Oxylabs vs Smartproxy: Who can still buy residential IPs, what $8/GB costs over a year, and which billing meter blows up your budget (plan table + KYC checklist)

Bright Data now sells residential traffic only to verified companies, at a $8/GB list rate. Oxylabs starts at $30 a month, with residential tiers running from $6/GB down to $2.50/GB at a terabyte. Decodo (formerly Smartproxy) remains the cheapest entry at $4/GB pay-as-you-go, but it blocks several site categories by default.

Those three facts settle the shortlist for most readers. What follows covers the parts that change the decision: whether your account type can pass Bright Data's review at all, what the advertised $499 actually costs by month four, and why a per-request meter and a per-GB meter produce wildly different bills on the same crawl.

Everything here comes from the vendors' current pricing, policy and trust pages as of October 2026, not from bench tests. Where a number is my arithmetic on top of a published price, I say so.

> **Quick pick:** if you have a corporate email domain and expect 100 GB or more a month, price out Bright Data's 141 GB residential plan first. It shows $499/month for the first three months with the on-page coupon, then reverts to the $7/GB list rate. Solo developers and anyone without a registered company should skip straight to the alternatives below.
> 👉 [See Bright Data's residential plans and the current coupon](https://get.brightdata.com/1i6720kvc3fm)

## Bright Data residential plans (the full table on the pricing page)

| Plan | Included traffic per month | List price per GB | Displayed price (RESIGB50, first 3 months) | Get started |
| --- | --- | --- | --- | --- |
| Pay as you go | none | $8/GB | $8/GB | [Start with pay-as-you-go](https://get.brightdata.com/1i6720kvc3fm) |
| 141 GB | 141 GB | $7/GB | $499/month | [Take the 141 GB plan](https://get.brightdata.com/1i6720kvc3fm) |
| 332 GB | 332 GB | $6/GB | $999/month | [Price the 332 GB plan](https://get.brightdata.com/1i6720kvc3fm) |
| 798 GB | 798 GB | $5/GB | $1,999/month | [Open the 798 GB plan](https://get.brightdata.com/1i6720kvc3fm) |
| Above 1 TB | custom | custom | quote | [Request enterprise pricing](https://get.brightdata.com/1i6720kvc3fm) |

Scope note: this table covers the **residential proxy line only**, which is what the pricing page lists as plans. Bright Data prices ISP proxies, datacenter proxies and the Web Unlocker/Scraper APIs on separate meters with their own rates, so don't read this as the company's entire price list.

Three things about that table matter more than the headline numbers.

The coupon is real and it is temporary. RESIGB50 is printed on the pricing page and takes 50% off the first three months. At list price the same plans work out to roughly $987, $1,992 and $3,990 a month (volume × per-GB rate). The $499/$999/$1,999 figures are the discounted view, not the steady state.

The commitment doesn't shrink to fit. A plan is a monthly commitment billed on the 1st. If you take 141 GB and use 50, you still pay $499, and the unused 91 GB don't roll over.

Exceeding the balance suspends the account rather than billing overage quietly. You get a warning at 85%, and auto-recharge is the vendor's suggested fix. Bandwidth is counted in both directions, so request and response headers count too.

## The 2026 change most comparison posts skip: residential access now runs through a company check

This is the single most consequential difference between the three providers, and it isn't a pricing line.

Bright Data's Residential Network Access Policy, applied to residential zones created after **7 July 2026**, restricts residential access to verified businesses with a corporate email domain. Gmail, Outlook and iCloud addresses are rejected, and individual projects are not approved. The flow is: add funds, submit a KYC form with your use case and company registration documents, then wait for a compliance team to review it by hand. Approval is never automatic. The team can ask for a video call or a government-issued ID for the contact, and once requested, the video call is mandatory.

Zones created before that date keep working under the old terms. ISP proxies, datacenter proxies and the Web Unlocker API sit outside this policy.

The consequence arrives after onboarding. Requests to domains outside your approved use case return "Access denied", and government sites are blocked across all networks regardless of what you wrote. A use case description like "market research" is what produces that error two weeks into a project. Write the actual domains and the actual purpose.

The acceptable use policy also rules out logged-in non-public data, DDoS work, fake account creation, ticket bots and ad fraud. Those are account-ending, not warning-level.

## Three-way comparison: price and entry threshold

|  | Bright Data | Oxylabs | Decodo |
| --- | --- | --- | --- |
| Residential entry | $8/GB pay-as-you-go (list) | $30/month subscription, $6/GB up to 5 GB | $4/GB pay-as-you-go; 3 GB for $11.25 |
| Residential at ~1 TB | $5/GB list on the 798 GB plan; custom above 1 TB | $2.50/GB at 1 TB+ | $2.00/GB on the 1,000 GB plan ($2,000) |
| Lowest cash outlay | $499 displayed price (141 GB) | $30/month | $11.25 (3 GB) |
| Billing meter | Proxies per GB; Web Unlocker per request | Proxies and Web Unblocker per GB; Scraper API per 1,000 results | Per GB, plus a per-1,000-request option |
| Free entry | Not applicable to residential | $5 one-time credit | 3-day, 100 MB residential trial |

Oxylabs' residential ladder is $6/GB to 5 GB, $5/GB to 20 GB, $4/GB to 125 GB and $2.50/GB at 1 TB and above, which maps onto $30, $100 and $500 plans. Its other lines are priced separately: mobile from $7.50/GB, ISP from $1.50/IP, datacenter from $1/IP or $0.60/GB, Web Unblocker from $7.20/GB down to $3/GB at 833 GB and above, Agent Browser from $8/GB.

Decodo's residential ladder is published in full and it is the only one of the three where small volumes get a real discount: 10 GB at $35 ($3.50/GB), 25 GB at $81.25, 50 GB at $150, 100 GB at $275, 250 GB at $625, 1,000 GB at $2,000. No annual billing is listed.

## Three-way comparison: who gets in, and what gets blocked

|  | Bright Data | Oxylabs | Decodo |
| --- | --- | --- | --- |
| Who can buy residential | Registered companies with a corporate domain only | Any customer who passes the KYC questionnaire | Any customer who passes automated checks |
| KYC depth | Human review, company documents, video call or ID on request | Questionnaire for every customer; about 1 in 4 enquiries rejected each year | Automated plus third-party anti-fraud screening; ID "when needed" |
| Scope enforcement | Out-of-use-case domains blocked; government sites blocked | AUP limits you to public data unless the site permits otherwise | Default blocks on financial, government, ticketing, gaming and telecom sites |
| Certification (vendor-stated) | ISO 27701, SOC 3, SOC 2 on request | ISO/IEC 27001:2022; SOC 2 Type 2 for two API products | ISO/IEC 27001:2022 |
| EWDCI | Not listed on the trust centre | Founding member | Co-founder |

Decodo's blocking is the trade you make for $4/GB. Government, financial, ticketing, gaming and telecom targets are off by default. Email, streaming and general commercial sites can be unlocked after ID verification, and only on rotating residential plans. If your target list includes a bank's public rate page or a ticket marketplace, the cheapest option on this list is the wrong one.

Oxylabs asks every customer for a KYC questionnaire covering company details, contact details and planned use, and states that at least a quarter of enquiries are rejected annually. Its acceptable use policy, last updated 8 October 2025, allows scraping publicly available data unless the site gives permission, and prohibits circumventing authentication or host security.

## The billing meter question: per request or per GB

Bright Data bills its Web Unlocker at $1.50 per 1,000 requests. Oxylabs bills Web Unblocker per GB, from $7.20/GB down to $3/GB at 833 GB and above. Decodo bills Site Unblocker from $10/GB down to $5.50/GB at 500 GB.

On identical traffic those meters diverge by more than an order of magnitude, depending on page weight. Run the arithmetic: at $1.50 per 1,000 requests you pay $0.0015 per page. If the average page is 2 MB, one GB holds about 500 pages, so the effective rate is roughly $0.75/GB. If the average page is 50 KB, one GB holds about 20,000 pages, and the same meter costs about $30/GB.

So "which is cheaper" has no answer without your average response size. Pull a sample of your targets, measure the bytes, then compare. A team scraping lightweight JSON endpoints and a team pulling image-heavy product pages should not be reading the same comparison table.

👉 [Compare Bright Data's per-request and per-GB pricing on one page](https://get.brightdata.com/1i6720kvc3fm)

## What year one actually costs on the 141 GB plan

Using only the figures shown on the pricing page in October 2026: three months at $499 plus nine months at the $7/GB list rate ($987) comes to about $10,380 for the first year, assuming you use the full commitment every month. Year two, with no coupon, is about $11,844 at the same volume. That gap is the reason to confirm the post-promotion rate before you commit rather than after.

Two smaller cost traps sit alongside it. Every product is metered separately, so a pipeline using residential proxies plus the Unlocker plus the Browser API pays three meters. And each proxy zone has a spend cap that recalculates every 15 minutes, which means a zone can overshoot its daily limit by up to a quarter hour of usage.

## Compliance and IP sourcing: what to ask before you sign

All three carry ISO/IEC 27001:2022 or the equivalent, and all three describe their residential pools as opt-in users who are compensated. Bright Data points to an SDK with a two-step opt-out and a trust centre listing ISO 27701, SOC 3 and CSA STAR, with SOC 2 available on request. Oxylabs grades suppliers in tiers and describes most of its network as "Tier A+", meaning consenting and rewarded users, under standards last updated in 2020. Decodo states explicit consent and reward for its pool.

Vendor self-description is where the diligence has to start, not end. In July 2026, Google's threat intelligence group disclosed the takedown of a residential proxy network known as NetNut (also Popa), involving at least two million devices, most of them smart TVs and streaming boxes enrolled through SDKs or preinstalled malware. None of the three providers here was named in that action. The reasonable response is to ask any provider for a written supplier audit process, with dates and scope, instead of relying on a marketing sentence about consent.

One more distinction that gets lost: a provider passing KYC does not give you a legal basis for processing personal data. Under GDPR you still need your own. Oxylabs writes this into its acceptable use policy explicitly, and it applies to all three.

## Who should pick which

**Bright Data** fits registered companies running compliance-reviewed programmes at volume, especially where the target set is hard and the workflow needs more than raw proxies. The Web Scraper API covers 700+ prebuilt targets with structured output, Scraper Studio builds custom scrapers on hosted infrastructure, and the Datasets marketplace and Scraping Browser have no real equivalent at Decodo. The cost of that breadth is the KYC gate and the price after month three.

**Oxylabs** fits mid-size and enterprise teams that want one invoice for proxies plus scraper APIs and a support relationship. The residential ladder is competitive past 125 GB, and the Web Scraper API at $0.50 per 1,000 generic results is cheap if you are buying results rather than bandwidth. Its per-customer KYC is lighter than Bright Data's company verification but stricter than Decodo's automated checks.

**Decodo** fits solo analysts and small teams with modest volume, a budget ceiling, and target lists that don't include government, banking, ticketing, gaming or telecom sites. At $11.25 for 3 GB with a 3-day trial, it is the only one of the three you can evaluate for less than a round of coffees.

Individual developers cannot buy Bright Data residential under the current policy. That isn't a pricing obstacle you can solve with a bigger budget; it's an eligibility rule, and it applies to new zones only.

## FAQ

**Can I buy Bright Data residential proxies as an individual?**
Not for zones created after 7 July 2026. The policy requires a corporate email domain and company registration documents, reviewed by a human. Personal email domains are rejected.

**Is $499 the final monthly price?**
No. It's the displayed price with RESIGB50 applied for the first three months. From month four the list rate applies, which is about $987 for 141 GB at $7/GB.

**How much does the price rise after the coupon?**
Roughly double, on every tier. The 332 GB plan goes from $999 to about $1,992; the 798 GB plan from $1,999 to about $3,990.

**Why is Decodo so much cheaper, and what's the catch?**
$4/GB pay-as-you-go with plans down to $2.00/GB at 1 TB. The catch is category blocking: financial, government, ticketing, gaming and telecom targets are blocked by default, and some categories only unlock after ID verification on rotating residential plans.

**What do I need ready for Bright Data's KYC?**
A corporate email domain, company registration documents, and a specific use-case description naming the domains you intend to reach. A video call or government ID may be requested, and the video call becomes mandatory once asked for.

**Are residential proxies legal?**
Collecting publicly available data is generally permissible, but it depends on the site's terms, your jurisdiction and whether personal data is involved. All three providers restrict what you may target; none of them transfers their compliance status to you.

## Before you order

Write the use case the way an engineer would describe it, with domains and purpose, not the way a procurement form expects. On Bright Data that text becomes an enforcement rule at the network layer, and a vague sentence costs you a support cycle later. Then confirm the unit price that applies after the promotional period ends, in writing, before the first invoice.

If your company can clear the review and you want the widest toolchain behind the proxy, start with the 141 GB residential plan and treat the first three months as a paid evaluation at the discounted rate.

👉 [Check current Bright Data residential pricing and start the KYC](https://get.brightdata.com/1i6720kvc3fm)
