# Kuha

Guests scan a QR code, land on a gallery, and upload photos and videos with no login.
Nuxt 3 + JavaScript, deployed on Vercel. Files go from the browser straight to Vercel Blob,
and a background job copies each one to Google Drive.

## How it works

- `/g/:slug` is the gallery the QR code points to. Newest items first, loaded 36 at a time.
- The yellow button opens the upload sheet. Photos are resized in the browser (max 2400 px, JPEG),
  a 480 px thumbnail is made for each photo and video, then everything uploads 3 files at a time.
- `/admin` creates galleries, shows the QR code, copies the link, downloads a zip, and runs the Drive backup.
- Deleting from the viewer (admin only) removes the file from the gallery. The Drive copy stays.

## Setup

1. **Install**: `npm install`
2. **Database**: create a Neon (or Vercel Postgres) database and run `db/schema.sql` in its SQL editor.
3. **Vercel Blob**: in the Vercel project, Storage, create a Blob store and connect it. This adds `BLOB_READ_WRITE_TOKEN`.
4. **Environment variables** (see `.env.example`): `ADMIN_KEY`, `DATABASE_URL`, `CRON_SECRET`, plus the three Google values below.
5. **Google Drive backup** (optional, skipped when unset):
   - In Google Cloud, enable the Drive API and create an OAuth client (type: Web application, redirect `https://developers.google.com/oauthplayground`).
   - In the OAuth Playground, open the settings gear, tick "Use your own OAuth credentials", paste the client ID and secret,
     authorize the scope `https://www.googleapis.com/auth/drive.file`, and exchange the code for a refresh token.
   - Put the client ID, client secret, and refresh token in `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`.
   - The app creates a folder called "Kuha" in that account's Drive, with one subfolder per gallery.
   - If the Google Cloud app is left in "Testing" mode, refresh tokens expire after 7 days. Publish the app to avoid that.
6. **Local dev**: `vercel env pull .env`, then `npm run dev`.
7. **Deploy**: push to Git and import the project in Vercel.

## Things to know

- **Cron frequency**: `vercel.json` runs the backup every 10 minutes. Vercel Hobby only allows daily cron jobs, and a more
  frequent schedule fails the deployment. On Hobby, change the schedule to `0 3 * * *` and use "Back up to Google Drive now" on `/admin`.
- **Limits** are in `server/utils/limits.js` (20 files per session, 15 MB per photo, 100 MB and 60 seconds per video).
  The 20-file limit is enforced in the browser. The server enforces file size, file type, and a per-gallery cap of 2000 items.
- **Rate limiting** is per server instance only. For a hard cap add Upstash Ratelimit.
- **Zip download** puts the admin key in the URL. Use it only on your own device, and rotate `ADMIN_KEY` if it leaks.
- **Long zips** can hit the function time limit. Very large galleries are better exported from Drive.
- **Videos** upload as-is. iPhone `.mov` files play in Safari but may not play in other browsers.
- **Function duration**: `nuxt.config.js` asks for 60 seconds on the Vercel preset. Check that this key is honoured by your Nitro version,
  or set the max duration in the Vercel project settings.
