# Payments, tax and invoices

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*Who takes the money: a merchant of record that handles VAT and invoices for you, or your own payment processor with you as the seller?*

For a solo German founder selling software to consumers in many countries, a merchant of record (MoR) such as Paddle is the default: it is legally the seller, so it collects and files EU VAT (no OSS returns), handles US sales tax and issues the invoices, for about 5% + 50¢. Use Stripe (or Mollie) with yourself as the seller when you sell mainly B2B in Germany/EU, need lower fees at volume, or need German e-invoices (XRechnung/ZUGFeRD) issued in your own name; domestic B2B e-invoicing becomes mandatory to send from 2027 (>€800k turnover) or 2028 (everyone else).

## Recommendation

- **Default:** Paddle as merchant of record for self-serve subscriptions and app licences
- **Runner-up:** Stripe Billing + Stripe Tax with you as seller, once volume makes the MoR premium (~2–3 points) worth the tax work
- **Switch when (most common):** B2B contracts → own e-invoices + SEPA; high volume → Stripe; EU-only processor → Mollie or Adyen
- **Why:**
  - Selling B2C across EU countries triggers OSS VAT returns and per-country rates; a merchant of record removes all of it
  - Sideloaded or web-distributed apps have no store billing; an MoR web checkout with licence keys or account entitlements fills that gap
  - Domestic B2B e-invoicing (send from 2027/2028) is easiest in a German accounting tool, not in payment processors.
  - Paddle is the established MoR; Lemon Squeezy is in transition to Stripe Managed Payments, and Polar is younger.
- **Choose otherwise when:**
  - Mostly German/EU business customers on contracts → own invoices (ZUGFeRD) + SEPA/Stripe/Mollie
  - High volume (roughly > €20–50k MRR) and you have a tax advisor → Stripe Billing + Tax as seller
  - Indie developer product with licence keys and you accept a younger vendor → Polar
  - EU-only processor required → Mollie (SMB) or Adyen (enterprise)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Paddle** | UK-based merchant of record for software and SaaS: checkout, subscriptions, tax, invoicing, dunning. | proprietary service | hosted | Self-serve SaaS and desktop/mobile app licences sold worldwide | large B2B contracts where a 5% cut and a third-party invoice are unacceptable |
| **Polar** | Developer-focused merchant of record (open-source platform) for SaaS, licence keys and digital products. | Apache-2.0 (platform code); service proprietary | hosted | Indie developer products and early SaaS | you need a long-established MoR for enterprise procurement |
| **Lemon Squeezy / Stripe Managed Payments** | Lemon Squeezy (MoR, acquired by Stripe 2024) and Stripe's own MoR product that is succeeding it. | proprietary service | hosted | Existing Stripe users who want MoR later | starting a new product on Lemon Squeezy in 2026 |
| **Stripe (Billing + Tax + Invoicing), you are the seller** | Payment processor with subscriptions, tax calculation and invoices in your name. | proprietary service | hosted | B2B SaaS in DACH/EU, high volume, or custom billing | you sell to consumers in many countries and don't want tax filings |
| **Mollie / Adyen** | EU payment processors: Mollie (Netherlands) for SMEs, Adyen (Netherlands) for enterprises. | proprietary service | hosted | EU-first businesses wanting an EU processor | you need global consumer reach with no tax work |
| **German e-invoicing (XRechnung / ZUGFeRD, EN 16931)** | Structured invoice formats mandatory for domestic German B2B: receiving since 2025-01-01, sending from 2027-01-01 (prior-year turnover > €800k) or 2028-01-01 (all others). | open standards; tools like Mustang (Apache-2.0), lexoffice/sevDesk (SaaS) | both | Any German seller with German business customers | pure MoR setup (the MoR issues invoices to customers; you invoice only the MoR) |

## Pros and cons

- **Paddle** (very mature (since 2012); 5% + 50¢ per transaction, no monthly fee)
  - Pros: Paddle is the seller: VAT/OSS, US sales tax and chargebacks are its problem · Your accounting sees one payout from one B2B customer (reverse charge) · Subscriptions, trials, localized pricing, invoices with VAT IDs for B2B buyers
  - Cons: Highest fee tier; currency conversion margins · Approval process; restricted categories (some AI content may be reviewed) · Customers see Paddle on statements and invoices
