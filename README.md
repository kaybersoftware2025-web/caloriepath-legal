# caloriepath-legal

Static site hosting Privacy Policy, Terms of Use, and Support page for the CaloriePath iOS app.

**Live at:** https://caloriepath.kaybersoftware.com

## Pages

- `index.html` — landing page with links to all three documents
- `privacy.html` — Privacy Policy (App Store + GDPR-compliant, HealthKit terms included)
- `terms.html` — Terms of Use (medical disclaimer, subscription clauses, Apple-specific terms)
- `support.html` — App Store-required support page with FAQ

## Stack

Pure HTML + a single CSS file. No build step. No JavaScript. Works on the cheapest possible hosting (GitHub Pages free tier is more than enough).

## Editing

Content is plain HTML — open the file, edit the text, commit. Date headers (`Effective date`, `Last updated`) live near the top of each document; bump them whenever you make a material change.

The contact email `kaybersoftware2025@gmail.com` appears in several places. To change it, run a find-replace across `*.html`.

## Hosting setup — first time

This is a one-time setup, ~10 minutes total.

### 1. Push this folder as a GitHub repo

```bash
cd /Users/kaankaya/Desktop/KaanProducts/caloriepath-legal
git init
git add .
git commit -m "feat: initial legal site for CaloriePath"
gh repo create caloriepath-legal --public --source=. --remote=origin --push
```

### 2. Enable GitHub Pages

1. Open https://github.com/kaybersoftware2025-web/caloriepath-legal/settings/pages
2. Under **Source**, choose **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`
4. Save

GitHub Pages will start building. The site will appear at `https://kaybersoftware2025-web.github.io/caloriepath-legal/` first, before the custom domain takes effect.

### 3. Set up the subdomain DNS record

The repository already contains a `CNAME` file with `caloriepath.kaybersoftware.com`, so once DNS is wired up GitHub will serve it on that hostname.

In the DNS dashboard for `kaybersoftware.com` (Cloudflare, Namecheap, GoDaddy, wherever the domain lives):

| Type  | Name          | Value                       | TTL    |
|-------|---------------|-----------------------------|--------|
| CNAME | `caloriepath` | `kaybersoftware2025-web.github.io`       | Auto   |

If your registrar uses Cloudflare with proxying enabled, set the proxy status to **DNS only** (the grey cloud) for this record — GitHub Pages handles its own TLS.

### 4. Wait for propagation, then verify

DNS usually propagates within minutes, sometimes up to a few hours. Verify with:

```bash
dig caloriepath.kaybersoftware.com +short
# expected: kaybersoftware2025-web.github.io plus a few IPs
```

Then back in GitHub Pages settings:

1. Reload the Pages settings page
2. The **Custom domain** field should show `caloriepath.kaybersoftware.com` with a green check
3. Tick **Enforce HTTPS** (this becomes available a minute or two after the DNS check passes — GitHub provisions a Let's Encrypt cert automatically)

### 5. Confirm it works

Open in a browser:

- https://caloriepath.kaybersoftware.com — should redirect to the index page
- https://caloriepath.kaybersoftware.com/privacy.html
- https://caloriepath.kaybersoftware.com/terms.html
- https://caloriepath.kaybersoftware.com/support.html

All four should load over HTTPS with no certificate warnings.

## Updating the site

```bash
# Edit whatever HTML file you need
git add privacy.html
git commit -m "docs: clarify HealthKit data retention"
git push
```

GitHub Pages redeploys within ~30 seconds.

## App Store Connect references

These URLs go into App Store Connect when you submit the app:

- **Privacy Policy URL** → `https://caloriepath.kaybersoftware.com/privacy.html`
- **Support URL** → `https://caloriepath.kaybersoftware.com/support.html`
- **Marketing URL** (optional) → `https://caloriepath.kaybersoftware.com/`

The same URLs are also linked from inside the iOS app (Profile → Privacy section, when wired up).
