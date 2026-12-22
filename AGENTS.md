# nargan pages

Static Cloudflare Pages site. The project name stays `nargan`, so the hostname stays `nargan.pages.dev`. `public/index.html` embeds the same path on `https://nargan-projects.hf.space`. Do not turn this back into the `nargan` Worker.

Pushing `main` runs `.github/workflows/deploy.yml` (`wrangler pages deploy` with GitHub secret `CLOUDFLARE_EDIT_TOKEN` as `CLOUDFLARE_API_TOKEN`) and the GitLab, Codeberg, and Tangled mirror workflows. Do not commit secrets.
