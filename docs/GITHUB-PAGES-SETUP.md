# Turn GitHub Pages back on (one-time)

If https://northpointrp.xyz shows **404** or **Site not found**, GitHub Pages is using the source branch instead of the built website, or the custom domain is not attached after a repo rename.

The live repo is **https://github.com/freddyfoxyten1/NRP_CAD_test**.

1. Open **https://github.com/freddyfoxyten1/NRP_CAD_test/settings/pages**
2. Under **Build and deployment**:
   - **Source:** GitHub Actions
3. Under **Custom domain**:
   - Enter `northpointrp.xyz`
   - Save
   - Wait for DNS check (your domain already points at GitHub Pages)
   - Enable **Enforce HTTPS**
4. Open **Actions** → **Deploy GitHub Pages** → **Run workflow** → branch `cursor/vps-deploy-ia-roster-fixes` → Run

After ~1 minute the site should load at:

- https://northpointrp.xyz
- https://freddyfoxyten1.github.io/NRP_CAD_test/

A `CNAME` file is included at the repo root and in each Pages deploy.

## Verify

```bash
curl -sI https://northpointrp.xyz/ | head -3
curl -s https://nrp-cad-api.onrender.com/api/public/live-stats
```

Homepage **Members / Online** cards use Render + Supabase. See [`LIVE-SETUP.md`](LIVE-SETUP.md).
