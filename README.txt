SWITCHTRACK — SETUP GUIDE

Included files
- index.html: app shell and forms
- styles.css: responsive light/dark styling
- app.js: Supabase email authentication and cloud CRUD
- schema.sql: database tables, indexes and Row Level Security policies

1) Set up the database
- Open https://supabase.com/dashboard
- Select your project.
- Open SQL Editor > New query.
- Open schema.sql, copy all its contents, paste into the editor and click Run.

2) Configure email authentication
- Open Authentication > Providers > Email.
- Enable Email provider.
- For a quick first test, you may disable Confirm email. For a real deployment, keep confirmation enabled and configure SMTP / email templates.
- Open Authentication > URL Configuration and add your deployed website URL to Site URL / Redirect URLs. During local testing, add http://localhost:5500 and http://127.0.0.1:5500.

3) Run locally
- Keep all three app files in the same folder.
- Use VS Code Live Server or run: python -m http.server 5500
- Open http://localhost:5500
- Create an account with email and password.

4) Deploy
- Upload index.html, styles.css and app.js to a static host such as Vercel.
- Add the deployed URL to Supabase Authentication > URL Configuration > Redirect URLs.
- No service-role key is needed in the browser. The publishable key is intended for frontend use; RLS protects each user's rows.

5) First use
- Sign in, open Roadmap & tasks and choose Add starter roadmap.
- Add your own tasks, resources and job applications.
- Data is stored in Supabase and is available after signing in from another browser or device.

Important
- Never put a Supabase service_role or secret key in app.js or any frontend file.
- This is a starter dashboard. It currently supports email/password auth, password reset, theme switching, tasks, resources and application tracking. It does not yet include edit-in-place, realtime multi-tab subscriptions, file uploads or calendar integrations.
- If sign-up requires email confirmation, check your inbox before signing in.
