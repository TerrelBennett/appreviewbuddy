# AppReview Buddy — Setup Guide

Three files matter:

- `appreview-buddy.html` — the app. **Rename it to `index.html` when you deploy** (the privacy/terms pages link back to `index.html`)
- `privacy.html`, `terms.html` — legal pages, linked from the footer
- `functions/index.js` + `functions/package.json` — the Cloud Function that runs the analysis and enforces the free limit
- `firestore.rules` — security rules

## 1. Firebase project basics

1. Firebase Console → Project settings → Your apps → add a **Web app**, copy the config object, and paste it over the `PASTE_YOUR_...` placeholders near the top of the `<script>` in `appreview-buddy.html`.
2. **Authentication** → Sign-in method → enable **Email/Password**.
3. **Firestore Database** → Create database (production mode).
4. Firestore → Rules tab → paste the contents of `firestore.rules` → Publish.

> Note: Cloud Functions and the Stripe extension require the **Blaze (pay-as-you-go)** plan. Light usage typically stays within the free tier.

## 2. Stripe + the extension

1. Create a [Stripe](https://dashboard.stripe.com) account. In **Products**, create "AppReview Buddy Pro" with a **recurring $29/month** price. Copy the price's API ID (`price_...`).
2. Paste it into `STRIPE_PRICE_ID` in `appreview-buddy.html`.
3. Firebase Console → **Extensions** → install **Run Payments with Stripe** (`invertase/firestore-stripe-payments`). During install:
   - Customer collection: `customers` (default)
   - Products collection: `products` (default)
   - Sync new users to Stripe: optional
   - Provide your Stripe **restricted API key** as prompted
4. Follow the extension's post-install steps to add the **webhook** in Stripe (the extension shows the exact URL and events). This webhook is what writes `customers/{uid}/subscriptions` — the app treats any `active` or `trialing` subscription as Pro.

## 3. Add your OpenAI API key (server secret)

The analysis is AI-first (gpt-4o-mini) with the keyword engine as automatic fallback. Your key lives only on the server:

```bash
firebase functions:secrets:set OPENAI_API_KEY
# paste your sk-... key when prompted
```

Never put this key in the HTML file.

## 4. Deploy the Cloud Function

```bash
npm install -g firebase-tools
firebase login
cd <this folder>
firebase init functions   # choose "Use an existing project", JavaScript, skip overwriting index.js/package.json
cd functions && npm install && cd ..
firebase deploy --only functions
```

The function deploys to `us-central1`. If you change the region, also pass it to `getFunctions(app, "your-region")` in the HTML.

## 5. Test the whole loop

1. Open the app, sign up with a test email.
2. Run 2 analyses — the header pill counts down, Firestore shows `users/{uid}.analysesUsed`.
3. Run a 3rd — the paywall appears (enforced by the function, not just the UI).
4. Click **Upgrade to Pro**. Use Stripe test card `4242 4242 4242 4242`, any future date, any CVC.
5. After redirect, the extension writes the subscription, the pill flips to **PRO · unlimited**, and analyses are unmetered.
6. Submit a consultation request and confirm it appears in the `consultationRequests` collection.

## How the pieces fit

- The rejection-analysis engine now lives **only** in the Cloud Function. The client sends the pasted text to `analyzeRejection`; the function checks auth, checks for an active subscription, and if the user is free-tier, increments their counter inside a Firestore **transaction** — so editing the page's JavaScript can't get free unlimited usage.
- Firestore rules block all client writes to `users/{uid}`, so nobody can reset their own counter or fake Pro.
- Pro status is derived from the Stripe extension's `customers/{uid}/subscriptions` docs, which only Stripe's webhook (via the extension) can create.

## Consultation payments ($150)

Requests land in `consultationRequests`. Simplest flow: reply by email with a Stripe **Payment Link** for $150 when you schedule the call. If you want it automated later, add a second one-time price and reuse the same checkout flow with `mode: "payment"`.
