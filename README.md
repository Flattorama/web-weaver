# Web Weaver

Roaring Twenties event site with Supabase Edge Functions for waiver capture, Stripe Checkout, Google Sheets sync, and MailerLite sync.

## Active Supabase project

All app and function configuration should point to:

```text
https://ikkqxadrlmyyawrcxhph.supabase.co
```

Frontend deployment variables:

```text
VITE_SUPABASE_PROJECT_ID=ikkqxadrlmyyawrcxhph
VITE_SUPABASE_URL=https://ikkqxadrlmyyawrcxhph.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<publishable anon key from project ikkqxadrlmyyawrcxhph>
```

Supabase Edge Function secrets needed in the same project:

All three Stripe values below must belong to the **Roaring 20s** Stripe account
(`acct_1Ta232949kCD6D1U`). The account that receives the money is decided solely
by `STRIPE_SECRET_KEY`. Using a secret key from another account (e.g. Earth Song
Festival) silently routes Roaring 20s ticket sales into that other account.
The two Price IDs below are the verified Roaring 20s live, one-time CAD prices
(General Admission $75, Bed Space $100).

```text
STRIPE_SECRET_KEY=<Roaring 20s account secret key (acct_1Ta232949kCD6D1U)>
STRIPE_GENERAL_ADMISSION_PRICE_ID=price_1TagyX949kCD6D1UPkI7s3Kf
STRIPE_BED_SPACE_PRICE_ID=price_1TagyX949kCD6D1Uav8NFRFU
SUPABASE_SERVICE_ROLE_KEY=<service role key from project ikkqxadrlmyyawrcxhph>
SUPABASE_ANON_KEY=<anon key from project ikkqxadrlmyyawrcxhph>
GOOGLE_SERVICE_ACCOUNT_KEY=<Google service account JSON>
GOOGLE_SPREADSHEET_ID=<target spreadsheet id>
MAILERLITE_API_KEY=<MailerLite API key>
MAILERLITE_GROUP_ID_WAIVER=<MailerLite group id>
MAILERLITE_GROUP_ID_PURCHASER=<optional purchaser group id>
```

## Checkout troubleshooting

1. Confirm the live website deployment uses the `ikkqxadrlmyyawrcxhph` Supabase URL and publishable key. A stale key from another project can cause browser-side `failed to fetch` or authorization errors.
2. Confirm these Edge Functions are deployed in Supabase project `ikkqxadrlmyyawrcxhph`: `create-checkout`, `google-sheets-sync`, and `mailerlite-sync`.
3. In Supabase, open Edge Function logs for `create-checkout`, then submit the waiver form. If no log appears, the site is not reaching the active Supabase project. If a log appears with `Checkout is not fully configured`, one of the function secrets is missing.
4. If the function logs show `Failed to record waiver acceptance`, inspect the `waivers` table schema and confirm the function has the active project's `SUPABASE_SERVICE_ROLE_KEY`.
5. Confirm `STRIPE_SECRET_KEY` is a live-mode key when selling live tickets, and that the configured price IDs are active live-mode, one-time prices in the same Stripe account.
   - The key and price IDs must all belong to the **Roaring 20s** account (`acct_1Ta232949kCD6D1U`). If sales are showing up in a different account (e.g. Earth Song Festival), the deployed `STRIPE_SECRET_KEY` is from that other account — the request still succeeds, so there is no error in the logs; the money just lands in whichever account the key belongs to. Replace all three Stripe secrets with the Roaring 20s values above.
   - The verified Roaring 20s prices are `price_1TagyX949kCD6D1UPkI7s3Kf` (General Admission, $75 CAD) and `price_1TagyX949kCD6D1Uav8NFRFU` (Bed Space, $100 CAD). Each product also has an older recurring price (`price_1Tafho...`, `price_1Tafjb...`) that must NOT be used with Checkout `mode: "payment"`.
6. If the function reaches Stripe but fails there, inspect Stripe API logs for the matching timestamp and compare the error message with the Supabase function log.
7. The app currently creates Stripe Checkout sessions directly from `create-checkout`. A separate Stripe webhook is still recommended if completed payments need to be reliably recorded in `stripe_orders` after payment succeeds.

## Client content requests noted

- FAQ should state that camping is available.
- Shared luxury trailer space should be described as available for $100 per person per night.
- Early Bird checkout copy should mention May 5, 2026.
- Adult wording should include babies in arms where relevant.
- Mobile waiver flow should keep the submit/payment button reachable after the waiver form is completed.
