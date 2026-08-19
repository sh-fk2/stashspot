# StashSpot — Spec

## Core loop

**Store:** photo → one line about where it went → saved.
**Retrieve:** search or browse → see photo + location → go get it.

Everything else is secondary to keeping those two paths short.

## Data model (DynamoDB, single table)

Scoped by household, not by user — see CLAUDE.md for why this matters.

| Attribute | Type | Notes |
|---|---|---|
| `PK` | S | `HOUSEHOLD#<householdId>` |
| `SK` | S | `ITEM#<itemId>` (ULID — sortable by creation time) |
| `name` | S | Item name, user-entered |
| `location` | S | Free text, e.g. `押入れ上段 右の衣装ケース` |
| `locationParts` | M | Optional structured form: `{room, furniture, shelf}` |
| `note` | S | Optional |
| `category` | S | User-set or Bedrock-suggested (P2) |
| `photoKey` | S | S3 object key |
| `createdBy` | S | Cognito `sub` |
| `createdAt` | N | Epoch ms |
| `updatedAt` | N | Epoch ms |

**Household membership** (same table):

| Attribute | Value |
|---|---|
| `PK` | `USER#<cognitoSub>` |
| `SK` | `HOUSEHOLD#<householdId>` |
| `role` | `owner` \| `member` |

Lookup flow: authenticated request → resolve `householdId` from `USER#<sub>` → all
item queries scope to that household. A user in no household gets one created on first login.

**Search (MVP):** `Query` on `PK = HOUSEHOLD#<id>` and filter client-side or in Lambda on
`name` / `location` / `note` substring match. Household item counts are small (hundreds,
not millions) — do not reach for OpenSearch. If it gets slow, add a GSI on `category` first.

## API surface

All endpoints require a Cognito JWT. `householdId` is derived server-side from the token —
never accept it from the client.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/items` | Create a record |
| `GET` | `/items` | List (supports `?q=` and `?category=`) |
| `GET` | `/items/{id}` | Single record |
| `PATCH` | `/items/{id}` | Edit |
| `DELETE` | `/items/{id}` | Remove |
| `POST` | `/uploads` | Returns a presigned S3 PUT URL for the photo |
| `GET` | `/household` | Current household + members |
| `POST` | `/household/invite` | Invite code for a second member (P1) |

Photo upload: client asks `/uploads` for a presigned URL, PUTs the file directly to S3,
then sends the returned `photoKey` with `POST /items`. Photos never pass through Lambda —
that path gets expensive and hits payload limits.

## Screens

1. **Login** — Cognito Hosted UI. No custom auth screens; not worth the hours.
2. **Add item** — camera/file picker, name, location (single free-text field),
   optional note. One screen, no wizard.
3. **List** — thumbnail grid, most recent first. Search box at top.
4. **Detail** — full photo, all fields, edit / delete.
5. **Household** (P1) — members, invite code.

## Deliberately out of scope

Listed here so they don't creep in mid-build:

- Voice input (P3 — Transcribe)
- Barcode / receipt scanning
- Quantity or stock tracking (this is a *location* tracker, not inventory)
- Reminders and notifications
- Offline mode
- Multiple households per user

## Open questions

- Does free-text location actually retrieve well after a year, or is structure needed?
  → answer from the prototype, record the answer in the article.
- How large should uploaded photos be resized to client-side before upload?
  (Storage cost and upload time both matter; 1024px longest edge is a reasonable start.)
