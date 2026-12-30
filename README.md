# Nugurala Media

A responsive technology and education publication built with Next.js 15, TypeScript and Supabase. The project is deployable to Netlify or Vercel and includes a Supabase-backed admin CMS.

## Features
- Home, About, Contact, Privacy Policy, Terms, Disclaimer, Blog, Articles, Categories, Search and 404 pages
- Five original starter articles in `supabase/seed.sql`
- Supabase email/password admin authentication and protected create/edit/delete dashboard
- Search, category filtering, article pages, related articles and pagination
- Metadata, canonical URLs, Open Graph, JSON-LD Article/Organization/Breadcrumb schemas
- `robots.txt`, dynamic XML sitemap, `ads.txt` starter and responsive ad component
- Accessible navigation, skip link, responsive layout and security headers
- Contact form with server-side validation; optional Resend email delivery

## 1. Requirements
- Node.js 20.9+
- A Supabase account/project
- A GitHub repository for deployment

## 2. Run locally
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000.

Set `NEXT_PUBLIC_SITE_URL` to your local URL during local development.

## 3. Configure Supabase CMS
1. Create a project at https://supabase.com.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. Run `supabase/seed.sql` to insert the five sample articles.
4. In **Project Settings → API**, copy the Project URL and anon/public key into `.env.local`.
5. In **Authentication → Users**, create your own user. Only users whose email is included in the `admin_users` table can manage articles.
6. Add your admin email to `admin_users` in the SQL editor:
   ```sql
   insert into public.admin_users (email) values ('you@example.com')
   on conflict (email) do nothing;
   ```
7. Open `/admin/login`, sign in with that Supabase user, then manage posts at `/admin`.

The SQL enables row-level security. Public visitors can only read published articles. Admin users can insert, update and delete articles. Do not expose a Supabase service-role key in browser variables.

## 4. Contact form
The form validates and accepts submissions without requiring an email service. To deliver messages to your inbox, create a Resend account and set `RESEND_API_KEY`, `CONTACT_TO_EMAIL` and `CONTACT_FROM_EMAIL`. Verify your sending domain with Resend before production use. Without these settings, the form confirms receipt in the interface but does not persist or email the message; configure Resend for real delivery.

## 5. AdSense setup
- The layout includes a responsive ad component. It stays hidden until a real publisher ID is configured.
- Set `NEXT_PUBLIC_ADSENSE_CLIENT` to the exact publisher ID Google gives you, e.g. `ca-pub-1234567890123456`.
- Replace the placeholder line in `public/ads.txt` with the exact seller record Google provides. Do not publish the placeholder.
- Add/verify your custom domain in AdSense and follow Google's current site review and policy requirements.
- This project is AdSense-ready; approval is not guaranteed and is decided by Google.

## 6. Deploy to Vercel
1. Push this folder to GitHub.
2. Import the repository in https://vercel.com/new.
3. Add all required environment variables from `.env.example` in Project Settings → Environment Variables.
4. Deploy. Add your custom domain in Settings → Domains and follow the DNS instructions.
5. Add the final domain to `NEXT_PUBLIC_SITE_URL`, redeploy, and update Supabase Auth → URL Configuration with the production site URL and allowed redirect URLs.

## 7. Deploy to Netlify
1. Push this folder to GitHub and import it at https://app.netlify.com/start.
2. Build command: `npm run build`. Next.js is supported through Netlify's Next.js runtime/plugin.
3. Add the environment variables in Site configuration → Environment variables.
4. Deploy, add the custom domain in Domain management, and follow Netlify's DNS instructions.
5. Set `NEXT_PUBLIC_SITE_URL` to the final HTTPS domain and redeploy. Update Supabase Auth URL configuration.

## 8. SEO checklist before launch
- Replace the placeholder site URL and contact email.
- Add a real logo/brand asset and a real About/contact identity.
- Review and personalize the legal pages for your jurisdiction, data practices and actual ad/analytics vendors. These starter legal pages are templates, not legal advice.
- Review, fact-check and expand sample articles before publishing.
- Connect Google Search Console, verify the domain, submit `/sitemap.xml`.
- Add a real AdSense publisher ID and exact `ads.txt` seller record when supplied by Google.
- Keep admin credentials private and enable MFA on Supabase.

## Project structure
```text
src/
  app/                 App Router pages and API route
  components/          Shared UI and CMS components
  lib/                 Supabase client, content helpers and types
supabase/
  schema.sql           Database, RLS and admin authorization
  seed.sql             Five sample articles
public/
  ads.txt
  favicon.svg
```

## Notes
- The site displays bundled sample content when Supabase is not configured, so the public pages can be previewed immediately. CMS operations require Supabase configuration.
- The CMS uses Supabase Auth plus database RLS. Never disable RLS or place the service-role key in client-side code.
