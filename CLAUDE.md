# StashSpot — Project Context

Storage-location tracker: photograph an item when you put it away, write one short line
about where it went, search for it months later. See `README.md` for the pitch and stack.

## Key design decisions (already made — do not relitigate without cause)

- **Records belong to a household, not a user.** Every item is keyed by a household ID
  resolved server-side from the Cognito token. Do not build per-user records and retrofit
  sharing later — it's a schema change, not a feature toggle. See `docs/SPEC.md` for the
  table design.
- **Location is free text by default**, with optional structured fields
  (`room` / `furniture` / `shelf`). Faster to enter and faster to build than a fully
  structured form.
- **Photos never pass through Lambda.** Client requests a presigned S3 URL, uploads
  directly, and sends back only the object key.
- **`householdId` is never accepted from the client** — always derived server-side from the
  Cognito JWT.

## Build priority (strict order)

1. **P0 — MVP.** Auth, photo upload, create record, list, keyword search. Text input only.
2. **P1 — UX.** Category filter, thumbnail grid, household sharing view.
3. **P2 — nice to have.** Bedrock category auto-tagging.
4. **P3 — cut unless everything else is done.** Voice input via Transcribe.

## Conventions

- Keep infra as code (CDK) so the deploy is reproducible.
- No secrets in the repo — this repo is public.

## Related files

- `README.md` — stack, status
- `docs/SPEC.md` — data model, API surface, screens
