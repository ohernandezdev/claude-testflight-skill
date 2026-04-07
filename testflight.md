# TestFlight — App Store Connect CLI

Skill for querying App Store Connect API: builds, beta status, crash diagnostics, testers, and feedback.

## Arguments: $ARGUMENTS

Subcommands:
- `status` — Latest builds with processing state and beta status
- `crashes [buildNumber]` — Diagnostic signatures for a build (default: latest)
- `testers` — List beta testers and their status
- `feedback [buildNumber]` — Beta review submission status for a build
- `apps` — List all apps in the account
- `detail [buildNumber]` — Full detail for a specific build

## Configuration

The skill requires three values. Load them in this order:
1. Shell environment (`$ASC_KEY_ID`, `$ASC_ISSUER_ID`, `$ASC_KEY_PATH`)
2. If not set, read from `~/.appstoreconnect/config` (format: `KEY_ID=value`, one per line):
   ```bash
   eval $(grep -v '^#' ~/.appstoreconnect/config | sed 's/^/export ASC_/; s/KEY_ID/KEY_ID/; s/ISSUER_ID/ISSUER_ID/; s/KEY_PATH/KEY_PATH/')
   ```
   Mapping: `KEY_ID` → `ASC_KEY_ID`, `ISSUER_ID` → `ASC_ISSUER_ID`, `KEY_PATH` → `ASC_KEY_PATH`
3. If still missing, tell the user to run setup (see README)

## JWT Token Generation

Generate a short-lived (15 min) JWT for auth:

```bash
TOKEN=$(ASC_KEY_ID="$ASC_KEY_ID" ASC_ISSUER_ID="$ASC_ISSUER_ID" ASC_KEY_PATH="$ASC_KEY_PATH" python3 -c "
import os, time, jwt
key_id = os.environ['ASC_KEY_ID']
issuer_id = os.environ['ASC_ISSUER_ID']
with open(os.path.expanduser(os.environ['ASC_KEY_PATH'])) as f:
    pk = f.read()
now = int(time.time())
print(jwt.encode({'iss': issuer_id, 'iat': now, 'exp': now + 900, 'aud': 'appstoreconnect-v1'}, pk, algorithm='ES256', headers={'kid': key_id}))
")
```

If PyJWT is not installed, tell the user: `pip install PyJWT`

## API Details

- Base: `https://api.appstoreconnect.apple.com/v1`
- Auth header: `Authorization: Bearer $TOKEN`
- URL-encode bracket parameters: use `fields%5Bbuilds%5D` not `fields[builds]`

## Subcommand: status

1. Fetch latest 5 builds sorted by upload date:
   ```
   GET /builds?sort=-uploadedDate&limit=5
   ```
2. For each build, fetch its `buildBetaDetail` to get `internalBuildState` and `externalBuildState`:
   ```
   GET /buildBetaDetails/{buildId}
   ```
3. Present as a table:
   | Build | Uploaded | Processing | Internal Beta | External Beta |
   |-------|----------|------------|---------------|---------------|

## Subcommand: crashes [buildNumber]

1. If buildNumber given, find build ID: `GET /builds?filter%5Bversion%5D={buildNumber}&sort=-uploadedDate&limit=1`
2. If no buildNumber, use the latest build
3. Fetch diagnostic signatures: `GET /builds/{id}/diagnosticSignatures?limit=20`
4. For each signature, fetch logs: `GET /diagnosticSignatures/{id}/logs?limit=5`
5. Present crash groups with:
   - Signature name/description
   - Crash count (weight)
   - Sample stack trace if available

Note: Diagnostics return 404 if Apple hasn't processed them yet (24-48h after upload). Tell the user.

## Subcommand: testers

1. Fetch beta testers: `GET /betaTesters?limit=50`
2. Present as table:
   | Name | Email | Invite Type | State |
   |------|-------|-------------|-------|

## Subcommand: feedback [buildNumber]

1. Find build ID (same as crashes)
2. Fetch beta review submission: `GET /betaAppReviewSubmissions?filter%5Bbuild%5D={buildId}`
3. Present submission status and review state

## Subcommand: apps

1. Fetch all apps: `GET /apps?limit=10&fields%5Bapps%5D=name%2CbundleId`
2. Present as table:
   | App ID | Name | Bundle ID |
   |--------|------|-----------|

## Subcommand: detail [buildNumber]

1. Find build ID
2. Fetch build + buildBetaDetail + preReleaseVersion
3. Present all attributes in a readable format

## Error Handling

- **401**: Token expired or invalid key. Regenerate.
- **403**: Key role insufficient. User needs Admin for some write endpoints.
- **404 on diagnostics**: Normal for builds < 48h old. Tell the user.
- **429**: Rate limited. Wait and retry.
- **Empty response / JSON parse error**: Likely a curl issue with bracket encoding. Ensure URL-encoded params.

## Output Style

- Use markdown tables for lists
- Use bullet points for detail views
- Show build number prominently
- Convert timestamps to relative time when possible ("2 hours ago")
- If no argument provided, default to `status`
