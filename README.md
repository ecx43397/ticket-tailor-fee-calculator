# Ticket Tailor fees calculator: work out what you really keep per ticket

**Quick answer:** in the US, Ticket Tailor’s pay-as-you-sell price is **$0.85 per paid ticket**, with card processing extra. Using Stripe’s standard US rate of **2.9% + $0.30 per order**, a $25 ticket sold in its own order leaves you **$23.125 before any tax on Ticket Tailor’s fees**. Depending on when a calculator rounds, that appears as **$23.12 or $23.13**.

Prepaid credits reduce the $0.85 part, not Stripe’s fee. Credits cost less per ticket at higher volumes, never expire, and can be topped up automatically.

[👉 Open Ticket Tailor and choose your pricing option](https://get.tickettailor.com/vjqvj0rq0zgm)

*Affiliate disclosure: links in this article are affiliate links. If you buy through them, I may earn a commission. The calculations below are the same whichever link you use.*

## Ticket Tailor plans and prices

The prices below were checked against Ticket Tailor’s current pricing information in December 2026. Ticket Tailor displays pricing in your selected currency, so make sure you are comparing the US, UK or euro pricing page with your actual box-office currency.

| Plan or add-on | Current price | Billing and key differences | Get it |
| --- | ---: | --- | --- |
| Free tickets | £0 / $0 for up to 5,000 free tickets per year | Regular free tickets use no credits within this fair-use allowance. Seating charts use extra usage even for free tickets. Above the allowance, contact Ticket Tailor for pricing. | [ Start with free tickets](https://get.tickettailor.com/vjqvj0rq0zgm) |
| Pay as you sell — US | $0.85 per paid ticket, plus payment processing | No contract and no prepayment. One paid ticket normally equals one charge or credit. Taxes may be added to Ticket Tailor’s invoice. | [ Choose US pay as you sell](https://get.tickettailor.com/vjqvj0rq0zgm) |
| Pay as you go — UK | £0.60 per ticket + VAT, plus payment processing | The UK equivalent of pay as you sell. Payment-processing fees go to your payment provider, not Ticket Tailor. | [ Choose UK pay as you go](https://get.tickettailor.com/vjqvj0rq0zgm) |
| Prepaid ticket credits | Discounted amount per credit; US examples run from $0.70 for a small pack down toward $0.30–$0.34 at high volume | One credit normally covers one paid ticket. Credits have no expiry date, and you can automate top-ups. You can also set your account to use pay-as-you-sell pricing after the balance reaches zero. | [ Check the live credit calculator](https://get.tickettailor.com/vjqvj0rq0zgm) |
| White labelling | $49 per month in US pricing references | An optional branding add-on, not required to sell tickets. Confirm currency and current availability before adding it. | [ Review Ticket Tailor add-ons](https://get.tickettailor.com/vjqvj0rq0zgm) |
| Custom domain | $8 per month in US pricing references | Optional domain add-on. Confirm the current price in your box office before buying. | [ Review the custom-domain option](https://get.tickettailor.com/vjqvj0rq0zgm) |

The first five tickets sold on a new account are free as a one-off starter offer. That does not mean the sixth ticket triggers a monthly subscription: there is still no contract for normal ticket sales.

Registered charities receive **50% off Ticket Tailor’s fees**. Payment-processing fees still apply. Ticket Tailor also lists discounts for B Corps, PTAs and not-for-profits, plus discretionary discounted pricing for qualifying low-price tickets.

## The calculator formula that actually matches your event

For a simple event selling identical tickets, with you absorbing the fees, use this:

**Money you keep = ticket revenue − Ticket Tailor fees − payment-processing fees**

For US sales on Stripe, where every ticket costs the same and uses one unit of Ticket Tailor usage:

- **Ticket revenue** = ticket price × number of tickets
- **Ticket Tailor fees** = number of tickets × effective Ticket Tailor cost per ticket
- **Stripe percentage fee** = 2.9% × total ticket revenue
- **Stripe fixed fee** = $0.30 × number of orders

That last line is important. The 30 cents is generally **per order**, not per ticket. A calculator that applies it separately to every ticket is giving you a cautious estimate, but it will overstate your fees when buyers purchase in groups.

For a spreadsheet, with ticket price in `B2`, tickets sold in `B3`, number of orders in `B4`, and effective Ticket Tailor cost per ticket in `B5`, this US formula calculates what you keep before taxes and refunds:

text
=B2*B3-B3*B5-(0.029*B2*B3+0.3*B4)


Use the actual processing rate if you are not on Stripe’s standard US-card pricing, or if you sell outside the US.

## Single-ticket calculations at common prices

These figures assume US Stripe processing of 2.9% + $0.30, one ticket per order, pay-as-you-sell pricing, and no extra usage for seating, payment plans or products.

| Ticket price | Ticket Tailor fee | Stripe fee, unrounded | Total fees | You keep, unrounded |
| ---: | ---: | ---: | ---: | ---: |
| $10 | $0.85 | $0.59 | $1.44 | $8.56 |
| $25 | $0.85 | $1.025 | $1.875 | $23.125 |
| $50 | $0.85 | $1.75 | $2.60 | $47.40 |
| $100 | $0.85 | $3.20 | $4.05 | $95.95 |

This is why Ticket Tailor can look especially inexpensive on higher-priced tickets and merely good on cheap ones. Its platform charge is fixed in currency, rather than a percentage of the ticket. On a $100 ticket, $0.85 is less than 1% of the price. On a $10 ticket, it is 8.5%, before processing.

### Why different calculators give you $23.12 or $23.13

Both can come from the same fees:

- Deduct the rounded components: $25 − $0.85 − $1.03 = **$23.12**.
- Deduct everything without intermediate rounding: $25 − $1.875 = **$23.125**, which rounds to **$23.13**.

For a 100-ticket event where every buyer purchases separately, rounding each ticket’s processing fee to $1.03 produces $188 in estimated fees and $2,312 kept. Calculating the unrounded Stripe charges first gives $187.50 in fees and **$2,312.50 kept**.

The half-dollar difference is rounding, not a hidden Ticket Tailor charge. For larger events, calculate the order totals first and round the final amount.

## What changes when buyers order multiple tickets?

Suppose four people buy one $25 ticket each, but all four tickets are purchased in one order.

- Ticket revenue: **$100**
- Four Ticket Tailor charges at $0.85: **$3.40**
- Stripe’s percentage fee: 2.9% × $100 = **$2.90**
- Stripe’s fixed charge: **$0.30 once**
- Total fees: **$6.60**
- You keep: **$93.40**, or **$23.35 per ticket**

If those same four tickets arrive in four separate orders, the four 30-cent charges add $1.20 to processing instead of $0.30. You would keep **$92.50**.

For a realistic forecast, divide expected attendance by expected tickets per order. A family-friendly event where orders commonly contain three or four tickets will usually have a lower fixed-processing cost per ticket than an event where almost everyone buys alone.

## Prepaid credits: prices and the mistake to avoid

US credit pricing gets cheaper with volume. The following are the published pack benchmarks; very large-volume pricing is advertised from **$0.30 per credit**, so check the live credit calculator for your exact quantity.

| US credit quantity or tier | Platform cost per credit | Pay-as-you-sell saving per ordinary paid ticket |
| ---: | ---: | ---: |
| Pay as you sell, no credits | $0.85 | — |
| 100 credits | $0.70 | $0.15 |
| 500 credits | $0.60 | $0.25 |
| 1,000 credits | $0.52 | $0.33 |
| 5,000 credits | $0.43 | $0.42 |
| 10,000 credits | $0.39 | $0.46 |
| 20,000-credit tier | $0.34 | $0.51 |

These savings apply to Ticket Tailor’s fee only. Stripe still takes its percentage and fixed order charges.

The mistake is comparing credit price with pay-as-you-sell price without checking **credit usage**. A seated paid ticket uses two units: one for the reservation and one for the ticket. On a $0.52-per-credit pack, the Ticket Tailor cost of that seated ticket is therefore **$1.04**, not $0.52.

Credits also do not cover Stripe, PayPal or Square processing. Once your credit balance reaches zero, further sales move to pay-as-you-sell pricing unless you have arranged an automatic top-up. Ticket Tailor offers auto-renewal monthly or when the balance gets low, including a threshold of 25 credits or fewer.

A sensible buying rule is to estimate the tickets you are confident you will sell, not merely the tickets you hope to sell. Credits do not expire, which reduces the risk of buying too early, but buying a large pack rarely makes sense if your effective per-ticket saving is only a few cents and you would rather keep the cash.

[👉 Compare credits with pay as you sell in your box office](https://get.tickettailor.com/vjqvj0rq0zgm)

## Charges that a basic fee calculator leaves out

Ticket Tailor’s help documentation defines charges in units of usage. One ordinary paid ticket equals one usage, but several other activities consume usage too.

| Activity | Ticket Tailor usage charged | What that means for your calculation |
| --- | ---: | --- |
| Ordinary free ticket within fair usage | 0 | Normally free up to the annual allowance |
| Free ticket with a seating reservation | 1 | “Free” does not mean credit-free when seats are reserved |
| Paid seated ticket | 2 | Two credits, or two pay-as-you-sell charges |
| Ticket sold on a payment plan | 2 total | One for the ticket and one extra for the payment plan; fees are charged when the order is placed |
| Product sold alongside a ticket | 1 per product | A £10 ticket plus a £10 T-shirt creates two usage charges, not one |
| Ticket issued through the API | 1 | Applies even when the ticket itself is free |
| Imported ticket | 1 | Applies even when you import a free ticket |
| Paid bundle | One per ticket in the bundle | A bundle is not charged as a single ticket merely because it is sold in one transaction |
| Qualifying low-price ticket | 0.5 | Available by application for tickets under £5/$5, including booking fees and taxes |
| Donation | 0 | Ticket Tailor’s own usage charge is free; processing may still apply |

The low-price threshold includes booking fees and taxes. At ordinary US pay-as-you-sell pricing, 0.5 usage works out to **$0.425** in Ticket Tailor fees, though you still pay processing. Because the discounted pricing is discretionary and requires an application, do not build it into a budget until it has been approved for your account.

For a more complicated event, calculate **total usage first**, multiply by your per-credit cost, and only then add processing. That avoids quietly pricing a seated, payment-plan or merchandise order as an ordinary ticket.

## Payment processing can matter more than the platform fee

Ticket Tailor does not process the payment itself. The money goes directly to your own Stripe, PayPal or Square account, and your processor determines settlement timing, currency conversion and most processing terms.

For Stripe, published examples include:

| Market or card type | Stripe fee example |
| --- | ---: |
| Standard US card | 2.9% + $0.30 |
| US account, international card | 4.4% + $0.30 |
| US account, currency conversion required | 5.4% + $0.30 |
| Standard UK card | 1.5% + £0.20 |
| Standard European Economic Area card | 1.5% + €0.25 |

PayPal and Square have their own rates, which can differ by card, payment method and country. If your audience is international, do not use 2.9% + $0.30 across the whole event. Either estimate the mix of domestic and international payments or run separate totals for each segment.

On a $25 US ticket, raising the processing rate from 2.9% to 4.4% for international cards adds another **$0.375** in percentage fees. That can cost more than the saving from moving from a 500-credit pack to a 1,000-credit pack.

## Should you absorb the fees or pass them to buyers?

Ticket Tailor does not automatically add its fees to the buyer’s checkout total. By default, you absorb them. You can instead create your own per-ticket booking fee, per-order transaction fee, or both.

Absorbing them keeps the advertised ticket price clean. Passing them on protects your net revenue, but buyers see a higher checkout total. You can also cover only part of the cost—for example, adding a round booking fee rather than an awkward amount designed to the cent.

If you pass fees on, remember that processing is normally calculated on the **amount actually charged to the card**, including the booking fee. Adding exactly $0.85 does not completely recover your costs if that $0.85 itself is subject to processing.

For US dollar events, Ticket Tailor displays the total price including booking fees up front in line with the US FTC’s fee rule, which took effect on **May 12, 2025**. Ticket Tailor also advises US sellers to avoid separate per-order transaction fees and instead build extra costs into the ticket price. That is a practical checkout consideration as well as a fee-calculation one: a single all-in ticket price is easier for buyers to understand.

To calculate a ticket price that nets a target amount under US pay-as-you-sell pricing, use:

**Required ticket price = (target net + Ticket Tailor fee + fixed processing charge) ÷ (1 − processing percentage)**

To net exactly $25 from one ticket in its own order:

**(25 + 0.85 + 0.30) ÷ 0.971 = $26.93**

That gives $24.99963 before final rounding, so **$26.93** is enough on exact arithmetic. Charging **$26.94** leaves a little rounding cushion and is what many calculators recommend.

## Refunds and cancellations can change your real cost

Ticket Tailor’s own ticket fees are not refunded, even when an event is cancelled. You can refund buyers the full amount or keep the booking fees you added, but that choice does not restore Ticket Tailor’s platform fees.

Before estimating profit, decide whether your budget includes a refund reserve. For an event with meaningful cancellation risk, a simple approach is to calculate:

- fees on all tickets sold, because those fees are not assumed to come back;
- expected payment-processing losses according to your processor’s current refund terms;
- any venue, production or staff costs that will not be recovered.

A calculator showing “net per ticket” only describes a completed, non-refunded sale. It is not your final event profit.

## How Ticket Tailor compares at $25 per ticket

The fairest comparison separates the platform charge from card processing and states whether fees are included. The following examples assume one $25 US ticket per order and standard US Stripe processing where that processing is additional.

| Platform or model | Fee basis in this example | Approximate cost per ticket | Approximate amount kept |
| --- | --- | ---: | ---: |
| Ticket Tailor pay as you sell | $0.85 plus 2.9% + $0.30 processing | $1.88 | $23.12–$23.13 |
| Ticket Tailor with 100 credits | $0.70 plus processing | $1.73 | $23.27–$23.28 |
| Eventbrite | 3.7% + $1.79 per ticket, plus processing | $3.74 | $21.26 |
| Humanitix | 5% + $1.29 per ticket, processing included | $2.54 | $22.46 |
| TixFox | $0.39 platform fee plus 2.9% + $0.30 processing | $1.42 | About $23.59 |

Ticket Tailor is substantially cheaper than Eventbrite’s listed fee structure in this straightforward US example, and its flat-fee model also beats percentage-heavy fees on expensive tickets. Eventbrite can still make sense for an organiser who values its marketplace and discovery audience enough to pay for them; Ticket Tailor is primarily the ticket-selling system, not a promise to supply the audience.

A per-ticket competitor such as TixFox can undercut Ticket Tailor’s ordinary pay-as-you-sell rate. Ticket Tailor becomes more competitive when you use suitable prepaid credits, qualify for charity or low-price discounts, or place enough value on its established features and integrations. Humanitix’s pricing may appeal to organisers whose priorities extend beyond finding the lowest numerical fee.

Those comparisons only cover fees. Before choosing, compare seating, widgets, check-in, integrations, customer support and the payment experience your buyers will actually use.

## Which Ticket Tailor option should you choose?

**Pay as you sell** is the easy starting point for a first event, an uncertain launch or a small number of sales. The $0.85 US rate is higher than prepaid credits, but there is no large pack to buy upfront. You can switch your buying strategy later.

**Prepaid credits** suit organisers with a reasonably predictable sales volume. Calculate your saving from the effective credit usage of your event, especially if you sell assigned seats. A 1,000-credit pack at $0.52 saves $0.33 against pay as you sell on each ordinary ticket, or $330 across 1,000 such tickets, before considering tax and processing.

**The 50% charity discount** changes the arithmetic enough to recalculate rather than rely on generic comparisons. Ticket Tailor’s discounted platform charge and a lower-cost competitor’s processing can produce a different answer from standard pricing.

**For free events**, stay within the 5,000-free-ticket annual allowance and avoid unnecessary seating reservations if you want zero credit usage. Seat maps are useful, but a free seated ticket still consumes one unit of usage.

If you are ready to set up your box office, the live pricing and credit calculator will show the options in your own currency:

[👉 Get started with Ticket Tailor and check your exact fees](https://get.tickettailor.com/vjqvj0rq0zgm)

Before paying, check four things in your account: the currency shown, whether your prices include VAT or other applicable tax, your actual credit usage per order, and your payment processor’s rate for the cards your buyers use. Those four checks will usually matter more than the last cent of difference between two fee calculators.