- **Polar** (young but growing; free tier changed to 5% + 50¢ for organizations created from 2026-05-27, paid plans lower the rate)
  - Pros: Good developer experience: SDKs, licence keys, usage-based billing, benefits · MoR tax handling like Paddle
  - Cons: Young company; extra fees for international cards, payouts and disputes · Smaller track record with tax authorities
- **Lemon Squeezy / Stripe Managed Payments** (Lemon Squeezy 5% + 50¢, still running but Stripe steers merchants to Managed Payments (public preview 2026-02))
  - Pros: Stripe infrastructure with MoR tax handling · Easy if you already use Stripe Billing
  - Cons: Product in transition: migration risk for new Lemon Squeezy merchants · Managed Payments pricing and country coverage still settling (one report: 6.4% + 30¢)
- **Stripe (Billing + Tax + Invoicing), you are the seller** (very mature; EU cards ~1.5% + €0.25, plus Billing (~0.7%) and Tax (~0.5%) fees)
  - Pros: Lowest total cost at volume, best APIs and docs · Stripe Tax calculates VAT; customer portal, dunning, SEPA debit · You own the customer relationship and invoices
  - Cons: You are the seller: OSS VAT returns, US sales-tax registrations past thresholds, chargebacks · German invoice rules and e-invoicing formats (XRechnung/ZUGFeRD) need extra tooling · US company processing payment data (DPA standard)
- **Mollie / Adyen** (both very mature)
  - Pros: EU companies; strong local methods (SEPA, iDEAL/Wero, Bancontact, Klarna) · Mollie: simple pricing per method, recurring payments · Adyen: unified commerce at scale
  - Cons: Not MoR: VAT and invoicing are yours · Mollie's subscription tooling is thinner than Stripe Billing · Adyen has volume minimums and enterprise onboarding
- **German e-invoicing (XRechnung / ZUGFeRD, EN 16931)** (law in force (Wachstumschancengesetz, §14 UStG); EU ViDA extends e-invoicing to cross-border B2B from 2030)
  - Pros: Machine-readable invoices, ready for EU ViDA reporting
  - Cons: Plain PDFs stop being valid B2B invoices for domestic sales after the transition · Many payment tools don't emit XRechnung/ZUGFeRD natively

## Traps

- Thinking Stripe Tax files taxes for you: it calculates; you still register and file (OSS, US states).
- Kleinunternehmer status and OSS: the €10,000 EU-wide B2C threshold for distance sales of digital services applies separately; check before selling abroad.
- Sending plain PDF invoices to German business customers after your e-invoicing date.
- Storing card data yourself; always use hosted checkout/elements to stay out of PCI DSS scope.
- No webhook idempotency: duplicate `invoice.paid` events grant double entitlements; key on event IDs.
- Selling subscriptions without a cancellation button: German law (§312k BGB) requires an online 'Kündigungsbutton' for consumer contracts concluded online.
- Starting a new product on Lemon Squeezy while Stripe migrates merchants to Managed Payments.
- Building fragile gap-free invoice counters: German invoices need a unique, sequential number (§14(4) no. 4 UStG), but a gap-free sequence is not required (UStAE 14.5 para. 10). Use per-series sequences, and keep the reason for any gap documented (GoBD).

## Sources

- [Paddle pricing](https://www.paddle.com/pricing), 2026-09
- [Introducing Polar Plans](https://polar.sh/blog/introducing-polar-plans), 2026-05
- [Lemon Squeezy 2026 update](https://www.lemonsqueezy.com/blog/2026-update), 2026-01
- [Stripe pricing (DE)](https://stripe.com/de/pricing), 2026
- [Mollie pricing](https://www.mollie.com/pricing), 2026
- [E-Rechnungspflicht für B2B-Umsätze (IHK Rhein-Neckar)](https://www.ihk.de/rhein-neckar/recht/steuerrecht/umsatzsteuer/e-rechnungspflicht-5931752), 2026
- [Ab 2025 müssen alle Unternehmen E-Rechnungen empfangen (IHK Dresden)](https://www.ihk.de/dresden/hauptnavigation/recht-steuern/erechnung-6232764), 2026
