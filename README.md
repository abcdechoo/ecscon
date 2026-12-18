# ECScon — public information and policy site

This repository contains the public information website and policy drafts for **ECScon**, a social media management and analytics product developed under the ECSoficient brand.

## Pages
- `index.html` — ECScon product overview
- `privacy.html` — preliminary privacy policy
- `terms.html` — preliminary terms of service
- `support.html` — support contact
- `assets/style.css` — shared styles

## GitHub Pages
GitHub Pages is configured to deploy from `main` at the repository root (`/(root)`). Verify the deployment status in the repository Actions tab and test each published URL in a private browser window.

The expected public URLs are:
- `https://abcdechoo.github.io/ecscon/`
- `https://abcdechoo.github.io/ecscon/privacy.html`
- `https://abcdechoo.github.io/ecscon/terms.html`
- `https://abcdechoo.github.io/ecscon/support.html`

The URLs depend on a successful GitHub Pages deployment. Do not submit them to TikTok until each page is publicly accessible and the policy content is complete.

## Before publication or TikTok review
1. Confirm that the operator identity and public contact details are accurate and intentionally published.
2. Supabase has been selected as the intended backend/database provider. Deploy and configure it, then verify the OAuth architecture, data region, token storage/security controls, logs, retention, deletion process, and any additional subprocessors. Update the Privacy Policy to match actual behavior.
3. Review the Terms and Privacy Policy for applicable law and the actual release. These drafts are not legal advice.
4. Verify all links and page accessibility after deployment.
5. Confirm the final URLs, verify URL ownership in TikTok Developer Portal, and meet the current app-review requirements.

Do not claim a security control, data-retention period, deletion capability, or integration is implemented until it has been built and verified.

## Project identity
ECScon is an Obsidian plugin and planned software product developed by an individual developer using the ECSoficient name as a developer brand. This repository does not represent ECSoficient as a registered corporation or DTI-registered business.
