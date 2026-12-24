# lapsedacademics.com

Static landing page for **Lapsed Academics** (Tony & Abby Acero).

Zero build step required — deploy directly to **Cloudflare Pages** (either **Direct Upload** of this directory or **Connect to Git**).

## Assets

All owl illustrations come from the Google Drive `Owls` folder, resized and converted to transparent WebP under `images/`:

- **Center hero:** `together-coffee.webp` (`LA-OWL-Together-CoffeeToast.png`, 960×960)
- **Left wing:** `chess.webp`, `skyoracle.webp`, `programmer.webp`, `calligrapher.webp` (512×512)
- **Right wing:** `opera.webp`, `piano.webp`, `conductor.webp`, `singing-lesson.webp` (512×512)

## Deploying on Cloudflare Pages

1. **Cloudflare Dashboard → Workers & Pages → Create → Pages**
2. Choose **Direct Upload** (upload this folder) or **Connect to Git** (if pushed to a repo).
3. Inside the Pages project: **Custom domains → Set up a custom domain** → add `lapsedacademics.com` (and optionally `www.lapsedacademics.com`).
4. In the `lapsedacademics.com` zone: **Rules → Redirect Rules** → disable/delete `Redirect to GitHub blog` so the static site is served instead of redirecting to `aacero.github.io/blog/`.
