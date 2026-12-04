# Deployment Guide (Google Cloud Run & Vercel)

## Option A: Google Cloud Run (`web/Dockerfile`)

Deploy the static showcase + simulator + `demo.mp4` on Google Cloud Run (`$PORT=8080`, non-root `nginxinc/nginx-unprivileged`, gzip + CSP/security headers):

```bash
gcloud config set project YOUR_GCP_PROJECT_ID
gcloud run deploy meta-monkey-demo \
  --source . \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --port 8080
```

Or deploy directly from the `web/` build context using `web/Dockerfile`:

```bash
gcloud run deploy meta-monkey-demo \
  --source web \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --port 8080
```

GitHub Actions manual deployment workflow is also included at `.github/workflows/deploy-cloudrun.yml` (set `GCP_PROJECT_ID` and `GCP_SA_KEY` repository secrets).

## Option B: GitHub Pages (Active Live Showcase)

Every push to `main` automatically deploys `web/` via `.github/workflows/pages.yml` to:
`https://harishnarayanaan-prog.github.io/VIT---CLASH-OF-COMMITS---META-MONKEY/`

## Option C: Vercel Mirror (`vercel.json`)

Connect the repository in Vercel (`outputDirectory: "web"`) to deploy with the strict CSP and immutable cache headers in `vercel.json`.
