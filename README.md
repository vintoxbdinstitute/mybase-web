# MyBase web bundle

Compiled Flutter web bundle of the MyBase app (source repo: private).
Served at **https://mybase.vintoxbd.online** via GitHub Pages + custom domain.

This repo contains build output only — no Dart source, no secrets
(the Supabase publishable key is public-by-design).

Redeploy: `flutter build web` (with SUPABASE_URL + SUPABASE_PUBLISHABLE_KEY
defines) → copy `build/web/*` here (keep `CNAME`, refresh `404.html`) → push.
