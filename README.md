# Government Medical Institute Kazipur — MATS

Premium static website and admin dashboard for Government Medical Institute Kazipur, Kazipur, Sirajganj, Bangladesh.

## Project structure

```text
kazipur-mats/
├── index.html
├── admin.html
├── assets/
│   ├── images/
│   ├── icons/
│   └── css/
├── js/
├── vercel.json
└── README.md
```

## Deploy to Vercel

1. Create a GitHub repository named `kazipur-mats`.
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the root, not nested inside another `kazipur-mats` folder).
3. In Vercel, choose **Add New → Project** and import the GitHub repository.
4. Select **Other** as the framework preset.
5. Leave the Build Command empty and set the Output Directory to `.` (or leave Vercel's default for a static site).
6. Deploy. Connect the repository's `main` branch for automatic production deployments on every push.

## Pages

- Public website: `/`
- Admin dashboard: `/admin.html`

## Notes

- The current V3 pages keep their CSS and JavaScript inside the HTML files. The `assets/css/` and `js/` folders are prepared for future separation of those files.
- Images and fonts referenced by the current pages are loaded from their existing external URLs; the folders are ready for local assets later.
- The site uses its existing Supabase project configuration. Keep Supabase Row Level Security (RLS) enabled and verify the admin authorization policies before production use. Never put a Supabase `service_role` key in browser code; only a publishable/anon key intended for public clients may be used in frontend HTML.
- Vercel deployment does not replace Supabase. Authentication, database records, and uploaded PDF storage continue to be handled by Supabase.
