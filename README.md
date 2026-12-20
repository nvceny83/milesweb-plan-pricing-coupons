# MilesWeb hosting offer: £0.99/mo Single, £1.89/mo Smart or £5.99/mo Alpha Cloud — which one, what renews, and can you stack coupons?

MilesWeb's UK storefront currently lists Single at **£0.99/mo** (80% off £4.99), Smart at **£1.89/mo**, Max at **£2.49/mo** and Alpha Cloud at **£5.99/mo**, with three coupon codes still live on its December coupons page: CPOFF, FLASH10 and TRYCLOUD. Every one of those prices is a first-term rate, and the renewal price printed beside each plan is roughly double. What follows covers the four plans in detail, the 36-month arithmetic on first term versus renewal, the stacking rules that decide whether a coupon is worth using at all, and the refund deduction that applies if you take the free domain.

> **Quick pick.** One website: Single at £0.99/mo (10 GB NVMe, 2 mailboxes) covers it. Several small sites: Smart at £1.89/mo, or Max at £2.49/mo if you need 50 sites and 150 mailboxes. cPanel plus 4 GB RAM and a 3M inode limit: Alpha Cloud at £5.99/mo.
> 👉 [Check the current MilesWeb offer and plan prices](https://my.milesweb.com/aff.php?aff=8575)

## All four MilesWeb plans side by side

Prices below are the long-term rates displayed on the UK pricing page. The term selector on that page lists several lengths (3 years, 4 years, 1 year, monthly), so treat these as the discounted rate for the longest billing term rather than a fixed monthly contract.

| Plan | Websites | NVMe storage | Price now / renews at | Order |
| --- | --- | --- | --- | --- |
| Single | 1 | 10 GB | **£0.99/mo** (80% off £4.99) / £1.89/mo | [Single at £0.99/mo](https://my.milesweb.com/aff.php?aff=8575) |
| Smart | 5 (25 on the coupons page) | 30 GB (50 GB on the coupons page) | **£1.89/mo** (79% off £8.99) / £3.69/mo | [Smart at £1.89/mo](https://my.milesweb.com/aff.php?aff=8575) |
| Max | 50 | 100 GB | **£2.49/mo** (79% off £11.99) / £4.79/mo | [Max at £2.49/mo](https://my.milesweb.com/aff.php?aff=8575) |
| Alpha Cloud | 100 | 150 GB | **£5.99/mo** (65% off £16.99) / confirm with support | [Alpha Cloud at £5.99/mo](https://my.milesweb.com/aff.php?aff=8575) |

Two footnotes on that table. Smart's website count and storage appear as 5 sites and 30 GB on the features comparison page, but as 25 sites and 50 GB on the coupons page; both are MilesWeb's own pages and I can't tell which one was updated last, so check the plan card in your cart. Alpha Cloud's renewal line on the coupons page shows a figure lower than its own sale price, which is plainly a template error, so there is no reliable renewal number to quote for that plan.

Resource limits are where the four plans actually separate:

| Plan | CPU cores | RAM | Concurrent / processes | IO limit | Inode limit |
| --- | --- | --- | --- | --- | --- |
| Single | 1 | 756 MB | 10 / 20 | 1 MBPS | 300,000 |
| Smart | 2 | 2 GB | 20 / 40 | 3 MBPS | 500,000 |
| Max | 3 | 3 GB | 50 / 100 | 5 MBPS | 700,000 |
| Alpha Cloud | 2 | 4 GB | 50 / 100 | 10 MBPS | 3,000,000 |
| Plan | MySQL databases | Mailboxes | Email sends per hour | Control panel |  |
| --- | --- | --- | --- | --- |  |
| Single | 2 (1 GB each) | 2 (500 MB each, 1 GB total) | 25 | Standard panel |  |
| Smart | 100 (1 GB each) | 100 (5 GB each, 50 GB total) | 50 | mPanel |  |
| Max | 100 (1 GB each) | 150 (5 GB each, 50 GB total) | 100 | mPanel |  |
| Alpha Cloud | Unlimited (10 GB each) | 150 (5 GB each, 50 GB total) | 100 | cPanel |  |

All four include unmetered bandwidth, unlimited SSL certificates, a drag-and-drop site builder, one-click installer, free migration, free backup and a 30-day money-back guarantee. The server stack is shared across plans: LiteSpeed, HTTP/2, PHP 4.4 through 8.2, multiple Node.js and Python versions, WAF, Memcached, OPCache, CageFS and CloudLinux. Uptime is quoted as **99.9%** on the coupons page and **99.95%** in the guarantee row of the features page, so pick whichever number you see in your cart.

## What the first term actually costs over 36 months

Take the displayed rate as a 36-month rate and the renewal gap becomes concrete:

- **Single:** 36 × £0.99 = **£35.64** for the first term, then 36 × £1.89 = £68.04 at renewal. The rate rises 91%.
- **Smart:** £68.04 first term, then £132.84. Up 95%.
- **Max:** £89.64 first term, then £172.44. Up 92%.
- **Alpha Cloud:** £215.64 first term at £5.99. Renewal not quotable.

The renewal prices are printed openly on the plan cards, which is more than most budget hosts do, but they still reset the maths. A Single plan costs about £104 across six years, not £36.

## CPOFF, FLASH10 and TRYCLOUD: what each one does

- **CPOFF** takes 50% off the first month on Single, Smart and Max cPanel hosting.
- **FLASH10** takes an extra 10% off web hosting, cloud, reseller, VPS and dedicated servers, on any billing term.
- **TRYCLOUD** takes 25% off the first month on cloud hosting. Of the cloud plans it names, only Alpha Cloud appears on the pricing page, so there is nothing else to price.

The rules that govern all three come from MilesWeb's own FAQ. One coupon per order. Coupons apply to a new purchase, not to a renewal. The extra 10% applies to the first billing cycle only, after which standard rates resume.

> **The rule that decides whether a coupon is worth using:** the three free months are given automatically on a 3-year plan, and the offer is void if you use any additional discount or coupon code during the purchase.

Run the numbers and that warning bites hardest on CPOFF and TRYCLOUD, because both discount a single month. On a 36-month Single order, 50% off one month at £0.99 saves about £0.50, while the three free months are worth about £2.97 at the same rate. On Max the comparison is £1.25 saved against £7.47 of free months. TRYCLOUD is worse: 25% off one month of Alpha Cloud saves about £1.50, against roughly £17.97 for three free months. On a 3-year term, applying either code costs you money.

FLASH10 is the closer call, because 10% applies to the whole first bill. On a 36-month Single order that is about £3.56 against £2.97 of free months, so it comes out a few pounds ahead; on Max it is £8.96 against £7.47. On monthly or 1-year billing there are no free months to lose, so FLASH10 is straightforward savings. The decision is simple enough: on a 3-year order, skip CPOFF and TRYCLOUD, and treat FLASH10 as roughly break-even with the free months rather than a bonus on top.

## Which plan fits which job

**Single** is a one-site plan, and the 756 MB of RAM and 10 concurrent connections are sized for that. A brochure site, a blog, a landing page, a portfolio: fine. A small WooCommerce store, or anything with a traffic spike, will hit the RAM ceiling.

**Smart** is the step up that most people running two to five sites want: 2 GB RAM, 2 CPU cores, 100 databases, and 100 mailboxes at 5 GB each. If you are moving several client sites or a handful of content projects, this is where the price-to-resource ratio sits best.

**Max** triples the CPU to 3 cores, raises RAM to 3 GB and allows 50 websites with 150 mailboxes. That mailbox allowance is the real differentiator: 150 business addresses at 5 GB each is a mail hosting product in its own right, and it is the reason to pick Max over Alpha Cloud for an agency running email for clients.

**Alpha Cloud** is the only plan with cPanel, and the only one with 4 GB RAM, a 10 MBPS IO limit and a 3,000,000 inode limit. Node.js apps, multiple Python services, staging copies, or a reseller-style setup where clients expect cPanel: this is the one. Note that it has 2 CPU cores, fewer than Max's 3, so if raw CPU is your bottleneck rather than panel type or inode count, Max is the better buy.

What you don't need: Max's 50 websites and 3 cores if you run a single static site, and Alpha Cloud's 100 websites if you want one cPanel account for one application. Both are legitimate plans that plenty of buyers overpay for.

## Refunds, and the domain deduction

MilesWeb offers a 30-day money-back guarantee, and its refund FAQ spells out one condition worth reading before you buy: if your plan included a free domain, the domain's registration cost is deducted from the refund, because domain registrations are non-refundable. You get the hosting fee back, including tax, minus that amount. The refund is requested from the client area and typically processed within one to three business days.

The domain is a separate cost from year two onwards. MilesWeb's India price list, which is the one published in full, quotes **₹899/year for .IN, ₹749/year for .CO.IN and ₹1,699/year for .COM**, plus 18% GST, billed separately from hosting. Free domains apply to the first year on 12- and 36-month plans only.

👉 [Start a MilesWeb plan with the 30-day refund window](https://my.milesweb.com/aff.php?aff=8575)

## The same offer costs different money depending on which site you land on

MilesWeb runs separate storefronts with separate currencies and separate promotions, and the numbers are not interchangeable:

- **UK (milesweb.co.uk):** Single from £0.99/mo, prices in pounds.
- **India (milesweb.in):** from **₹69/mo** on 36-month billing, quoted before 18% GST, with a renewal example of ₹149/mo for the following 36-month term. The same offers page also shows ₹99/mo for MilesWeb in a vendor-built comparison table, so confirm the figure in the cart.
- **US (milesweb.com):** shared hosting from **$1.49/mo**, with plans listing 100 websites/100 GB NVMe and 200 websites/200 GB NVMe.

Do not convert one into another to compare. Pick the storefront that bills in your currency, and check whether tax is added at checkout; India states 18% GST explicitly, while the UK pages leave the tax treatment to the cart total.

👉 [Compare the MilesWeb plans for your region](https://my.milesweb.com/aff.php?aff=8575)

## FAQ

**Can I use a coupon on a renewal?** No. Coupons apply to a new purchase, and the extra 10% covers the first billing cycle only.

**Can I stack two coupons?** No. One discount per order, per MilesWeb's FAQ.

**How do I get the three free months?** Sign up on a 3-year plan and leave every coupon field empty. The offer is applied automatically and is voided by any additional discount.

**Is the domain refundable?** No. Its registration cost is deducted from a 30-day refund.

**Is uptime 99.9% or 99.95%?** Both figures appear on MilesWeb's own pages. The guarantee row says 99.95%; the coupons page says 99.9%.

**Are coupons for new customers only?** The coupons page headline says new customers only, while its FAQ says new and existing customers can use them on a new plan. Go by what the checkout accepts.

**Can I upgrade later?** Yes, from the client area, paying the pro-rata difference for the remaining term. Shared to cloud upgrades take effect immediately without migration.

**How many sites will Single really hold?** One. If you need two, the jump to Smart is £0.90/mo at the sale rate.

## Before you pay

Match the plan to the constraint, not the price: one site and no email volume, Single. Two to five sites or a stack of client mailboxes, Smart. Fifty sites, 150 mailboxes and 3 CPU cores, Max. cPanel, 4 GB RAM, 10 MBPS IO and a 3M inode ceiling, Alpha Cloud.

Then confirm two things on the checkout page: the final total including any tax, and whether you have traded away the three free months for a coupon that saves less than they are worth. On a 3-year order, that second check is where the money is.

👉 [See the live MilesWeb pricing and pick a plan](https://my.milesweb.com/aff.php?aff=8575)
