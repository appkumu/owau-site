# owauapp.com — website

Static site for GitHub Pages: landing page with the App Store download, privacy policy and support page.

## Files

- `index.html` — home page: hero, how it works, app preview, features, portal dates, FAQ, download
- `privacy.html` — privacy policy (DRAFT: fill in every [bracketed] item) — App Store "Privacy Policy URL"
- `terms.html` — terms of use (DRAFT: fill in every [bracketed] item) — needed for subscriptions
- `support.html` — support / FAQ page (App Store "Support URL")
- `404.html` — "page not found" page
- `og-image-live.png` — preview image shown when the link is shared
- `apple-touch-icon.png` — icon when someone saves the site to their home screen
- `style.css` — shared styles in Owau brand colors
- `CNAME` — tells GitHub Pages to serve the site at owauapp.com

## 1. Waitlist (retired)

The waitlist forms were removed at launch on 2026-12-26. Emails already collected are still
in the Owau Supabase project.

## 2. Publish on GitHub Pages

1. Create a repo (e.g. `owau-site`) and upload these files to the root.
2. Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
3. Custom domain: `owauapp.com` (already set by the `CNAME` file).
4. After DNS is live, tick "Enforce HTTPS".

## 3. DNS at Network Solutions

| Type  | Host | Value                           |
|-------|------|---------------------------------|
| A     | @    | 185.199.108.153                 |
| A     | @    | 185.199.109.153                 |
| A     | @    | 185.199.110.153                 |
| A     | @    | 185.199.111.153                 |
| CNAME | www  | YOURGITHUBUSERNAME.github.io    |

Remove any existing parking/forwarding record on `@`.

## 4. Before App Store submission

- Fill in every [bracketed] item in `privacy.html` and `support.html`.
- Set up `support@owauapp.com` (Network Solutions email forwarding to your inbox works).
- Use `https://owauapp.com/privacy.html` and `https://owauapp.com/support.html` in App Store Connect,
  and link `https://owauapp.com/terms.html` in the app description / paywall.

## 5. After launch

- App Store badge and Safari app banner: done 2026-12-26 (app ID 6822487148).
- Swap the CSS phone mockups for real screenshots if you like.
