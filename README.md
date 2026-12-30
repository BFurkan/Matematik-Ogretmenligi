# Şükran Hoca – Matematik Öğretmeni web sitesi

## Files
- `index.html` – the whole website (text, colours, layout)
- `logo.png`, `logo-sm.png`, `favicon.png` – logo
- `images/` – lesson and coaching photos (see `images/BURAYA-FOTOGRAF-KOYUN.txt` for the exact file names)

## Put it on GitHub Pages
1. Create a new **public** repository on github.com, e.g. `sukranhoca`.
2. Click **Add file → Upload files** and drag in everything from this folder (including the `images` folder). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/(root)**, Save.
4. After 1–2 minutes the site is live at `https://YOUR-USERNAME.github.io/sukranhoca/`.

## Update it
- Text: open `index.html` on github.com, click the pencil icon, edit, **Commit changes**.
- Photos: open the `images` folder → **Add file → Upload files** → upload with the exact names → Commit.
- Colours: in `index.html`, the `RENKLER` block (light) and `KOYU TEMA RENKLERİ` block (dark) near the top.
Changes go live in about a minute (refresh the page, or open it in a private tab).

## Later: her own domain (sukranhoca.com.tr)
Settings → Pages → Custom domain → `sukranhoca.com.tr`, then add the DNS records GitHub shows in Cloudflare (set them to "DNS only", grey cloud), and tick **Enforce HTTPS**.
