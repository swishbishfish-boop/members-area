# Members Area

A simple login-gated page using **Supabase Auth with Google sign-in**.

## Stack
- Frontend: plain HTML/CSS/JS, Supabase JS client via CDN
- Backend: Supabase Auth (Google OAuth provider) + a `profiles` table that auto-fills on first login

## Pages
- `index.html` — login page with "Sign in with Google"
- `members.html` — protected page, redirects to login if not signed in

## Required setup (one-time, manual)
Google sign-in needs OAuth credentials from Google Cloud Console, then plugged into Supabase:

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials → Create OAuth client ID (type: Web application).
2. Add this Authorized redirect URI:
   `https://koctawglvhoqefwnjzhq.supabase.co/auth/v1/callback`
3. Copy the **Client ID** and **Client Secret**.
4. In your [Supabase dashboard](https://supabase.com/dashboard/project/koctawglvhoqefwnjzhq/auth/providers) → Authentication → Providers → Google: paste the Client ID/Secret and enable the provider.
5. In Supabase Auth → URL Configuration, add your GitHub Pages URL (e.g. `https://swishbishfish-boop.github.io/members-area/`) to **Redirect URLs**.

Once that's done, sign-in works end to end.
