# /testflight — Claude Code Skill

Query App Store Connect directly from Claude Code. Get build status, crash diagnostics, beta testers, and feedback without leaving your terminal.

## Setup

### 1. Get an App Store Connect API Key

1. Go to [App Store Connect → Users & Access → Integrations → Keys](https://appstoreconnect.apple.com/access/integrations/api)
2. Click **Generate API Key**
3. Name it anything (e.g., "Claude Code")
4. Select **Developer** role (or **Admin** for full access)
5. Download the `.p8` file
6. Note the **Key ID** and **Issuer ID** from the page

### 2. Store your credentials

```bash
mkdir -p ~/.appstoreconnect
mv ~/Downloads/AuthKey_XXXXXXXXXX.p8 ~/.appstoreconnect/
chmod 600 ~/.appstoreconnect/AuthKey_XXXXXXXXXX.p8

cat > ~/.appstoreconnect/config << EOF
KEY_ID=XXXXXXXXXX
ISSUER_ID=your-issuer-uuid-here
KEY_PATH=~/.appstoreconnect/AuthKey_XXXXXXXXXX.p8
EOF

chmod 600 ~/.appstoreconnect/config
```

### 3. Install PyJWT

```bash
pip install PyJWT
```

### 4. Add the skill to your project

Copy `testflight.md` to `.claude/commands/testflight.md` in your project.

Or add it globally:

```bash
mkdir -p ~/.claude/commands
cp testflight.md ~/.claude/commands/testflight.md
```

## Usage

```
/testflight status              # Latest builds with beta status
/testflight crashes [build#]    # Crash diagnostics (default: latest build)
/testflight testers             # List beta testers
/testflight feedback [build#]   # Beta review submission status
/testflight apps                # List all apps in your account
/testflight detail [build#]     # Full detail for a specific build
/testflight                     # Defaults to status
```

## Example Output

```
/testflight status

| Build | Uploaded   | Processing | Internal Beta  | External Beta          |
|-------|------------|------------|----------------|------------------------|
| 32    | 2026-04-07 | VALID      | IN_BETA_TESTING| READY_FOR_BETA_SUBMISSION |
| 30    | 2026-04-07 | VALID      | IN_BETA_TESTING| READY_FOR_BETA_SUBMISSION |
| 4     | 2026-04-05 | VALID      | PROCESSING     | —                      |
```

## Requirements

- Python 3.8+ with `PyJWT` (`pip install PyJWT`)
- App Store Connect API Key (`.p8` file)
- Claude Code (CLI, desktop app, or IDE extension)

## Notes

- Crash diagnostics take 24-48h after upload to become available from Apple
- Developer role works for all read operations
- Admin role needed if you want to submit builds for review via the API
- The JWT token is generated fresh for each invocation (15 min TTL)
- No data is stored or transmitted beyond the App Store Connect API

## License

MIT
