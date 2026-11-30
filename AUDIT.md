# Publication audit

This repository was audited before publication with the course audit prompt,
run by an AI coding assistant (Claude) from the repository root. The audit
itself was read-only: it did not change files, run project code, commit or
push. Fixes were made afterwards on the `docs-and-audit` branch and merged
through a pull request. Secret values are not reproduced here.

## Run 1 — before fixes (2026-11-30)

### What was checked

- All 13 tracked files on `main`, the contents of `focus-tab.zip`, and every
  file version in the Git history (2 commits).
- Git status, untracked and ignored files, commit author and committer
  emails.
- Secrets: API keys, OAuth client secrets, tokens, passwords, private keys.
- Personal data: name, email, phone number, school, employer, local file
  paths, CV details, and metadata inside the PNG icons.
- Files that should be excluded, `.gitignore` rules, setup instructions,
  configuration examples, and the README against the seven required topics.

### Issues found

| # | Type | Finding | Location |
|---|---|---|---|
| C1 | Confirmed | No README at the repository root; the existing one covered setup only (no data collection, persistence rationale, learning, limitations/assistance) and had no screenshot | `README.md` |
| C2 | Confirmed | No `.gitignore`; nothing stopped a private signing key (`*.pem`), a packed build or OS/editor files from being committed | `.gitignore` |
| C3 | Confirmed | Generated file tracked: `focus-tab.zip` was an exact copy of `focus-tab/` | `focus-tab.zip` |
| C4 | Confirmed | No audit record | `AUDIT.md` |
| R1 | Improvement | The old setup text said "Unzip the folder", which no longer fits once the zip is removed | `focus-tab/README.md` |
| R2 | Improvement | The PM document's file name had spaces and sat in the root | PM document |
| R3 | Improvement | The `tabs` permission was not explained against the PM document's permission list | `manifest.json` |

### Checked, no action needed

- `manifest.json` → `key` is an RSA **public** key that fixes the extension
  ID, so the OAuth client keeps working. It is not a secret. No private key
  exists in the files or the history.
- `manifest.json` → `oauth2.client_id` is the placeholder
  `YOUR_CLIENT_ID.apps.googleusercontent.com`.
- No secrets and no personal data in the files, the zip, the icons or the
  history. All commits use the GitHub noreply address.

## Fixes made

| Finding | Fix |
|---|---|
| C1, R1, R3 | New root `README.md` with Purpose, Data collection, Data persistence, User interaction, Setup, Learning, Limitations and assistance, plus `docs/screenshot.png`. The setup steps of `focus-tab/README.md` were folded in and that file removed, so there is one source of truth. The permissions table explains `tabs`. |
| C2 | Added `.gitignore` for `*.pem`, `*.crx`, `*.zip`, OS and editor files. |
| C3 | Removed `focus-tab.zip` from the repository; it can be rebuilt from `focus-tab/`. |
| C4 | This file. |
| R2 | Moved the PM document to `docs/pm-document.md` (content unchanged). |

The screenshot was taken from the real extension loaded in Chromium, with
sample tasks and fictional calendar events, and contains no personal data.

## Run 2 — after fixes (2026-11-30)

Same prompt and checks on the `docs-and-audit` branch.

- Working tree clean; 14 tracked files; no generated or local files tracked.
- `.gitignore` verified with `git check-ignore`: `*.pem`, `*.zip`, `*.crx`,
  `.DS_Store` and `.vscode/` are ignored; project files are not.
- Secrets and personal-data scans over all files and every version in the
  history (including the removed zip): no findings.
- README contains all seven sections; its links (`docs/screenshot.png`,
  `docs/pm-document.md`, `AUDIT.md`) resolve.
- Result: no remaining confirmed issues.

In addition (outside the read-only audit), the unpacked extension was loaded
in headless Chromium and checked: the extension ID matches the `key`, a
dashboard tab opens on install, tasks can be added, ticked, deleted and
survive a reload, the timer runs, stays in sync across two tabs, pauses and
resets, settings apply, the calendar shows the "not set up" message without a
client ID, **Delete all data** empties storage, and there were no JavaScript
errors.

## Remaining limitations

- Google Calendar sign-in could not be verified end to end: it needs a real
  OAuth client and Google account (README, Setup step 2).
- The PM document's "10 restarts" and "after a Chrome update" criteria need a
  real Chrome profile and were not tested automatically.
- The audit cannot see files on the author's computer outside the repository
  (for example a `.pem` created by "Pack extension"); `.gitignore` now blocks
  it from being committed.
- `focus-tab.zip` remains in the Git history of the first version. It
  contains only the same public files as `focus-tab/`, so the history was not
  rewritten.
- Finding no issues does not prove the project is safe.
