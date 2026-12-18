# ECScon — public information and policy site

This repository contains the public information website for **ECScon**, an Obsidian plugin in development under the **ECSoficient** developer brand.

## Pages

- `index.html` — product overview and current development status
- `privacy.html` — development-stage privacy notice
- `terms.html` — development-stage terms
- `support.html` — support contact and current integration status
- `assets/style.css` — shared ECSoficient-inspired visual styles

## GitHub Pages

GitHub Pages is configured to deploy from the `main` branch at the repository root (`/(root)`).

Expected public URLs:

- https://abcdechoo.github.io/ecscon/
- https://abcdechoo.github.io/ecscon/privacy.html
- https://abcdechoo.github.io/ecscon/terms.html
- https://abcdechoo.github.io/ecscon/support.html

These URLs must be checked after each deployment. A configured Pages source does not by itself prove that the latest deployment succeeded or that every page is accessible.

## Current product status

The current plugin build includes a Dashboard, a content-planning workspace connection, an Accounts interface, and analytics data structures. TikTok OAuth, live TikTok API retrieval, server-side credential storage, token refresh, and account deletion workflows are not yet implemented and verified.

The intended architecture is:

- Content-planning notes and dashboard workspace data remain in the user's local Obsidian vault.
- A future separate account-connection service handles connected-account records and OAuth credentials.
- Supabase is the selected intended backend/database provider. The production project has not yet been deployed or configured for ECScon.

Do not describe planned services or security controls as operational. In particular, do not claim token encryption, key management, retention periods, deletion automation, hosting region, or subprocessors until they have been configured and verified.

## Before TikTok production review

1. Complete and test the actual OAuth flow and approved API scopes.
2. Deploy and configure the backend; verify its data region, access controls, token encryption/key management, logs, backups, and service providers.
3. Implement and test disconnect, token revocation, and deletion of associated server-side records.
4. Set and document retention periods and the handling of user requests.
5. Update the Privacy Policy and Terms to match the deployed product and actual data flows.
6. Confirm the final public URLs load successfully and contain no placeholders or contradictory draft notes.
7. Check TikTok's current app-review requirements and submit only when the integration and demonstration are ready.

These documents are development drafts, not legal advice. Review them for applicable law and the actual release before production use.

## Project identity

ECScon is developed by an individual developer using ECSoficient as a developer brand. This repository does not represent ECSoficient as a registered corporation or DTI-registered business.
