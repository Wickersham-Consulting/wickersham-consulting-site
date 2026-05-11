# wickershamconsulting.com

Brochure site for Wickersham Consulting. Astro + Tailwind, hosted on S3 + CloudFront.

## Develop

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
```

Output goes to `dist/`. The GitHub Actions workflow at `.github/workflows/deploy.yml`
syncs that directory to S3 and invalidates the CloudFront distribution on every
push to `main`.

Deploy targets are wired up in the WC infra repo under `live/wickersham_consulting.tf`.
The site repo expects three GitHub secrets matching the module outputs:
`AWS_DEPLOY_ROLE_ARN`, `BUCKET_NAME`, `DISTRIBUTION_ID`.
