# Create Deriv V2

This template was generated using `create-deriv-v2`

## Getting started

To run the development server:

```bash
npm run dev
```

To generate a build:

```bash
npm run build
```

## Deploying to Cloudflare Pages

In order to generate a deployment to Cloudflare Pages, ensure that the following secrets are set in the Github Actions:

```bash
CLOUDFLARE_ACCOUNT_ID=****
CLOUDFLARE_API_TOKEN=****
CLOUDFLARE_PROJECT_NAME=****
```

## Generating a test link preview to Cloudflare Pages

In order to generate a test link deployment to Cloudflare Pages, ensure that the following secrets are set in the Github Actions:

```bash
CLOUDFLARE_ACCOUNT_ID=****
CLOUDFLARE_TEST_LINK_TOKEN=****
CLOUDFLARE_PROJECT_NAME=****
```

## Notifications to Slack

To allow notifications to be sent to Slack whenever a new staging build is triggered, ensure that the following secrets are set in the Github Actions:

```bash
SLACK_WEBHOOK=***
```


## LINKSSK BOTFORGE setup

This is an independently branded community project built from the supplied Deriv Bot source.
It is not an official Deriv website and is not endorsed by Deriv.

### Connect a Deriv account

1. Register an application in the Deriv developer area using the exact production URL and callback/redirect URL for your deployment.
2. Set `DERIV_APP_ID` to the numeric App ID issued for that application in your deployment environment.
3. Rebuild and deploy the site. On an unconfigured custom domain, the app intentionally does not fall back to Deriv's official production App ID.
4. Use the site's Deriv sign-in flow. Never paste a Deriv password or API token into this project or share it with anyone.

The source already contains Deriv OAuth callback handling and WebSocket authorization. A working live connection still depends on a valid App ID, approved redirect URL, HTTPS hosting, and the Deriv account's authorization.
