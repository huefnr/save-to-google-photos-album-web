# Save to Google Photos Album — Website

Product, pricing, policies, and support for the **Save to Google Photos Album** Chrome extension, published with GitHub Pages.

This branch is for the free launch. New customers sign in to the extension
without payment details. The public checkout page does not execute Paddle.js.
Existing subscriptions are still managed in Paddle. The release must be
coordinated with the Worker enablement and verified against the Store build;
website copy alone does not enable free access or disable provider billing.

- Home: https://save-to-album.com/
- FAQ: https://save-to-album.com/faq/
- Privacy: https://save-to-album.com/privacy/
- Terms: https://save-to-album.com/terms/
- Refunds: https://save-to-album.com/refunds/
- Support: https://save-to-album.com/support/
- Checkout: https://save-to-album.com/checkout/

## Copy Release Gates

Run `node scripts/test-launch-copy.mjs` and the policy browser test
`node scripts/test-policy-pages.mjs` before publishing copy edits. Read
`LAUNCH_CHECKLIST.md` before public launch; `PUBLIC_LAUNCH=1 node
scripts/test-launch-copy.mjs` must pass before enabling public purchases.
