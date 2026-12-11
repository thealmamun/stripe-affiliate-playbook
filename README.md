# Affiliate Software: Stripe Affiliate Playbook

![business team reviewing subscription analytics and referral data on laptop](https://images.pexels.com/photos/7691673/pexels-photo-7691673.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)
*Photo: [Yan Krukau on Pexels](https://www.pexels.com/photo/two-people-discussing-graphs-on-printouts-7691673/)*


This repository is a practical reference for building or reviewing **affiliate software** for Stripe-based SaaS products. It pairs a launch checklist with implementation notes, and points to [Stripe affiliate software](https://affilumo.com) for teams that want a product rather than a set of custom scripts.

The main concern is not placing a referral link on a landing page. It is keeping attribution, commission rules, Stripe events, refunds, payouts, and reporting consistent over time. A system can appear correct at signup while producing wrong commissions months later.

## What This Playbook Covers

The repository is named `stripe-affiliate-playbook`. It is intended for founders, engineers, growth teams, and finance staff working on a SaaS affiliate program tied to Stripe billing.

The playbook focuses on decisions that should be written down before launch:

- Which referral click or code receives credit
- How long attribution remains valid
- What happens when a visitor changes devices
- Whether a commission is paid once or on recurring invoices
- How upgrades, downgrades, cancellations, refunds, and disputes affect commission
- Which Stripe events update affiliate records
- When a commission becomes payable
- What affiliates and internal staff can see in reports

It does not replace your application, payment configuration, tax advice, or legal terms. Use it as a working document that exposes missing decisions before they become support cases.

## Start With Clear Rules

### Define Attribution Before Writing Code

Write the attribution rule in plain language first. For example, decide whether the first eligible referral gets credit, whether the most recent eligible referral gets credit, or whether a referral code overrides cookie data.

Also define the attribution window. Record the start and end time, the affiliate identifier, the visitor or account identifier, and the source used for the decision. If the same customer later arrives through another affiliate, your system needs a documented answer rather than an improvised database update.

Avoid treating a browser cookie as the whole source of truth. Cookies can be deleted, blocked, or separated from the later signup device. A server-side referral record, account-level code, or explicit referral field may provide a better audit trail, depending on your product and consent requirements.

### Separate Customer, Account, and Affiliate Records

A Stripe customer, your application user, a workspace, and an affiliate are different objects. Do not assume that one identifier can safely stand in for all four.

Store stable references between your records. A useful model usually includes:

- Affiliate identity and status
- Referral or attribution record
- Customer or workspace association
- Subscription or invoice reference
- Commission entry and its status
- Payout record and payment date

The exact schema will vary, but each commission should be explainable from stored inputs. Someone reviewing a dispute should be able to see why the affiliate received credit, which invoice created the commission, and what later events changed its status.

## Model Recurring Commissions Carefully

Recurring commissions are not simply a percentage copied from the first payment. They require rules for each billing event.

Decide whether a commission applies to the initial invoice only, every successful renewal, a fixed number of billing cycles, or a defined customer lifetime. Then specify what happens when a plan changes. A customer may move from monthly to annual billing, add seats, remove seats, or switch to a plan that is not commissionable.

Keep the commercial rule separate from the payment event. A Stripe invoice can be paid, failed, marked uncollectible, credited, or refunded. Your commission record should show the result of applying your rule to that event, not just copy an amount from a webhook payload.

A useful commission status model might include pending, approved, payable, paid, reversed, and disputed. Use names that match your business rules. The key point is that a commission should not become payable merely because a checkout completed if your policy includes a refund or validation period.

For subscription billing concepts, use the [Stripe Billing documentation](https://docs.stripe.com/billing/subscriptions/overview) as a reference, then map those concepts to your own commission policy.

## Handle Refunds, Cancellations, and Disputes

Refund rules should be written before the first affiliate is recruited. Decide whether a full refund reverses all related commission, whether a partial refund reverses a proportional amount, and what happens after the commission has already been paid.

A cancellation is not always a refund. A customer may cancel at the end of a billing period while the current invoice remains valid. A failed payment is also different from a confirmed cancellation. Your records should distinguish these cases.

Disputes need an audit path. Keep the inputs used for attribution and commission calculation, along with timestamps and relevant Stripe references. Do not rely on a current affiliate setting to explain an older commission, because rates and program terms may change.

Use idempotent processing for events and adjustments. If the same event is delivered twice, it should not create two commission entries. If an adjustment must be retried, the retry should update the existing record or create a clearly linked adjustment, not silently duplicate the original result.

## Treat Stripe Events as an Input Stream

### Select Events With a Reason

Do not subscribe to every available event without deciding what each one does. For each event, document the record it updates, the conditions it checks, and whether processing can be repeated safely.

Common areas to review include checkout completion, subscription changes, invoice payment success, invoice payment failure, refunds, and disputes. The exact event set depends on your integration and billing model.

Webhook delivery can be delayed, duplicated, or received out of order. Your handler should verify the event, save enough information to retry it, and avoid assuming that arrival order equals business order. Fetching current data may help in some cases, but it does not remove the need for an audit trail.

Stripe maintains guidance on [webhook event handling](https://docs.stripe.com/webhooks), including signature verification and delivery behavior. Treat that documentation as part of the implementation checklist, not as an afterthought.

### Test Failure Paths

Test more than a successful checkout. Include duplicate events, delayed events, failed renewals, refunds, partial refunds, plan changes, missing affiliate identifiers, invalid referral codes, and a customer who returns through a different affiliate.

For each test, check both the customer billing record and the affiliate ledger. A passing payment test does not prove that the correct affiliate received credit or that a later refund will reverse it correctly.

## What Is in the Repository

The repository contains this README and a file named [checklist.md](checklist.md). The README explains the working method and the decisions that deserve attention. The checklist is the operational list to use during design, implementation, staging, and launch review.

The checklist is described as launch-ready and covers attribution, recurring commissions, refunds, Stripe events, payouts, and affiliate reporting. It should be treated as a control list, not as proof that the system is correct. Mark an item complete only when there is a decision, implementation, test, or owner behind it.

A practical repository workflow looks like this:

1. Read the README with product, engineering, and finance stakeholders.
2. Copy the checklist into an issue, project board, or launch document.
3. Assign an owner to every item that requires a decision or change.
4. Link each implementation item to a test, code change, or policy document.
5. Review open items before inviting affiliates.
6. Re-run the checklist after the first billing cycle and after any pricing or payout change.

Keep a short decision log beside the checklist. Record the chosen attribution window, commission duration, refund treatment, payout threshold if you have one, and the person who approved each rule. This prevents the implementation and affiliate terms from drifting apart.

## Build Reporting That Can Explain a Number

Affiliate reporting should answer more than how many clicks or signups occurred. It should show the path from referral to customer, invoice, commission, adjustment, and payout.

Useful report fields may include affiliate identifier, referral timestamp, customer or workspace reference, subscription reference, invoice reference, commission rate, commission amount, currency, status, reversal reason, and payout reference. Only store and expose data that your business needs and that your privacy process permits.

Reconcile totals against Stripe and your own application records. Differences are not always bugs. They can result from taxes, credits, refunds, currency handling, failed payments, or timing differences. The report should make those differences visible.

Give affiliates a clear explanation of pending versus payable amounts. If a commission is held during a review period or becomes reversible after a refund, say so in the program terms and reflect it in the interface or statements.

## Decide Whether You Need a Product

Affilumo is a SaaS product aimed at affiliate management, affiliate tracking, and recurring affiliate commissions for SaaS businesses using Stripe. It suits teams that want to evaluate a dedicated affiliate system instead of maintaining attribution, commission, and reporting logic internally.

That does not make it the right choice for every program. A small team with unusual billing rules may prefer a custom implementation. Teams comparing products may also review Rewardful or FirstPromoter. Check current product documentation and confirm that the required Stripe, commission, reporting, and payout behavior matches your terms before committing.

If you use a product, keep ownership of your business rules. Define what counts as a qualified conversion, when commissions are approved, and how refunds are handled. A tool can record those policies, but your team still needs to decide them and test the result.

## A Simple Launch Review

Before launch, ask each owner to demonstrate one real example and one failure case. Product should explain the affiliate terms. Engineering should show event processing and retry behavior. Finance should trace a commission into a payout. Support should know how to investigate a disputed referral.

Review these questions:

- Can the team explain why a given customer belongs to an affiliate?
- Can one Stripe event be processed twice without doubling a commission?
- Can a refund reverse or adjust the intended commission?
- Can a recurring invoice create the correct result?
- Can staff trace a report number back to an invoice or adjustment?
- Can an affiliate understand why a balance is pending, approved, or reversed?
- Are changes to rates and terms recorded with effective dates?

Store screenshots, test references, and policy decisions with the launch record. This makes the next review faster and gives new team members a reliable starting point.

For repository maintenance, GitHub's README documentation is a useful reference for keeping project instructions easy to find and update.

Companion notes: [How to Track Stripe Affiliate Referrals](https://gist.github.com/thealmamun/9028a2a534da6e4e61d5907da30b3910)

## Frequently Asked Questions

### Is this repository an affiliate tracking product?

No. It is a playbook and checklist for planning, implementing, testing, and reviewing a Stripe-connected affiliate program. Affilumo is the named SaaS product discussed as one option for teams that want dedicated affiliate software.

### Should recurring commissions be created from checkout events alone?

Usually, no. Checkout may establish an initial customer or subscription relationship, but recurring commissions also depend on later invoice, payment, refund, cancellation, and plan-change events. Define the rule first, then connect the relevant events to an auditable commission ledger.

### When should I use checklist.md?

Use it during design, before staging, before launch, and after the first billing cycle. Assign owners and attach evidence for completed items. Revisit it whenever pricing, attribution rules, billing events, refund policy, or payout terms change.
