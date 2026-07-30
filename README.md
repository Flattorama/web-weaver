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

```text
STRIPE_SECRET_KEY=<Stripe secret key>
STRIPE_GENERAL_ADMISSION_PRICE_ID=price_1TagyX949kCD6D1UPkI7s3Kf
STRIPE_BED_SPACE_PRICE_ID=price_1Tytsi949kCD6D1Uq0MrEqDh
STRIPE_AIRBNB_BED_SPACE_PRICE_ID=price_1Tytv1949kCD6D1UG7e9w5W0
SUPABASE_SERVICE_ROLE_KEY=<service role key from project ikkqxadrlmyyawrcxhph>
SUPABASE_ANON_KEY=<anon key from project ikkqxadrlmyyawrcxhph>
GOOGLE_SERVICE_ACCOUNT_KEY=<Google service account JSON>
GOOGLE_SPREADSHEET_ID=<target spreadsheet id>
MAILERLITE_API_KEY=<MailerLite API key>
MAILERLITE_GROUP_ID_WAIVER=<MailerLite group id>
MAILERLITE_GROUP_ID_PURCHASER=<optional purchaser group id>
```

### Ticket type to Stripe product mapping

Stripe account `acct_1Ta232949kCD6D1U` ("Roaring 20s Live"). All three prices must stay
one-time CAD — `create-checkout` uses `mode: "payment"`, which Stripe rejects for recurring prices.

| Ticket key | Public label | Stripe product | Price |
| --- | --- | --- | --- |
| `general-admission` | General Admission | Still Life Retreat — General Admission | $75 |
| `bed-space` | RV Shared Bedspace | Still Life Retreat — RV Shared Bedspace (`prod_UZpOBVor5pC4Qq`) | $175 |
| `airbnb-bed-space` | Airbnb Shared Bedspace | Still Life Retreat — Airbnb Shared Bedspace (`prod_Uyh4VHQU2SqJ3K`) | $225 |

The `bed-space` product was renamed from "Still Life Retreat — Bed Space" (originally "Shared Luxury
Trailer Space") on 2026-07-30. Renaming does not change the price ID, so the secret was unaffected.

Accommodation prices were raised on 2026-07-30: RV $100 to $175, Airbnb $150 to $225. Each raise
means a NEW Stripe price ID, so both secrets had to be updated — unlike a rename. Superseded price
IDs, kept here so historical `stripe_orders` rows can still be traced:

| Ticket key | Old price ID | Old amount |
| --- | --- | --- |
| `bed-space` | `price_1TagyX949kCD6D1Uav8NFRFU` | $100 |
| `airbnb-bed-space` | `price_1TyjgY949kCD6D1Ubu4MUPd9` | $150 |

## Checkout troubleshooting

1. Confirm the live website deployment uses the `ikkqxadrlmyyawrcxhph` Supabase URL and publishable key. A stale key from another project can cause browser-side `failed to fetch` or authorization errors.
2. Confirm these Edge Functions are deployed in Supabase project `ikkqxadrlmyyawrcxhph`: `create-checkout`, `google-sheets-sync`, and `mailerlite-sync`.
3. In Supabase, open Edge Function logs for `create-checkout`, then submit the waiver form. If no log appears, the site is not reaching the active Supabase project. If a log appears with `Checkout is not fully configured`, one of the function secrets is missing.
4. If the function logs show `Failed to record waiver acceptance`, inspect the `waivers` table schema and confirm the function has the active project's `SUPABASE_SERVICE_ROLE_KEY`.
5. Confirm `STRIPE_SECRET_KEY` is a live-mode key when selling live tickets, and that the configured price IDs are active live-mode, one-time prices in the same Stripe account.
6. If the function reaches Stripe but fails there, inspect Stripe API logs for the matching timestamp and compare the error message with the Supabase function log.
7. The app currently creates Stripe Checkout sessions directly from `create-checkout`. A separate Stripe webhook is still recommended if completed payments need to be reliably recorded in `stripe_orders` after payment succeeds.

## Client content requests noted

- FAQ should state that camping is available.
- Shared RV bedspace (ticket key `bed-space`) is $175 per person per night with shared restroom
  access. Shared Airbnb bedspace (ticket key `airbnb-bed-space`) is $225 per person per night and
  includes shower and bathroom access. Both include entry to the evening. The `bed-space` key is
  intentionally unchanged from when the tier was labelled "Bed Space" / "Shared Luxury Trailer
  Space", so historical `waivers` and `stripe_orders` rows stay unambiguous.
- Early Bird checkout copy should mention May 5, 2026.
- Adult wording should include babies in arms where relevant.
- Mobile waiver flow should keep the submit/payment button reachable after the waiver form is completed.
