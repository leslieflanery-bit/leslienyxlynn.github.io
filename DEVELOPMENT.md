# Website review — December 21, 2026
Baseline main commit: 8d3e9a5817ccbcaba242d4d9d4af3d85f76a018f. Backup: backup/pre-reading-room-2026-12-21.

## Scope and audit
Original site is a 3.2 MB single index.html with five inline images, CNAME, no favicon, no description, OG metadata, no book detail pages, no article archive, no shop, no press resources, no social navigation. Existing CSS and content preserved; images extracted as standalone unchanged blobs. Corrected Substack destination and restored requested sign-off. All new work on development branch only. No Actions or deployment settings modified.

## Reading Room
Eight freely readable posts verified without payment or subscription gate, imported from author’s public pages (body only, no comments). Paid posts explicitly excluded: Winter solstice 2026, Author’s Note, Between the Long Nights Moon and the Promise of Birch. The Funeral Eulogy is free but requires email sign-in; link only until author supplies original. Formatting and missing article images should be checked against author originals. Source canonical URLs avoid competing with Substack in search. Manual updates only; any automation must fail closed and check public audience, never fetch subscriber-only content. A recurring synchronization job is not enabled.

## Payments (read-only)
Stripe account verified: charges and payouts enabled; card payments active. Planner accepted hosted fixed-price Payment Links. No products/prices/links created. Static shop is intentionally disabled. After explicit approval: verify account may sell books separately from Substack, use dedicated Stripe product/price ($18 USD), US-only $4.39 shipping, one unit per completed session, maximum 10 paid orders, inscription custom field, applicable tax confirmed first. Use separate sandbox to test; configure signed webhook/event-driven fulfillment for checkout.session.completed and checkout.session.async_payment_succeeded, verify payment_status and amount, handle duplicate events, failures/refunds. No API keys or customer data in GitHub. Manual dashboard reconciliation before shipping; verify inventory cap enforced and stop link when sold out. No paid tools/hosting without approval. Payment processing fees apply if launched.

## Link checks and remaining steps
Substack archive and public articles verified. LinkedIn confirmed through search. Amazon short links did not resolve and their order not known; retain existing Amazon destinations plus independently found retailer listings. Goodreads bot gate; Facebook, TikTok, YouTube channel and live domain inaccessible to web verification. vidIQ has no connected YouTube channel; no paid credits spent. Video embed component prepared, but needs confirmed public video IDs before enabling. Past gathering photos and dates absent; archive section ready. Verify publication photo rights and final author press materials. Review social preview with actual Facebook share debugger after approved deployment. No made-up reviews, quotes, uploads, or past events.

## Launch gate
Review branch locally via static HTTP server. Check every page at mobile and desktop, confirm article text and images, verify all external links especially Amazon/YouTube, test subscription embed. Do not merge or publish until Leslie approves. Checkout requires separate approval and sandbox test.
