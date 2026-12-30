# ROS KAMPUCHEA — Vercel setup

This project includes the mobile-friendly pre-registration page, email-link verification, and an admin page to view verified emails and export CSV.

## Important
The website uses Supabase for email confirmation and registration storage. You must configure Supabase before launch. The default Supabase email sender has strict rate limits and is for testing; configure custom SMTP before a public launch. Never put a Supabase `service_role` key in website files.

## 1. Create Supabase
1. Go to https://supabase.com/dashboard and create a project.
2. In Project Settings → API, copy the Project URL and the anon/public key.
3. Open `public/config.js` and replace both placeholder values. Use only the anon/public key.

## 2. Create the database
1. In Supabase, open SQL Editor → New query.
2. Paste the contents of `supabase-schema.sql`.
3. Replace `admin@example.com` with the exact email address you will use for the admin panel.
4. Run the SQL. Users can insert only their own verified email; only the configured admin email can read registrations.

## 3. Set email redirect URLs
In Supabase → Authentication → URL Configuration, set Site URL to your Vercel URL and add these Redirect URLs:
- `https://YOUR-VERCEL-DOMAIN/`
- `https://YOUR-VERCEL-DOMAIN/admin.html`
Keep Email provider enabled. Configure custom SMTP for reliable public delivery.

## 4. Deploy on Vercel
Upload the complete contents of this ZIP to the root of your GitHub repository, keeping the `public` folder and its contents together. The `vercel.json` file tells Vercel to publish the `public` folder. In Vercel choose Framework Preset `Other`, Root Directory `./`, and deploy.

## 5. Admin panel
Open `https://YOUR-VERCEL-DOMAIN/admin.html` and sign in with the exact admin email entered in the SQL policy. A secure link is sent to that email. The dashboard lists verified registrations and exports CSV.

## Troubleshooting
- Setup required: `public/config.js` still has placeholders or wasn't committed.
- Admin access denied: check the exact admin email in the SQL policy and sign in again with that address.
- Email not arriving: check spam, Supabase Auth email settings/rate limits, and custom SMTP configuration.
