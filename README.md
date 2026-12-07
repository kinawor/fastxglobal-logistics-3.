# FastXGlobal Logistics — Here to Serve

React + Vite + TypeScript courier website with Supabase authentication, shipment administration, and manual tracking updates.

## Included
- Responsive company homepage and tracking page
- Admin sign-in and shipment management dashboard
- Manual status/location/description updates
- Supabase schema and automatic customer-profile trigger
- Public tracking Edge Function that returns shipment route/status/timeline fields only (not recipient name)
- Supabase project URL and publishable key prefilled in `.env` for the project supplied by the owner

## Important: what is not yet live
This ZIP does not deploy or change your hosted website or Supabase Edge Function. Your SQL setup was run separately in the Supabase dashboard. The website still needs to be built and hosted, and the `public-track` Edge Function needs deployment. Tracking updates are manually entered by an administrator; this is not live GPS tracking.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this ZIP.
3. In a terminal in this folder, run `npm install`.
4. Run `npm run dev` and open the local URL shown.

## Deploy the public tracking function
Requires the Supabase CLI and access to the project. From this folder run:

```bash
supabase login
supabase link --project-ref cwgwgbzwtfnpyqsvnzek
supabase functions deploy public-track
```

The function uses the Supabase-provided server-side `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` environment variables. Never put a service-role key in `.env` or frontend code. The function is public and currently has wildcard CORS; before a public launch, restrict CORS to your real website domain and add rate limiting/CAPTCHA to reduce abuse.

## Admin access
Sign in through the site's Admin portal using the Auth user you created. Its `public.profiles.role` must be `admin`. You confirmed this for `milkupper@gmail.com`. Do not share your password.

## Build
Run `npm run build` after installing dependencies. This archive has not been built or deployed in this environment.
