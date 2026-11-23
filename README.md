# vivalarocket.com

Personal and professional site for Michael Potiska. Plain HTML + CSS, no build step.

## Publish with GitHub Pages
1. In GitHub Desktop: File → Add local repository → choose this folder → "create a repository" → Publish (public).
2. On github.com: repo Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain is set by the `CNAME` file (www.vivalarocket.com). At the domain registrar (Dynadot), set DNS:
   - `CNAME` record: `www` → `vivalarocket4431.github.io`
   - `A` records for the bare domain `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
4. Back in Settings → Pages, tick "Enforce HTTPS" once the certificate is issued.
