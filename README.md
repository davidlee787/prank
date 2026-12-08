# PRANK

Static website built with plain HTML and CSS. No framework, package installation, build command, or server runtime is required.

## Deploy to Cloudflare Pages

1. Open the Cloudflare dashboard and go to **Workers & Pages**.
2. Choose **Create application** → **Pages** → **Connect to Git**.
3. Select the GitHub repository `davidlee787/prank`.
4. Configure the deployment:
   - Production branch: `main`
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: `/`
5. Select **Save and Deploy**.

The site entry point is `index.html`. The `_headers` file contains response headers supported by Cloudflare Pages.

Every push to `main` will trigger a new deployment after the Git integration is configured.
