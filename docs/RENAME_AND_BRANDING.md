# Renaming to Sazvio

## In this project (done)
- Site name, page titles, footer and docs now say Sazvio. The header and footer use your logo
  (`public/logo-horizontal.png` for light backgrounds, `public/logo-horizontal-light.png` for the dark footer),
  and `public/favicon.png` is the browser tab icon. To change the logo later, replace those files, keeping the names.
- The main dark colour (`ink` in `tailwind.config.js`) is now your logo green, `#0f3729`. Change that one line to go back to charcoal.
- Your logo's tagline reads "CRAFTED FOR WHATS's NEXT". That looks like a typo (should be "WHAT'S"). Fix it in the
  original artwork before using the full logo with the tagline anywhere (packaging, social, Shopify).

## Shopify store name (yes, you can change it)
1. **Store name** (shown in emails, checkout, invoices): Shopify Admin > Settings > Store details (or General) > Store name.
2. **Logo and colours in Shopify:** Settings > Brand (logo, colours, slogan) and Checkout > Customize > Branding, so
   checkout and emails match the site. Upload the PNG logos from `public/`.
3. **Email sender and templates:** Settings > Notifications. Update the sender name and any template text that has the old name.
4. **Policies:** Settings > Policies. Replace the old name in refund, shipping, privacy and terms text.
5. **Payment gateway and business details:** if you use Razorpay or a similar gateway, make sure your registered business
   name and any statement descriptor still match what you tell customers. A mismatch can cause verification questions.

## The myshopify.com address (optional, and riskier)
Your store address is `<something>.myshopify.com`. You can change it in Settings > Domains, but everything that uses the old address breaks until updated:
- GitHub variable `VITE_SHOPIFY_STORE_DOMAIN` (then re-run the deploy workflow) and your local `.env`
- `SHOPIFY_STORE_DOMAIN` on the newsletter function host
- `VITE_ACCOUNT_URL` if you set it
Test the Storefront token and checkout straight after. I'm not sure how long Shopify keeps redirecting the old address, so don't rely on it.
**Better option:** buy a custom domain (e.g. sazvio.com) and set it as primary in Settings > Domains. Customers then see
your brand on checkout and account pages, and the myshopify address can stay as is.

## GitHub repo and Pages address (optional)
The repo is still named `simply-wrap`, so the site stays at `simplywrap26-coder.github.io/simply-wrap/`.
If you rename the repo (Settings > General > Repository name), also update `VITE_BASE_PATH` in
`.github/workflows/deploy.yml`, `homepage` in `package.json`, and the git remote, then redeploy.
