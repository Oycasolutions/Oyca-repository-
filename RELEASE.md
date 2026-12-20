# OYCA connected candidate

This source targets the existing OYCA schema. It is not a standalone replacement database. The separately deployed role lab runs in-memory sample SQL and resets on reload. Never promote the lab to production.

## Release sequence

1. Clone the existing database into an isolated environment using redacted data. Back up database, storage and deployed code before applying schema changes. The provided backup contains source only.
2. Confirm the existing live session functions, free post moderation (oyca_moderate), creator sites, booking, authentication, sales, notifications and admin mail tables exist. Apply only missing migrations in filename order. Eligibility migration 008 is already installed on OYCA production. The Admin button uses 008 independently. The gap at 003 intentionally avoids replacing existing free post moderation. Do not apply test fixtures to a real database.
3. Set isolated Supabase credentials in config.js (publishable only) and corresponding server settings. Configure redirect URLs. Keep checkout on Razorpay test credentials and keep outbound email disabled in staging. Run node build-static.js. Protected views require the server router. A static public directory alone is insufficient.
4. Test separate verified fan, creator and admin sessions across two devices. Verify legacy Studio access, opt-in and withdrawal via Fan Feed → Profile, cross-account isolation, moderation, locked media, an expired session, payment webhooks and delivery before production. Verify website suspension and rate limits. Self-service currently publishes a verified new site after checks. Post moderation is separate. Existing registrations use Studio.
5. Confirm production approval separately. Confirm live payment approval and KYC separately. No automatic subscription billing, settlement or push delivery has been certified. Site verification and email dispatch are production guarded. Roll back to the previous website deployment if needed. Preserve new data and review schema rollback separately.

## Validation scope

Local PostgreSQL fixtures exercised signup, booking, inbox, social actions, warnings, public card opt-in, withdrawal and permissions. Chromium tested mobile flows. Authentication, file storage and email were simulated. The hosted lab uses sample accounts and loads PostgreSQL from a version-pinned CDN. It does not exercise Supabase or real payments.
