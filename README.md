# Class Project Arcade

A static GitHub Pages site with a shared project library powered by Supabase.

## What it does

- Anyone with the site link can submit a display name and project URL.
- All visitors read the same shared project list.
- New submissions sync to open pages in real time.
- The database is shared; it is not stored only in one visitor's browser.

## 1. Create the shared database

1. Create a free project at [Supabase](https://supabase.com/).
2. Open **SQL Editor** in the Supabase dashboard.
3. Paste and run `supabase/schema.sql`.
4. In Supabase, open **Project Settings → API** (or **Data API**, depending on dashboard version).
5. Copy the Project URL and the anon/public key. The anon/public key is intended for browser use when Row Level Security policies are enabled.

## 2. Connect the website

Open `index.html` and replace:

- `YOUR_SUPABASE_PROJECT_URL`
- `YOUR_SUPABASE_ANON_PUBLIC_KEY`

Use the **anon/public** key only. Never paste a `service_role` key, secret key, password, or personal access token into website code or GitHub.

## 3. Put it in your GitHub repository

1. On GitHub, create a repository named `class-project-arcade`.
2. Upload `index.html`, `README.md`, and the `supabase` folder (including `schema.sql`) to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish. The site address will look like `https://YOUR-GITHUB-USERNAME.github.io/class-project-arcade/`.

Share that Pages URL with the class. Everyone using that same site will see the same database-backed list.

## Important notes

- GitHub Pages hosts the website files; Supabase stores shared submissions and broadcasts updates.
- The included policies allow anyone with the site configuration to read and add entries. There is no sign-in or moderation in this starter version, so share the site only with the intended class and consider adding moderation/rate limits before public use.
- Do not collect private information. Use first names or classroom-approved display names.
- The starter intentionally has no delete button. A teacher/admin moderation workflow can be added later.
- The database credentials are not included. You must create the Supabase project and paste its URL and anon/public key into `index.html` before the shared features work.
