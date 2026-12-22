# Iowa 99 Sports: set up your new GitHub + Supabase site

Your site will be at **https://iowa99sports.github.io/**. Anyone can create an account, confirm their email, and get in.
The files for each step are in the numbered folders of this zip.

## Part A: Supabase (about 10 minutes)
1. Go to supabase.com and open your new project.
2. Left menu: **SQL Editor** > **New query**. Open the file in folder **1** (`setup.sql`), copy all of it, paste it in, and click **Run**. You should see "Success".
3. Left menu: **Storage**. You should now see a bucket named **site-data** with a lock (private).
4. Open **site-data** > **Upload files**. Upload all 6 files from folder **3** (`app.html`, `players.json`, `stats.json`, `rosters.json`, `articles.json`, `past.json`).
5. Left menu: **Authentication** > **Sign In / Providers**. Make sure **Allow new users to sign up** is ON and **Confirm email** is ON.
6. **Authentication** > **URL Configuration**:
   - **Site URL**: `https://iowa99sports.github.io/`
   - **Redirect URLs** > **Add URL**: `https://iowa99sports.github.io/` > Save.

## Part B: Email sending (do this before you share the site)
Supabase's built-in email only sends about 2 emails an hour, so new people would get stuck waiting for their confirmation email. Use your Gmail instead:
1. In Gmail (iowa99sports@gmail.com): **Google Account** > **Security** > turn on **2-Step Verification**.
2. Same page: search **App passwords** > create one named "Supabase" > copy the 16-letter password (keep it private, don't paste it in a chat).
3. Supabase: **Authentication** > **Emails** > **SMTP Settings** > turn on **Enable custom SMTP**:
   - Sender email: `iowa99sports@gmail.com`   Sender name: `Iowa 99 Sports`
   - Host: `smtp.gmail.com`   Port: `587`
   - Username: `iowa99sports@gmail.com`   Password: the app password from step 2
   - Save.
4. Optional: **Authentication** > **Emails** > **Templates** to change the wording of the confirmation and reset emails (keep the `{{ .ConfirmationURL }}` link in them).

## Part C: GitHub (about 5 minutes)
1. Sign in to github.com as **iowa99sports**.
2. Top right **+** > **New repository**. Name it exactly **iowa99sports.github.io**, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file** (or **Add file** > **Upload files**). Drag in everything from folder **2**: `index.html`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`. Click **Commit changes**.
4. **Settings** > **Pages**. Source: **Deploy from a branch**. Branch: **main**, folder **/(root)** > **Save**.
5. Wait 1–2 minutes, then open **https://iowa99sports.github.io/**. You should see the Iowa 99 Sports sign-in page.

## Part D: Your own account and admin access
1. On your site, click **Create account** and sign up with **iowa99sports@gmail.com** and a strong password.
2. Open the confirmation email and click the link. The site opens.
3. Supabase: **SQL Editor** > **New query**. Paste the file in folder **4** (`make-me-admin.sql`) and click **Run**. The last line should show `role = admin`.
4. On your site: open the ☰ menu or the account menu, **sign out**, then sign in again. You now see the private **Press Box** in the ☰ menu and the owner-only Site visits page.

## Part E: Check it works
1. Open your site in a private/incognito window: you should only see the sign-in page.
2. Sign in: the full site loads with today's scores.
3. Ask a friend to create an account: they should get the confirmation email within a minute.

## Keeping it updated
- After each twice-a-day update, Claude sends `supabase-update.zip`. Open **Storage** > **site-data**, upload its files and choose to **replace** the old ones. (`past.json` rarely changes; only upload it when it's in the zip.)
- The GitHub page itself almost never changes.

## Good to know
- **Never** paste the secret key (it starts with `sb_secret_`) or service_role key anywhere: not in GitHub, not in a chat. The publishable key in `index.html` is meant to be public.
- To remove someone: **Authentication** > **Users** > click them > **Delete user**.
- Free Supabase projects pause after about 7 days with no visits (they email you first). If the site stops loading, open the dashboard and click **Resume project**. Nothing is lost.
- The SQL files can be deleted from the SQL Editor after they run; deleting doesn't undo them. Running `setup.sql` again is safe.
