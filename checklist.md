Made by the team behind [Affilumo](https://affilumo.com)

# Stripe Affiliate Program Launch Checklist

A practical checklist for launching an affiliate program for a subscription SaaS business with Stripe. Use it to define your rules, connect referrals to paid invoices, and avoid disputes when subscriptions change.

## 1. Define the program before choosing software

Write down the answers to these questions:

- Who can become an affiliate?
- Which customers, regions, or industries are excluded?
- Is self-referral prohibited?
- Does a referral need to be a new customer?
- What counts as a conversion: signup, trial start, paid invoice, or retained subscription?
- How long does the referral cookie or referral code remain valid?
- Can one customer be attributed to more than one affiliate?
- What happens when a customer cancels, receives a refund, or disputes a payment?

For subscription businesses, paying on a paid Stripe invoice is usually easier to audit than paying on a free trial or an unverified signup. Document the rule in plain language so affiliates can explain it accurately.

## 2. Choose a commission model

Pick one model and test it against several realistic customer journeys.

### Recurring commission
The affiliate receives a percentage of eligible subscription revenue for a defined period, such as the first 12 months. This aligns incentives with retention but requires accurate recurring affiliate commissions and clear rules for refunds.

### One-time commission
The affiliate receives a fixed amount or percentage after the first successful payment. This is simpler to forecast and administer, but it may provide less incentive to refer customers who need onboarding help.

### Hybrid commission
Pay a smaller first-payment commission followed by a limited recurring commission. This can balance acquisition cost and long-term partner motivation.

For every model, define the commission base. State whether it includes discounts, taxes, credits, add-ons, setup fees, and payment processor fees. A useful formula is:

`eligible revenue = paid invoice subtotal - excluded items - refunded amount`

## 3. Map Stripe events to affiliate states

Create a small event map before implementation or configuration:

| Stripe event or state | Affiliate action |
| --- | --- |
| Referral captured | Store affiliate ID, campaign, and timestamp |
| Customer created | Associate customer with the referral record |
| Invoice paid | Create a pending commission |
| Invoice payment failed | Do not approve the commission |
| Invoice refunded | Reverse the related commission amount |
| Subscription canceled | Stop future recurring commissions according to the program terms |
| Charge disputed | Hold or reverse the related commission |

Use an immutable commission record with the invoice ID, customer ID, affiliate ID, currency, amount, status, and source event. Idempotency matters: processing the same Stripe event twice must not create duplicate commissions.

## 4. Set approval and payout rules

Decide how long commissions remain pending. A 14 to 30 day hold can give your team time to account for refunds, failed payments, and fraud reviews. Record the approval date and the reason for any manual adjustment.

Define a minimum payout threshold and supported payout methods. Collect the legal and tax information required in the countries where you operate. Publish a payout schedule, such as monthly payouts for balances approved by the last day of the previous month.

Your affiliate payout policy should answer:

- What is the minimum payable balance?
- When is the balance considered approved?
- Which currencies are supported?
- Who pays transaction or currency-conversion fees?
- What happens to balances after an account is closed?
- How are negative adjustments handled?

## 5. Prepare the affiliate experience

Give affiliates a simple portal or reporting view that shows clicks, referred signups, paid invoices, pending commissions, approved commissions, reversals, and payouts. Include the attribution window and commission status definitions.

Provide reusable assets:

- A short product description
- Ideal customer profile
- Approved claims and prohibited claims
- Email and social copy
- Referral link or code instructions
- FAQ for billing, refunds, and cancellations
- Contact process for disputed attribution

Avoid promising commissions before the related payment is confirmed. Affiliates should be able to distinguish pending earnings from payable earnings.

## 6. Test before launch

Run test cases for:

- A new customer using an affiliate link
- A returning customer using a different link
- A trial that never converts
- A paid invoice followed by a full refund
- A partial refund
- A failed recurring invoice that later succeeds
- A canceled subscription
- A duplicate webhook delivery
- A currency different from the affiliate’s payout currency
- Two affiliates claiming the same customer

For each case, compare the Stripe invoice, attribution record, commission ledger, and affiliate report. Keep a record of expected and actual outcomes.

## 7. Review program health monthly

Track conversion rate, approved commission rate, refund rate, reversal rate, time to payout, active affiliates, revenue per affiliate, and customer retention by affiliate source. Review unusual spikes in clicks, signups, or low-quality accounts.

A good affiliate program is easy to understand, auditable from payment records, and fair when billing changes. Revisit the rules after the first 30 and 90 days using real customer and payout data.
