w1sh.dc — CONNECTED WEBSITE PACKAGE

Included:
- index.html: public one-page website
- admin.html: Supabase email/password login + content manager
- config.js: project URL and publishable key (public browser key only)
- supabase-setup.sql: tables, RLS policies, public media bucket, admin-only writes
- style.css: pink / white / dark magenta styling
- assets/images/w1sh-group-background.png: user-provided group photo background
- assets/music/buckshot-roulette-ost.mp3: user-provided soundtrack

IMPORTANT BEFORE DEPLOY
1) In Supabase project w1sh-dc, create the admin Auth user if not already present. Its Auth UID must be exactly:
   f32b4325-c431-416c-8146-4982ea8d6584
   The email can match the Osamu Works admin email, but Auth users are separate per Supabase project.
2) Open SQL Editor and run supabase-setup.sql. It creates/updates this package's tables and policies. It does not delete table data.
3) Confirm Storage > w1sh-media exists and is Public. SQL also upserts it as Public.
4) config.js is prefilled with the supplied Supabase Project URL and publishable key. Never replace it with a secret/service_role key.
5) Upload the entire folder contents to GitHub (index.html must be at repository root), then import the repository into Vercel. Framework preset: Other; build command/output directory can remain blank/default for this static site.

ADMIN
Open /admin.html and sign in with the email/password for the Auth user in THIS w1sh-dc project. Admin page checks the configured UID before showing the dashboard. If login succeeds but dashboard is denied, check Authentication > Users and ensure UID matches.

CONTENT
Admin can add and delete member cards, photo/video activities, Japanese/English quotes, music tracks, and Discord/social links. Activity upload supports image/* and video/*; storage limit is 100 MB per file. Browser playback requires the visitor to tap Play.

NOTES
- The website does not invent member profiles or activity documentation; it displays only content added by the admin.
- The supplied group photo is the hero background. A separate logo file was not supplied, so the brand mark is text-based.
- This is a static frontend using Supabase JS v2 from jsDelivr; visitors need an internet connection.
- Public reads are enabled for the listed content. Writes are restricted by RLS to the configured admin UID.
