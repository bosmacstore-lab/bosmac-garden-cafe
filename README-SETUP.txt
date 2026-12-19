# BOSMAC Garden Cafe — Supabase-connected starter

## Important
This is a prepared starter package, not yet deployed or connected. Keep the currently live website until the new files have been tested.

## Files
- `index.html`: customer menu, cart, checkout, order submission.
- `admin.html`: private admin login, menu management, order management.
- `config.js`: browser-safe Supabase Project URL and Publishable Key placeholders.
- `supabase-schema.sql`: database tables, RLS policies, secure order-submission RPC, starter menu.
- `assets/bosmac_logo_transparent.png`: exact supplied logo.

## Before uploading
1. In Supabase, check whether the SQL Editor script previously run created `admin_users`, `products`, `orders`, and `order_items`.
2. This SQL is a clean setup for these exact column definitions. If tables already exist with different columns, DO NOT run it blindly; inspect each table's columns first and adapt the migration.
3. The admin Auth user must already exist. Its UUID must have exactly one row in `public.admin_users`. If already inserted, do not insert it again.
4. Add the Supabase Project URL and Publishable Key to `config.js`. Never use a `sb_secret_` key or database password in browser files.
5. Deploy only after the schema and configuration are confirmed.

## Security model
- Public visitors can read available products.
- Public visitors cannot read customer orders or edit products.
- Customers submit orders through `submit_bosmac_order`; database prices are used, not client-submitted prices.
- Only the Auth user whose UUID exists in `admin_users` can manage menu and view/update orders.
- Do not expose Supabase Secret keys in Vercel client-side variables or GitHub.

## GitHub upload
Use Add file → Upload files and upload the contents of this folder to the repository root. Review the diff before committing. For a safer rollout, first make a backup branch or download the current repository files.
