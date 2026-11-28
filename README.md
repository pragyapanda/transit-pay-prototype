# Ferrow: transit pay for riders and agencies

A clickable concept of a transit payment app and the payment gateway console behind it, for an invented US city transit agency.

**Live demo:** https://pragyapanda.github.io/transit-pay-prototype/

## Start here

Picture a rider who takes the bus and pays per trip. She should never pay more than a day pass would cost, or have to guess whether to buy one. Fare capping does that: once her rides add up to the daily cap, the rest are free. The transit agency, meanwhile, has to handle declined cards and refunds.

Ferrow tests both sides. The rider app counts each $2 ride toward a $5 daily cap and offers another card when one declines. The agency console shows every payment, why some failed, and lets staff refund.

### What to look for in 2 minutes

1. In the rider app, tap **Tap to ride** twice and watch the daily fare cap fill up, so the next ride is free.
2. Buy a 7 day pass with the test card ending 0002, see it decline, and recover with the card ending 4242.
3. Switch to **Agency console**, find your purchase at the top of the feed and refund it.

![Ferrow rider app in a phone frame on desktop, showing a wallet balance, the daily fare cap filled to $5.00 and a message that the rest of today's rides are free](docs/screenshots/rider-fare-cap.png)

## At a glance

| | |
|---|---|
| Role | Concept prototype based on a product I led. Rebuilt from scratch with invented data; the original product is private. |
| Status | Concept prototype. One static page, simulated data, no backend. |
| Tools | Built with Claude Code. Plain HTML, CSS and JavaScript in a single `index.html`. |
| Case study | https://pragya-panda.pages.dev/work/us-payments/ |

<!-- DRAFT: replace with your own words -->
I was the product manager for the US launch of the original product, a real time payments platform for transit with a rider app and the gateway behind it. I owned the roadmap, priorities and product quality end to end, including the commercial and technical integration with regional payment processors.

## Problem

Riders in a mid sized US city pay for transit in too many ways that don't talk to each other: a paper pass from one place, a reloadable card from another, cash on the bus. They have to guess up front whether a pass will pay off, and when a card declines at the gate they're stuck on the platform with no idea why.

The agency has the mirror image of that problem. Payments arrive from gates, ticket machines and an app through different channels, so finance can't see one clean view of what was authorized, what was captured, what failed and why, or what will land in the bank tomorrow. Every refund is a ticket to a vendor.

<!-- DRAFT: replace with your own words -->
The case on the original product was simple: US transit agencies needed a payment app and gateway that worked with their regional payment processors so riders could pay digitally. Once we had transaction analytics, failure rates told us which problems to fix first.

## Users and non users

The prototype is built for two people. The first is a daily rider who pays per trip and wants to stop thinking about fares. The second is someone on the agency's revenue or finance team who reconciles payments and handles refund requests.

It isn't built for unbanked or cash only riders (they need retail reload and a physical card, which is a separate track), for paratransit booking, for transit planners looking at ridership, or for the payment processor's own operations staff.

## Key decisions and tradeoffs

<!-- DRAFT: replace with your own words -->

**1. Fare capping instead of asking riders to pick a pass.** Every ride counts toward a daily cap ($5.00) and a weekly cap ($20.00). Once you've paid the cap, further rides are free. I rejected keeping passes as the main product because it pushes the risk onto riders: buy a pass and ride less than planned, and you've overpaid. Passes stay in the app for people who want a fixed price up front, but the app tells you when you don't need one.

**2. Account based ticketing, not card based.** The fare logic, balance and trip history live on the server against a rider account, and the QR code or contactless card is only a token that points to it. The alternative was storing value on the card itself, which works offline at the gate but makes capping across bus, rail and the app close to impossible, and loses the balance when the card is lost. The cost of the choice is that gates need a fast, reliable connection, or a fallback that lets riders through and settles later.

**3. Let the rider board when the wallet is short.** If a tap fails for lack of funds, the gate still opens and the fare becomes a debt on the account, with a clear prompt to settle it. Blocking at the gate was the safer option for revenue, but it strands people over two dollars and creates crowding at the gate. The exposure is capped at one fare per account before the account is blocked.

**4. Authorize at the gate, capture at end of day.** Gate taps are authorized immediately and held, then captured once the day's cap has been applied. Capturing every tap in real time would mean refunding the overcharge later, which shows up on statements as confusing extra lines. The tradeoff is that the agency's settled numbers lag the day by a batch.

**5. Decline reasons in the console, grouped by whether they're recoverable.** Insufficient funds or a timeout can be fixed by the rider in the app; an expired or blocked card can't. Splitting them tells the agency which declines a better recovery flow would win back. A single "decline rate" number was simpler but didn't point at anything to fix.

## What's faked

Everything behind the UI. There's no processor, bank, issuer or server. Taps, authorizations, captures, declines and settlement are generated in the browser from a seeded random list, and anything you do in the rider app is pushed into the console feed in memory. Refresh and it resets.

The test cards are the public test numbers 4242 4242 4242 4242 (always approves) and 4000 0000 0000 0002 (always declines). The QR code is decorative and doesn't encode anything. Fees are a made up 2.2% plus $0.05. Ferrow, Calder Bay Transit, the routes and the rider "Sam" are all invented.

## Out of scope, on purpose

PCI scope and card data handling, tokenization, and 3D Secure. Integration with a real acquirer or regional processor. Chargebacks and dispute evidence. Reduced fare programs and eligibility checks. Offline gate behavior and deny lists. Cash and retail reload. Login, account recovery and fraud scoring. Accessibility testing beyond sensible defaults.

These are the hard parts of a real launch. Leaving them out keeps the prototype about the experience questions: does capping make sense to riders, does recovery work, can finance answer "where's my money" in one screen.

## Success metrics

The north star is the share of rides paid digitally with no rider intervention (tap or scan, gate opens, nothing else to do).

Supporting metrics:

- Payment approval rate at the gate and in the app
- Recovery rate after a decline: share of declined riders who complete a payment within 24 hours
- Days to reconcile a settlement batch for the agency's finance team

Counter metric: fare revenue per rider. Capping and "board now, pay later" should raise ridership and convenience, but if revenue per rider drops faster than ridership rises, the cap is set wrong or the debt policy is being abused.

<!-- DRAFT: replace with your own words -->
For what happened on the original product (the US payment app and gateway launched and integrated with regional payment processors), see the [case study](https://pragya-panda.pages.dev/work/us-payments/); every number in this prototype is simulated.

## What I'd test next

Whether riders understand the cap before they hit it (copy test on the progress card). Whether "board now, pay later" gets settled at the same rate for regular riders and first week riders. Whether finance users trust the console's net payout number enough to stop exporting to a spreadsheet.

## What I learned

<!-- DRAFT: replace with your own words -->
Letting transaction analytics and failure rates set priorities was the most useful habit from the original product. A single decline number doesn't tell anyone what to fix, which is why the console here splits declines by whether the rider can recover. Integrating with regional processors was commercial work as much as technical work, and a PM launching payments for an agency should plan for both. I'd also put monitoring in place before launch: on a related telemetry product I defined real time dashboards and alerting so problems surfaced before riders reported them, and payments deserve the same.

## Screenshots

| | |
|---|---|
| ![Payment recovery sheet in the rider app after the test card ending 0002 is declined, offering to pay with the card ending 4242 instead](docs/screenshots/rider-payment-recovery.png) | ![Rider ticket screen with a refreshing QR code and an active 7 day pass](docs/screenshots/rider-qr-ticket.png) |
| ![Agency console with KPIs, a transaction feed showing captured, authorized, declined and refunded payments, a decline reasons breakdown and today's settlement summary](docs/screenshots/console-overview.png) | ![Refund drawer in the agency console with a partial refund of $5.00 being entered for a 7 day pass](docs/screenshots/console-refund.png) |
| ![Rider app full screen on a phone sized viewport, showing the wallet balance and daily cap](docs/screenshots/mobile-rider-home.png) | |

## Run locally

Open `index.html` in a browser. No build, no install.
