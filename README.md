<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-teal-dark.png" />
  <img src="assets/banner-teal-light.png" alt="Umoh Andem. Full-stack engineer, QA and support, Uyo, Nigeria. I build apps, test them, and support the people who use them." width="100%" />
</picture>

I'm a full-stack software engineer, a QA and a support engineer in Uyo, Nigeria. I run [Kobo & Code](https://umoh.name.ng), a small studio that makes careful software for the way Nigeria works: apps that count every kobo, run on the phones people carry, and say plainly what they do with your data.

## Products

| Product                                         | What it is                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------ |
| [Ajo Ledger](https://ajo.umoh.name.ng)          | Android record book for ajo, esusu and adashe savings groups. Records only, offline  |
| [Lumen Cycle](https://lumen.umoh.name.ng)       | Android period and cycle tracker. Everything stays on the phone, no account          |
| [Solar Sales](https://solar-crm.umoh.name.ng)   | WhatsApp sales console for solar businesses: one shared inbox, quotes and follow-ups |
| [RenewalDesk](https://renewaldesk.umoh.name.ng) | Android renewals and collections desk for agencies billing clients in naira          |

## Payments work

**[`@umohpyro/better-auth-nuvion`](https://www.npmjs.com/package/@umohpyro/better-auth-nuvion)** is a [Better Auth](https://better-auth.com) plugin for [Nuvion](https://nuvion.co). A customer pays a merchant once, and the plugin moves each parent's share up the chain: a platform, a reseller, a merchant. It also covers refunds, retries and withdrawals. It is an independent beta, not an official Nuvion product, and the docs say exactly what has and has not been run against Nuvion.

- [Read the docs](https://docs.better-auth-nuvion.umoh.name.ng)
- Optional add-ons, also independent betas that never move money: [accounting](https://www.npmjs.com/package/@umohpyro/better-auth-nuvion-accounting) (CSV, QuickBooks, Xero, Sage and OFX exports, and bank statement matching), [events](https://www.npmjs.com/package/@umohpyro/better-auth-nuvion-events) (signed outbound events with a retry queue) and [Xero](https://www.npmjs.com/package/@umohpyro/better-auth-nuvion-xero) (OAuth connection that sends draft manual journals)
- [Try the live example](https://better-auth-nuvion-example.umoh.name.ng), with your own Nuvion sandbox key ([source](https://github.com/umohpyro/better-auth-nuvion-example))
- Start from a [Next.js starter](https://github.com/umohpyro/better-auth-nuvion-starter) ([live](https://better-auth-nuvion-starter.vercel.app), with your own sandbox key) or a [TanStack Start starter](https://github.com/umohpyro/better-auth-nuvion-tanstack-starter): the smallest useful app on each, MIT licensed

SDKs for the Nuvion API, independent and MIT licensed, tested against the Nuvion sandbox:

- **[Node.js and TypeScript](https://www.npmjs.com/package/@umohpyro/nuvion)** ([source](https://github.com/umohpyro/nuvion-node)): typed, no runtime dependencies, webhook verification, and `transfers.send`, which pays at most once even when the answer is lost
- **[PHP](https://packagist.org/packages/umohpyro/nuvion)** ([source](https://github.com/umohpyro/nuvion-php)): no Composer dependencies, so it runs on shared hosting and inside WordPress plugins, with webhook verification and the same `transfers->send()`
- **[Python](https://pypi.org/project/umohpyro-nuvion/)** ([source](https://github.com/umohpyro/nuvion-python)): typed, sync and async clients, webhook verification, and the same `transfers.send`
- **[Go](https://pkg.go.dev/github.com/umohpyro/nuvion-go)** ([source](https://github.com/umohpyro/nuvion-go)): standard library only, webhook verification, and the same send that pays at most once
- **[Rust](https://crates.io/crates/nuvion-unofficial)** ([source](https://github.com/umohpyro/nuvion-rust)): async on Tokio, webhook verification, and the same `transfers().send`

For Laravel, **[`umohpyro/nuvion-laravel`](https://packagist.org/packages/umohpyro/nuvion-laravel)** ([source](https://github.com/umohpyro/nuvion-laravel), [live](https://nuvion-laravel.umoh.name.ng)) takes open banking and bank transfer payments with verified webhooks. It is an early release, run on the sandbox only.

Small apps I've built on the Nuvion sandbox, each one complete enough to read and run (no real money moves):

| App                                                            | What it shows                                                                  |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [Mercato](https://mercato.umoh.name.ng) ([source][mercato])    | Every way of sending money within Nuvion, one scenario at a time               |
| [Hookline](https://hooks.umoh.name.ng) ([source][hookline])    | Register, test, inspect and verify a webhook                                   |
| [Treasury](https://treasury.umoh.name.ng) ([source][treasury]) | Holding stablecoin, a deposit address per network, and converting with a quote |
| [Remit](https://remit.umoh.name.ng) ([source][remit])          | Sending money home across currencies, with a quote and delivery tracking       |
| [Payroll](https://payroll.umoh.name.ng) ([source][payroll])    | Paying contractors abroad: FX quotes, batch payments and a timeline            |
| [Shop](https://shop.umoh.name.ng) ([source][shop])             | A small coffee store that takes card payments, with no database                |

[mercato]: https://github.com/umohpyro/nuvion-move-funds-nextjs
[hookline]: https://github.com/umohpyro/nuvion-webhook-inspector
[treasury]: https://github.com/umohpyro/nuvion-stablecoin-example
[remit]: https://github.com/umohpyro/nuvion-remittance-example
[payroll]: https://github.com/umohpyro/nuvion-payroll-example
[shop]: https://github.com/umohpyro/nuvion-ecommerce-example

Also built on the Nuvion sandbox, with the source kept private for now (the live ones take your own sandbox key):

- A **reference app** for building on the Nuvion API with Next.js 16, shadcn/ui, Prisma and SQLite.
- A **[virtual card issuing](https://cards.umoh.name.ng)** example: issue and manage cards. Live, with your own sandbox key.
- A **[marketplace](https://craftline.umoh.name.ng)** example (Craftline): one card payment split between sellers and the platform. Live, with your own sandbox key.
- A **[Hookbox](https://hook.umoh.name.ng)** webhook inbox for testing: catch every delivery, check its signature, replay it, and set the response to test retries. Live, with no account and no key; deliveries are deleted after 7 days.
- An **[onboarding](https://onboard.umoh.name.ng)** example (Vestibule): create individual and business entities, upload documents and follow the review. Live, with your own sandbox key.
- A **[SaaS onboarding dashboard](https://gangway.umoh.name.ng)** (Gangway): the same journey from the customer's side, from sign-up to a first account. Live, with your own sandbox key.
- A **[WordPress plugin](https://nuvion-wp.umoh.name.ng)** (Pay by bank for Nuvion): open banking payments in GBP and EUR straight into your own Nuvion account, as a payment form on any page or a WooCommerce checkout option. Live demo store, with your own sandbox key.
- A **[corridor tester](https://corridors.umoh.name.ng)** that runs payout, receive and funding rails across currencies against the sandbox and shows each request and response as it happens. Live, with your own sandbox key.

## Earlier

- [DietGPT](https://diet-gpt-alx-project.vercel.app): a diet bot that speaks Pidgin ([source](https://github.com/umohpyro/DietGPT)), built during my Software Engineering programme at ALX.

## What I work with

- **Build:** TypeScript, Next.js, React Native and Expo, Node.js, PHP and WordPress, Prisma, Better Auth, PostgreSQL and MySQL, Redis, Cloudflare, the WhatsApp Cloud API.
- **Test:** automated browser and API tests with Playwright, and manual testing on the mid-range Android phones people actually carry.
- **Support:** reading a failing payment or webhook until I can say why, and writing it down so the next person doesn't have to.

## GitHub in numbers

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg" />
  <img src="assets/stats-light.svg" alt="GitHub in numbers: contributions in the last year, day streak, pull requests, followers, and languages by code in public repositories. Refreshed four times a day." width="100%" />
</picture>

Most of my work is in private repositories, so the public graph understates it. The card refreshes four times a day and counts private contributions as totals only.

## Find me

[LinkedIn](https://linkedin.com/in/umohpyro) · [Medium](https://medium.com/umohpyro) · [X](https://twitter.com/umohpyro) · [hello@umoh.name.ng](mailto:hello@umoh.name.ng)
