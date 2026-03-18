# Cloudflare Pages Deployment

## Deploy via Wrangler
```bash
wrangler pages deploy ./out --project-name my-app
```

## CI/CD (GitHub Actions)
```yaml
- name: Deploy to Cloudflare Pages
  uses: cloudflare/pages-action@v1
  with:
    apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
    projectName: my-app
    directory: out
```

## Custom Domain
Set in Cloudflare Dashboard → Pages → Custom Domains.
