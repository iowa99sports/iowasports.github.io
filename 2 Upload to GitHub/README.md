# Iowa 99 Sports (sign-in page)

This repository holds only the sign-in page. All scores, stats, rosters and stories are in a private
Supabase storage bucket (`site-data`) and load only after a person signs in.

Never put `app.html` or the `.json` data files here, and never put a secret or service_role key here.
The Supabase URL and publishable key in `index.html` are meant to be public.
