# Publishing Rules (Sensitive Data Safety)

These are the rules I will follow before pushing anything public from this repo.

## Required Checks

- Scan all files for credentials, tokens, secrets, API keys, cookies, or session IDs.
- Replace any login details or account identifiers with `[REDACTED]`.
- Remove private URLs, invite links, or non-public endpoints.
- Verify that docs do not include customer data or private business information.
- Confirm that code snippets do not contain private keys, seed phrases, or wallet mnemonics.
- Search for common secret patterns:
  - `api_key`
  - `apikey`
  - `token`
  - `secret`
  - `password`
  - `bearer`
  - `private_key`
  - `mnemonic`
  - `seed`

## Commit Discipline

- Commit in small, traceable steps with descriptive messages.
- Run the safety checks before every push.
- Never push if any redaction is incomplete.

## Quick Scan Command

```bash
rg -n -i "api_key|apikey|token|secret|password|bearer|private_key|mnemonic|seed" .
```
