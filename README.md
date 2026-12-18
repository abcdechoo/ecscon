# ECScon — public information and policy site

This repository contains the public information website and policy drafts for **ECScon**, a social media management and analytics product developed under the ECSoficient brand.

## Pages
- `index.html` — ECScon product overview
- `privacy.html` — preliminary privacy policy
- `terms.html` — preliminary terms of service
- `support.html` — support contact
- `assets/style.css` — shared styles

## GitHub Pages
After reviewing and merging the website changes, enable GitHub Pages in repository Settings → Pages:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/(root)`

After the repository is renamed to `ECScon` (or the lowercase slug `ecscon`), the expected URLs are:
- `https://abcdechoo.github.io/ecscon/`
- `https://abcdechoo.github.io/ecscon/privacy.html`
- `https://abcdechoo.github.io/ecscon/terms.html`
- `https://abcdechoo.github.io/ecscon/support.html`

These URLs are proposed only; they are not live until the repository rename, Pages configuration, and deployment are completed and verified.

## Before publication or TikTok review
1. Replace the legal-operator placeholder with the developer's correct legal identity and suitable contact details.
2. Confirm the actual OAuth architecture, backend provider, data locations, token storage/security controls, logs, retention, deletion process, and any subprocessors. Update the Privacy Policy to match implemented behavior.
3. Review the Terms and Privacy Policy for applicable law and the actual release. These drafts are not legal advice.
4. Verify all links and page accessibility after deployment.
5. Confirm the final URLs and current TikTok app-review requirements in TikTok Developer Portal.

Do not claim a security control, data-retention period, deletion capability, or integration is implemented until it has been built and verified.

## Project identity
ECScon is an Obsidian plugin and planned software product developed by an individual developer using the ECSoficient name as a developer brand. This repository does not represent ECSoficient as a registered corporation or DTI-registered business.
