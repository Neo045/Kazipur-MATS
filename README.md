# Government Medical Institute Kazipur — MATS

Premium static institute website and Single Admin notice dashboard for Government Medical Institute Kazipur, Kazipur, Sirajganj, Bangladesh.

## Files
- `index.html` — public institute website and live notice board
- `admin.html` — single-owner administrator login and notice dashboard
- `vercel.json` — Vercel static hosting headers/configuration
- `supabase/single-admin-cleanup.sql` — optional database migration to remove the Multi-Admin registry while preserving Notice/PDF access
- `SINGLE_ADMIN_SETUP_BN.md` — Bangla deployment and Supabase instructions

## Deploy to Vercel
1. Upload the contents of this folder to the root of the GitHub repository (not a nested folder).
2. Import the repository into the existing Vercel project or connect its `main` branch.
3. Use the `Other` framework preset, leave Build Command empty, and set Output Directory to `.`.

## Admin
- URL: `/admin.html`
- Authorized account: `mdnayonrahman641@gmail.com`
- Sign-in, email password reset, password setup, dashboard password change, notice create/edit/publish/unpublish/delete, PDF attachments, filtering and local draft support are retained.

## Supabase safety
Deploy the updated `admin.html` first. Then, if you want to remove the old Multi-Admin database registry, run `supabase/single-admin-cleanup.sql` in the existing Supabase project. It replaces `is_notice_admin()` with a fixed owner-email check, removes `is_notice_super_admin()` and drops only `admin_users` (without CASCADE). Existing `notices` and `notice-files` policies continue using `is_notice_admin()`. Do not delete the Supabase project, notices table, storage bucket, or owner Auth user. Keep RLS enabled. Never expose a service-role key in browser code.
