# StashSpot

Photograph an item when you put it away, write one short line about where it went, search
for it when you need it back. Built for *koromogae* (衣替え) — Japan's twice-yearly seasonal
wardrobe rotation — where a full year passes between storing something and needing it again.

Entry for the AWS **Full Stack Challenge** (Aug 19–21, 2026).

## Stack

- **Frontend** — React (SPA), static-hosted via S3 + CloudFront
- **Auth** — Amazon Cognito (Hosted UI)
- **API** — Amazon API Gateway (HTTP API) + AWS Lambda
- **Data** — Amazon DynamoDB (single table)
- **Photos** — S3, uploaded via presigned URL, served through CloudFront
- **AI (P2)** — Amazon Bedrock, image → category tag
- **Infra** — AWS CDK

## Docs

- [`docs/SPEC.md`](docs/SPEC.md) — data model, API surface, screens, out-of-scope list

## Status

Pre-implementation. See `docs/SPEC.md` for the design.
