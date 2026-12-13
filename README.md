# Finext QuickBooks legal and OAuth information site

Public repository for the private Finext QuickBooks Online integration's informational pages.

## Status: DRAFT — NOT APPROVED FOR INTUIT SUBMISSION

The legal pages intentionally contain bracketed placeholders and draft notices. Do not submit these URLs to Intuit until all items below are verified and approved.

## Pages
- `/privacy/` — draft privacy policy
- `/terms/` — draft end-user licence agreement
- `/connect/` — connection instructions (not an OAuth handler)
- `/disconnect/` — disconnection instructions
- `/` — service overview

## Required before publication
1. Confirm legal operator name, registered address and support/privacy email.
2. Confirm QuickBooks data scopes and record categories.
3. Inspect deployed n8n workflows and document every data destination.
4. Verify n8n execution-data retention, credential storage, backups and deletion procedures.
5. Confirm hosting region, subprocessors and security controls.
6. Confirm governing law and obtain legal review.
7. Confirm Intuit's required launch, disconnect and connect/reconnect URL behaviour.
8. Replace draft pages with approved text, then enable GitHub Pages and test every URL.

## Security
Never commit Intuit client secrets, OAuth tokens, n8n API keys, webhook secrets or other credentials here. Store secrets in restricted secret management and n8n credentials.

GitHub Pages is static hosting. The `connect` and `disconnect` pages are informational only; they do not implement OAuth callbacks or revoke tokens themselves.
