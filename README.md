# Lumen — Public Site

Static landing page + Privacy/Terms for Lumen. Designed to be served by **GitHub Pages** (or any static host) with zero build step.

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy (linked from the app)
- `terms.html` — terms of use (linked from the app)
- `_config.yml` — minimal Jekyll config so GitHub Pages serves cleanly

## How to publish on GitHub Pages (10 minutes)

### Option A — dedicated repo (recommended)

1. Create a new GitHub repo, e.g. `hermesdigital/lumen-site`.
2. Push the contents of this `public/` directory to the repo's `main` branch (or use `gh-pages` branch).
3. In the repo → **Settings → Pages**:
   - Source: `Deploy from a branch`
   - Branch: `main` · folder: `/ (root)`
4. Wait ~1 minute. The site goes live at `https://hermesdigital.github.io/lumen-site/`.
5. (Optional, recommended) add a custom domain `hermesdigital.app/lumen`:
   - Add a `CNAME` file containing `hermesdigital.app` to this directory.
   - Configure your DNS A/AAAA records or CNAME per GitHub's instructions.

### Option B — same repo as code, /docs folder

If you'd rather keep the code repo and the site repo together:

1. Rename this `public/` folder to `docs/` and push it.
2. In repo → **Settings → Pages**, choose `Branch: main / docs`.

### Update the in-app URLs

After deciding the final URL, open `Lumen/Services/AppLinks.swift` and set:

```swift
static let privacyURL = URL(string: "https://hermesdigital.app/lumen/privacy.html")!
static let termsURL   = URL(string: "https://hermesdigital.app/lumen/terms.html")!
```

Then re-archive the app. App Store Connect will need the privacy URL pasted into the App Information tab in EVERY localized language.

## Local preview

Anything that serves a directory works:

```bash
python3 -m http.server 4000 --directory public
# open http://localhost:4000
```

## Notes

- No JavaScript. No tracking. Same posture as the app itself.
- Inline SVG favicon — no extra asset.
- The styling is intentionally close to the iOS app (parchment + gold accent + serif display) so the brand feels coherent end-to-end.
